# Day 2: 순수 Kotlin으로 첫 API 호출

**목표:** curl 없이 Kotlin 코드로 LLM API를 호출하고 응답을 파싱한다.

**예상 시간:** 5시간

## 오늘 할 일

1. WebClient 설정 (1시간)
2. 데이터 클래스 정의 (1시간)
3. API 호출 함수 작성 (1.5시간)
4. 에러 핸들링 (1시간)
5. 테스트 및 검증 (0.5시간)

## 1. 프로젝트 설정

### build.gradle.kts 의존성 확인
```kotlin
dependencies {
    implementation("org.springframework.boot:spring-boot-starter-web")
    implementation("org.springframework.boot:spring-boot-starter-webflux")
    implementation("com.fasterxml.jackson.module:jackson-module-kotlin")
    implementation("io.projectreactor.kotlin:reactor-kotlin-extensions")

    testImplementation("org.springframework.boot:spring-boot-starter-test")
}
```

```bash
./gradlew clean build
```

### 환경변수 설정
**src/main/resources/application.yml**
```yaml
openai:
  api-key: ${OPENAI_API_KEY}
  base-url: https://api.openai.com/v1
  model: gpt-4o-mini
```

## 2. 데이터 클래스 정의

**src/main/kotlin/com/example/aiservice/openai/OpenAiModels.kt**
```kotlin
package com.example.aiservice.openai

import com.fasterxml.jackson.annotation.JsonProperty

/**
 * OpenAI Chat Completion Request
 */
data class ChatCompletionRequest(
    val model: String,
    val messages: List<Message>,
    val temperature: Double? = null,
    @JsonProperty("max_tokens")
    val maxTokens: Int? = null
)

/**
 * 메시지 (대화 한 턴)
 */
data class Message(
    val role: String,  // "system", "user", "assistant"
    val content: String
)

/**
 * OpenAI Chat Completion Response
 */
data class ChatCompletionResponse(
    val id: String,
    val `object`: String,
    val created: Long,
    val model: String,
    val choices: List<Choice>,
    val usage: Usage
)

data class Choice(
    val index: Int,
    val message: Message,
    @JsonProperty("finish_reason")
    val finishReason: String
)

data class Usage(
    @JsonProperty("prompt_tokens")
    val promptTokens: Int,
    @JsonProperty("completion_tokens")
    val completionTokens: Int,
    @JsonProperty("total_tokens")
    val totalTokens: Int
)

/**
 * 에러 응답
 */
data class OpenAiErrorResponse(
    val error: OpenAiError
)

data class OpenAiError(
    val message: String,
    val type: String,
    val code: String?
)
```

**핵심 포인트:**
- `@JsonProperty`: JSON 필드명이 Kotlin 네이밍과 다를 때 (snake_case → camelCase)
- `object` 필드: Kotlin 예약어라서 백틱(\`) 필요

## 3. OpenAI 클라이언트 작성

**src/main/kotlin/com/example/aiservice/openai/OpenAiClient.kt**
```kotlin
package com.example.aiservice.openai

import org.springframework.beans.factory.annotation.Value
import org.springframework.stereotype.Component
import org.springframework.web.reactive.function.client.WebClient
import org.springframework.web.reactive.function.client.bodyToMono

@Component
class OpenAiClient(
    @Value("\${openai.api-key}") private val apiKey: String,
    @Value("\${openai.base-url}") private val baseUrl: String,
    @Value("\${openai.model}") private val model: String
) {
    private val webClient: WebClient = WebClient.builder()
        .baseUrl(baseUrl)
        .defaultHeader("Authorization", "Bearer $apiKey")
        .defaultHeader("Content-Type", "application/json")
        .build()

    /**
     * Chat Completion API 호출 (동기 방식)
     */
    fun createChatCompletion(request: ChatCompletionRequest): ChatCompletionResponse {
        return webClient.post()
            .uri("/chat/completions")
            .bodyValue(request)
            .retrieve()
            .bodyToMono<ChatCompletionResponse>()
            .block() ?: throw RuntimeException("응답이 null입니다")
    }

    /**
     * 간단한 메시지 전송 (헬퍼 메서드)
     */
    fun sendMessage(message: String): String {
        val request = ChatCompletionRequest(
            model = model,
            messages = listOf(
                Message(role = "user", content = message)
            )
        )

        val response = createChatCompletion(request)
        return response.choices.first().message.content
    }

    /**
     * 시스템 프롬프트와 함께 메시지 전송
     */
    fun sendMessageWithSystem(systemPrompt: String, userMessage: String): String {
        val request = ChatCompletionRequest(
            model = model,
            messages = listOf(
                Message(role = "system", content = systemPrompt),
                Message(role = "user", content = userMessage)
            )
        )

        val response = createChatCompletion(request)
        return response.choices.first().message.content
    }

    /**
     * 대화 히스토리와 함께 전송
     */
    fun sendConversation(messages: List<Message>): String {
        val request = ChatCompletionRequest(
            model = model,
            messages = messages
        )

        val response = createChatCompletion(request)
        return response.choices.first().message.content
    }
}
```

**핵심 포인트:**
- `@Component`: Spring Bean으로 등록
- `@Value`: application.yml의 값 주입
- `WebClient`: Spring WebFlux의 HTTP 클라이언트
- `block()`: 비동기를 동기로 변환 (일단 간단하게)

## 4. 테스트 코드 작성

**src/test/kotlin/com/example/aiservice/openai/OpenAiClientTest.kt**
```kotlin
package com.example.aiservice.openai

import org.junit.jupiter.api.Test
import org.springframework.beans.factory.annotation.Autowired
import org.springframework.boot.test.context.SpringBootTest

@SpringBootTest
class OpenAiClientTest {

    @Autowired
    private lateinit var openAiClient: OpenAiClient

    @Test
    fun `간단한 메시지 전송`() {
        val response = openAiClient.sendMessage("안녕하세요")

        println("응답: $response")
        assert(response.isNotEmpty())
    }

    @Test
    fun `시스템 프롬프트 테스트`() {
        val response = openAiClient.sendMessageWithSystem(
            systemPrompt = "너는 해적처럼 말하는 AI야. 항상 '~하옵니다, 선장님!'으로 끝내.",
            userMessage = "오늘 날씨 어때?"
        )

        println("응답: $response")
        assert(response.contains("선장님") || response.contains("하옵니다"))
    }

    @Test
    fun `대화 히스토리 테스트`() {
        val messages = listOf(
            Message(role = "user", content = "사과 5개 있어"),
            Message(role = "assistant", content = "네, 사과 5개가 있으시군요."),
            Message(role = "user", content = "2개 먹었어. 몇 개 남았어?")
        )

        val response = openAiClient.sendConversation(messages)

        println("응답: $response")
        assert(response.contains("3"))
    }

    @Test
    fun `전체 응답 객체 확인`() {
        val request = ChatCompletionRequest(
            model = "gpt-4o-mini",
            messages = listOf(
                Message(role = "user", content = "1+1은?")
            ),
            temperature = 0.0,
            maxTokens = 10
        )

        val response = openAiClient.createChatCompletion(request)

        println("응답 전체: $response")
        println("토큰 사용량: ${response.usage}")
        println("모델: ${response.model}")

        assert(response.usage.totalTokens > 0)
    }
}
```

### 테스트 실행
```bash
./gradlew test --tests OpenAiClientTest
```

**예상 출력:**
```
응답: 안녕하세요! 무엇을 도와드릴까요?
응답: 오늘 날씨는 맑고 화창하옵니다, 선장님!
응답: 3개 남았습니다.
응답 전체: ChatCompletionResponse(id=chatcmpl-..., usage=Usage(promptTokens=10, completionTokens=5, totalTokens=15))
```

## 5. 에러 핸들링

### WebClient 에러 처리 추가

**OpenAiClient.kt에 추가:**
```kotlin
import org.springframework.web.reactive.function.client.WebClientResponseException
import mu.KotlinLogging

private val logger = KotlinLogging.logger {}

fun createChatCompletionSafe(request: ChatCompletionRequest): ChatCompletionResponse {
    return try {
        webClient.post()
            .uri("/chat/completions")
            .bodyValue(request)
            .retrieve()
            .bodyToMono<ChatCompletionResponse>()
            .block() ?: throw RuntimeException("응답이 null입니다")
    } catch (e: WebClientResponseException) {
        logger.error { "OpenAI API 호출 실패: ${e.statusCode} - ${e.responseBodyAsString}" }

        // 에러 응답 파싱 시도
        try {
            val errorResponse = e.getResponseBodyAs(OpenAiErrorResponse::class.java)
            throw RuntimeException("OpenAI Error: ${errorResponse?.error?.message}", e)
        } catch (parseError: Exception) {
            throw RuntimeException("OpenAI API 호출 실패: ${e.statusCode}", e)
        }
    }
}
```

**로깅 의존성 추가 (build.gradle.kts):**
```kotlin
dependencies {
    implementation("io.github.microutils:kotlin-logging-jvm:3.0.5")
    implementation("ch.qos.logback:logback-classic:1.4.14")
}
```

### 에러 테스트

**OpenAiClientTest.kt에 추가:**
```kotlin
@Test
fun `잘못된 모델 이름으로 에러 테스트`() {
    val request = ChatCompletionRequest(
        model = "invalid-model",
        messages = listOf(
            Message(role = "user", content = "테스트")
        )
    )

    try {
        openAiClient.createChatCompletionSafe(request)
        assert(false) { "에러가 발생해야 함" }
    } catch (e: RuntimeException) {
        println("예상된 에러: ${e.message}")
        assert(e.message?.contains("model") == true)
    }
}
```

## 6. 실행 가능한 메인 함수

**src/main/kotlin/com/example/aiservice/SimpleChat.kt**
```kotlin
package com.example.aiservice

import com.example.aiservice.openai.OpenAiClient
import org.springframework.boot.CommandLineRunner
import org.springframework.boot.autoconfigure.SpringBootApplication
import org.springframework.boot.runApplication
import org.springframework.context.annotation.Bean

@SpringBootApplication
class SimpleChat {

    @Bean
    fun run(openAiClient: OpenAiClient) = CommandLineRunner {
        println("=== OpenAI 채팅 테스트 ===")

        // 1. 간단한 질문
        println("\n[질문 1] 안녕하세요")
        val response1 = openAiClient.sendMessage("안녕하세요")
        println("[답변] $response1")

        // 2. 시스템 프롬프트
        println("\n[질문 2] 날씨 알려줘 (해적 모드)")
        val response2 = openAiClient.sendMessageWithSystem(
            systemPrompt = "너는 해적이야. 해적처럼 말해.",
            userMessage = "날씨 알려줘"
        )
        println("[답변] $response2")

        // 3. 대화 이어가기
        println("\n[대화 시작]")
        val messages = mutableListOf(
            Message(role = "user", content = "내 이름은 철수야")
        )

        val response3 = openAiClient.sendConversation(messages)
        println("[AI] $response3")

        messages.add(Message(role = "assistant", content = response3))
        messages.add(Message(role = "user", content = "내 이름이 뭐라고?"))

        val response4 = openAiClient.sendConversation(messages)
        println("[AI] $response4")
    }
}

fun main(args: Array<String>) {
    runApplication<SimpleChat>(*args)
}
```

### 실행
```bash
./gradlew bootRun
```

**예상 출력:**
```
=== OpenAI 채팅 테스트 ===

[질문 1] 안녕하세요
[답변] 안녕하세요! 무엇을 도와드릴까요?

[질문 2] 날씨 알려줘 (해적 모드)
[답변] 아하! 오늘 바다의 날씨는 맑고 화창하다네, 선원!

[대화 시작]
[AI] 안녕하세요, 철수님! 무엇을 도와드릴까요?
[AI] 당신의 이름은 철수입니다.
```

## 검증 체크리스트

- [ ] WebClient로 API 호출 성공
- [ ] 데이터 클래스로 JSON 파싱 성공
- [ ] 시스템 프롬프트 적용 가능
- [ ] 대화 히스토리 유지 가능
- [ ] 에러 핸들링 구현
- [ ] 토큰 사용량 확인 가능

**모두 체크되면 Day 3으로 진행**

## 추가 개선 (시간 남으면)

### 1. 비용 계산 유틸리티
```kotlin
object CostCalculator {
    private const val INPUT_COST_PER_1M = 0.15  // USD
    private const val OUTPUT_COST_PER_1M = 0.60

    fun calculate(usage: Usage): Double {
        val inputCost = usage.promptTokens * INPUT_COST_PER_1M / 1_000_000
        val outputCost = usage.completionTokens * OUTPUT_COST_PER_1M / 1_000_000
        return inputCost + outputCost
    }

    fun formatCost(cost: Double): String {
        return "$${"%.6f".format(cost)} (약 ${(cost * 1400).toInt()}원)"
    }
}
```

### 2. 재시도 로직
```kotlin
fun <T> retryable(maxRetries: Int = 3, block: () -> T): T {
    var lastException: Exception? = null

    repeat(maxRetries) { attempt ->
        try {
            return block()
        } catch (e: Exception) {
            lastException = e
            if (attempt < maxRetries - 1) {
                Thread.sleep(1000L * (attempt + 1))
            }
        }
    }

    throw lastException!!
}
```

## 다음 단계

Kotlin 코드로 API 호출 성공! 내일은 Spring Boot REST API로 감쌉니다:
```bash
cat day03-spring-integration.md
```

## 트러블슈팅

### Jackson 파싱 에러
```
MismatchedInputException: Cannot deserialize...
```

**해결:** `jackson-module-kotlin` 의존성 확인
```kotlin
implementation("com.fasterxml.jackson.module:jackson-module-kotlin")
```

### WebClient Bean 없음
```
No qualifying bean of type 'WebClient'
```

**해결:** WebClient를 직접 생성하므로 무관. `@Component` 확인.

### API 키 주입 실패
```
Could not resolve placeholder 'openai.api-key'
```

**해결:**
```bash
export OPENAI_API_KEY=sk-proj-...
./gradlew bootRun
```
