# Group Chat Design

Date: 2026-06-21
Status: Approved for planning

## Goal

Add a first-version group chat mode to OrangeChat where one human user chats with exactly two AI Assistants in the same conversation. The feature should reuse the existing chat UI, message model, provider pipeline, tools, memory, transformers, and persistence where practical, while keeping direct one-assistant chats and group chats clearly separated in data and behavior.

The first version is not a multi-human or remote realtime chat feature. It is a local group conversation orchestration feature.

## Scope

In scope:

- A new group conversation type alongside existing direct conversations.
- Group conversations with exactly two AI Assistant members.
- A configurable per-group maximum number of AI replies generated after one user message.
- Per-Assistant group reply settings:
  - trigger mode
  - reply intensity
  - judge model
- A judge-model gate that decides whether an Assistant should reply.
- AI-to-AI cascades until no Assistant wants to reply or the group hard limit is reached.
- A virtual "All group chats" entry in the existing Assistant picker area.

Out of scope for the first version:

- Multi-human chat.
- Remote realtime sync between users or devices.
- More than two AI Assistants in a group.
- Per-group overrides for an Assistant's group reply settings.
- Showing judge reasons in the normal chat UI.

## Data Model

Add a conversation type:

```kotlin
enum class ConversationType {
    DIRECT,
    GROUP
}
```

Extend `Conversation`:

```kotlin
data class Conversation(
    val type: ConversationType = ConversationType.DIRECT,
    val groupConfig: GroupConversationConfig? = null,
    ...
)
```

Add group configuration:

```kotlin
data class GroupConversationConfig(
    val assistantIds: List<Uuid>,
    val maxAiRepliesPerUserMessage: Int,
)
```

First-version validation:

- `assistantIds.size == 2`
- `maxAiRepliesPerUserMessage > 0`

`Conversation.assistantId` remains for direct conversations. For group conversations, it should keep the existing default assistant id to reduce migration risk, but group business logic must use `groupConfig.assistantIds` instead of `assistantId`.

## Message Sender

Do not add new values to `MessageRole`. Instead, add optional sender metadata to `UIMessage`:

```kotlin
val sender: MessageSender? = null
```

Suggested sender model:

```kotlin
sealed class MessageSender {
    data object User : MessageSender()
    data class Assistant(val assistantId: Uuid) : MessageSender()
}
```

Behavior:

- Group user messages must have `MessageSender.User`.
- Group AI messages must have `MessageSender.Assistant(assistantId)`.
- Old direct-chat messages may have `sender == null`.
- Direct-chat code can keep using `role` as the primary behavior signal.

## Assistant Group Reply Settings

Group reply settings belong to each Assistant globally, not to each group membership.

```kotlin
data class AssistantGroupChatSetting(
    val triggerMode: GroupReplyTriggerMode,
    val replyIntensity: ReplyIntensity,
    val judgeModelId: Uuid?,
)
```

Trigger modes:

```kotlin
enum class GroupReplyTriggerMode {
    USER_ONLY,
    USER_AND_USER_TRIGGERED_AI,
    ANY_MESSAGE
}
```

Reply intensity:

```kotlin
enum class ReplyIntensity {
    VERY_HIGH,
    HIGH,
    MEDIUM,
    LOW,
    VERY_LOW
}
```

Meaning:

- `USER_ONLY`: only consider replying to user messages.
- `USER_AND_USER_TRIGGERED_AI`: consider replying to user messages and AI replies that were directly triggered by a user message.
- `ANY_MESSAGE`: consider replying to user messages and any AI message.

Judge model fallback:

1. `Assistant.groupChatSetting.judgeModelId`
2. Assistant chat model
3. global default chat model
4. skip this Assistant for judging if no usable model exists

## Drawer Scope

The "All group chats" entry must be placed in the existing Assistant picker area near the bottom of the chat drawer. It is not a conversation item and must not appear inside the middle conversation history list.

Represent the drawer filter explicitly:

```kotlin
sealed class ConversationScope {
    data class Assistant(val id: Uuid) : ConversationScope()
    data object AllGroups : ConversationScope()
}
```

Behavior:

- `ConversationScope.Assistant(id)` shows direct conversations for that Assistant.
- `ConversationScope.AllGroups` shows all group conversations.
- The middle `ConversationList` stays a list of conversations only.
- "All group chats" is a virtual picker item, not a fake Assistant and not a fake Conversation.

## Persistence

Extend `ConversationEntity`:

- `type`: serialized `ConversationType`, default `DIRECT`
- `group_config`: serialized `GroupConversationConfig?`, default `null`

`MessageNodeEntity.messages` already stores serialized `UIMessage` JSON. Adding optional `sender` to `UIMessage` should be backward-compatible for old messages.

Migration behavior:

- Existing conversations become `DIRECT`.
- Existing conversations have `group_config = null`.
- Existing messages without `sender` continue to deserialize.

Repository behavior:

- Direct conversation queries should filter `type = DIRECT`.
- Group conversation queries should filter `type = GROUP`.
- Existing assistant-specific conversation lists should not include group conversations.
- Add a group conversation list query for the "All group chats" picker scope.

## Group Chat Orchestration

Direct conversations continue through the existing send path. Group conversations use a dedicated group send path, for example `sendGroupMessage`, implemented through a focused orchestrator such as `GroupChatOrchestrator`.

Internal trigger origin:

```kotlin
sealed class GroupTriggerOrigin {
    data object UserMessage : GroupTriggerOrigin()
    data object AiReplyToUserMessage : GroupTriggerOrigin()
    data object AiReplyToAiMessage : GroupTriggerOrigin()
}
```

Algorithm after a user sends a group message:

1. Save the user message with `MessageSender.User`.
2. Start `aiReplyCount = 0`.
3. Treat the user message as `GroupTriggerOrigin.UserMessage`.
4. Select candidate Assistants whose `triggerMode` allows the current origin.
5. For each candidate, call the judge model and parse JSON.
6. If no candidate replies, stop.
7. If one candidate replies, generate that Assistant's reply.
8. If two candidates reply, randomly choose the first responder.
9. Save the first AI reply with `MessageSender.Assistant(assistantId)`.
10. Increment `aiReplyCount`.
11. If the hard limit is reached, stop.
12. Re-run the judge for the other Assistant against the updated history.
13. If the other Assistant still wants to reply, generate and save its reply.
14. Continue using each generated AI message as the new trigger event.
15. Stop when no Assistant wants to reply or `aiReplyCount >= maxAiRepliesPerUserMessage`.

The same Assistant may speak multiple times during one user-message cascade. This is intentional.

## History Mapping

For both judging and final reply generation, convert the group history into the current Assistant's personal perspective:

- The current Assistant's own previous messages become `assistant` role.
- User messages become `user` role with a user-name prefix.
- The other Assistant's messages become `user` role with an Assistant-name prefix.

Example:

```text
User: What do you think?
Assistant B: I would start from the data model.
```

This avoids changing provider adapters or adding provider-specific custom roles. It also preserves the current Assistant's continuity with its own prior messages.

## Judge Model Prompt

The judge call uses the same Assistant identity and prompt context as the Assistant, but with a manually selectable judge model.

The judge instruction is appended at the end of the conversation history as an `assistant` role message to improve cache reuse. It includes:

- Current trigger sender.
- Trigger origin.
- Assistant trigger mode.
- Assistant reply intensity.
- A strict JSON output contract.

Output contract:

```json
{"reply": true, "reason": "short reason"}
```

Rules:

- The judge reason is for logs and debugging only.
- The judge reason is not injected into final reply generation.
- JSON parse failure means `reply = false`.
- Judge model failure means `reply = false`.

## Final Reply Generation

When the judge allows a reply, the final reply generation uses the Assistant's normal generation behavior:

- System prompt
- memory
- recent-chat reference
- prompt injections
- local/system/search/MCP/plugin tools
- input and output transformers
- streaming behavior

The key difference is that the message list passed to generation is the group history mapped into the current Assistant's personal perspective.

## UI

Group creation:

- Add a first-version "new group chat" entry.
- User chooses exactly two Assistants.
- User configures title and `maxAiRepliesPerUserMessage`.

Assistant detail:

- Add a "Group chat reply" settings section.
- Fields:
  - trigger mode
  - reply intensity
  - judge model

Chat drawer:

- Add "All group chats" to the bottom Assistant picker area.
- Selecting it switches the middle conversation list to group conversations.
- It is not shown as a conversation row.

Chat page:

- Direct chats keep current behavior.
- Group chats show sender names for user and AI messages.
- Message actions should remain compatible where possible.
- Move-to-Assistant should be disabled or replaced for group conversations.

Export:

- Group chat exports should include sender names in message labels.
- Existing direct chat export behavior should remain unchanged.

## Error Handling

- Judge JSON parse failure: treat as no reply and log raw output.
- Judge model call failure: treat as no reply and log the error.
- Final reply generation failure: show an error in the group conversation using the existing chat error pattern.
- Missing Assistant: skip that member.
- Both Assistants missing: save the user message and stop AI orchestration.
- Hard limit reached: stop the cascade and log a debug event.

## Testing

Unit tests for the orchestrator:

- `USER_ONLY` responds only to user messages.
- `USER_AND_USER_TRIGGERED_AI` responds to user messages and AI replies directly triggered by user messages.
- `USER_AND_USER_TRIGGERED_AI` does not respond to AI replies triggered by AI replies.
- `ANY_MESSAGE` can participate in AI-to-AI cascades.
- When both Assistants want to reply, order is randomized.
- The second Assistant re-runs judgment after the first Assistant reply is saved.
- The same Assistant may reply multiple times in one cascade.
- The hard limit stops the cascade by AI message count.
- Invalid judge JSON produces no reply.

Persistence and migration tests:

- Old conversations migrate to `DIRECT`.
- Old conversations have no group config.
- Group config saves and loads correctly.
- Old messages without `sender` deserialize correctly.

UI or VM verification:

- Assistant picker can select `AllGroups`.
- Direct scope and group scope use different repository queries.
- Group chat messages display sender names.

## Implementation Notes

Prefer adding focused group-chat types and orchestration helpers instead of folding group behavior into the existing direct-chat path. The direct path is already mature; group chat should adapt around it and reuse lower-level generation components rather than changing direct-chat assumptions everywhere.

The first implementation plan should start from model and migration work, then repository scope queries, then the orchestrator, then UI wiring.

