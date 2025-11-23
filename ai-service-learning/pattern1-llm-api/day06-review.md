# Day 6: 복기 및 체크포인트

**목표:** 5일간 배운 내용을 정리하고, 체크포인트를 통과하여 Pattern 1을 완료한다.

**예상 시간:** 4시간

## 오늘 할 일

1. 코드 리뷰 및 리팩토링 (1.5시간)
2. 성능 측정 (0.5시간)
3. 체크포인트 테스트 (1.5시간)
4. 학습 정리 및 다음 단계 준비 (0.5시간)

## 1. 5일간 배운 것 복습

### Day 1: LLM API 개념
- ✓ HTTP POST로 메시지 전송, 응답 받기
- ✓ 토큰 개념과 비용 계산
- ✓ system/user/assistant 역할
- ✓ temperature, max_tokens 파라미터

### Day 2: Kotlin 구현
- ✓ WebClient로 API 호출
- ✓ 데이터 클래스로 JSON 파싱
- ✓ 에러 핸들링

### Day 3: Spring Boot 통합
- ✓ REST API 구축
- ✓ Service 레이어 분리
- ✓ DTO 설계

### Day 4: 스트리밍
- ✓ Server-Sent Events (SSE)
- ✓ Flux를 이용한 비동기 스트림
- ✓ 실시간 응답 처리

### Day 5: 실전 프로젝트
- ✓ 세션 관리
- ✓ 대화 히스토리 유지
- ✓ 비용 추적

## 2. 코드 리뷰 및 리팩토링

### 체크 항목

#### 코드 품질
```bash
# 1. 빌드 성공 확인
./gradlew clean build

# 2. 테스트 통과 확인
./gradlew test

# 3. 린트 (선택)
./gradlew ktlintCheck
```

#### 구조 확인
```
src/main/kotlin/com/example/aiservice/
├── config/           ✓ Configuration 분리
├── client/           ✓ 외부 API 호출
│   └── model/        ✓ API 모델
├── domain/           ✓ 도메인 모델
├── service/          ✓ 비즈니스 로직
├── controller/       ✓ REST 엔드포인트
├── repository/       ✓ 데이터 저장
└── dto/              ✓ API DTO
```

#### 리팩토링 포인트

**1. 중복 코드 제거**
```kotlin
// Before: 비용 계산 로직이 여러 곳에 흩어짐

// After: 유틸리티로 분리
object CostCalculator {
    private const val INPUT_COST_PER_1M = 0.15
    private const val OUTPUT_COST_PER_1M = 0.60

    fun calculate(usage: Usage): Double {
        val inputCost = usage.promptTokens * INPUT_COST_PER_1M / 1_000_000
        val outputCost = usage.completionTokens * OUTPUT_COST_PER_1M / 1_000_000
        return inputCost + outputCost
    }
}
```

**2. 설정 외부화**
```yaml
# application.yml
openai:
  api-key: ${OPENAI_API_KEY}
  model: gpt-4o-mini
  cost:
    input-per-1m: 0.15
    output-per-1m: 0.60
```

**3. 로깅 개선**
```kotlin
// 구조화된 로깅
logger.info {
    "API 호출 - SessionId: $sessionId, Tokens: ${usage.totalTokens}, Cost: $$cost"
}
```

## 3. 성능 측정

### 응답 시간 측정

**src/test/kotlin/com/example/aiservice/PerformanceTest.kt**
```kotlin
package com.example.aiservice

import com.example.aiservice.service.SessionChatService
import org.junit.jupiter.api.Test
import org.springframework.beans.factory.annotation.Autowired
import org.springframework.boot.test.context.SpringBootTest
import kotlin.system.measureTimeMillis

@SpringBootTest
class PerformanceTest {

    @Autowired
    private lateinit var sessionChatService: SessionChatService

    @Test
    fun `응답 시간 측정`() {
        val session = sessionChatService.createSession()

        val times = mutableListOf<Long>()

        repeat(5) { i ->
            val time = measureTimeMillis {
                sessionChatService.sendMessage(session.sessionId, "안녕하세요 $i")
            }
            times.add(time)
            println("요청 ${i + 1}: ${time}ms")
        }

        val avgTime = times.average()
        println("평균 응답 시간: ${avgTime}ms")

        // 평균 5초 이내 (OpenAI API 속도)
        assert(avgTime < 5000)
    }

    @Test
    fun `스트리밍 첫 응답 시간 측정`() {
        val session = sessionChatService.createSession()

        val firstChunkTime = measureTimeMillis {
            sessionChatService.sendMessageStream(session.sessionId, "긴 이야기 해줘")
                .take(1)
                .blockFirst()
        }

        println("첫 청크 도착 시간: ${firstChunkTime}ms")

        // 첫 응답 1초 이내
        assert(firstChunkTime < 1000)
    }
}
```

```bash
./gradlew test --tests PerformanceTest
```

**예상 결과:**
```
요청 1: 850ms
요청 2: 920ms
요청 3: 780ms
요청 4: 890ms
요청 5: 810ms
평균 응답 시간: 850ms

첫 청크 도착 시간: 450ms
```

### 비용 추적

```kotlin
@Test
fun `비용 계산 정확도 테스트`() {
    val session = sessionChatService.createSession()

    // 10회 요청
    repeat(10) {
        sessionChatService.sendMessage(session.sessionId, "테스트 $it")
    }

    val finalSession = sessionChatService.getSession(session.sessionId)

    println("총 토큰: ${finalSession.totalTokensUsed}")
    println("총 비용: $${finalSession.totalCost}")
    println("메시지당 평균: ${finalSession.totalTokensUsed / 20} 토큰")  // user + assistant

    // 비용이 합리적인 범위인지
    assert(finalSession.totalCost > 0)
    assert(finalSession.totalCost < 0.01)  // 10회에 1센트 미만
}
```

## 4. 체크포인트

**checkpoint.md** 파일의 모든 항목을 테스트하세요.

### 필수 체크리스트

```bash
cat checkpoint.md
```

각 항목을 직접 실행하고 결과 확인:

- [ ] **기본 호출**: curl로 OpenAI API 직접 호출
- [ ] **Kotlin 구현**: Kotlin 코드로 응답 받기
- [ ] **REST API**: Spring Boot API 동작
- [ ] **스트리밍**: 실시간 응답 확인
- [ ] **세션 관리**: 대화 히스토리 유지
- [ ] **비용 추적**: 토큰 및 비용 계산

### 실전 시나리오 테스트

**시나리오 1: 고객 지원 챗봇**
```http
POST http://localhost:8080/api/sessions
{
  "systemPrompt": "너는 전자제품 고객지원 담당자야. 친절하게 문제를 해결해줘."
}

POST http://localhost:8080/api/sessions/{sessionId}/messages
{
  "message": "노트북이 안 켜져요"
}

POST http://localhost:8080/api/sessions/{sessionId}/messages
{
  "message": "전원 버튼은 눌렀어요"
}
```

**기대 결과:** 컨텍스트를 유지하며 단계별 해결책 제시

**시나리오 2: 코드 리뷰 봇**
```http
POST http://localhost:8080/api/sessions
{
  "systemPrompt": "너는 Kotlin 코드 리뷰어야. 개선점을 제안해줘.",
  "temperature": 0.3
}

POST http://localhost:8080/api/sessions/{sessionId}/messages
{
  "message": "다음 코드를 리뷰해줘: fun add(a: Int, b: Int) = a + b"
}
```

**기대 결과:** 낮은 temperature로 일관된 리뷰

## 5. 학습 정리

### 핵심 개념 정리

**1. LLM API는 간단하다**
- HTTP POST로 메시지 전송
- JSON으로 응답 받기
- 그게 전부

**2. 대화는 배열로 관리**
```kotlin
val messages = listOf(
    Message("user", "안녕"),
    Message("assistant", "안녕하세요"),
    Message("user", "날씨는?")
)
```

**3. 비용은 토큰 기반**
- 입력 토큰: $0.15 / 1M
- 출력 토큰: $0.60 / 1M
- 매우 저렴함

**4. 스트리밍 = 사용자 경험 개선**
- 전체 응답 시간은 같음
- 체감 속도는 훨씬 빠름

### 만든 것

**완전히 동작하는 챗봇 API:**
- ✓ REST 엔드포인트
- ✓ 스트리밍 지원
- ✓ 세션 관리
- ✓ 대화 히스토리
- ✓ 비용 추적

**이것만으로도 실전 프로젝트 가능!**

## 6. 다음 단계 준비

### Pattern 2 (RAG)에서 사용할 것

**재사용:**
- `OpenAiClient`: 그대로 사용
- `ChatService`: 확장해서 사용
- `SessionManagement`: 그대로 활용

**추가할 것:**
- 문서 임베딩
- 벡터 DB (Pinecone, Qdrant 등)
- 검색 로직

**연결 방법:**
```
사용자 질문 → 벡터 검색 → 관련 문서 찾기 → 문서 + 질문을 LLM에 전달
                                                  ↑
                                            (여기는 이미 완성!)
```

### 추천 복습

**헷갈렸던 부분:**
- [ ] WebFlux/Reactor 비동기 개념
- [ ] SSE 형식
- [ ] Jackson JSON 직렬화

**다시 보면 좋은 코드:**
- [ ] `OpenAiClient.kt`: API 호출 패턴
- [ ] `SessionChatService.kt`: 세션 관리
- [ ] `day04-streaming.md`: 스트리밍 구현

## 7. 학습 일지 작성

**templates/daily-log.md** 템플릿을 사용하여 6일간의 학습 정리:

```markdown
# Pattern 1 완료 정리

## 기간
Day 1 ~ Day 6

## 목표 달성도
- [x] LLM API 호출
- [x] Spring Boot REST API
- [x] 스트리밍 응답
- [x] 세션 관리
- [x] 실전 프로젝트

## 가장 어려웠던 것
- (작성)

## 가장 재미있었던 것
- (작성)

## 실전에 적용 가능한 것
- (작성)

## Pattern 2 준비 상태
- [ ] 준비됨 / [ ] 추가 복습 필요
```

## 검증 체크리스트

Pattern 1 완료 기준:

- [ ] `checkpoint.md`의 모든 항목 통과
- [ ] 성능 테스트 통과 (평균 응답 5초 이내)
- [ ] 실전 시나리오 2개 이상 성공
- [ ] 코드 리팩토링 완료
- [ ] 학습 정리 작성 완료

**모두 체크되면 Pattern 1 완료!**

## 다음 단계

Pattern 1 완료 축하합니다!

**쉬어가기:**
- 하루 쉬거나
- 만든 API로 간단한 프론트엔드 연동해보기

**Pattern 2 시작:**
```bash
cd ../pattern2-rag
cat overview.md
```

## 선택 사항 (시간 여유 있으면)

### 1. 프론트엔드 연동
간단한 웹 페이지로 챗봇 UI 만들기

**chat.html:**
```html
<!DOCTYPE html>
<html>
<head>
    <title>My Chatbot</title>
    <style>
        #chat { border: 1px solid #ccc; height: 400px; overflow-y: scroll; padding: 10px; }
        .user { color: blue; }
        .assistant { color: green; }
    </style>
</head>
<body>
    <h1>My Chatbot</h1>
    <div id="chat"></div>
    <input type="text" id="input" size="50">
    <button onclick="send()">Send</button>

    <script>
        let sessionId = null;

        // 세션 생성
        fetch('http://localhost:8080/api/sessions', {
            method: 'POST',
            headers: {'Content-Type': 'application/json'},
            body: JSON.stringify({})
        })
        .then(r => r.json())
        .then(data => {
            sessionId = data.sessionId;
            console.log('Session created:', sessionId);
        });

        function send() {
            const message = document.getElementById('input').value;
            const chat = document.getElementById('chat');

            // 사용자 메시지 표시
            chat.innerHTML += `<div class="user">You: ${message}</div>`;

            // 스트리밍 응답
            const eventSource = new EventSource(
                `http://localhost:8080/api/sessions/${sessionId}/stream?message=${encodeURIComponent(message)}`
            );

            let response = '';
            eventSource.onmessage = (event) => {
                response += event.data;
                chat.innerHTML = chat.innerHTML.replace(
                    /<div class="assistant">AI: .*<\/div>$/,
                    ''
                );
                chat.innerHTML += `<div class="assistant">AI: ${response}</div>`;
                chat.scrollTop = chat.scrollHeight;
            };

            eventSource.onerror = () => eventSource.close();

            document.getElementById('input').value = '';
        }
    </script>
</body>
</html>
```

### 2. Docker 배포
```dockerfile
FROM gradle:7.6-jdk17 AS build
WORKDIR /app
COPY . .
RUN ./gradlew bootJar

FROM openjdk:17-jdk-slim
WORKDIR /app
COPY --from=build /app/build/libs/*.jar app.jar
EXPOSE 8080
CMD ["java", "-jar", "app.jar"]
```

```bash
docker build -t my-chatbot .
docker run -p 8080:8080 -e OPENAI_API_KEY=$OPENAI_API_KEY my-chatbot
```

### 3. 모니터링 추가
```kotlin
@RestController
class MetricsController(
    private val sessionRepository: ChatSessionRepository
) {
    @GetMapping("/api/metrics")
    fun metrics(): Map<String, Any> {
        val sessions = sessionRepository.findAll()
        return mapOf(
            "totalSessions" to sessions.size,
            "totalTokens" to sessions.sumOf { it.totalTokensUsed },
            "totalCost" to sessions.sumOf { it.totalCost }
        )
    }
}
```

## 최종 점검

```bash
# 1. 빌드
./gradlew clean build

# 2. 테스트
./gradlew test

# 3. 실행
./gradlew bootRun

# 4. API 테스트
curl http://localhost:8080/api/chat/health

# 5. 체크포인트 확인
cat checkpoint.md
```

**모든 항목 통과 시 Pattern 1 완료!**
