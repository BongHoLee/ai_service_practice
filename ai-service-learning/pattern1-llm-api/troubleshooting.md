# Pattern 1 트러블슈팅 가이드

학습 중 자주 발생하는 문제와 해결 방법

---

## API 키 관련

### 1. API 키가 로드되지 않음

**증상:**
```
Could not resolve placeholder 'openai.api-key'
```

**원인:** 환경변수가 설정되지 않음

**해결:**
```bash
# 1. 환경변수 확인
echo $OPENAI_API_KEY

# 2. 없으면 설정
export OPENAI_API_KEY=sk-proj-xxxxx

# 3. IntelliJ에서 실행 시
# Run > Edit Configurations > Environment variables에 추가

# 4. 또는 application.yml에 직접 (비추천)
openai:
  api-key: sk-proj-xxxxx  # .gitignore 필수!
```

---

### 2. 401 Unauthorized

**증상:**
```json
{
  "error": {
    "message": "Incorrect API key provided",
    "type": "invalid_request_error"
  }
}
```

**원인:**
- API 키가 잘못됨
- 키 앞뒤 공백
- 만료된 키

**해결:**
```bash
# 1. 키 확인
echo $OPENAI_API_KEY
# sk-proj-로 시작하는지 확인

# 2. 공백 제거
export OPENAI_API_KEY=$(echo $OPENAI_API_KEY | xargs)

# 3. OpenAI 대시보드에서 새 키 발급
# https://platform.openai.com/api-keys
```

---

### 3. 429 Rate Limit Exceeded

**증상:**
```json
{
  "error": {
    "message": "Rate limit reached",
    "type": "rate_limit_error"
  }
}
```

**원인:**
- 무료 플랜: 분당 3회 제한
- 요금제별 제한 초과

**해결:**
```kotlin
// 재시도 로직 추가
fun <T> retryWithBackoff(
    maxRetries: Int = 3,
    initialDelay: Long = 1000,
    block: () -> T
): T {
    var delay = initialDelay
    repeat(maxRetries) { attempt ->
        try {
            return block()
        } catch (e: WebClientResponseException) {
            if (e.statusCode.value() == 429 && attempt < maxRetries - 1) {
                Thread.sleep(delay)
                delay *= 2  // Exponential backoff
            } else {
                throw e
            }
        }
    }
    throw RuntimeException("Max retries exceeded")
}
```

---

### 4. 요금 미납

**증상:**
```json
{
  "error": {
    "message": "You exceeded your current quota"
  }
}
```

**원인:** 무료 크레딧 소진 또는 카드 등록 필요

**해결:**
1. https://platform.openai.com/account/billing 접속
2. 사용량 확인
3. 결제 수단 등록

---

## 빌드 & 의존성 관련

### 5. WebClient 의존성 없음

**증상:**
```
Unresolved reference: WebClient
```

**원인:** `spring-boot-starter-webflux` 의존성 누락

**해결:**
```kotlin
// build.gradle.kts
dependencies {
    implementation("org.springframework.boot:spring-boot-starter-webflux")
}
```

```bash
./gradlew clean build
```

---

### 6. Jackson Kotlin 모듈 에러

**증상:**
```
MismatchedInputException: Cannot deserialize value
```

**원인:** Kotlin 데이터 클래스 역직렬화 실패

**해결:**
```kotlin
// build.gradle.kts
dependencies {
    implementation("com.fasterxml.jackson.module:jackson-module-kotlin")
}
```

```kotlin
// JacksonConfig.kt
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

---

### 7. @Value 주입 실패

**증상:**
```
Could not autowire. No beans of 'String' type found.
```

**원인:** `@Component` 누락 또는 컴포넌트 스캔 문제

**해결:**
```kotlin
@Component  // 이거 있는지 확인
class OpenAiClient(
    @Value("\${openai.api-key}") private val apiKey: String
) {
    // ...
}
```

```kotlin
// Application.kt에 컴포넌트 스캔 경로 확인
@SpringBootApplication
class Application
```

---

## 런타임 에러

### 8. NullPointerException in response

**증상:**
```
kotlin.KotlinNullPointerException
```

**원인:** `block()` 결과가 null

**해결:**
```kotlin
// Before
val response = webClient.post()
    .bodyValue(request)
    .retrieve()
    .bodyToMono<ChatCompletionResponse>()
    .block()  // null 가능

response.choices  // NPE!

// After
val response = webClient.post()
    .bodyValue(request)
    .retrieve()
    .bodyToMono<ChatCompletionResponse>()
    .block() ?: throw RuntimeException("응답이 null입니다")

response.choices  // 안전
```

---

### 9. JSON 파싱 실패

**증상:**
```
Unrecognized field "finish_reason"
```

**원인:** JSON 필드명과 Kotlin 프로퍼티명 불일치

**해결:**
```kotlin
// @JsonProperty 사용
data class Choice(
    val index: Int,
    val message: Message,
    @JsonProperty("finish_reason")  // snake_case → camelCase
    val finishReason: String
)
```

---

### 10. SSE 파싱 에러 (스트리밍)

**증상:** 스트리밍 응답이 빈 문자열

**원인:** SSE 형식 파싱 로직 오류

**해결:**
```kotlin
// 디버깅 로그 추가
private fun parseStreamLine(line: String): Flux<String> {
    logger.debug { "Received line: [$line]" }  // 로그 확인

    if (!line.startsWith("data: ")) {
        return Flux.empty()
    }

    val data = line.substring(6).trim()

    if (data == "[DONE]") {
        return Flux.empty()
    }

    return try {
        val chunk = objectMapper.readValue(data, ChatCompletionChunk::class.java)
        // ...
    } catch (e: Exception) {
        logger.warn { "파싱 실패: $data - ${e.message}" }
        Flux.empty()
    }
}
```

**OpenAI 응답 형식 변경 시:**
- API 문서 확인: https://platform.openai.com/docs/api-reference/chat/streaming
- 실제 응답 로그로 형식 확인

---

## 네트워크 관련

### 11. Connection Timeout

**증상:**
```
java.net.SocketTimeoutException: timeout
```

**원인:** OpenAI API 응답 지연 또는 네트워크 문제

**해결:**
```kotlin
private val webClient: WebClient = WebClient.builder()
    .baseUrl(baseUrl)
    .defaultHeader("Authorization", "Bearer $apiKey")
    .clientConnector(
        ReactorClientHttpConnector(
            HttpClient.create()
                .responseTimeout(Duration.ofSeconds(60))  // 타임아웃 증가
        )
    )
    .build()
```

---

### 12. CORS 에러 (프론트엔드 연동 시)

**증상:**
```
Access to XMLHttpRequest blocked by CORS policy
```

**원인:** 브라우저에서 다른 도메인 호출 시 CORS 정책

**해결:**
```kotlin
@Configuration
class WebConfig : WebMvcConfigurer {
    override fun addCorsMappings(registry: CorsRegistry) {
        registry.addMapping("/api/**")
            .allowedOrigins("http://localhost:3000", "http://localhost:5173")  // 프론트엔드 URL
            .allowedMethods("GET", "POST", "PUT", "DELETE", "OPTIONS")
            .allowedHeaders("*")
            .allowCredentials(true)
    }
}
```

---

## 성능 관련

### 13. 메모리 누수 (세션 관리)

**증상:** 시간이 지날수록 메모리 사용량 증가

**원인:** 세션이 계속 쌓임

**해결:**
```kotlin
@Scheduled(fixedRate = 3600000)  // 1시간마다
fun cleanupOldSessions() {
    val threshold = LocalDateTime.now().minusHours(24)

    sessionRepository.findAll()
        .filter { it.createdAt.isBefore(threshold) }
        .forEach { sessionRepository.deleteById(it.sessionId) }

    logger.info { "오래된 세션 정리 완료" }
}
```

**build.gradle.kts 스케줄러 활성화:**
```kotlin
// Application.kt
@EnableScheduling
@SpringBootApplication
class Application
```

---

### 14. 응답이 너무 느림

**증상:** 응답 시간 10초 이상

**가능한 원인:**
1. OpenAI API 자체 응답 지연
2. 네트워크 문제
3. 프롬프트가 너무 김

**해결:**
```kotlin
// 1. max_tokens 제한
val request = ChatCompletionRequest(
    model = "gpt-4o-mini",
    messages = messages,
    maxTokens = 500  // 응답 길이 제한
)

// 2. 빠른 모델 사용
model = "gpt-4o-mini"  // gpt-4o보다 빠름

// 3. 스트리밍 사용
// 전체 응답 시간은 같지만 체감 속도 향상
```

---

## 테스트 관련

### 15. 테스트 실패: API 키 없음

**증상:**
```
IllegalArgumentException: API key is required
```

**원인:** 테스트 환경에 환경변수 없음

**해결:**
```kotlin
// test/resources/application.yml
openai:
  api-key: ${OPENAI_API_KEY:test-key}  # 기본값 제공

// 또는 테스트용 프로파일
@ActiveProfiles("test")
@SpringBootTest
class MyTest {
    // ...
}
```

```yaml
# application-test.yml
openai:
  api-key: sk-test-xxxxx  # 테스트용 키
```

---

### 16. 스트리밍 테스트 타임아웃

**증상:** 테스트가 완료되지 않고 멈춤

**원인:** `subscribe()` 후 대기 안 함

**해결:**
```kotlin
@Test
fun `스트리밍 테스트`() {
    val latch = CountDownLatch(1)

    client.createChatCompletionStream(request)
        .doOnComplete { latch.countDown() }
        .subscribe()

    latch.await(30, TimeUnit.SECONDS)  // 대기 필수
}
```

---

## 로컬 환경

### 17. Port 8080 이미 사용 중

**증상:**
```
Port 8080 was already in use
```

**해결:**
```yaml
# application.yml
server:
  port: 8081  # 다른 포트 사용
```

또는:
```bash
# 8080 포트 사용 프로세스 찾기
lsof -i :8080

# 프로세스 종료
kill -9 <PID>
```

---

### 18. IntelliJ에서 환경변수 안 먹힘

**원인:** Run Configuration에 환경변수 설정 안 됨

**해결:**
1. Run > Edit Configurations
2. Environment variables 클릭
3. `OPENAI_API_KEY=sk-proj-xxxxx` 추가
4. Apply

또는:
```bash
# .envrc 파일 사용 (direnv)
echo 'export OPENAI_API_KEY=sk-proj-xxxxx' > .envrc
direnv allow
```

---

## 기타

### 19. 한글 깨짐

**증상:** 응답에 한글이 깨져서 나옴

**원인:** 인코딩 문제

**해결:**
```kotlin
// WebClient 설정
private val webClient: WebClient = WebClient.builder()
    .baseUrl(baseUrl)
    .defaultHeader("Content-Type", "application/json; charset=UTF-8")
    .build()
```

```yaml
# application.yml
spring:
  http:
    encoding:
      charset: UTF-8
      enabled: true
      force: true
```

---

### 20. 응답이 중간에 끊김

**증상:** `finish_reason`: "length"

**원인:** `max_tokens` 제한 도달

**해결:**
```kotlin
val request = ChatCompletionRequest(
    model = "gpt-4o-mini",
    messages = messages,
    maxTokens = 2000  // 더 큰 값으로 증가
)
```

또는:
```kotlin
if (response.choices.first().finishReason == "length") {
    logger.warn { "응답이 max_tokens 제한으로 잘렸습니다" }
    // 재요청 또는 사용자에게 알림
}
```

---

## 디버깅 팁

### 로깅 레벨 조정
```yaml
# application.yml
logging:
  level:
    com.example.aiservice: DEBUG
    org.springframework.web.reactive: DEBUG  # WebClient 로그
```

### 요청/응답 로깅
```kotlin
private val webClient: WebClient = WebClient.builder()
    .baseUrl(baseUrl)
    .filter(ExchangeFilterFunction.ofRequestProcessor { request ->
        logger.debug { "Request: ${request.method()} ${request.url()}" }
        logger.debug { "Headers: ${request.headers()}" }
        Mono.just(request)
    })
    .filter(ExchangeFilterFunction.ofResponseProcessor { response ->
        logger.debug { "Response: ${response.statusCode()}" }
        Mono.just(response)
    })
    .build()
```

### API 호출 비용 추적
```kotlin
logger.info {
    "API 호출 - Tokens: ${usage.totalTokens}, " +
    "Cost: $${"%.6f".format(cost)}, " +
    "Cumulative: $${"%.6f".format(totalCost)}"
}
```

---

## 도움 받기

### 1. 로그 확인
```bash
# 전체 로그
./gradlew bootRun

# 로그 파일
tail -f logs/spring.log
```

### 2. OpenAI 상태 확인
https://status.openai.com

### 3. 공식 문서
- OpenAI: https://platform.openai.com/docs
- Spring WebFlux: https://docs.spring.io/spring-framework/reference/web/webflux.html

### 4. 커뮤니티
- GitHub Issues (프로젝트가 있다면)
- Stack Overflow
- OpenAI Community Forum

---

## 그래도 안 되면

1. **최소 재현 코드 작성**
   - 문제를 재현하는 가장 작은 코드
   - 공유 가능한 형태로

2. **로그 전체 확인**
   - 에러 메시지 전체
   - 스택 트레이스
   - 요청/응답 내용

3. **환경 확인**
   - Kotlin 버전
   - Spring Boot 버전
   - Java 버전

4. **처음부터 다시**
   - 새 프로젝트로 단계별 재시도
   - Day 1부터 차근차근
