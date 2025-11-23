# 학습 일지 템플릿

매일 학습 내용을 기록하는 템플릿. 복사해서 사용하세요.

---

## 날짜: YYYY-MM-DD

### 패턴: Pattern X - Day X

**학습 목표:** [오늘 목표 간단히]

---

## 오늘 배운 것

### 핵심 개념
- **개념 1:** [설명]
- **개념 2:** [설명]
- **개념 3:** [설명]

### 코드/실습
```kotlin
// 오늘 작성한 주요 코드
```

**동작 확인:**
- [ ] 기능 1 동작
- [ ] 기능 2 동작
- [ ] 테스트 통과

---

## 어려웠던 점

### 문제 1: [문제 제목]
**증상:**
```
에러 메시지 또는 문제 상황
```

**원인:**
[왜 발생했는지]

**해결:**
```kotlin
// 해결 코드 또는 방법
```

**배운 점:**
[이 문제를 통해 배운 것]

---

### 문제 2: [문제 제목]
(위와 동일한 형식)

---

## 새로 알게 된 것

- [예상하지 못했던 것 1]
- [예상하지 못했던 것 2]

---

## 코드 스니펫

### [기능명]
```kotlin
// 나중에 재사용할 만한 코드
```

---

## 질문/추가 학습 필요

- [ ] [이해가 부족한 부분]
- [ ] [더 알아보고 싶은 것]

---

## 시간 기록

| 활동 | 시간 |
|------|------|
| 문서 읽기 | X시간 |
| 코드 작성 | X시간 |
| 디버깅 | X시간 |
| 테스트 | X시간 |
| **총계** | **X시간** |

---

## 내일 할 일

- [ ] [작업 1]
- [ ] [작업 2]
- [ ] [작업 3]

---

## 메모

[기타 메모사항]

---

## 기분/상태

**오늘의 학습 만족도:** ⭐⭐⭐⭐⭐ (5점 만점)

**컨디션:** 좋음 / 보통 / 피곤함

**총평:**
[오늘 학습에 대한 한 줄 평가]

---

# 예시 (Pattern 1 - Day 2)

## 날짜: 2025-01-21

### 패턴: Pattern 1 - Day 2

**학습 목표:** Kotlin 코드로 OpenAI API 호출하기

---

## 오늘 배운 것

### 핵심 개념
- **WebClient:** Spring WebFlux의 HTTP 클라이언트, 비동기 지원
- **데이터 클래스:** JSON 직렬화/역직렬화를 위한 Kotlin 클래스
- **@JsonProperty:** JSON 필드명이 다를 때 매핑 (snake_case → camelCase)

### 코드/실습
```kotlin
@Component
class OpenAiClient(
    @Value("\${openai.api-key}") private val apiKey: String
) {
    private val webClient = WebClient.builder()
        .baseUrl("https://api.openai.com/v1")
        .defaultHeader("Authorization", "Bearer $apiKey")
        .build()

    fun sendMessage(message: String): String {
        val request = ChatCompletionRequest(
            model = "gpt-4o-mini",
            messages = listOf(Message("user", message))
        )

        val response = webClient.post()
            .uri("/chat/completions")
            .bodyValue(request)
            .retrieve()
            .bodyToMono<ChatCompletionResponse>()
            .block()

        return response?.choices?.first()?.message?.content ?: ""
    }
}
```

**동작 확인:**
- [x] API 호출 성공
- [x] 응답 파싱 성공
- [x] 테스트 코드 통과

---

## 어려웠던 점

### 문제 1: Jackson 파싱 에러
**증상:**
```
MismatchedInputException: Cannot deserialize ChatCompletionResponse
```

**원인:**
jackson-module-kotlin 의존성이 없어서 Kotlin 데이터 클래스 역직렬화 실패

**해결:**
```kotlin
// build.gradle.kts에 추가
implementation("com.fasterxml.jackson.module:jackson-module-kotlin")

// JacksonConfig.kt 생성
@Configuration
class JacksonConfig {
    @Bean
    fun objectMapper() = ObjectMapper().apply {
        registerKotlinModule()
    }
}
```

**배운 점:**
Kotlin으로 Spring Boot 사용 시 jackson-module-kotlin은 필수

---

### 문제 2: 환경변수 주입 실패
**증상:**
```
Could not resolve placeholder 'openai.api-key'
```

**원인:**
IntelliJ Run Configuration에 환경변수 설정 안 됨

**해결:**
Run > Edit Configurations > Environment variables에 `OPENAI_API_KEY=sk-...` 추가

**배운 점:**
IntelliJ에서는 터미널 환경변수와 별도로 설정 필요

---

## 새로 알게 된 것

- `block()`을 쓰면 Reactive를 동기로 변환 (일단 간단하게)
- `@Component`로 Bean 등록하면 `@Value`로 설정 주입 가능
- OpenAI API가 생각보다 빠름 (1초 이내)

---

## 코드 스니펫

### 비용 계산 유틸
```kotlin
object CostCalculator {
    fun calculate(usage: Usage): Double {
        val inputCost = usage.promptTokens * 0.15 / 1_000_000
        val outputCost = usage.completionTokens * 0.60 / 1_000_000
        return inputCost + outputCost
    }
}
```

---

## 질문/추가 학습 필요

- [ ] Reactor (Mono, Flux) 더 공부하기
- [ ] WebClient vs RestTemplate 차이
- [x] Jackson 설정 방법

---

## 시간 기록

| 활동 | 시간 |
|------|------|
| 문서 읽기 | 1시간 |
| 코드 작성 | 2시간 |
| 디버깅 | 1.5시간 |
| 테스트 | 0.5시간 |
| **총계** | **5시간** |

---

## 내일 할 일

- [ ] Spring Boot REST API 구축
- [ ] Controller, Service 레이어 분리
- [ ] Postman으로 API 테스트

---

## 메모

- OpenAI API 응답 속도 빠름, 스트리밍도 궁금해짐
- 테스트 코드 작성 습관화하기

---

## 기분/상태

**오늘의 학습 만족도:** ⭐⭐⭐⭐ (4점)

**컨디션:** 보통

**총평:**
처음엔 에러 때문에 막혔지만 해결하고 나니 재밌음. curl 대신 코드로 하니 더 활용 가능성이 보임.

---

# 주간 요약 템플릿

## Week X 요약

**기간:** YYYY-MM-DD ~ YYYY-MM-DD

**패턴:** Pattern X

---

### 이번 주 목표
- [목표 1]
- [목표 2]
- [목표 3]

### 달성도
- [x] 목표 1
- [x] 목표 2
- [ ] 목표 3 (진행 중)

---

### 주요 학습 내용

#### Day 1-2: [주제]
- 배운 것 요약

#### Day 3-4: [주제]
- 배운 것 요약

#### Day 5-7: [주제]
- 배운 것 요약

---

### 완성한 것
- [결과물 1]
- [결과물 2]

---

### 가장 어려웠던 것
[설명]

### 가장 재미있었던 것
[설명]

---

### 다음 주 계획
- [계획 1]
- [계획 2]
- [계획 3]

---

### 총 학습 시간
XX시간

---

# 패턴 완료 정리 템플릿

## Pattern X 완료 정리

**기간:** YYYY-MM-DD ~ YYYY-MM-DD (총 X주)

---

### 학습 목표 달성도

- [x] 목표 1
- [x] 목표 2
- [ ] 목표 3 (부분 달성)

---

### 완성한 결과물

1. **[결과물 1]**
   - 기능: [설명]
   - 코드: [링크 또는 파일명]

2. **[결과물 2]**
   - 기능: [설명]
   - 코드: [링크 또는 파일명]

---

### 핵심 배운 것

1. [개념 1]
2. [개념 2]
3. [개념 3]

---

### 가장 어려웠던 것

[설명]

**어떻게 극복했는지:**
[설명]

---

### 가장 재미있었던 것

[설명]

---

### 실전 적용 아이디어

- [아이디어 1]
- [아이디어 2]

---

### 추가 학습 필요

- [ ] [주제 1]
- [ ] [주제 2]

---

### 다음 패턴 준비도

**Pattern X+1 시작 준비:**
- [x] 환경 설정
- [ ] 배경 지식 습득
- [ ] 예제 코드 준비

**시작 예정일:** YYYY-MM-DD

---

### 총평

[이번 패턴을 통해 배운 점, 느낀 점을 자유롭게 작성]

---

**총 학습 시간:** XX시간

**API 비용:** $X.XX

**체크포인트 통과:** O / X
