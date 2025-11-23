# Day 3: Spring Boot REST API 통합

**목표:** REST API로 외부 클라이언트가 챗봇을 사용할 수 있게 만든다.

**예상 시간:** 5시간

## 오늘 할 일

1. 프로젝트 구조 설계 (0.5시간)
2. Configuration 작성 (1시간)
3. Service 레이어 구현 (1.5시간)
4. Controller 작성 (1시간)
5. 테스트 및 검증 (1시간)

## 최종 구조

```
src/main/kotlin/com/example/aiservice/
├── config/
│   └── OpenAiConfig.kt
├── client/
│   ├── OpenAiClient.kt          # Day 2에서 작성
│   └── model/
│       └── OpenAiModels.kt      # Day 2에서 작성
├── service/
│   └── ChatService.kt           # 오늘 작성
├── controller/
│   └── ChatController.kt        # 오늘 작성
└── dto/
    ├── ChatRequest.kt           # 오늘 작성
    └── ChatResponse.kt          # 오늘 작성
```

## 1. DTO 정의

외부 API용 Request/Response 정의 (내부 OpenAI 모델과 분리)

**src/main/kotlin/com/example/aiservice/dto/ChatDto.kt**
```kotlin
package com.example.aiservice.dto

/**
 * 클라이언트가 보내는 요청
 */
data class ChatRequest(
    val message: String,
    val systemPrompt: String? = null,
    val temperature: Double? = null
)

/**
 * 클라이언트에게 보내는 응답
 */
data class ChatResponse(
    val response: String,
    val tokensUsed: Int,
    val cost: Double
)

/**
 * 대화 히스토리 포함 요청
 */
data class ConversationRequest(
    val messages: List<ConversationMessage>,
    val systemPrompt: String? = null
)

data class ConversationMessage(
    val role: String,  // "user" or "assistant"
    val content: String
)

/**
 * 에러 응답
 */
data class ErrorResponse(
    val error: String,
    val message: String,
    val timestamp: Long = System.currentTimeMillis()
)
```

## 2. Configuration

설정을 한 곳에서 관리

**src/main/kotlin/com/example/aiservice/config/OpenAiConfig.kt**
```kotlin
package com.example.aiservice.config

import org.springframework.boot.context.properties.ConfigurationProperties
import org.springframework.context.annotation.Configuration

@Configuration
@ConfigurationProperties(prefix = "openai")
data class OpenAiConfig(
    var apiKey: String = "",
    var baseUrl: String = "https://api.openai.com/v1",
    var model: String = "gpt-4o-mini",
    var defaultTemperature: Double = 1.0,
    var defaultMaxTokens: Int = 1000
)
```

**application.yml 업데이트:**
```yaml
openai:
  api-key: ${OPENAI_API_KEY}
  base-url: https://api.openai.com/v1
  model: gpt-4o-mini
  default-temperature: 1.0
  default-max-tokens: 1000

# 로깅
logging:
  level:
    com.example.aiservice: DEBUG
```

**build.gradle.kts에 추가:**
```kotlin
dependencies {
    // 기존 의존성...

    annotationProcessor("org.springframework.boot:spring-boot-configuration-processor")
}
```

## 3. Service 레이어

비즈니스 로직 처리

**src/main/kotlin/com/example/aiservice/service/ChatService.kt**
```kotlin
package com.example.aiservice.service

import com.example.aiservice.client.OpenAiClient
import com.example.aiservice.client.model.Message
import com.example.aiservice.dto.ChatRequest
import com.example.aiservice.dto.ChatResponse
import com.example.aiservice.dto.ConversationMessage
import com.example.aiservice.dto.ConversationRequest
import mu.KotlinLogging
import org.springframework.stereotype.Service

private val logger = KotlinLogging.logger {}

@Service
class ChatService(
    private val openAiClient: OpenAiClient
) {
    companion object {
        // gpt-4o-mini 가격 (USD per 1M tokens)
        private const val INPUT_COST_PER_1M = 0.15
        private const val OUTPUT_COST_PER_1M = 0.60
    }

    /**
     * 단순 메시지 전송
     */
    fun chat(request: ChatRequest): ChatResponse {
        logger.info { "채팅 요청: ${request.message}" }

        val messages = buildMessages(request.systemPrompt, request.message)

        val chatRequest = com.example.aiservice.client.model.ChatCompletionRequest(
            model = "gpt-4o-mini",
            messages = messages,
            temperature = request.temperature
        )

        val response = openAiClient.createChatCompletion(chatRequest)

        val tokensUsed = response.usage.totalTokens
        val cost = calculateCost(response.usage)

        logger.info { "응답 완료 - Tokens: $tokensUsed, Cost: $$cost" }

        return ChatResponse(
            response = response.choices.first().message.content,
            tokensUsed = tokensUsed,
            cost = cost
        )
    }

    /**
     * 대화 히스토리 포함 전송
     */
    fun conversation(request: ConversationRequest): ChatResponse {
        logger.info { "대화 요청 - 메시지 수: ${request.messages.size}" }

        val messages = mutableListOf<Message>()

        // 시스템 프롬프트 추가
        request.systemPrompt?.let {
            messages.add(Message(role = "system", content = it))
        }

        // 대화 히스토리 추가
        messages.addAll(
            request.messages.map {
                Message(role = it.role, content = it.content)
            }
        )

        val chatRequest = com.example.aiservice.client.model.ChatCompletionRequest(
            model = "gpt-4o-mini",
            messages = messages
        )

        val response = openAiClient.createChatCompletion(chatRequest)

        return ChatResponse(
            response = response.choices.first().message.content,
            tokensUsed = response.usage.totalTokens,
            cost = calculateCost(response.usage)
        )
    }

    private fun buildMessages(systemPrompt: String?, userMessage: String): List<Message> {
        val messages = mutableListOf<Message>()

        systemPrompt?.let {
            messages.add(Message(role = "system", content = it))
        }

        messages.add(Message(role = "user", content = userMessage))

        return messages
    }

    private fun calculateCost(usage: com.example.aiservice.client.model.Usage): Double {
        val inputCost = usage.promptTokens * INPUT_COST_PER_1M / 1_000_000
        val outputCost = usage.completionTokens * OUTPUT_COST_PER_1M / 1_000_000
        return inputCost + outputCost
    }
}
```

## 4. Controller

REST API 엔드포인트

**src/main/kotlin/com/example/aiservice/controller/ChatController.kt**
```kotlin
package com.example.aiservice.controller

import com.example.aiservice.dto.*
import com.example.aiservice.service.ChatService
import mu.KotlinLogging
import org.springframework.http.ResponseEntity
import org.springframework.web.bind.annotation.*

private val logger = KotlinLogging.logger {}

@RestController
@RequestMapping("/api/chat")
class ChatController(
    private val chatService: ChatService
) {

    /**
     * POST /api/chat
     * 단순 메시지 전송
     */
    @PostMapping
    fun chat(@RequestBody request: ChatRequest): ResponseEntity<ChatResponse> {
        return try {
            val response = chatService.chat(request)
            ResponseEntity.ok(response)
        } catch (e: Exception) {
            logger.error(e) { "채팅 중 에러 발생" }
            ResponseEntity.internalServerError().body(
                ChatResponse(
                    response = "오류가 발생했습니다: ${e.message}",
                    tokensUsed = 0,
                    cost = 0.0
                )
            )
        }
    }

    /**
     * POST /api/chat/conversation
     * 대화 히스토리 포함 전송
     */
    @PostMapping("/conversation")
    fun conversation(@RequestBody request: ConversationRequest): ResponseEntity<ChatResponse> {
        return try {
            val response = chatService.conversation(request)
            ResponseEntity.ok(response)
        } catch (e: Exception) {
            logger.error(e) { "대화 중 에러 발생" }
            ResponseEntity.internalServerError().body(
                ChatResponse(
                    response = "오류가 발생했습니다: ${e.message}",
                    tokensUsed = 0,
                    cost = 0.0
                )
            )
        }
    }

    /**
     * GET /api/chat/health
     * 헬스 체크
     */
    @GetMapping("/health")
    fun health(): ResponseEntity<Map<String, String>> {
        return ResponseEntity.ok(
            mapOf(
                "status" to "OK",
                "service" to "ChatService"
            )
        )
    }
}
```

## 5. 테스트

### 서버 실행
```bash
./gradlew bootRun
```

### curl로 테스트

#### 1. 헬스 체크
```bash
curl http://localhost:8080/api/chat/health
```

**예상 응답:**
```json
{
  "status": "OK",
  "service": "ChatService"
}
```

#### 2. 단순 메시지
```bash
curl -X POST http://localhost:8080/api/chat \
  -H "Content-Type: application/json" \
  -d '{
    "message": "안녕하세요"
  }'
```

**예상 응답:**
```json
{
  "response": "안녕하세요! 무엇을 도와드릴까요?",
  "tokensUsed": 25,
  "cost": 0.000010
}
```

#### 3. 시스템 프롬프트 포함
```bash
curl -X POST http://localhost:8080/api/chat \
  -H "Content-Type: application/json" \
  -d '{
    "message": "날씨 알려줘",
    "systemPrompt": "너는 해적이야. 해적처럼 말해.",
    "temperature": 1.2
  }'
```

#### 4. 대화 히스토리
```bash
curl -X POST http://localhost:8080/api/chat/conversation \
  -H "Content-Type: application/json" \
  -d '{
    "messages": [
      {"role": "user", "content": "내 이름은 철수야"},
      {"role": "assistant", "content": "안녕하세요, 철수님!"},
      {"role": "user", "content": "내 이름이 뭐라고?"}
    ]
  }'
```

**예상 응답:**
```json
{
  "response": "당신의 이름은 철수입니다.",
  "tokensUsed": 45,
  "cost": 0.000018
}
```

### Postman 또는 HTTP 클라이언트

**request.http 파일 생성 (IntelliJ IDEA HTTP Client):**
```http
### Health Check
GET http://localhost:8080/api/chat/health

### 단순 메시지
POST http://localhost:8080/api/chat
Content-Type: application/json

{
  "message": "안녕하세요"
}

### 시스템 프롬프트 포함
POST http://localhost:8080/api/chat
Content-Type: application/json

{
  "message": "오늘 날씨 어때?",
  "systemPrompt": "너는 친절한 기상 캐스터야.",
  "temperature": 0.7
}

### 대화 히스토리
POST http://localhost:8080/api/chat/conversation
Content-Type: application/json

{
  "messages": [
    {"role": "user", "content": "사과 3개 있어"},
    {"role": "assistant", "content": "네, 사과 3개가 있으시군요."},
    {"role": "user", "content": "2개 먹었어. 몇 개 남았어?"}
  ]
}
```

## 6. 통합 테스트

**src/test/kotlin/com/example/aiservice/controller/ChatControllerTest.kt**
```kotlin
package com.example.aiservice.controller

import com.example.aiservice.dto.ChatRequest
import com.example.aiservice.dto.ConversationMessage
import com.example.aiservice.dto.ConversationRequest
import com.fasterxml.jackson.databind.ObjectMapper
import org.junit.jupiter.api.Test
import org.springframework.beans.factory.annotation.Autowired
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc
import org.springframework.boot.test.context.SpringBootTest
import org.springframework.http.MediaType
import org.springframework.test.web.servlet.MockMvc
import org.springframework.test.web.servlet.post
import org.springframework.test.web.servlet.get

@SpringBootTest
@AutoConfigureMockMvc
class ChatControllerTest {

    @Autowired
    private lateinit var mockMvc: MockMvc

    @Autowired
    private lateinit var objectMapper: ObjectMapper

    @Test
    fun `헬스 체크`() {
        mockMvc.get("/api/chat/health")
            .andExpect {
                status { isOk() }
                jsonPath("$.status") { value("OK") }
            }
    }

    @Test
    fun `단순 메시지 전송`() {
        val request = ChatRequest(message = "안녕하세요")

        mockMvc.post("/api/chat") {
            contentType = MediaType.APPLICATION_JSON
            content = objectMapper.writeValueAsString(request)
        }.andExpect {
            status { isOk() }
            jsonPath("$.response") { exists() }
            jsonPath("$.tokensUsed") { isNumber() }
            jsonPath("$.cost") { isNumber() }
        }.andDo {
            print()
        }
    }

    @Test
    fun `대화 히스토리 전송`() {
        val request = ConversationRequest(
            messages = listOf(
                ConversationMessage(role = "user", content = "사과 5개"),
                ConversationMessage(role = "assistant", content = "네, 5개군요."),
                ConversationMessage(role = "user", content = "2개 먹음. 몇 개?")
            )
        )

        mockMvc.post("/api/chat/conversation") {
            contentType = MediaType.APPLICATION_JSON
            content = objectMapper.writeValueAsString(request)
        }.andExpect {
            status { isOk() }
            jsonPath("$.response") { exists() }
        }.andDo {
            print()
        }
    }
}
```

```bash
./gradlew test --tests ChatControllerTest
```

## 검증 체크리스트

- [ ] Spring Boot 서버 정상 실행
- [ ] /api/chat 엔드포인트 동작
- [ ] /api/chat/conversation 엔드포인트 동작
- [ ] 시스템 프롬프트 적용됨
- [ ] 토큰 사용량 및 비용 반환
- [ ] 에러 핸들링 동작 (잘못된 요청시)

**모두 체크되면 Day 4로 진행**

## 추가 개선 (시간 남으면)

### 1. 입력 검증
```kotlin
import javax.validation.constraints.NotBlank
import javax.validation.constraints.Size

data class ChatRequest(
    @field:NotBlank(message = "메시지는 필수입니다")
    @field:Size(max = 4000, message = "메시지는 4000자 이하여야 합니다")
    val message: String,

    val systemPrompt: String? = null,

    @field:Min(0)
    @field:Max(2)
    val temperature: Double? = null
)
```

### 2. 전역 예외 핸들러
```kotlin
@RestControllerAdvice
class GlobalExceptionHandler {

    @ExceptionHandler(Exception::class)
    fun handleException(e: Exception): ResponseEntity<ErrorResponse> {
        return ResponseEntity.internalServerError().body(
            ErrorResponse(
                error = "INTERNAL_ERROR",
                message = e.message ?: "Unknown error"
            )
        )
    }
}
```

### 3. 요청/응답 로깅 필터
```kotlin
@Component
class LoggingFilter : Filter {
    override fun doFilter(request: ServletRequest, response: ServletResponse, chain: FilterChain) {
        val start = System.currentTimeMillis()
        chain.doFilter(request, response)
        val duration = System.currentTimeMillis() - start
        logger.info { "Request processed in ${duration}ms" }
    }
}
```

## 다음 단계

REST API 완성! 내일은 스트리밍 응답을 구현합니다:
```bash
cat day04-streaming.md
```

## 트러블슈팅

### Port 8080 이미 사용 중
```
Port 8080 was already in use
```

**해결:**
```yaml
# application.yml
server:
  port: 8081
```

### JSON 파싱 에러
```
HttpMessageNotReadableException
```

**해결:** Content-Type 헤더 확인
```bash
curl -H "Content-Type: application/json" ...
```

### CORS 에러 (프론트엔드 연동 시)
```kotlin
@Configuration
class WebConfig : WebMvcConfigurer {
    override fun addCorsMappings(registry: CorsRegistry) {
        registry.addMapping("/api/**")
            .allowedOrigins("*")
            .allowedMethods("GET", "POST", "PUT", "DELETE")
    }
}
```
