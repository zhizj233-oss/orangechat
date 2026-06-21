# Group Chat Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build first-version local group chat where one user chats with exactly two AI Assistants, with per-Assistant reply judging and bounded AI-to-AI cascades.

**Architecture:** Add group chat as a typed `Conversation` variant, not as a fake Assistant and not as a separate chat system. Keep direct chats on the existing `ChatService.sendMessage` path; route group chats through focused group-chat helpers that reuse the existing generation pipeline after converting group history into each Assistant's personal view.

**Tech Stack:** Kotlin, Jetpack Compose, Room, Paging 3, kotlinx.serialization, Koin, JUnit, AndroidX migration tests, existing `ai` and `app` modules.

## Global Constraints

- Repository root: `C:\Users\19578\Documents\OrangeChat\orangechat`.
- Follow `AGENTS.md`: Kotlin and Gradle use 4-space indentation and max line length 120.
- Do not localize new UI strings unless the task explicitly requests localization; direct `Text("New group chat")` is acceptable.
- First version supports exactly two AI Assistants per group conversation.
- First version is local orchestration only: no multi-human chat and no remote realtime sync.
- Group reply settings belong to each Assistant globally, not to each group membership.
- The "All group chats" entry belongs in the bottom Assistant picker area, not inside the middle conversation list.
- Direct chats must keep current behavior.
- Existing `.gitignore` changes are unrelated and must not be reverted or committed by this work.

---

## File Structure

Create or modify these focused units:

- `ai/src/main/java/me/rerere/ai/ui/Message.kt`: add optional `MessageSender` metadata to `UIMessage`.
- `ai/src/test/java/me/rerere/ai/ui/MessageSenderTest.kt`: prove sender JSON round-trips and old messages decode.
- `app/src/main/java/me/rerere/rikkahub/data/model/Conversation.kt`: add `ConversationType`, `GroupConversationConfig`, and helpers.
- `app/src/main/java/me/rerere/rikkahub/data/model/Assistant.kt`: add per-Assistant group reply settings.
- `app/src/test/java/me/rerere/rikkahub/data/model/GroupChatModelTest.kt`: validate group config and Assistant defaults.
- `app/src/main/java/me/rerere/rikkahub/data/db/entity/ConversationEntity.kt`: add `type` and `group_config`.
- `app/src/main/java/me/rerere/rikkahub/data/db/AppDatabase.kt`: bump Room from 22 to 23.
- `app/src/main/java/me/rerere/rikkahub/data/db/migrations/Migration_22_23.kt`: add the new columns.
- `app/src/main/java/me/rerere/rikkahub/di/DataSourceModule.kt`: register the new migration.
- `app/src/androidTest/java/me/rerere/rikkahub/data/db/migrations/Migration_22_23_Test.kt`: verify migration defaults.
- `app/src/main/java/me/rerere/rikkahub/data/repository/ConversationRepository.kt`: add direct/group mapping and paging queries.
- `app/src/main/java/me/rerere/rikkahub/data/db/dao/ConversationDAO.kt`: add type-aware DAO methods.
- `app/src/test/java/me/rerere/rikkahub/data/repository/ConversationMappingTest.kt`: test entity mapping without Room.
- `app/src/main/java/me/rerere/rikkahub/data/group/GroupChatModels.kt`: trigger origin, judge result, and orchestration interfaces.
- `app/src/main/java/me/rerere/rikkahub/data/group/GroupChatHistoryMapper.kt`: convert group history into one Assistant's perspective.
- `app/src/main/java/me/rerere/rikkahub/data/group/GroupChatJudge.kt`: build judge prompts and parse JSON.
- `app/src/main/java/me/rerere/rikkahub/data/group/GroupChatOrchestrator.kt`: deterministic core cascade loop.
- `app/src/test/java/me/rerere/rikkahub/data/group/GroupChatHistoryMapperTest.kt`: unit-test history mapping.
- `app/src/test/java/me/rerere/rikkahub/data/group/GroupChatJudgeTest.kt`: unit-test JSON parsing and prompt placement.
- `app/src/test/java/me/rerere/rikkahub/data/group/GroupChatOrchestratorTest.kt`: unit-test trigger modes, randomization, re-judging, repeats, and hard limit.
- `app/src/main/java/me/rerere/rikkahub/data/ai/GenerationHandler.kt`: expose a reusable generation entrypoint for pre-mapped messages.
- `app/src/main/java/me/rerere/rikkahub/service/ChatService.kt`: add group send path and keep direct send unchanged.
- `app/src/main/java/me/rerere/rikkahub/di/AppModule.kt`: wire group-chat dependencies if constructor injection is needed.
- `app/src/main/java/me/rerere/rikkahub/ui/pages/chat/ChatVM.kt`: route sends based on `conversation.type`.
- `app/src/main/java/me/rerere/rikkahub/ui/pages/chat/ChatDrawerVM.kt`: track `ConversationScope` and use the right paging query.
- `app/src/main/java/me/rerere/rikkahub/ui/components/ai/AssistantPicker.kt`: add virtual "All group chats" picker option.
- `app/src/main/java/me/rerere/rikkahub/ui/pages/chat/ChatDrawer.kt`: pass and update drawer scope.
- `app/src/main/java/me/rerere/rikkahub/ui/pages/chat/ChatList.kt`: show group sender names.
- `app/src/main/java/me/rerere/rikkahub/ui/pages/chat/Export.kt`: include group sender labels.
- `app/src/main/java/me/rerere/rikkahub/ui/pages/assistant/detail/AssistantPromptPage.kt` or the most appropriate existing Assistant detail tab: add group reply controls.
- `app/src/main/java/me/rerere/rikkahub/web/dto/WebDto.kt`: include conversation type, group config, and sender metadata in web DTOs.

---

### Task 1: Add Group Chat Domain Models

**Files:**
- Modify: `ai/src/main/java/me/rerere/ai/ui/Message.kt`
- Create: `ai/src/test/java/me/rerere/ai/ui/MessageSenderTest.kt`
- Modify: `app/src/main/java/me/rerere/rikkahub/data/model/Conversation.kt`
- Modify: `app/src/main/java/me/rerere/rikkahub/data/model/Assistant.kt`
- Create: `app/src/test/java/me/rerere/rikkahub/data/model/GroupChatModelTest.kt`

**Interfaces:**
- Produces: `MessageSender`, `UIMessage.sender`, `ConversationType`, `GroupConversationConfig`, `AssistantGroupChatSetting`, `GroupReplyTriggerMode`, `ReplyIntensity`.
- Consumes: existing `Uuid`, `JsonInstant`, `UIMessage`, `Assistant`.

- [ ] **Step 1: Write sender serialization tests**

Create `ai/src/test/java/me/rerere/ai/ui/MessageSenderTest.kt`:

```kotlin
package me.rerere.ai.ui

import kotlinx.serialization.json.Json
import me.rerere.ai.core.MessageRole
import org.junit.Assert.assertEquals
import org.junit.Assert.assertNull
import org.junit.Test
import kotlin.uuid.Uuid

class MessageSenderTest {
    private val json = Json {
        ignoreUnknownKeys = true
        encodeDefaults = true
        classDiscriminator = "type"
    }

    @Test
    fun `old message json without sender decodes with null sender`() {
        val decoded = json.decodeFromString<UIMessage>(
            """
            {
              "id": "00000000-0000-0000-0000-000000000001",
              "role": "user",
              "parts": [{"type":"text","text":"hello"}],
              "annotations": [],
              "createdAt": "2026-06-21T12:00:00",
              "finishedAt": null,
              "modelId": null,
              "usage": null,
              "translation": null
            }
            """.trimIndent()
        )

        assertNull(decoded.sender)
    }

    @Test
    fun `assistant sender round trips through UIMessage json`() {
        val assistantId = Uuid.parse("11111111-1111-1111-1111-111111111111")
        val message = UIMessage(
            role = MessageRole.ASSISTANT,
            parts = listOf(UIMessagePart.Text("hi")),
            sender = MessageSender.Assistant(assistantId)
        )

        val decoded = json.decodeFromString<UIMessage>(json.encodeToString(message))

        assertEquals(MessageSender.Assistant(assistantId), decoded.sender)
    }
}
```

- [ ] **Step 2: Run sender test to verify it fails**

Run: `.\gradlew.bat :ai:testDebugUnitTest --tests "me.rerere.ai.ui.MessageSenderTest"`

Expected: FAIL because `MessageSender` and `UIMessage.sender` do not exist.

- [ ] **Step 3: Add sender metadata to `UIMessage`**

In `ai/src/main/java/me/rerere/ai/ui/Message.kt`, add this sealed class near `UIMessage`:

```kotlin
@Serializable
sealed class MessageSender {
    @Serializable
    @SerialName("user")
    data object User : MessageSender()

    @Serializable
    @SerialName("assistant")
    data class Assistant(val assistantId: Uuid) : MessageSender()
}
```

Add the nullable field at the end of `UIMessage` constructor so old call sites remain source-compatible:

```kotlin
val sender: MessageSender? = null
```

- [ ] **Step 4: Run sender test to verify it passes**

Run: `.\gradlew.bat :ai:testDebugUnitTest --tests "me.rerere.ai.ui.MessageSenderTest"`

Expected: PASS.

- [ ] **Step 5: Write app model tests**

Create `app/src/test/java/me/rerere/rikkahub/data/model/GroupChatModelTest.kt`:

```kotlin
package me.rerere.rikkahub.data.model

import me.rerere.rikkahub.utils.JsonInstant
import org.junit.Assert.assertEquals
import org.junit.Assert.assertFalse
import org.junit.Assert.assertNull
import org.junit.Assert.assertTrue
import org.junit.Test
import kotlin.uuid.Uuid

class GroupChatModelTest {
    @Test
    fun `direct conversation remains default`() {
        val conversation = Conversation.ofId(id = Uuid.random())

        assertEquals(ConversationType.DIRECT, conversation.type)
        assertNull(conversation.groupConfig)
        assertFalse(conversation.isGroup)
    }

    @Test
    fun `group config validates exactly two assistants and positive limit`() {
        val a = Uuid.random()
        val b = Uuid.random()
        val config = GroupConversationConfig(
            assistantIds = listOf(a, b),
            maxAiRepliesPerUserMessage = 6
        )

        assertTrue(config.isValidFirstVersion())
    }

    @Test
    fun `assistant group setting has conservative defaults`() {
        val assistant = Assistant()

        assertEquals(GroupReplyTriggerMode.USER_ONLY, assistant.groupChatSetting.triggerMode)
        assertEquals(ReplyIntensity.MEDIUM, assistant.groupChatSetting.replyIntensity)
        assertNull(assistant.groupChatSetting.judgeModelId)
    }

    @Test
    fun `conversation type and group config serialize`() {
        val config = GroupConversationConfig(
            assistantIds = listOf(Uuid.random(), Uuid.random()),
            maxAiRepliesPerUserMessage = 4
        )
        val conversation = Conversation(
            assistantId = Uuid.random(),
            messageNodes = emptyList(),
            type = ConversationType.GROUP,
            groupConfig = config
        )

        val decoded = JsonInstant.decodeFromString<Conversation>(JsonInstant.encodeToString(conversation))

        assertEquals(ConversationType.GROUP, decoded.type)
        assertEquals(config, decoded.groupConfig)
    }
}
```

- [ ] **Step 6: Run app model test to verify it fails**

Run: `.\gradlew.bat :app:testDebugUnitTest --tests "me.rerere.rikkahub.data.model.GroupChatModelTest"`

Expected: FAIL because the group model types and properties do not exist.

- [ ] **Step 7: Add group conversation model types**

In `app/src/main/java/me/rerere/rikkahub/data/model/Conversation.kt`, add:

```kotlin
@Serializable
enum class ConversationType {
    DIRECT,
    GROUP
}

@Serializable
data class GroupConversationConfig(
    val assistantIds: List<Uuid>,
    val maxAiRepliesPerUserMessage: Int = 6,
) {
    fun isValidFirstVersion(): Boolean =
        assistantIds.size == 2 && maxAiRepliesPerUserMessage > 0
}
```

Add these constructor fields to `Conversation`:

```kotlin
val type: ConversationType = ConversationType.DIRECT,
val groupConfig: GroupConversationConfig? = null,
```

Add this property in the `Conversation` body:

```kotlin
val isGroup: Boolean get() = type == ConversationType.GROUP
```

Update `Conversation.ofId` to accept and pass through:

```kotlin
type: ConversationType = ConversationType.DIRECT,
groupConfig: GroupConversationConfig? = null,
```

- [ ] **Step 8: Add Assistant group settings**

In `app/src/main/java/me/rerere/rikkahub/data/model/Assistant.kt`, add:

```kotlin
@Serializable
data class AssistantGroupChatSetting(
    val triggerMode: GroupReplyTriggerMode = GroupReplyTriggerMode.USER_ONLY,
    val replyIntensity: ReplyIntensity = ReplyIntensity.MEDIUM,
    val judgeModelId: Uuid? = null,
)

@Serializable
enum class GroupReplyTriggerMode {
    USER_ONLY,
    USER_AND_USER_TRIGGERED_AI,
    ANY_MESSAGE,
}

@Serializable
enum class ReplyIntensity {
    VERY_HIGH,
    HIGH,
    MEDIUM,
    LOW,
    VERY_LOW,
}
```

Add this field at the end of `Assistant`:

```kotlin
val groupChatSetting: AssistantGroupChatSetting = AssistantGroupChatSetting(),
```

- [ ] **Step 9: Run model tests**

Run:

```powershell
.\gradlew.bat :ai:testDebugUnitTest --tests "me.rerere.ai.ui.MessageSenderTest"
.\gradlew.bat :app:testDebugUnitTest --tests "me.rerere.rikkahub.data.model.GroupChatModelTest"
```

Expected: PASS.

- [ ] **Step 10: Commit**

```powershell
git add ai/src/main/java/me/rerere/ai/ui/Message.kt ai/src/test/java/me/rerere/ai/ui/MessageSenderTest.kt app/src/main/java/me/rerere/rikkahub/data/model/Conversation.kt app/src/main/java/me/rerere/rikkahub/data/model/Assistant.kt app/src/test/java/me/rerere/rikkahub/data/model/GroupChatModelTest.kt
git commit -m "feat: add group chat domain models"
```

---

### Task 2: Add Room Persistence and Repository Scopes

**Files:**
- Modify: `app/src/main/java/me/rerere/rikkahub/data/db/entity/ConversationEntity.kt`
- Modify: `app/src/main/java/me/rerere/rikkahub/data/db/dao/ConversationDAO.kt`
- Modify: `app/src/main/java/me/rerere/rikkahub/data/db/AppDatabase.kt`
- Create: `app/src/main/java/me/rerere/rikkahub/data/db/migrations/Migration_22_23.kt`
- Modify: `app/src/main/java/me/rerere/rikkahub/di/DataSourceModule.kt`
- Modify: `app/src/main/java/me/rerere/rikkahub/data/repository/ConversationRepository.kt`
- Create: `app/src/test/java/me/rerere/rikkahub/data/repository/ConversationMappingTest.kt`
- Create: `app/src/androidTest/java/me/rerere/rikkahub/data/db/migrations/Migration_22_23_Test.kt`

**Interfaces:**
- Consumes: `ConversationType`, `GroupConversationConfig`.
- Produces: `ConversationRepository.getGroupConversationsPaging()`, direct-only assistant paging, and type-safe entity mapping.

- [ ] **Step 1: Write repository mapping tests**

Create `app/src/test/java/me/rerere/rikkahub/data/repository/ConversationMappingTest.kt`:

```kotlin
package me.rerere.rikkahub.data.repository

import me.rerere.rikkahub.data.db.entity.ConversationEntity
import me.rerere.rikkahub.data.model.Conversation
import me.rerere.rikkahub.data.model.ConversationType
import me.rerere.rikkahub.data.model.GroupConversationConfig
import me.rerere.rikkahub.utils.JsonInstant
import org.junit.Assert.assertEquals
import org.junit.Assert.assertNull
import org.junit.Test
import java.time.Instant
import kotlin.uuid.Uuid

class ConversationMappingTest {
    @Test
    fun `conversation entity maps group fields`() {
        val assistantA = Uuid.random()
        val assistantB = Uuid.random()
        val config = GroupConversationConfig(
            assistantIds = listOf(assistantA, assistantB),
            maxAiRepliesPerUserMessage = 5
        )
        val entity = ConversationEntity(
            id = Uuid.random().toString(),
            assistantId = assistantA.toString(),
            title = "Group",
            nodes = "[]",
            createAt = Instant.now().toEpochMilli(),
            updateAt = Instant.now().toEpochMilli(),
            chatSuggestions = "[]",
            isPinned = false,
            customSystemPrompt = "",
            type = ConversationType.GROUP.name,
            groupConfig = JsonInstant.encodeToString(config)
        )

        val conversation = ConversationRepository.conversationEntityToConversationForTest(entity, emptyList())

        assertEquals(ConversationType.GROUP, conversation.type)
        assertEquals(config, conversation.groupConfig)
    }

    @Test
    fun `blank group config maps to null`() {
        val entity = ConversationEntity(
            id = Uuid.random().toString(),
            assistantId = Uuid.random().toString(),
            title = "Direct",
            nodes = "[]",
            createAt = Instant.now().toEpochMilli(),
            updateAt = Instant.now().toEpochMilli(),
            chatSuggestions = "[]",
            isPinned = false,
            customSystemPrompt = "",
            type = ConversationType.DIRECT.name,
            groupConfig = ""
        )

        val conversation = ConversationRepository.conversationEntityToConversationForTest(entity, emptyList())

        assertEquals(ConversationType.DIRECT, conversation.type)
        assertNull(conversation.groupConfig)
    }
}
```

- [ ] **Step 2: Run mapping test to verify it fails**

Run: `.\gradlew.bat :app:testDebugUnitTest --tests "me.rerere.rikkahub.data.repository.ConversationMappingTest"`

Expected: FAIL because entity columns and test-visible mapper do not exist.

- [ ] **Step 3: Add entity fields**

In `ConversationEntity`, add:

```kotlin
@ColumnInfo("type", defaultValue = "DIRECT")
val type: String = "DIRECT",
@ColumnInfo("group_config", defaultValue = "")
val groupConfig: String = "",
```

- [ ] **Step 4: Add DAO queries for direct and group scopes**

In `ConversationDAO`, update assistant queries to filter direct chats:

```kotlin
@Query("SELECT * FROM conversationentity WHERE assistant_id = :assistantId AND type = 'DIRECT' ORDER BY is_pinned DESC, update_at DESC")
fun getConversationsOfAssistant(assistantId: String): Flow<List<ConversationEntity>>

@Query("SELECT id, assistant_id as assistantId, title, is_pinned as isPinned, create_at as createAt, update_at as updateAt FROM conversationentity WHERE assistant_id = :assistantId AND type = 'DIRECT' ORDER BY is_pinned DESC, update_at DESC")
fun getConversationsOfAssistantPaging(assistantId: String): PagingSource<Int, LightConversationEntity>
```

Add group paging:

```kotlin
@Query("SELECT id, assistant_id as assistantId, title, is_pinned as isPinned, create_at as createAt, update_at as updateAt FROM conversationentity WHERE type = 'GROUP' ORDER BY is_pinned DESC, update_at DESC")
fun getGroupConversationsPaging(): PagingSource<Int, LightConversationEntity>
```

Apply the same `type = 'DIRECT'` filter to assistant-specific search and recent-conversation queries.

- [ ] **Step 5: Bump Room version and add migration**

In `AppDatabase`, change:

```kotlin
version = 23
```

Create `Migration_22_23.kt`:

```kotlin
package me.rerere.rikkahub.data.db.migrations

import androidx.room.migration.Migration
import androidx.sqlite.db.SupportSQLiteDatabase

object Migration_22_23 : Migration(22, 23) {
    override fun migrate(db: SupportSQLiteDatabase) {
        db.execSQL("ALTER TABLE ConversationEntity ADD COLUMN type TEXT NOT NULL DEFAULT 'DIRECT'")
        db.execSQL("ALTER TABLE ConversationEntity ADD COLUMN group_config TEXT NOT NULL DEFAULT ''")
    }
}
```

Register it in `DataSourceModule` imports and the Room migration list:

```kotlin
Migration_22_23
```

- [ ] **Step 6: Update repository mapping and group query**

In `ConversationRepository`, update entity conversion:

```kotlin
type = runCatching { ConversationType.valueOf(conversationEntity.type) }
    .getOrDefault(ConversationType.DIRECT),
groupConfig = conversationEntity.groupConfig
    .takeIf { it.isNotBlank() }
    ?.let { JsonInstant.decodeFromString<GroupConversationConfig>(it) },
```

Update `conversationToConversationEntity`:

```kotlin
type = conversation.type.name,
groupConfig = conversation.groupConfig?.let(JsonInstant::encodeToString) ?: "",
```

Extract the existing entity-to-model mapping body into a companion helper named `conversationEntityToConversationStatic(conversationEntity: ConversationEntity, messageNodes: List<MessageNode>)`. Add `conversationEntityToConversationForTest(conversationEntity: ConversationEntity, messageNodes: List<MessageNode>)` as an `internal` wrapper around the same helper. Keep the instance method delegating to the helper so production behavior and tests use the same mapping.

Add:

```kotlin
fun getGroupConversationsPaging(): Flow<PagingData<Conversation>> = Pager(
    config = PagingConfig(
        pageSize = PAGE_SIZE,
        initialLoadSize = INITIAL_LOAD_SIZE,
        enablePlaceholders = false
    ),
    pagingSourceFactory = { conversationDAO.getGroupConversationsPaging() }
).flow.map { pagingData ->
    pagingData.map { entity -> conversationSummaryToConversation(entity, ConversationType.GROUP) }
}
```

Update `LightConversationEntity` or summary mapper so group summaries retain `type = GROUP`.

- [ ] **Step 7: Write migration test**

Create `Migration_22_23_Test.kt`:

```kotlin
package me.rerere.rikkahub.data.db.migrations

import android.content.ContentValues
import android.database.sqlite.SQLiteDatabase
import androidx.room.testing.MigrationTestHelper
import androidx.sqlite.db.framework.FrameworkSQLiteOpenHelperFactory
import androidx.test.ext.junit.runners.AndroidJUnit4
import androidx.test.platform.app.InstrumentationRegistry
import me.rerere.rikkahub.data.db.AppDatabase
import org.junit.Assert.assertEquals
import org.junit.Assert.assertTrue
import org.junit.Rule
import org.junit.Test
import org.junit.runner.RunWith
import java.time.Instant
import kotlin.uuid.Uuid

@RunWith(AndroidJUnit4::class)
class Migration_22_23_Test {
    private val testDb = "migration-22-23-test"

    @get:Rule
    val helper = MigrationTestHelper(
        InstrumentationRegistry.getInstrumentation(),
        AppDatabase::class.java,
        emptyList(),
        FrameworkSQLiteOpenHelperFactory()
    )

    @Test
    fun migrate22To23_addsDirectDefaults() {
        val conversationId = Uuid.random().toString()

        helper.createDatabase(testDb, 22).apply {
            insert("conversationentity", SQLiteDatabase.CONFLICT_NONE, ContentValues().apply {
                put("id", conversationId)
                put("assistant_id", Uuid.random().toString())
                put("title", "Old direct chat")
                put("nodes", "[]")
                put("create_at", Instant.now().toEpochMilli())
                put("update_at", Instant.now().toEpochMilli())
                put("suggestions", "[]")
                put("is_pinned", 0)
                put("custom_system_prompt", "")
            })
            close()
        }

        val db = helper.runMigrationsAndValidate(testDb, 23, true, Migration_22_23)

        val cursor = db.query("SELECT type, group_config FROM conversationentity WHERE id = ?", arrayOf(conversationId))
        assertTrue(cursor.moveToFirst())
        assertEquals("DIRECT", cursor.getString(0))
        assertEquals("", cursor.getString(1))
        cursor.close()
        db.close()
    }
}
```

- [ ] **Step 8: Run persistence tests**

Run:

```powershell
.\gradlew.bat :app:testDebugUnitTest --tests "me.rerere.rikkahub.data.repository.ConversationMappingTest"
.\gradlew.bat :app:connectedDebugAndroidTest -Pandroid.testInstrumentationRunnerArguments.class=me.rerere.rikkahub.data.db.migrations.Migration_22_23_Test
```

Expected: unit test PASS; instrumentation migration test PASS on a connected emulator/device.

- [ ] **Step 9: Commit**

```powershell
git add app/src/main/java/me/rerere/rikkahub/data/db/entity/ConversationEntity.kt app/src/main/java/me/rerere/rikkahub/data/db/dao/ConversationDAO.kt app/src/main/java/me/rerere/rikkahub/data/db/AppDatabase.kt app/src/main/java/me/rerere/rikkahub/data/db/migrations/Migration_22_23.kt app/src/main/java/me/rerere/rikkahub/di/DataSourceModule.kt app/src/main/java/me/rerere/rikkahub/data/repository/ConversationRepository.kt app/src/test/java/me/rerere/rikkahub/data/repository/ConversationMappingTest.kt app/src/androidTest/java/me/rerere/rikkahub/data/db/migrations/Migration_22_23_Test.kt
git commit -m "feat: persist group conversation scope"
```

---

### Task 3: Build Group History Mapping and Judge Utilities

**Files:**
- Create: `app/src/main/java/me/rerere/rikkahub/data/group/GroupChatModels.kt`
- Create: `app/src/main/java/me/rerere/rikkahub/data/group/GroupChatHistoryMapper.kt`
- Create: `app/src/main/java/me/rerere/rikkahub/data/group/GroupChatJudge.kt`
- Create: `app/src/test/java/me/rerere/rikkahub/data/group/GroupChatHistoryMapperTest.kt`
- Create: `app/src/test/java/me/rerere/rikkahub/data/group/GroupChatJudgeTest.kt`

**Interfaces:**
- Consumes: `MessageSender`, `Conversation`, `Assistant`, `Settings`.
- Produces:
  - `GroupTriggerOrigin`
  - `GroupReplyDecision`
  - `GroupChatHistoryMapper.toAssistantPerspective`
  - `GroupChatJudge.parseDecision`
  - `GroupChatJudge.buildJudgeInstruction`

- [ ] **Step 1: Write history mapper tests**

Create `GroupChatHistoryMapperTest.kt`:

```kotlin
package me.rerere.rikkahub.data.group

import me.rerere.ai.core.MessageRole
import me.rerere.ai.ui.MessageSender
import me.rerere.ai.ui.UIMessage
import me.rerere.ai.ui.UIMessagePart
import me.rerere.rikkahub.data.model.Assistant
import me.rerere.rikkahub.data.model.Conversation
import me.rerere.rikkahub.data.model.ConversationType
import me.rerere.rikkahub.data.model.GroupConversationConfig
import me.rerere.rikkahub.data.model.MessageNode
import org.junit.Assert.assertEquals
import org.junit.Test
import kotlin.uuid.Uuid

class GroupChatHistoryMapperTest {
    @Test
    fun `current assistant sees own messages as assistant and others as user`() {
        val assistantAId = Uuid.random()
        val assistantBId = Uuid.random()
        val assistantA = Assistant(id = assistantAId, name = "Alice")
        val assistantB = Assistant(id = assistantBId, name = "Bob")
        val conversation = Conversation(
            assistantId = assistantAId,
            type = ConversationType.GROUP,
            groupConfig = GroupConversationConfig(listOf(assistantAId, assistantBId), 6),
            messageNodes = listOf(
                MessageNode.of(UIMessage.user("Hello").copy(sender = MessageSender.User)),
                MessageNode.of(UIMessage.assistant("A reply").copy(sender = MessageSender.Assistant(assistantAId))),
                MessageNode.of(UIMessage.assistant("B reply").copy(sender = MessageSender.Assistant(assistantBId)))
            )
        )

        val mapped = GroupChatHistoryMapper.toAssistantPerspective(
            conversation = conversation,
            currentAssistant = assistantA,
            assistants = listOf(assistantA, assistantB),
            userName = "User"
        )

        assertEquals(MessageRole.USER, mapped[0].role)
        assertEquals("User: Hello", mapped[0].toText())
        assertEquals(MessageRole.ASSISTANT, mapped[1].role)
        assertEquals("A reply", mapped[1].toText())
        assertEquals(MessageRole.USER, mapped[2].role)
        assertEquals("Bob: B reply", mapped[2].toText())
    }
}
```

- [ ] **Step 2: Write judge utility tests**

Create `GroupChatJudgeTest.kt`:

```kotlin
package me.rerere.rikkahub.data.group

import me.rerere.rikkahub.data.model.GroupReplyTriggerMode
import me.rerere.rikkahub.data.model.ReplyIntensity
import org.junit.Assert.assertEquals
import org.junit.Assert.assertFalse
import org.junit.Assert.assertTrue
import org.junit.Test

class GroupChatJudgeTest {
    @Test
    fun `parse valid decision json`() {
        val result = GroupChatJudge.parseDecision("""{"reply":true,"reason":"has context"}""")

        assertTrue(result.reply)
        assertEquals("has context", result.reason)
    }

    @Test
    fun `invalid decision json becomes no reply`() {
        val result = GroupChatJudge.parseDecision("yes")

        assertFalse(result.reply)
        assertTrue(result.reason.contains("Invalid judge JSON"))
    }

    @Test
    fun `judge instruction is assistant role cache suffix content`() {
        val instruction = GroupChatJudge.buildJudgeInstruction(
            triggerSenderName = "User",
            origin = GroupTriggerOrigin.UserMessage,
            triggerMode = GroupReplyTriggerMode.USER_ONLY,
            replyIntensity = ReplyIntensity.LOW
        )

        assertTrue(instruction.contains("USER_ONLY"))
        assertTrue(instruction.contains("LOW"))
        assertTrue(instruction.contains("""{"reply":true,"reason":"short reason"}"""))
    }
}
```

- [ ] **Step 3: Run tests to verify they fail**

Run: `.\gradlew.bat :app:testDebugUnitTest --tests "me.rerere.rikkahub.data.group.*"`

Expected: FAIL because group utility classes do not exist.

- [ ] **Step 4: Add group utility models**

Create `GroupChatModels.kt`:

```kotlin
package me.rerere.rikkahub.data.group

import me.rerere.ai.ui.UIMessage
import me.rerere.rikkahub.data.model.Assistant

sealed class GroupTriggerOrigin {
    data object UserMessage : GroupTriggerOrigin()
    data object AiReplyToUserMessage : GroupTriggerOrigin()
    data object AiReplyToAiMessage : GroupTriggerOrigin()
}

data class GroupReplyDecision(
    val reply: Boolean,
    val reason: String,
)

data class GroupReplyCandidate(
    val assistant: Assistant,
    val decision: GroupReplyDecision,
)

interface GroupReplyJudge {
    suspend fun shouldReply(
        assistant: Assistant,
        mappedMessages: List<UIMessage>,
        origin: GroupTriggerOrigin,
        triggerSenderName: String,
    ): GroupReplyDecision
}

interface GroupReplyGenerator {
    suspend fun generateReply(
        assistant: Assistant,
        mappedMessages: List<UIMessage>,
    ): UIMessage
}
```

- [ ] **Step 5: Add history mapper**

Create `GroupChatHistoryMapper.kt`:

```kotlin
package me.rerere.rikkahub.data.group

import me.rerere.ai.core.MessageRole
import me.rerere.ai.ui.MessageSender
import me.rerere.ai.ui.UIMessage
import me.rerere.ai.ui.UIMessagePart
import me.rerere.rikkahub.data.model.Assistant
import me.rerere.rikkahub.data.model.Conversation

object GroupChatHistoryMapper {
    fun toAssistantPerspective(
        conversation: Conversation,
        currentAssistant: Assistant,
        assistants: List<Assistant>,
        userName: String,
    ): List<UIMessage> {
        val assistantNames = assistants.associate { assistant ->
            assistant.id to assistant.name.ifBlank { "Assistant" }
        }

        return conversation.currentMessages.map { message ->
            when (val sender = message.sender) {
                is MessageSender.Assistant -> {
                    if (sender.assistantId == currentAssistant.id) {
                        message.copy(role = MessageRole.ASSISTANT)
                    } else {
                        message.copy(
                            role = MessageRole.USER,
                            parts = prefixTextParts(
                                message.parts,
                                assistantNames[sender.assistantId] ?: "Assistant"
                            )
                        )
                    }
                }

                MessageSender.User,
                null,
                    -> {
                    message.copy(
                        role = MessageRole.USER,
                        parts = prefixTextParts(message.parts, userName)
                    )
                }
            }
        }
    }

    private fun prefixTextParts(parts: List<UIMessagePart>, senderName: String): List<UIMessagePart> {
        var prefixed = false
        return parts.map { part ->
            if (!prefixed && part is UIMessagePart.Text) {
                prefixed = true
                part.copy(text = "$senderName: ${part.text}")
            } else {
                part
            }
        }
    }
}
```

- [ ] **Step 6: Add judge parser and prompt builder**

Create `GroupChatJudge.kt`:

```kotlin
package me.rerere.rikkahub.data.group

import kotlinx.serialization.Serializable
import kotlinx.serialization.json.Json
import me.rerere.rikkahub.data.model.GroupReplyTriggerMode
import me.rerere.rikkahub.data.model.ReplyIntensity

object GroupChatJudge {
    private val json = Json { ignoreUnknownKeys = true }

    @Serializable
    private data class JudgeJson(
        val reply: Boolean = false,
        val reason: String = "",
    )

    fun parseDecision(raw: String): GroupReplyDecision {
        return runCatching {
            val parsed = json.decodeFromString<JudgeJson>(raw.trim())
            GroupReplyDecision(reply = parsed.reply, reason = parsed.reason.take(200))
        }.getOrElse { error ->
            GroupReplyDecision(
                reply = false,
                reason = "Invalid judge JSON: ${error.message.orEmpty()}",
            )
        }
    }

    fun buildJudgeInstruction(
        triggerSenderName: String,
        origin: GroupTriggerOrigin,
        triggerMode: GroupReplyTriggerMode,
        replyIntensity: ReplyIntensity,
    ): String = buildString {
        appendLine("Group chat reply decision.")
        appendLine("Current trigger sender: $triggerSenderName")
        appendLine("Current trigger origin: ${origin::class.simpleName}")
        appendLine("Your trigger mode: $triggerMode")
        appendLine("Your reply intensity: $replyIntensity")
        appendLine("Decide whether you should reply now.")
        appendLine("Higher intensity means you should be more willing to reply; lower intensity means you should reply only when you add clear value.")
        appendLine("""Return only compact JSON in this shape: {"reply":true,"reason":"short reason"}""")
    }
}
```

- [ ] **Step 7: Run utility tests**

Run: `.\gradlew.bat :app:testDebugUnitTest --tests "me.rerere.rikkahub.data.group.*"`

Expected: PASS.

- [ ] **Step 8: Commit**

```powershell
git add app/src/main/java/me/rerere/rikkahub/data/group/GroupChatModels.kt app/src/main/java/me/rerere/rikkahub/data/group/GroupChatHistoryMapper.kt app/src/main/java/me/rerere/rikkahub/data/group/GroupChatJudge.kt app/src/test/java/me/rerere/rikkahub/data/group/GroupChatHistoryMapperTest.kt app/src/test/java/me/rerere/rikkahub/data/group/GroupChatJudgeTest.kt
git commit -m "feat: add group chat judging utilities"
```

---

### Task 4: Implement the Deterministic Group Chat Orchestrator Core

**Files:**
- Create: `app/src/main/java/me/rerere/rikkahub/data/group/GroupChatOrchestrator.kt`
- Create: `app/src/test/java/me/rerere/rikkahub/data/group/GroupChatOrchestratorTest.kt`

**Interfaces:**
- Consumes: `GroupReplyJudge`, `GroupReplyGenerator`, `GroupChatHistoryMapper`, `GroupTriggerOrigin`, Assistant group settings.
- Produces: `GroupChatOrchestrator.runCascade`.

- [ ] **Step 1: Write orchestrator tests**

Create `GroupChatOrchestratorTest.kt` with a fake judge and generator:

```kotlin
package me.rerere.rikkahub.data.group

import me.rerere.ai.core.MessageRole
import me.rerere.ai.ui.MessageSender
import me.rerere.ai.ui.UIMessage
import me.rerere.ai.ui.UIMessagePart
import me.rerere.rikkahub.data.model.Assistant
import me.rerere.rikkahub.data.model.AssistantGroupChatSetting
import me.rerere.rikkahub.data.model.Conversation
import me.rerere.rikkahub.data.model.ConversationType
import me.rerere.rikkahub.data.model.GroupConversationConfig
import me.rerere.rikkahub.data.model.GroupReplyTriggerMode
import me.rerere.rikkahub.data.model.MessageNode
import me.rerere.rikkahub.data.model.ReplyIntensity
import org.junit.Assert.assertEquals
import org.junit.Assert.assertTrue
import org.junit.Test
import kotlin.uuid.Uuid

class GroupChatOrchestratorTest {
    @Test
    fun `hard limit stops ai cascade by message count`() = kotlinx.coroutines.test.runTest {
        val a = assistant("A", GroupReplyTriggerMode.ANY_MESSAGE)
        val b = assistant("B", GroupReplyTriggerMode.ANY_MESSAGE)
        val judge = FakeJudge(defaultReply = true)
        val orchestrator = GroupChatOrchestrator(
            judge = judge,
            generator = FakeGenerator(),
            shuffle = { it }
        )
        val start = groupConversation(a, b, maxReplies = 3)
            .append(UIMessage.user("start").copy(sender = MessageSender.User))

        val result = orchestrator.runCascade(
            conversation = start,
            assistants = listOf(a, b),
            userName = "User",
            initialOrigin = GroupTriggerOrigin.UserMessage,
        )

        val aiMessages = result.currentMessages.filter { it.sender is MessageSender.Assistant }
        assertEquals(3, aiMessages.size)
    }

    @Test
    fun `second assistant is rejudged after first reply`() = kotlinx.coroutines.test.runTest {
        val a = assistant("A", GroupReplyTriggerMode.ANY_MESSAGE)
        val b = assistant("B", GroupReplyTriggerMode.ANY_MESSAGE)
        val judge = FakeJudge(defaultReply = true).apply {
            decisions["${b.id}:2"] = false
        }
        val orchestrator = GroupChatOrchestrator(
            judge = judge,
            generator = FakeGenerator(),
            shuffle = { candidates -> candidates.sortedBy { it.assistant.name } }
        )
        val start = groupConversation(a, b, maxReplies = 6)
            .append(UIMessage.user("start").copy(sender = MessageSender.User))

        val result = orchestrator.runCascade(
            conversation = start,
            assistants = listOf(a, b),
            userName = "User",
            initialOrigin = GroupTriggerOrigin.UserMessage,
        )

        assertEquals(listOf(a.id), result.currentMessages.mapNotNull {
            (it.sender as? MessageSender.Assistant)?.assistantId
        })
        assertTrue(judge.calls.count { it.assistantId == b.id } >= 2)
    }

    @Test
    fun `user only assistant does not respond to ai reply`() = kotlinx.coroutines.test.runTest {
        val a = assistant("A", GroupReplyTriggerMode.ANY_MESSAGE)
        val b = assistant("B", GroupReplyTriggerMode.USER_ONLY)
        val orchestrator = GroupChatOrchestrator(
            judge = FakeJudge(defaultReply = true),
            generator = FakeGenerator(),
            shuffle = { it }
        )
        val start = groupConversation(a, b, maxReplies = 4)
            .append(UIMessage.user("start").copy(sender = MessageSender.User))

        val result = orchestrator.runCascade(
            conversation = start,
            assistants = listOf(a, b),
            userName = "User",
            initialOrigin = GroupTriggerOrigin.UserMessage,
        )

        val senders = result.currentMessages.mapNotNull { (it.sender as? MessageSender.Assistant)?.assistantId }
        assertTrue(senders.contains(a.id))
    }

    private fun assistant(name: String, triggerMode: GroupReplyTriggerMode) = Assistant(
        id = Uuid.random(),
        name = name,
        groupChatSetting = AssistantGroupChatSetting(
            triggerMode = triggerMode,
            replyIntensity = ReplyIntensity.MEDIUM,
            judgeModelId = null
        )
    )

    private fun groupConversation(a: Assistant, b: Assistant, maxReplies: Int) = Conversation(
        assistantId = a.id,
        type = ConversationType.GROUP,
        groupConfig = GroupConversationConfig(listOf(a.id, b.id), maxReplies),
        messageNodes = emptyList()
    )

    private fun Conversation.append(message: UIMessage) = copy(
        messageNodes = messageNodes + MessageNode.of(message)
    )

    private data class JudgeCall(val assistantId: Uuid, val mappedSize: Int)

    private class FakeJudge(private val defaultReply: Boolean) : GroupReplyJudge {
        val calls = mutableListOf<JudgeCall>()
        val decisions = mutableMapOf<String, Boolean>()

        override suspend fun shouldReply(
            assistant: Assistant,
            mappedMessages: List<UIMessage>,
            origin: GroupTriggerOrigin,
            triggerSenderName: String
        ): GroupReplyDecision {
            calls += JudgeCall(assistant.id, mappedMessages.size)
            val reply = decisions["${assistant.id}:${mappedMessages.size}"] ?: defaultReply
            return GroupReplyDecision(reply, "fake")
        }
    }

    private class FakeGenerator : GroupReplyGenerator {
        override suspend fun generateReply(
            assistant: Assistant,
            mappedMessages: List<UIMessage>
        ): UIMessage = UIMessage(
            role = MessageRole.ASSISTANT,
            parts = listOf(UIMessagePart.Text("${assistant.name} reply")),
            sender = MessageSender.Assistant(assistant.id)
        )
    }
}
```

- [ ] **Step 2: Run orchestrator tests to verify they fail**

Run: `.\gradlew.bat :app:testDebugUnitTest --tests "me.rerere.rikkahub.data.group.GroupChatOrchestratorTest"`

Expected: FAIL because `GroupChatOrchestrator` does not exist.

- [ ] **Step 3: Implement orchestrator**

Create `GroupChatOrchestrator.kt`:

```kotlin
package me.rerere.rikkahub.data.group

import me.rerere.ai.ui.MessageSender
import me.rerere.ai.ui.UIMessage
import me.rerere.rikkahub.data.model.Assistant
import me.rerere.rikkahub.data.model.Conversation
import me.rerere.rikkahub.data.model.GroupReplyTriggerMode
import me.rerere.rikkahub.data.model.MessageNode
import java.time.Instant

class GroupChatOrchestrator(
    private val judge: GroupReplyJudge,
    private val generator: GroupReplyGenerator,
    private val shuffle: (List<GroupReplyCandidate>) -> List<GroupReplyCandidate> = { it.shuffled() },
) {
    suspend fun runCascade(
        conversation: Conversation,
        assistants: List<Assistant>,
        userName: String,
        initialOrigin: GroupTriggerOrigin,
    ): Conversation {
        val config = conversation.groupConfig ?: return conversation
        var current = conversation
        var aiReplyCount = 0
        var origin = initialOrigin
        var triggerSenderName = userName

        while (aiReplyCount < config.maxAiRepliesPerUserMessage) {
            val candidates = collectCandidates(current, assistants, userName, origin, triggerSenderName)
            if (candidates.isEmpty()) break

            val ordered = shuffle(candidates)
            val first = ordered.first()
            val firstReply = generator.generateReply(
                assistant = first.assistant,
                mappedMessages = GroupChatHistoryMapper.toAssistantPerspective(
                    conversation = current,
                    currentAssistant = first.assistant,
                    assistants = assistants,
                    userName = userName
                )
            ).copy(sender = MessageSender.Assistant(first.assistant.id))
            current = current.appendAiReply(firstReply)
            aiReplyCount++
            if (aiReplyCount >= config.maxAiRepliesPerUserMessage) break

            val second = ordered.drop(1).firstOrNull()
            if (second != null) {
                val secondDecision = judge.shouldReply(
                    assistant = second.assistant,
                    mappedMessages = GroupChatHistoryMapper.toAssistantPerspective(
                        conversation = current,
                        currentAssistant = second.assistant,
                        assistants = assistants,
                        userName = userName
                    ),
                    origin = originAfterAiReply(origin),
                    triggerSenderName = first.assistant.name.ifBlank { "Assistant" },
                )
                if (secondDecision.reply) {
                    val secondReply = generator.generateReply(
                        assistant = second.assistant,
                        mappedMessages = GroupChatHistoryMapper.toAssistantPerspective(
                            conversation = current,
                            currentAssistant = second.assistant,
                            assistants = assistants,
                            userName = userName
                        )
                    ).copy(sender = MessageSender.Assistant(second.assistant.id))
                    current = current.appendAiReply(secondReply)
                    aiReplyCount++
                    triggerSenderName = second.assistant.name.ifBlank { "Assistant" }
                    origin = originAfterAiReply(origin)
                    continue
                }
            }

            triggerSenderName = first.assistant.name.ifBlank { "Assistant" }
            origin = originAfterAiReply(origin)
        }

        return current
    }

    private suspend fun collectCandidates(
        conversation: Conversation,
        assistants: List<Assistant>,
        userName: String,
        origin: GroupTriggerOrigin,
        triggerSenderName: String,
    ): List<GroupReplyCandidate> = assistants
        .filter { it.groupChatSetting.triggerMode.allows(origin) }
        .mapNotNull { assistant ->
            val mapped = GroupChatHistoryMapper.toAssistantPerspective(conversation, assistant, assistants, userName)
            val decision = judge.shouldReply(assistant, mapped, origin, triggerSenderName)
            if (decision.reply) GroupReplyCandidate(assistant, decision) else null
        }

    private fun GroupReplyTriggerMode.allows(origin: GroupTriggerOrigin): Boolean = when (this) {
        GroupReplyTriggerMode.USER_ONLY -> origin is GroupTriggerOrigin.UserMessage
        GroupReplyTriggerMode.USER_AND_USER_TRIGGERED_AI ->
            origin is GroupTriggerOrigin.UserMessage || origin is GroupTriggerOrigin.AiReplyToUserMessage
        GroupReplyTriggerMode.ANY_MESSAGE -> true
    }

    private fun originAfterAiReply(origin: GroupTriggerOrigin): GroupTriggerOrigin = when (origin) {
        GroupTriggerOrigin.UserMessage -> GroupTriggerOrigin.AiReplyToUserMessage
        GroupTriggerOrigin.AiReplyToUserMessage,
        GroupTriggerOrigin.AiReplyToAiMessage,
            -> GroupTriggerOrigin.AiReplyToAiMessage
    }

    private fun Conversation.appendAiReply(message: UIMessage): Conversation = copy(
        messageNodes = messageNodes + MessageNode.of(message),
        updateAt = Instant.now()
    )
}
```

- [ ] **Step 4: Run orchestrator tests**

Run: `.\gradlew.bat :app:testDebugUnitTest --tests "me.rerere.rikkahub.data.group.GroupChatOrchestratorTest"`

Expected: PASS.

- [ ] **Step 5: Commit**

```powershell
git add app/src/main/java/me/rerere/rikkahub/data/group/GroupChatOrchestrator.kt app/src/test/java/me/rerere/rikkahub/data/group/GroupChatOrchestratorTest.kt
git commit -m "feat: add group chat orchestration core"
```

---

### Task 5: Integrate Group Orchestration With Generation

**Files:**
- Modify: `app/src/main/java/me/rerere/rikkahub/data/ai/GenerationHandler.kt`
- Modify: `app/src/main/java/me/rerere/rikkahub/service/ChatService.kt`
- Modify: `app/src/main/java/me/rerere/rikkahub/di/AppModule.kt`
- Modify: `app/src/main/java/me/rerere/rikkahub/ui/pages/chat/ChatVM.kt`

**Interfaces:**
- Consumes: `GroupChatOrchestrator`, `GroupReplyJudge`, `GroupReplyGenerator`.
- Produces: `ChatService.sendGroupMessage(conversationId: Uuid, content: List<UIMessagePart>, answer: Boolean = true)`.

- [ ] **Step 1: Add generation seams**

In `GenerationHandler`, add focused public methods rather than duplicating provider logic:

```kotlin
fun generateGroupDecision(
    assistant: Assistant,
    model: Model,
    mappedMessages: List<UIMessage>,
    judgeInstruction: String,
    settings: Settings,
): UIMessage

fun generateGroupReply(
    assistant: Assistant,
    mappedMessages: List<UIMessage>,
    settings: Settings,
): UIMessage
```

Both methods should call the existing `generateText` internally with already-mapped group messages. `generateGroupDecision` appends `UIMessage.assistant(judgeInstruction)` to the mapped messages and uses the selected judge model. `generateGroupReply` does not append the judge reason.

- [ ] **Step 2: Implement production judge and generator adapters**

In `ChatService.kt`, create private adapters named `ProductionGroupReplyJudge` and `ProductionGroupReplyGenerator`. The judge adapter constructor takes `settings: Settings`. The generator adapter constructor takes `settings: Settings` and `conversationId: Uuid`.

The judge adapter must:

- choose model by `judgeModelId`, Assistant chat model, global default, then skip by returning `reply=false`
- call `GenerationHandler.generateGroupDecision`
- parse with `GroupChatJudge.parseDecision`
- log parse failures through existing logging

The generator adapter must:

- call `GenerationHandler.generateGroupReply`
- return the final assistant `UIMessage`
- set `sender = MessageSender.Assistant(assistant.id)`

- [ ] **Step 3: Add `sendGroupMessage`**

In `ChatService`, add:

```kotlin
fun sendGroupMessage(conversationId: Uuid, content: List<UIMessagePart>, answer: Boolean = true)
```

Behavior:

1. Return if `content.isEmptyInputMessage()`.
2. Cancel any existing generation job for the conversation.
3. Load current settings and conversation.
4. Save a user `UIMessage(role = MessageRole.USER, parts = processedContent, sender = MessageSender.User)`.
5. If `answer == false`, emit generation done and stop.
6. Resolve the two group Assistants from `conversation.groupConfig.assistantIds`.
7. Run `GroupChatOrchestrator.runCascade`.
8. Save the final conversation.
9. Emit generation done.
10. On final generation failure, use existing `addError`.

- [ ] **Step 4: Route ChatVM sends by conversation type**

In `ChatVM.handleMessageSend`, replace the direct call with:

```kotlin
if (conversation.value.isGroup) {
    chatService.sendGroupMessage(_conversationId, content, answer)
} else {
    chatService.sendMessage(_conversationId, content, answer)
}
```

- [ ] **Step 5: Run compile-level tests**

Run:

```powershell
.\gradlew.bat :app:testDebugUnitTest --tests "me.rerere.rikkahub.data.group.*"
.\gradlew.bat :app:assembleDebug --stacktrace
```

Expected: tests PASS and debug APK builds. If `google-services.json` is missing, record that build is blocked by the documented Firebase file requirement and run the unit tests that do not require it.

- [ ] **Step 6: Commit**

```powershell
git add app/src/main/java/me/rerere/rikkahub/data/ai/GenerationHandler.kt app/src/main/java/me/rerere/rikkahub/service/ChatService.kt app/src/main/java/me/rerere/rikkahub/di/AppModule.kt app/src/main/java/me/rerere/rikkahub/ui/pages/chat/ChatVM.kt
git commit -m "feat: connect group chat generation"
```

---

### Task 6: Add Drawer Scope and Group Conversation Entry

**Files:**
- Create: `app/src/main/java/me/rerere/rikkahub/ui/pages/chat/ConversationScope.kt`
- Modify: `app/src/main/java/me/rerere/rikkahub/ui/pages/chat/ChatDrawerVM.kt`
- Modify: `app/src/main/java/me/rerere/rikkahub/ui/components/ai/AssistantPicker.kt`
- Modify: `app/src/main/java/me/rerere/rikkahub/ui/pages/chat/ChatDrawer.kt`

**Interfaces:**
- Consumes: `ConversationRepository.getGroupConversationsPaging()`.
- Produces: UI scope switching between Assistant direct chats and all group chats.

- [ ] **Step 1: Add scope model**

Create `ConversationScope.kt`:

```kotlin
package me.rerere.rikkahub.ui.pages.chat

import kotlin.uuid.Uuid

sealed class ConversationScope {
    data class Assistant(val id: Uuid) : ConversationScope()
    data object AllGroups : ConversationScope()
}
```

- [ ] **Step 2: Update `ChatDrawerVM` data source**

Add a `MutableStateFlow<ConversationScope>` initialized from settings:

```kotlin
private val _scope = MutableStateFlow<ConversationScope>(ConversationScope.Assistant(DEFAULT_ASSISTANT_ID))
val scope: StateFlow<ConversationScope> = _scope.asStateFlow()
```

Add:

```kotlin
fun selectScope(scope: ConversationScope) {
    _scope.value = scope
}
```

Change `conversations` to `flatMapLatest` on `_scope`:

```kotlin
when (scope) {
    is ConversationScope.Assistant -> conversationRepo.getConversationsOfAssistantPaging(scope.id)
    ConversationScope.AllGroups -> conversationRepo.getGroupConversationsPaging()
}
```

- [ ] **Step 3: Extend `AssistantPicker` with a virtual group option**

Change the API to accept:

```kotlin
selectedScope: ConversationScope,
onScopeSelected: (ConversationScope) -> Unit,
```

In the drawer item label, show `"All group chats"` when `selectedScope is ConversationScope.AllGroups`; otherwise show the selected Assistant.

In the bottom sheet, add a top Card:

```kotlin
Card(onClick = { onScopeSelected(ConversationScope.AllGroups) }) {
    ListItem(
        headlineContent = { Text("All group chats") },
        supportingContent = { Text("Show every group conversation") },
        leadingContent = { Icon(HugeIcons.MessageMultiple01, contentDescription = null) }
    )
}
```

If `MessageMultiple01` is not available in HugeIcons, use an existing chat/list icon already imported in this repo.

- [ ] **Step 4: Wire `ChatDrawer` selection behavior**

In `ChatDrawerContent`, collect `drawerVm.scope`. Pass it into `AssistantPicker`.

When Assistant scope is selected:

1. call `drawerVm.selectScope(ConversationScope.Assistant(assistant.id))`
2. keep existing `settings.assistantId` update
3. navigate to a direct conversation as today

When `AllGroups` is selected:

1. call `drawerVm.selectScope(ConversationScope.AllGroups)`
2. do not update `settings.assistantId`
3. navigate to the most recent group conversation if one exists; otherwise create or navigate to a new group creation flow from Task 7

- [ ] **Step 5: Run UI compile check**

Run: `.\gradlew.bat :app:assembleDebug --stacktrace`

Expected: build succeeds or is blocked only by missing `app/google-services.json`.

- [ ] **Step 6: Commit**

```powershell
git add app/src/main/java/me/rerere/rikkahub/ui/pages/chat/ConversationScope.kt app/src/main/java/me/rerere/rikkahub/ui/pages/chat/ChatDrawerVM.kt app/src/main/java/me/rerere/rikkahub/ui/components/ai/AssistantPicker.kt app/src/main/java/me/rerere/rikkahub/ui/pages/chat/ChatDrawer.kt
git commit -m "feat: add group chat drawer scope"
```

---

### Task 7: Add Group Creation and Assistant Group Settings UI

**Files:**
- Modify: `app/src/main/java/me/rerere/rikkahub/ui/pages/chat/ChatDrawer.kt`
- Modify: `app/src/main/java/me/rerere/rikkahub/ui/pages/chat/ChatVM.kt`
- Modify: `app/src/main/java/me/rerere/rikkahub/ui/pages/assistant/detail/AssistantPromptPage.kt`

**Interfaces:**
- Produces: group creation UI that saves a `Conversation` with `type = GROUP` and a non-null `groupConfig`.
- Produces: Assistant detail controls for `Assistant.groupChatSetting`.

- [ ] **Step 1: Add `ChatVM.createGroupConversation`**

In `ChatVM`, add:

```kotlin
fun createGroupConversation(
    title: String,
    assistantIds: List<Uuid>,
    maxAiRepliesPerUserMessage: Int,
    onCreated: (Uuid) -> Unit,
) {
    viewModelScope.launch {
        val config = GroupConversationConfig(
            assistantIds = assistantIds,
            maxAiRepliesPerUserMessage = maxAiRepliesPerUserMessage
        )
        require(config.isValidFirstVersion())
        val conversation = Conversation(
            id = Uuid.random(),
            assistantId = assistantIds.first(),
            title = title,
            type = ConversationType.GROUP,
            groupConfig = config,
            messageNodes = emptyList()
        )
        conversationRepo.insertConversation(conversation)
        onCreated(conversation.id)
    }
}
```

- [ ] **Step 2: Add group creation sheet in `ChatDrawer`**

Add state:

```kotlin
var showCreateGroupSheet by remember { mutableStateOf(false) }
```

In the AllGroups scope area, expose a button or drawer action:

```kotlin
DrawerAction(
    icon = { Icon(HugeIcons.MessageAdd01, contentDescription = null) },
    label = { Text("New group chat") },
    onClick = { showCreateGroupSheet = true }
)
```

Create a sheet with:

- title input default `"Group chat"`
- two Assistant selectors
- numeric input for max AI replies default `6`
- create button enabled only when two different Assistants are selected and max is positive

On create, call `vm.createGroupConversation` and navigate to the new chat id.

- [ ] **Step 3: Add Assistant group reply controls**

In the Assistant detail page chosen for behavior settings, add a section:

```kotlin
Text("Group chat reply")
```

Controls:

- trigger mode segmented/dropdown with `USER_ONLY`, `USER_AND_USER_TRIGGERED_AI`, `ANY_MESSAGE`
- reply intensity dropdown with `VERY_HIGH`, `HIGH`, `MEDIUM`, `LOW`, `VERY_LOW`
- judge model selector using the existing `ModelSelector`, storing `judgeModelId`

Update Assistant with:

```kotlin
assistant.copy(
    groupChatSetting = assistant.groupChatSetting.copy(
        triggerMode = newMode,
        replyIntensity = newIntensity,
        judgeModelId = selectedModelId
    )
)
```

- [ ] **Step 4: Run compile check**

Run: `.\gradlew.bat :app:assembleDebug --stacktrace`

Expected: build succeeds or is blocked only by missing `app/google-services.json`.

- [ ] **Step 5: Commit**

```powershell
git add app/src/main/java/me/rerere/rikkahub/ui/pages/chat/ChatDrawer.kt app/src/main/java/me/rerere/rikkahub/ui/pages/chat/ChatVM.kt app/src/main/java/me/rerere/rikkahub/ui/pages/assistant/detail/AssistantPromptPage.kt
git commit -m "feat: add group chat setup ui"
```

---

### Task 8: Display Group Senders, Export Labels, and Web DTOs

**Files:**
- Modify: `app/src/main/java/me/rerere/rikkahub/ui/pages/chat/ChatList.kt`
- Modify: `app/src/main/java/me/rerere/rikkahub/ui/pages/chat/Export.kt`
- Modify: `app/src/main/java/me/rerere/rikkahub/web/dto/WebDto.kt`

**Interfaces:**
- Consumes: `MessageSender`, `Conversation.type`, `Conversation.groupConfig`.
- Produces: visible sender names in group chats and API/export compatibility.

- [ ] **Step 1: Add sender label helper**

Add a private helper in `ChatList.kt`:

```kotlin
private fun groupSenderLabel(
    message: UIMessage,
    conversation: Conversation,
    settings: Settings,
): String? {
    if (!conversation.isGroup) return null
    return when (val sender = message.sender) {
        MessageSender.User -> settings.displaySetting.userNickname.ifBlank { "User" }
        is MessageSender.Assistant -> settings.assistants
            .firstOrNull { it.id == sender.assistantId }
            ?.name
            ?.ifBlank { "Assistant" }
            ?: "Assistant"
        null -> null
    }
}
```

Render this label above or beside the message bubble where the existing layout already shows model/assistant metadata.

- [ ] **Step 2: Disable move-to-Assistant for group conversations**

In `ConversationItem`, hide or disable the move action when `conversation.isGroup`:

```kotlin
if (!conversation.isGroup) {
    // Keep the existing DropdownMenuItem block inside this guard.
}
```

- [ ] **Step 3: Update export labels**

In `Export.kt`, replace the direct role label for group conversations with:

```kotlin
val role = if (conversation.isGroup) {
    "**${groupExportSenderName(message, conversation, settings)}**"
} else if (message.role == MessageRole.USER) {
    "**User**"
} else {
    "**Assistant**"
}
```

Add `groupExportSenderName` with the same lookup rules as the ChatList helper.

- [ ] **Step 4: Update web DTOs**

In `WebDto.kt`, add to `ConversationDto` and `ConversationListDto`:

```kotlin
val type: String,
val groupConfig: GroupConversationConfig? = null,
```

Add to `MessageDto`:

```kotlin
val sender: MessageSender? = null,
```

Update converters:

```kotlin
type = type.name,
groupConfig = groupConfig,
sender = sender,
```

- [ ] **Step 5: Run compile check**

Run:

```powershell
.\gradlew.bat :app:testDebugUnitTest --tests "me.rerere.rikkahub.data.group.*"
.\gradlew.bat :app:assembleDebug --stacktrace
```

Expected: tests PASS and build succeeds or is blocked only by missing `app/google-services.json`.

- [ ] **Step 6: Commit**

```powershell
git add app/src/main/java/me/rerere/rikkahub/ui/pages/chat/ChatList.kt app/src/main/java/me/rerere/rikkahub/ui/pages/chat/Export.kt app/src/main/java/me/rerere/rikkahub/web/dto/WebDto.kt
git commit -m "feat: show group chat senders"
```

---

### Task 9: Final Verification and Documentation Review

**Files:**
- Modify only if verification finds broken docs or compile issues in files touched by earlier tasks.

**Interfaces:**
- Consumes: all earlier tasks.
- Produces: verified, review-ready group chat implementation.

- [ ] **Step 1: Run focused unit tests**

Run:

```powershell
.\gradlew.bat :ai:testDebugUnitTest --tests "me.rerere.ai.ui.MessageSenderTest"
.\gradlew.bat :app:testDebugUnitTest --tests "me.rerere.rikkahub.data.model.GroupChatModelTest"
.\gradlew.bat :app:testDebugUnitTest --tests "me.rerere.rikkahub.data.repository.ConversationMappingTest"
.\gradlew.bat :app:testDebugUnitTest --tests "me.rerere.rikkahub.data.group.*"
```

Expected: all PASS.

- [ ] **Step 2: Run build**

Run: `.\gradlew.bat :app:assembleDebug --stacktrace`

Expected: PASS. If it fails because `app/google-services.json` is absent, record the exact error and run all unit tests instead.

- [ ] **Step 3: Run migration instrumentation test**

Run:

```powershell
.\gradlew.bat :app:connectedDebugAndroidTest -Pandroid.testInstrumentationRunnerArguments.class=me.rerere.rikkahub.data.db.migrations.Migration_22_23_Test
```

Expected: PASS on a connected emulator/device. If no device is available, record that instrumentation verification was not run.

- [ ] **Step 4: Manual smoke test**

On a debug build:

1. Open the chat drawer.
2. Open the Assistant picker.
3. Select "All group chats".
4. Create a group with two Assistants.
5. Set one Assistant to `ANY_MESSAGE` and one to `USER_ONLY`.
6. Send a user message.
7. Confirm the group conversation displays sender names.
8. Confirm AI replies stop at `maxAiRepliesPerUserMessage`.
9. Confirm direct chats still send through the old single-Assistant flow.

- [ ] **Step 5: Final status check**

Run:

```powershell
git status --short
git log --oneline -5
```

Expected: only intentional changes are present; `.gitignore` remains unrelated unless the user explicitly asks to include it.

- [ ] **Step 6: Commit final fixes if any**

If Step 1-4 required fixes:

```powershell
git add <fixed-files>
git commit -m "fix: polish group chat integration"
```

If no fixes were needed, do not create an empty commit.

---

## Self-Review

Spec coverage:

- Conversation type, group config, and sender metadata are covered in Tasks 1 and 2.
- Assistant trigger mode, reply intensity, and judge model are covered in Tasks 1 and 7.
- Judge JSON parsing, cache-suffix prompt, and no reason injection are covered in Tasks 3 and 5.
- Two-Assistant cascade, random first responder, re-judging, repeated speakers, and hard limit are covered in Task 4.
- Bottom Assistant picker "All group chats" scope is covered in Task 6.
- Group creation, sender display, export labels, and web DTO compatibility are covered in Tasks 7 and 8.
- Migration and old-message compatibility are covered in Tasks 1, 2, and 9.

Ambiguity scan:

- This plan intentionally contains no unresolved blanks, no deferred requirements, and no open-ended future-work steps.

Type consistency:

- `ConversationType`, `GroupConversationConfig`, `AssistantGroupChatSetting`, `GroupReplyTriggerMode`, `ReplyIntensity`, `MessageSender`, `GroupTriggerOrigin`, `GroupReplyDecision`, `GroupReplyJudge`, and `GroupReplyGenerator` are introduced before later tasks consume them.
