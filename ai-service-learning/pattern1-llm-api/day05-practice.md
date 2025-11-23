# Day 5: 실습 프로젝트 - 완전한 챗봇 API

**목표:** 대화 히스토리 관리, 세션, 비용 추적까지 포함한 실전 챗봇 API 완성

**예상 시간:** 6시간

## 오늘 할 일

1. 요구사항 정의 (0.5시간)
2. 세션 관리 구현 (2시간)
3. 대화 히스토리 저장 (1.5시간)
4. 비용 추적 기능 (1시간)
5. 통합 테스트 (1시간)

## 완성할 기능

### 1. 세션 기반 대화
- 각 사용자는 고유한 세션 ID를 가짐
- 세션별로 대화 히스토리 유지
- 세션 조회/삭제 가능

### 2. 대화 히스토리
- 이전 대화 기억
- 컨텍스트 유지 대화
- 히스토리 조회 API

### 3. 비용 추적
- 세션별 토큰 사용량 추적
- 누적 비용 계산
- 통계 API

### 4. 설정 커스터마이징
- 세션별 시스템 프롬프트
- Temperature 설정
- Max tokens 제한

## 1. 도메인 모델 설계

**src/main/kotlin/com/example/aiservice/domain/ChatSession.kt**
```kotlin
package com.example.aiservice.domain

import java.time.LocalDateTime
import java.util.UUID

/**
 * 채팅 세션
 */
data class ChatSession(
    val sessionId: String = UUID.randomUUID().toString(),
    val systemPrompt: String? = null,
    val temperature: Double = 1.0,
    val maxTokens: Int = 1000,
    val messages: MutableList<ChatMessage> = mutableListOf(),
    val createdAt: LocalDateTime = LocalDateTime.now(),
    var totalTokensUsed: Int = 0,
    var totalCost: Double = 0.0
)

/**
 * 채팅 메시지
 */
data class ChatMessage(
    val role: String,  // "user" or "assistant"
    val content: String,
    val timestamp: LocalDateTime = LocalDateTime.now(),
    val tokensUsed: Int = 0
)

/**
 * 세션 통계
 */
data class SessionStats(
    val sessionId: String,
    val messageCount: Int,
    val totalTokens: Int,
    val totalCost: Double,
    val createdAt: LocalDateTime
)
```

## 2. 세션 저장소

**src/main/kotlin/com/example/aiservice/repository/ChatSessionRepository.kt**
```kotlin
package com.example.aiservice.repository

import com.example.aiservice.domain.ChatSession
import org.springframework.stereotype.Repository
import java.util.concurrent.ConcurrentHashMap

/**
 * 인메모리 세션 저장소
 * (실전에서는 Redis 등 사용)
 */
@Repository
class ChatSessionRepository {

    private val sessions = ConcurrentHashMap<String, ChatSession>()

    fun save(session: ChatSession): ChatSession {
        sessions[session.sessionId] = session
        return session
    }

    fun findById(sessionId: String): ChatSession? {
        return sessions[sessionId]
    }

    fun findAll(): List<ChatSession> {
        return sessions.values.toList()
    }

    fun deleteById(sessionId: String): Boolean {
        return sessions.remove(sessionId) != null
    }

    fun count(): Int {
        return sessions.size
    }
}
```

## 3. 세션 서비스

**src/main/kotlin/com/example/aiservice/service/SessionChatService.kt**
```kotlin
package com.example.aiservice.service

import com.example.aiservice.client.OpenAiClient
import com.example.aiservice.client.model.ChatCompletionRequest
import com.example.aiservice.client.model.Message
import com.example.aiservice.domain.ChatMessage
import com.example.aiservice.domain.ChatSession
import com.example.aiservice.domain.SessionStats
import com.example.aiservice.repository.ChatSessionRepository
import mu.KotlinLogging
import org.springframework.stereotype.Service
import reactor.core.publisher.Flux

private val logger = KotlinLogging.logger {}

@Service
class SessionChatService(
    private val openAiClient: OpenAiClient,
    private val sessionRepository: ChatSessionRepository
) {
    companion object {
        private const val INPUT_COST_PER_1M = 0.15
        private const val OUTPUT_COST_PER_1M = 0.60
    }

    /**
     * 새 세션 생성
     */
    fun createSession(
        systemPrompt: String? = null,
        temperature: Double = 1.0,
        maxTokens: Int = 1000
    ): ChatSession {
        val session = ChatSession(
            systemPrompt = systemPrompt,
            temperature = temperature,
            maxTokens = maxTokens
        )

        sessionRepository.save(session)
        logger.info { "새 세션 생성: ${session.sessionId}" }

        return session
    }

    /**
     * 세션에 메시지 전송
     */
    fun sendMessage(sessionId: String, userMessage: String): Pair<String, ChatSession> {
        val session = sessionRepository.findById(sessionId)
            ?: throw IllegalArgumentException("세션을 찾을 수 없습니다: $sessionId")

        logger.info { "세션 [$sessionId] 메시지: $userMessage" }

        // 사용자 메시지 추가
        session.messages.add(
            ChatMessage(role = "user", content = userMessage)
        )

        // LLM 호출
        val messages = buildMessages(session)
        val request = ChatCompletionRequest(
            model = "gpt-4o-mini",
            messages = messages,
            temperature = session.temperature,
            maxTokens = session.maxTokens
        )

        val response = openAiClient.createChatCompletion(request)

        // 응답 메시지 추가
        val assistantMessage = response.choices.first().message.content
        session.messages.add(
            ChatMessage(
                role = "assistant",
                content = assistantMessage,
                tokensUsed = response.usage.totalTokens
            )
        )

        // 통계 업데이트
        session.totalTokensUsed += response.usage.totalTokens
        session.totalCost += calculateCost(response.usage)

        sessionRepository.save(session)

        logger.info {
            "세션 [$sessionId] 응답 완료 - Tokens: ${response.usage.totalTokens}, " +
                    "Total: ${session.totalTokensUsed}"
        }

        return Pair(assistantMessage, session)
    }

    /**
     * 세션에 스트리밍 메시지 전송
     */
    fun sendMessageStream(sessionId: String, userMessage: String): Flux<String> {
        val session = sessionRepository.findById(sessionId)
            ?: throw IllegalArgumentException("세션을 찾을 수 없습니다: $sessionId")

        logger.info { "세션 [$sessionId] 스트리밍 메시지: $userMessage" }

        // 사용자 메시지 추가
        session.messages.add(
            ChatMessage(role = "user", content = userMessage)
        )

        // LLM 호출
        val messages = buildMessages(session)
        val request = ChatCompletionRequest(
            model = "gpt-4o-mini",
            messages = messages,
            temperature = session.temperature,
            maxTokens = session.maxTokens
        )

        val responseContent = StringBuilder()

        return openAiClient.createChatCompletionStream(request)
            .doOnNext { chunk ->
                responseContent.append(chunk)
            }
            .doOnComplete {
                // 스트림 완료 후 히스토리에 추가
                session.messages.add(
                    ChatMessage(
                        role = "assistant",
                        content = responseContent.toString(),
                        tokensUsed = estimateTokens(responseContent.toString())
                    )
                )
                sessionRepository.save(session)
                logger.info { "세션 [$sessionId] 스트리밍 완료" }
            }
    }

    /**
     * 세션 조회
     */
    fun getSession(sessionId: String): ChatSession {
        return sessionRepository.findById(sessionId)
            ?: throw IllegalArgumentException("세션을 찾을 수 없습니다: $sessionId")
    }

    /**
     * 세션 목록
     */
    fun getAllSessions(): List<SessionStats> {
        return sessionRepository.findAll().map { session ->
            SessionStats(
                sessionId = session.sessionId,
                messageCount = session.messages.size,
                totalTokens = session.totalTokensUsed,
                totalCost = session.totalCost,
                createdAt = session.createdAt
            )
        }
    }

    /**
     * 세션 삭제
     */
    fun deleteSession(sessionId: String): Boolean {
        return sessionRepository.deleteById(sessionId).also {
            if (it) {
                logger.info { "세션 삭제: $sessionId" }
            }
        }
    }

    private fun buildMessages(session: ChatSession): List<Message> {
        val messages = mutableListOf<Message>()

        // 시스템 프롬프트
        session.systemPrompt?.let {
            messages.add(Message(role = "system", content = it))
        }

        // 대화 히스토리
        messages.addAll(
            session.messages.map {
                Message(role = it.role, content = it.content)
            }
        )

        return messages
    }

    private fun calculateCost(usage: com.example.aiservice.client.model.Usage): Double {
        val inputCost = usage.promptTokens * INPUT_COST_PER_1M / 1_000_000
        val outputCost = usage.completionTokens * OUTPUT_COST_PER_1M / 1_000_000
        return inputCost + outputCost
    }

    private fun estimateTokens(text: String): Int {
        // 간단한 추정 (정확하진 않지만 충분)
        return (text.length / 2.0).toInt()
    }
}
```

## 4. 세션 Controller

**src/main/kotlin/com/example/aiservice/controller/SessionChatController.kt**
```kotlin
package com.example.aiservice.controller

import com.example.aiservice.domain.ChatSession
import com.example.aiservice.domain.SessionStats
import com.example.aiservice.service.SessionChatService
import mu.KotlinLogging
import org.springframework.http.MediaType
import org.springframework.http.ResponseEntity
import org.springframework.web.bind.annotation.*
import reactor.core.publisher.Flux

private val logger = KotlinLogging.logger {}

@RestController
@RequestMapping("/api/sessions")
class SessionChatController(
    private val sessionChatService: SessionChatService
) {

    /**
     * POST /api/sessions
     * 새 세션 생성
     */
    @PostMapping
    fun createSession(
        @RequestBody(required = false) request: CreateSessionRequest?
    ): ResponseEntity<ChatSession> {
        val session = sessionChatService.createSession(
            systemPrompt = request?.systemPrompt,
            temperature = request?.temperature ?: 1.0,
            maxTokens = request?.maxTokens ?: 1000
        )
        return ResponseEntity.ok(session)
    }

    /**
     * POST /api/sessions/{sessionId}/messages
     * 세션에 메시지 전송
     */
    @PostMapping("/{sessionId}/messages")
    fun sendMessage(
        @PathVariable sessionId: String,
        @RequestBody request: SendMessageRequest
    ): ResponseEntity<MessageResponse> {
        val (response, session) = sessionChatService.sendMessage(sessionId, request.message)

        return ResponseEntity.ok(
            MessageResponse(
                message = response,
                tokensUsed = session.totalTokensUsed,
                cost = session.totalCost
            )
        )
    }

    /**
     * GET /api/sessions/{sessionId}/stream?message=...
     * 스트리밍 방식 메시지 전송
     */
    @GetMapping("/{sessionId}/stream", produces = [MediaType.TEXT_EVENT_STREAM_VALUE])
    fun sendMessageStream(
        @PathVariable sessionId: String,
        @RequestParam message: String
    ): Flux<String> {
        return sessionChatService.sendMessageStream(sessionId, message)
            .map { "data: $it\n\n" }
    }

    /**
     * GET /api/sessions/{sessionId}
     * 세션 조회 (히스토리 포함)
     */
    @GetMapping("/{sessionId}")
    fun getSession(@PathVariable sessionId: String): ResponseEntity<ChatSession> {
        val session = sessionChatService.getSession(sessionId)
        return ResponseEntity.ok(session)
    }

    /**
     * GET /api/sessions
     * 모든 세션 목록
     */
    @GetMapping
    fun getAllSessions(): ResponseEntity<List<SessionStats>> {
        val sessions = sessionChatService.getAllSessions()
        return ResponseEntity.ok(sessions)
    }

    /**
     * DELETE /api/sessions/{sessionId}
     * 세션 삭제
     */
    @DeleteMapping("/{sessionId}")
    fun deleteSession(@PathVariable sessionId: String): ResponseEntity<Unit> {
        sessionChatService.deleteSession(sessionId)
        return ResponseEntity.noContent().build()
    }
}

data class CreateSessionRequest(
    val systemPrompt: String?,
    val temperature: Double?,
    val maxTokens: Int?
)

data class SendMessageRequest(
    val message: String
)

data class MessageResponse(
    val message: String,
    val tokensUsed: Int,
    val cost: Double
)
```

## 5. 통합 테스트

### HTTP 클라이언트로 전체 플로우 테스트

**requests.http:**
```http
### 1. 새 세션 생성
POST http://localhost:8080/api/sessions
Content-Type: application/json

{
  "systemPrompt": "너는 친절한 수학 선생님이야. 학생이 이해할 때까지 설명해줘.",
  "temperature": 0.7,
  "maxTokens": 500
}

> {%
  client.global.set("sessionId", response.body.sessionId);
%}

### 2. 세션에 메시지 전송
POST http://localhost:8080/api/sessions/{{sessionId}}/messages
Content-Type: application/json

{
  "message": "피타고라스 정리가 뭐야?"
}

### 3. 이어서 대화
POST http://localhost:8080/api/sessions/{{sessionId}}/messages
Content-Type: application/json

{
  "message": "예제 하나만 들어줄래?"
}

### 4. 세션 조회 (히스토리 확인)
GET http://localhost:8080/api/sessions/{{sessionId}}

### 5. 스트리밍으로 메시지 전송
GET http://localhost:8080/api/sessions/{{sessionId}}/stream?message=증명+과정도+설명해줘

### 6. 모든 세션 목록
GET http://localhost:8080/api/sessions

### 7. 세션 삭제
DELETE http://localhost:8080/api/sessions/{{sessionId}}
```

### Kotlin 테스트

**src/test/kotlin/com/example/aiservice/SessionChatServiceTest.kt**
```kotlin
package com.example.aiservice

import com.example.aiservice.service.SessionChatService
import org.junit.jupiter.api.Test
import org.springframework.beans.factory.annotation.Autowired
import org.springframework.boot.test.context.SpringBootTest

@SpringBootTest
class SessionChatServiceTest {

    @Autowired
    private lateinit var sessionChatService: SessionChatService

    @Test
    fun `세션 전체 플로우 테스트`() {
        // 1. 세션 생성
        val session = sessionChatService.createSession(
            systemPrompt = "너는 해적이야",
            temperature = 1.0
        )

        println("생성된 세션 ID: ${session.sessionId}")

        // 2. 첫 번째 메시지
        val (response1, _) = sessionChatService.sendMessage(
            session.sessionId,
            "안녕"
        )
        println("응답 1: $response1")
        assert(response1.isNotEmpty())

        // 3. 두 번째 메시지 (컨텍스트 유지 확인)
        val (response2, _) = sessionChatService.sendMessage(
            session.sessionId,
            "내가 방금 뭐라고 했어?"
        )
        println("응답 2: $response2")
        assert(response2.contains("안녕") || response2.contains("인사"))

        // 4. 세션 조회
        val retrievedSession = sessionChatService.getSession(session.sessionId)
        println("메시지 수: ${retrievedSession.messages.size}")
        println("총 토큰: ${retrievedSession.totalTokensUsed}")
        println("총 비용: $${retrievedSession.totalCost}")

        assert(retrievedSession.messages.size == 4)  // user, assistant, user, assistant

        // 5. 세션 삭제
        val deleted = sessionChatService.deleteSession(session.sessionId)
        assert(deleted)
    }
}
```

```bash
./gradlew test --tests SessionChatServiceTest
```

## 검증 체크리스트

- [ ] 세션 생성 가능
- [ ] 세션에 메시지 전송 후 응답 받기
- [ ] 대화 히스토리가 유지되는지 확인 (이전 대화 기억)
- [ ] 스트리밍도 세션에서 동작
- [ ] 토큰 사용량 및 비용 누적
- [ ] 세션 조회로 전체 히스토리 확인
- [ ] 세션 삭제 동작

**모두 체크되면 Day 6으로 진행**

## 추가 기능 (시간 남으면)

### 1. 대화 요약
```kotlin
fun summarizeSession(sessionId: String): String {
    val session = getSession(sessionId)

    val conversationText = session.messages.joinToString("\n") {
        "${it.role}: ${it.content}"
    }

    return sendMessage(
        sessionId,
        "다음 대화를 3줄로 요약해줘:\n\n$conversationText"
    ).first
}
```

### 2. 토큰 제한
```kotlin
fun sendMessage(sessionId: String, userMessage: String): Pair<String, ChatSession> {
    val session = getSession(sessionId)

    // 토큰 초과 시 오래된 메시지 제거
    while (estimateTokens(session.messages) > 4000) {
        session.messages.removeAt(0)
    }

    // 기존 로직...
}
```

### 3. 세션 만료
```kotlin
fun cleanupExpiredSessions(hoursThreshold: Long = 24) {
    val now = LocalDateTime.now()
    sessionRepository.findAll()
        .filter { session ->
            Duration.between(session.createdAt, now).toHours() > hoursThreshold
        }
        .forEach { session ->
            sessionRepository.deleteById(session.sessionId)
        }
}
```

## 다음 단계

실전 챗봇 완성! 내일은 복기 및 체크포인트:
```bash
cat day06-review.md
```

## 트러블슈팅

### 동시성 문제
여러 요청이 동시에 세션 수정 시 데이터 손실

**해결:** `ConcurrentHashMap` 사용 (이미 적용됨)

### 메모리 부족
세션이 계속 쌓이면 OOM

**해결:** 세션 만료 정책 구현 또는 Redis 사용

### 긴 대화 시 토큰 초과
**해결:** 오래된 메시지 제거 또는 대화 요약
