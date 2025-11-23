# Pattern 3: Agent 학습 로드맵

2-3주 동안의 상세 학습 계획 (개요)

## 전체 구조

```
Week 1: Function Calling 기초
  └─ AI가 도구를 호출하게 만들기

Week 2: 에이전트 루프
  └─ 자율적으로 반복 실행

Week 3: 실전 프로젝트
  └─ 복합 작업 자동화
```

---

## Week 1: Function Calling 기초

### Day 1-2: OpenAI Function Calling API
**목표:** LLM이 도구를 호출하도록 만들기

**배울 것:**
- Function schema 정의
- Tool call 응답 파싱
- 도구 실행 및 결과 전달

**실습:**
```kotlin
// 1. 도구 정의
val tool = FunctionTool(
    name = "get_weather",
    description = "Get current weather for a city",
    parameters = mapOf(
        "city" to Parameter(type = "string", description = "City name")
    )
)

// 2. LLM 호출
val request = ChatCompletionRequest(
    model = "gpt-4o-mini",
    messages = listOf(Message("user", "서울 날씨 알려줘")),
    tools = listOf(tool)
)

val response = openAiClient.createChatCompletion(request)

// 3. Tool call 확인
if (response.choices.first().message.toolCalls != null) {
    val toolCall = response.choices.first().message.toolCalls.first()
    println("도구: ${toolCall.function.name}")
    println("인자: ${toolCall.function.arguments}")
    // → 도구: get_weather, 인자: {"city": "서울"}
}
```

**검증:**
- [ ] Function schema 정의 가능
- [ ] LLM이 도구를 선택함
- [ ] Tool call 파싱 성공

---

### Day 3-4: 단일 도구 실행
**목표:** 실제 도구를 실행하고 결과를 LLM에 전달

**배울 것:**
- 도구 실행 인터페이스
- 결과를 LLM 메시지로 변환
- 최종 답변 생성

**실습:**
```kotlin
// 1. 도구 실행
fun executeTool(name: String, arguments: Map<String, Any>): String {
    return when (name) {
        "get_weather" -> {
            val city = arguments["city"] as String
            weatherService.getWeather(city)
            // → "{"temp": 15, "condition": "맑음"}"
        }
        else -> "Unknown tool"
    }
}

// 2. 결과를 LLM에 전달
val messages = mutableListOf(
    Message("user", "서울 날씨 알려줘"),
    Message("assistant", null, toolCalls = [toolCall]),  // LLM의 도구 호출
    Message("tool", toolResult, toolCallId = toolCall.id)  // 도구 실행 결과
)

val finalResponse = openAiClient.createChatCompletion(
    ChatCompletionRequest(model = "gpt-4o-mini", messages = messages)
)

println(finalResponse.choices.first().message.content)
// → "서울은 현재 15도이고 맑습니다."
```

**검증:**
- [ ] 도구 실행 성공
- [ ] 결과를 LLM에 전달
- [ ] 최종 답변 생성

---

### Day 5-7: 다중 도구 선택
**목표:** LLM이 여러 도구 중 적절한 것을 선택

**배울 것:**
- 여러 도구 등록
- LLM의 도구 선택 로직
- 도구 실행 라우팅

**실습:**
```kotlin
val tools = listOf(
    FunctionTool("get_weather", "날씨 조회"),
    FunctionTool("search_web", "웹 검색"),
    FunctionTool("calculate", "계산"),
    FunctionTool("get_time", "현재 시간")
)

// 다양한 질문 테스트
val questions = listOf(
    "서울 날씨는?" → "get_weather",
    "AI에 대해 검색해줘" → "search_web",
    "123 + 456은?" → "calculate",
    "지금 몇 시야?" → "get_time"
)

questions.forEach { (question, expectedTool) ->
    val response = agent.chat(question, tools)
    println("질문: $question → 선택된 도구: ${response.toolUsed}")
    assert(response.toolUsed == expectedTool)
}
```

**검증:**
- [ ] 4개 이상 도구 등록
- [ ] LLM이 올바른 도구 선택
- [ ] 모든 도구 실행 가능

---

## Week 2: 에이전트 루프

### Day 8-10: 반복 실행 로직
**목표:** 작업 완료까지 자동으로 반복

**배울 것:**
- Agent loop 구조
- 종료 조건 판단
- 최대 반복 횟수 제한

**실습:**
```kotlin
class Agent(
    private val openAiClient: OpenAiClient,
    private val tools: List<Tool>
) {
    fun execute(userMessage: String, maxSteps: Int = 10): AgentResult {
        val messages = mutableListOf(Message("user", userMessage))
        val steps = mutableListOf<AgentStep>()

        repeat(maxSteps) { step ->
            // 1. LLM 호출
            val response = openAiClient.createChatCompletion(
                ChatCompletionRequest(
                    model = "gpt-4o-mini",
                    messages = messages,
                    tools = tools
                )
            )

            val message = response.choices.first().message

            // 2. 도구 호출이 있는가?
            if (message.toolCalls != null) {
                // 도구 실행
                message.toolCalls.forEach { toolCall ->
                    val result = executeTool(toolCall)
                    messages.add(Message("assistant", null, toolCalls = [toolCall]))
                    messages.add(Message("tool", result, toolCallId = toolCall.id))
                    steps.add(AgentStep(toolCall.function.name, result))
                }
            } else {
                // 최종 답변
                return AgentResult(
                    response = message.content,
                    steps = steps,
                    completed = true
                )
            }
        }

        // 최대 스텝 초과
        return AgentResult(
            response = "작업을 완료하지 못했습니다",
            steps = steps,
            completed = false
        )
    }
}
```

**검증:**
- [ ] 단일 단계 작업 성공
- [ ] 다단계 작업 (2-3 스텝) 성공
- [ ] 최대 스텝 제한 동작

---

### Day 11-12: 상태 관리
**목표:** 에이전트의 실행 상태 추적 및 관리

**배울 것:**
- 실행 히스토리 저장
- 중간 결과 관리
- 세션 기반 에이전트

**실습:**
```kotlin
data class AgentSession(
    val sessionId: String,
    val messages: MutableList<Message>,
    val steps: MutableList<AgentStep>,
    val state: Map<String, Any> = mapOf()
)

class StatefulAgent(
    private val sessionRepository: AgentSessionRepository
) {
    fun continueSession(sessionId: String, userMessage: String): AgentResult {
        val session = sessionRepository.get(sessionId)

        // 이전 대화 이어서
        session.messages.add(Message("user", userMessage))

        val result = execute(session)

        sessionRepository.save(session)
        return result
    }
}
```

**검증:**
- [ ] 세션별 상태 유지
- [ ] 이전 실행 이어가기
- [ ] 히스토리 조회

---

### Day 13-14: 에러 핸들링
**목표:** 도구 실행 실패 처리

**배울 것:**
- Try-catch로 에러 포착
- 에러를 LLM에 전달
- 재시도 로직

**실습:**
```kotlin
fun executeTool(toolCall: ToolCall): String {
    return try {
        when (toolCall.function.name) {
            "get_weather" -> weatherService.get(...)
            else -> throw IllegalArgumentException("Unknown tool")
        }
    } catch (e: Exception) {
        // 에러를 문자열로 변환하여 LLM에 전달
        "Error: ${e.message}"
    }
}

// LLM이 에러를 보고 재시도 또는 다른 접근 시도
// 예: "날씨 API 실패했으니 웹 검색으로 시도"
```

**검증:**
- [ ] 도구 실행 실패 시 에러 처리
- [ ] LLM이 에러 메시지를 이해
- [ ] 대안 접근 시도

---

## Week 3: 실전 프로젝트

### Day 15-17: 복합 작업 에이전트
**목표:** 여러 도구를 조합한 복잡한 작업 수행

**기능:**
- [ ] 정보 조회 (날씨, 뉴스, DB)
- [ ] 데이터 처리 (계산, 변환)
- [ ] 액션 실행 (이메일, 파일 저장)
- [ ] Pattern 2 통합 (문서 검색)

**예시 시나리오:**
```
사용자: "오늘 서울 날씨 확인하고, 비 오면 우산 구매 링크 찾아줘"

Agent 실행:
Step 1: get_weather("서울") → "비"
Step 2: search_web("우산 구매") → [링크들]
Step 3: 답변 생성

최종: "서울에 비가 옵니다. 우산 구매 링크: [...]"
```

**더 복잡한 예시:**
```
사용자: "회사 휴가 정책 확인하고, 내일 날씨 좋으면 연차 신청해줘"

Agent 실행:
Step 1: search_documents("휴가 정책") → "15일"  [Pattern 2]
Step 2: get_weather("서울", "내일") → "맑음"
Step 3: create_leave_request("내일") → "신청 완료"
Step 4: 답변 생성

최종: "휴가는 15일이고, 내일 맑아서 연차 신청했습니다."
```

---

### Day 18-19: 통합 및 최적화
**목표:** 전체 시스템 통합 및 성능 개선

**배울 것:**
- LLM 호출 최소화
- 도구 실행 캐싱
- 비용 추적

**실습:**
```kotlin
// 1. 캐싱
@Cacheable("tool-results")
fun executeTool(name: String, args: Map<String, Any>): String {
    // 동일한 도구 + 인자는 캐시에서 반환
}

// 2. 비용 추적
data class AgentResult(
    val response: String,
    val steps: List<AgentStep>,
    val tokensUsed: Int,
    val cost: Double
)

// 3. 병렬 도구 실행
fun executeToolsInParallel(toolCalls: List<ToolCall>): List<String> {
    return toolCalls.map { toolCall ->
        async { executeTool(toolCall) }
    }.awaitAll()
}
```

**검증:**
- [ ] 불필요한 도구 호출 감소
- [ ] 응답 시간 최적화
- [ ] 비용 추적 정확

---

### Day 20-21: 체크포인트
**목표:** Pattern 3 완료

**최종 검증:**
- [ ] 단일 도구 사용 성공
- [ ] 다중 도구 선택 정확
- [ ] 다단계 작업 (3+ 스텝) 완료
- [ ] 에러 처리 및 복구
- [ ] Pattern 1, 2 통합
- [ ] 복잡한 시나리오 성공

**복잡한 시나리오 예시:**
```
"내일 서울 날씨 확인하고, 좋으면 회사 휴가 정책 찾아서 연차 가능한지 알려줘"

필요한 도구:
1. get_weather (Pattern 1 확장)
2. search_documents (Pattern 2)
3. 논리 판단 (LLM)
```

---

## 기술 스택

### 필수
- OpenAI Function Calling API
- Pattern 1의 OpenAiClient (확장)
- Pattern 2의 RagService (도구로 활용)

### 추가 도구 예시
- 날씨 API (OpenWeatherMap)
- 웹 검색 (SerpAPI)
- 데이터베이스 (Pattern 1의 Repository)
- 이메일 (JavaMail)

### 선택 (고급)
- LangChain Kotlin (프레임워크)
- Redis (도구 결과 캐싱)

---

## 비용 예상

### LLM 호출 증가
- 단순 질문: 1-2회 호출
- 복잡한 작업: 5-10회 호출
- 에이전트 루프: 호출 횟수 증가

**예상:**
- Pattern 1: 1회 호출 = $0.0001
- Pattern 3: 5회 평균 = $0.0005

**2-3주 학습 비용: $3-5**

### 비용 제어
```kotlin
class Agent(
    private val maxSteps: Int = 10,
    private val maxCost: Double = 0.01  // 작업당 최대 비용
) {
    fun execute(message: String): AgentResult {
        var totalCost = 0.0

        while (totalCost < maxCost) {
            // 실행...
            totalCost += stepCost

            if (totalCost >= maxCost) {
                throw CostLimitExceededException()
            }
        }
    }
}
```

---

## 고급 주제 (선택)

### ReAct 패턴
```
Thought: 날씨를 확인해야겠다
Action: get_weather("서울")
Observation: 맑음, 20도

Thought: 맑으니 야외 활동 추천하자
Action: search_web("서울 야외 활동")
Observation: [공원, 등산, ...]

Thought: 이제 답변할 수 있다
Answer: 서울은 맑고 20도입니다. 야외 활동으로 공원 산책이나 등산을 추천합니다.
```

### 멀티 에이전트
```kotlin
class MasterAgent {
    private val weatherAgent = Agent(tools = [weatherTool])
    private val searchAgent = Agent(tools = [searchTool])

    fun delegate(task: String): AgentResult {
        return when (classifyTask(task)) {
            "weather" -> weatherAgent.execute(task)
            "search" -> searchAgent.execute(task)
            else -> generalAgent.execute(task)
        }
    }
}
```

---

## Pattern 완료 후

### 전체 시스템 통합
```
사용자 → Agent (Pattern 3)
         ├─ LLM 직접 호출 (Pattern 1)
         ├─ RAG 검색 (Pattern 2)
         ├─ 날씨 API
         ├─ 웹 검색
         └─ 데이터베이스

→ 종합 답변
```

**실무 적용:**
- 고객 지원 봇 (문서 검색 + 티켓 생성)
- 개인 비서 (일정 + 이메일 + 알림)
- 데이터 분석 (DB 조회 + 시각화 + 리포트)

---

## 시작하기

Pattern 3은 개요만 작성됨. Pattern 1, 2 완료 후:

1. Function Calling 문서 읽기
2. 간단한 도구 (계산기 등) 준비
3. Pattern 2 코드 백업

**상세 일차별 가이드는 Pattern 2 완료 후 작성 예정**

---

## 참고

Pattern 1과 동일한 형식으로 상세 가이드 작성 예정:
- day01-function-calling.md
- day02-single-tool.md
- day03-multi-tools.md
- ...

**지금은 overview를 참고하여 학습 흐름 파악**
