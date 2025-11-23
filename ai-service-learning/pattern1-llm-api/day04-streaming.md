# Day 4: 스트리밍 응답 구현

**목표:** ChatGPT처럼 실시간으로 글자가 나타나는 스트리밍 응답을 구현한다.

**예상 시간:** 6시간

## 오늘 할 일

1. Server-Sent Events (SSE) 이해 (1시간)
2. OpenAI 스트리밍 API 이해 (1시간)
3. 스트리밍 파싱 구현 (2시간)
4. Controller에 스트리밍 엔드포인트 추가 (1시간)
5. 테스트 및 검증 (1시간)

## 1. Server-Sent Events (SSE) 이해

### SSE란?
서버에서 클라이언트로 실시간 데이터를 푸시하는 HTTP 표준.

**일반 HTTP:**
```
클라이언트 요청 → 서버 응답 (한 번에) → 연결 종료
```

**SSE:**
```
클라이언트 요청 → 서버 응답 스트림 시작
                → 데이터 1 전송
                → 데이터 2 전송
                → ...
                → 연결 종료
```

### SSE 형식
```
data: 첫 번째 메시지

data: 두 번째 메시지

data: {"type": "json", "content": "JSON도 가능"}

```

**핵심:**
- `data:` 로 시작
- 두 줄바꿈(`\n\n`)으로 구분
- Content-Type: `text/event-stream`

### OpenAI 스트리밍 응답 형식
```
data: {"choices":[{"delta":{"content":"안"}}]}

data: {"choices":[{"delta":{"content":"녕"}}]}

data: {"choices":[{"delta":{"content":"하세요"}}]}

data: [DONE]

```

## 2. 스트리밍 데이터 모델

**src/main/kotlin/com/example/aiservice/client/model/StreamingModels.kt**
```kotlin
package com.example.aiservice.client.model

import com.fasterxml.jackson.annotation.JsonProperty

/**
 * 스트리밍 응답 청크
 */
data class ChatCompletionChunk(
    val id: String,
    val `object`: String,
    val created: Long,
    val model: String,
    val choices: List<StreamChoice>
)

data class StreamChoice(
    val index: Int,
    val delta: Delta,
    @JsonProperty("finish_reason")
    val finishReason: String?
)

data class Delta(
    val role: String? = null,
    val content: String? = null
)
```

## 3. OpenAiClient에 스트리밍 메서드 추가

**OpenAiClient.kt에 추가:**
```kotlin
import org.springframework.web.reactive.function.client.bodyToFlux
import reactor.core.publisher.Flux
import com.fasterxml.jackson.databind.ObjectMapper

private val objectMapper = ObjectMapper().apply {
    registerKotlinModule()
}

/**
 * 스트리밍 방식으로 Chat Completion 호출
 */
fun createChatCompletionStream(request: ChatCompletionRequest): Flux<String> {
    val streamRequest = request.copy().let {
        // stream 파라미터 추가를 위해 Map으로 변환
        val map = objectMapper.convertValue(it, Map::class.java).toMutableMap()
        map["stream"] = true
        map
    }

    return webClient.post()
        .uri("/chat/completions")
        .bodyValue(streamRequest)
        .retrieve()
        .bodyToFlux<String>()
        .flatMap { parseStreamLine(it) }
}

/**
 * SSE 라인 파싱
 */
private fun parseStreamLine(line: String): Flux<String> {
    // "data: " 제거
    if (!line.startsWith("data: ")) {
        return Flux.empty()
    }

    val data = line.substring(6).trim()

    // 종료 신호
    if (data == "[DONE]") {
        return Flux.empty()
    }

    return try {
        val chunk = objectMapper.readValue(data, ChatCompletionChunk::class.java)
        val content = chunk.choices.firstOrNull()?.delta?.content

        if (content != null) {
            Flux.just(content)
        } else {
            Flux.empty()
        }
    } catch (e: Exception) {
        logger.warn { "스트림 파싱 실패: $line - ${e.message}" }
        Flux.empty()
    }
}
```

**ObjectMapper 설정 (의존성 주입):**
```kotlin
import com.fasterxml.jackson.module.kotlin.registerKotlinModule

@Component
class OpenAiClient(
    @Value("\${openai.api-key}") private val apiKey: String,
    @Value("\${openai.base-url}") private val baseUrl: String,
    @Value("\${openai.model}") private val model: String,
    private val objectMapper: ObjectMapper  // 주입받기
) {
    // ...
}
```

**Jackson 설정 Bean:**
```kotlin
package com.example.aiservice.config

import com.fasterxml.jackson.databind.ObjectMapper
import com.fasterxml.jackson.module.kotlin.registerKotlinModule
import org.springframework.context.annotation.Bean
import org.springframework.context.annotation.Configuration

@Configuration
class JacksonConfig {

    @Bean
    fun objectMapper(): ObjectMapper {
        return ObjectMapper().apply {
            registerKotlinModule()
        }
    }
}
```

## 4. ChatService에 스트리밍 메서드 추가

**ChatService.kt에 추가:**
```kotlin
import reactor.core.publisher.Flux

/**
 * 스트리밍 방식 채팅
 */
fun chatStream(request: ChatRequest): Flux<String> {
    logger.info { "스트리밍 채팅 요청: ${request.message}" }

    val messages = buildMessages(request.systemPrompt, request.message)

    val chatRequest = com.example.aiservice.client.model.ChatCompletionRequest(
        model = "gpt-4o-mini",
        messages = messages,
        temperature = request.temperature
    )

    return openAiClient.createChatCompletionStream(chatRequest)
}

/**
 * 대화 히스토리 포함 스트리밍
 */
fun conversationStream(request: ConversationRequest): Flux<String> {
    logger.info { "스트리밍 대화 요청 - 메시지 수: ${request.messages.size}" }

    val messages = mutableListOf<Message>()

    request.systemPrompt?.let {
        messages.add(Message(role = "system", content = it))
    }

    messages.addAll(
        request.messages.map {
            Message(role = it.role, content = it.content)
        }
    )

    val chatRequest = com.example.aiservice.client.model.ChatCompletionRequest(
        model = "gpt-4o-mini",
        messages = messages
    )

    return openAiClient.createChatCompletionStream(chatRequest)
}
```

## 5. Controller에 스트리밍 엔드포인트 추가

**ChatController.kt에 추가:**
```kotlin
import org.springframework.http.MediaType
import reactor.core.publisher.Flux

/**
 * GET /api/chat/stream?message=안녕하세요
 * 스트리밍 방식 메시지 전송
 */
@GetMapping("/stream", produces = [MediaType.TEXT_EVENT_STREAM_VALUE])
fun chatStream(
    @RequestParam message: String,
    @RequestParam(required = false) systemPrompt: String?,
    @RequestParam(required = false) temperature: Double?
): Flux<String> {
    val request = ChatRequest(
        message = message,
        systemPrompt = systemPrompt,
        temperature = temperature
    )

    return chatService.chatStream(request)
        .map { "data: $it\n\n" }  // SSE 형식으로 변환
        .doOnComplete {
            logger.info { "스트리밍 완료" }
        }
        .doOnError { error ->
            logger.error(error) { "스트리밍 중 에러" }
        }
}

/**
 * POST /api/chat/stream
 * POST 방식 스트리밍 (시스템 프롬프트 포함 가능)
 */
@PostMapping("/stream", produces = [MediaType.TEXT_EVENT_STREAM_VALUE])
fun chatStreamPost(@RequestBody request: ChatRequest): Flux<String> {
    return chatService.chatStream(request)
        .map { "data: $it\n\n" }
}
```

## 6. 테스트

### curl로 테스트
```bash
curl -N http://localhost:8080/api/chat/stream?message=긴+이야기+하나+들려줘
```

**`-N` 플래그**: 버퍼링 비활성화 (실시간 출력)

**예상 출력:**
```
data: 옛날

data: 에

data: 한

data: 마을

data: 에

...
```

### JavaScript 클라이언트 (HTML)

**test-streaming.html:**
```html
<!DOCTYPE html>
<html>
<head>
    <title>스트리밍 채팅 테스트</title>
    <meta charset="UTF-8">
</head>
<body>
    <h1>스트리밍 채팅</h1>

    <input type="text" id="messageInput" placeholder="메시지 입력" size="50">
    <button onclick="sendMessage()">전송</button>

    <div id="response" style="margin-top: 20px; border: 1px solid #ccc; padding: 10px; min-height: 100px;">
    </div>

    <script>
        function sendMessage() {
            const message = document.getElementById('messageInput').value;
            const responseDiv = document.getElementById('response');
            responseDiv.textContent = '';

            const eventSource = new EventSource(
                `http://localhost:8080/api/chat/stream?message=${encodeURIComponent(message)}`
            );

            eventSource.onmessage = function(event) {
                responseDiv.textContent += event.data;
            };

            eventSource.onerror = function(error) {
                console.error('EventSource error:', error);
                eventSource.close();
            };

            // 완료되면 자동으로 닫힘
            eventSource.addEventListener('done', function() {
                eventSource.close();
            });
        }
    </script>
</body>
</html>
```

**사용법:**
1. 파일 저장
2. 브라우저에서 열기
3. 메시지 입력하고 전송
4. 실시간으로 글자 나타나는 것 확인

### Kotlin 클라이언트 테스트

**src/test/kotlin/com/example/aiservice/StreamingTest.kt**
```kotlin
package com.example.aiservice

import com.example.aiservice.client.OpenAiClient
import com.example.aiservice.client.model.ChatCompletionRequest
import com.example.aiservice.client.model.Message
import org.junit.jupiter.api.Test
import org.springframework.beans.factory.annotation.Autowired
import org.springframework.boot.test.context.SpringBootTest
import java.util.concurrent.CountDownLatch
import java.util.concurrent.TimeUnit

@SpringBootTest
class StreamingTest {

    @Autowired
    private lateinit var openAiClient: OpenAiClient

    @Test
    fun `스트리밍 응답 테스트`() {
        val request = ChatCompletionRequest(
            model = "gpt-4o-mini",
            messages = listOf(
                Message(role = "user", content = "1부터 10까지 세어줘")
            )
        )

        val latch = CountDownLatch(1)
        val response = StringBuilder()

        openAiClient.createChatCompletionStream(request)
            .doOnNext { chunk ->
                print(chunk)  // 실시간 출력
                response.append(chunk)
            }
            .doOnComplete {
                println("\n=== 완료 ===")
                latch.countDown()
            }
            .doOnError { error ->
                println("에러: ${error.message}")
                latch.countDown()
            }
            .subscribe()

        // 최대 30초 대기
        latch.await(30, TimeUnit.SECONDS)

        println("전체 응답: $response")
        assert(response.isNotEmpty())
    }
}
```

```bash
./gradlew test --tests StreamingTest
```

## 7. 성능 비교

### 일반 응답 vs 스트리밍

**일반 응답:**
```
요청 → [5초 대기] → 전체 응답 수신
```

사용자 경험: 5초간 아무것도 안 보임 → 갑자기 전체 텍스트

**스트리밍:**
```
요청 → [0.5초] → 첫 글자
     → [0.1초] → 다음 글자
     → ...
     → [5초 총 소요]
```

사용자 경험: 즉시 응답 시작, 계속 진행 상황 확인

**체감 속도: 스트리밍이 훨씬 빠르게 느껴짐**

## 8. 실전 활용

### React에서 사용 (예시)
```typescript
const [response, setResponse] = useState('');

const sendMessage = async (message: string) => {
  const eventSource = new EventSource(
    `http://localhost:8080/api/chat/stream?message=${encodeURIComponent(message)}`
  );

  eventSource.onmessage = (event) => {
    setResponse(prev => prev + event.data);
  };

  eventSource.onerror = () => {
    eventSource.close();
  };
};
```

## 검증 체크리스트

- [ ] curl로 스트리밍 응답 확인
- [ ] 브라우저에서 실시간 글자 출력 확인
- [ ] Kotlin 테스트 코드로 스트리밍 수신
- [ ] 긴 응답도 정상 스트리밍
- [ ] 에러 발생 시 스트림 종료
- [ ] SSE 형식 올바르게 생성

**모두 체크되면 Day 5로 진행**

## 추가 개선 (시간 남으면)

### 1. 타임아웃 설정
```kotlin
fun createChatCompletionStream(request: ChatCompletionRequest): Flux<String> {
    return webClient.post()
        .uri("/chat/completions")
        .bodyValue(streamRequest)
        .retrieve()
        .bodyToFlux<String>()
        .timeout(Duration.ofSeconds(30))  // 30초 타임아웃
        .flatMap { parseStreamLine(it) }
}
```

### 2. 토큰 카운터
```kotlin
@GetMapping("/stream-with-stats", produces = [MediaType.TEXT_EVENT_STREAM_VALUE])
fun chatStreamWithStats(@RequestParam message: String): Flux<String> {
    val tokenCount = AtomicInteger(0)

    return chatService.chatStream(ChatRequest(message))
        .map { chunk ->
            tokenCount.incrementAndGet()
            "data: $chunk\n\n"
        }
        .concatWith(
            Flux.just("event: stats\ndata: {\"tokens\": ${tokenCount.get()}}\n\n")
        )
}
```

### 3. 에러 스트림
```kotlin
.onErrorResume { error ->
    Flux.just("data: [ERROR] ${error.message}\n\n")
}
```

## 다음 단계

스트리밍 구현 완료! 내일은 실전 프로젝트를 만듭니다:
```bash
cat day05-practice.md
```

## 트러블슈팅

### 스트림이 버퍼링됨
**현상:** 글자가 한 번에 나옴

**해결:** curl에 `-N` 플래그 추가
```bash
curl -N http://localhost:8080/api/chat/stream?message=test
```

### SSE 파싱 실패
**현상:** 빈 응답

**해결:** 로그 확인
```kotlin
logger.debug { "Received line: $line" }
```

OpenAI 응답 형식 변경 가능성 → API 문서 확인

### CORS 에러 (브라우저)
**해결:**
```kotlin
@Configuration
class WebConfig : WebMvcConfigurer {
    override fun addCorsMappings(registry: CorsRegistry) {
        registry.addMapping("/api/**")
            .allowedOrigins("*")
            .allowedMethods("GET", "POST")
    }
}
```

### EventSource 연결 안 됨
브라우저 콘솔 확인:
- Content-Type이 `text/event-stream`인지
- CORS 설정 되어있는지
- 서버가 실행 중인지
