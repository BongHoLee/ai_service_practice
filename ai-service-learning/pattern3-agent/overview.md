# Pattern 3: Agent (자율 에이전트)

AI가 스스로 도구를 선택하고 사용하여 작업을 완수하는 패턴.

## 학습 목표

2-3주 후 다음을 할 수 있다:
- Function Calling 구현
- AI가 자율적으로 도구 선택 및 사용
- 다단계 작업 자동화
- 실무 수준의 AI 에이전트 구축

## Agent란?

### 일반 LLM
```
사용자: "서울 날씨 알려줘"
LLM: "죄송하지만 실시간 날씨 정보는 모릅니다."
```

**한계:** 학습 데이터에만 의존, 외부 정보 접근 불가

### Agent (도구 사용)
```
사용자: "서울 날씨 알려줘"

Agent 사고 과정:
1. 날씨 API를 호출해야겠다
2. getWeather("서울") 실행
3. 결과: {temp: 15, condition: "맑음"}
4. 응답 생성

Agent: "서울은 현재 15도이고 맑습니다."
```

**핵심:** AI가 도구를 자율적으로 선택하고 사용

## 작동 원리

### 1단계: 도구 정의
```kotlin
val tools = listOf(
    Tool(
        name = "get_weather",
        description = "특정 도시의 현재 날씨를 조회합니다",
        parameters = mapOf(
            "city" to "도시 이름 (예: 서울)"
        )
    ),
    Tool(
        name = "search_web",
        description = "웹에서 정보를 검색합니다",
        parameters = mapOf(
            "query" to "검색어"
        )
    )
)
```

### 2단계: LLM에게 도구 설명
```
프롬프트: "다음 도구들을 사용할 수 있습니다:
1. get_weather: 날씨 조회
2. search_web: 웹 검색

사용자 질문: 서울 날씨 알려줘

어떤 도구를 사용할까요?"

LLM: "get_weather를 사용하겠습니다. 파라미터: city=서울"
```

### 3단계: 도구 실행
```kotlin
val toolCall = llm.response.toolCalls.first()
// { name: "get_weather", arguments: { city: "서울" } }

val result = when (toolCall.name) {
    "get_weather" -> weatherService.getWeather(toolCall.arguments["city"])
    "search_web" -> searchService.search(toolCall.arguments["query"])
}
// result: { temp: 15, condition: "맑음" }
```

### 4단계: 결과를 LLM에 전달
```
프롬프트: "get_weather 실행 결과: {temp: 15, condition: '맑음'}

이제 사용자에게 답변해주세요."

LLM: "서울은 현재 15도이고 맑습니다."
```

## 핵심 개념

### Function Calling
OpenAI/Claude API의 공식 기능:

```json
{
  "model": "gpt-4o-mini",
  "messages": [...],
  "tools": [
    {
      "type": "function",
      "function": {
        "name": "get_weather",
        "description": "Get current weather",
        "parameters": {
          "type": "object",
          "properties": {
            "city": {"type": "string"}
          }
        }
      }
    }
  ]
}
```

**LLM 응답:**
```json
{
  "choices": [{
    "message": {
      "tool_calls": [{
        "function": {
          "name": "get_weather",
          "arguments": "{\"city\": \"서울\"}"
        }
      }]
    }
  }]
}
```

### 에이전트 루프
```
1. 사용자 입력
2. LLM이 다음 행동 결정
   - 도구 사용? → 3번으로
   - 답변 완료? → 5번으로
3. 도구 실행
4. 결과를 LLM에 전달 → 2번으로
5. 최종 답변 반환
```

**복잡한 작업 예시:**
```
사용자: "내일 서울 날씨 좋으면 맛집 추천해줘"

Loop 1:
  LLM: get_weather("서울", "내일") 사용
  결과: 맑음, 20도

Loop 2:
  LLM: search_web("서울 맛집")
  결과: [강남 레스토랑, 홍대 카페, ...]

Loop 3:
  LLM: "내일 서울은 맑고 20도입니다. 추천 맛집은..."
  완료
```

### 도구의 종류

**1. 정보 조회**
- 날씨 API
- 주식 가격
- 뉴스 검색

**2. 데이터 처리**
- 데이터베이스 쿼리
- 계산기
- 파일 읽기

**3. 액션 실행**
- 이메일 전송
- 캘린더 일정 추가
- 주문 생성

**4. AI 기능**
- RAG (Pattern 2)
- 이미지 생성
- 번역

## 학습 계획 (2-3주)

### Week 1: Function Calling 기초
- Day 1-3: OpenAI Function Calling API
- Day 4-5: 단일 도구 사용
- Day 6-7: 다중 도구 선택

### Week 2: 에이전트 루프
- Day 8-10: 반복 실행 로직
- Day 11-12: 상태 관리
- Day 13-14: 에러 핸들링

### Week 3: 실전 프로젝트
- Day 15-17: 복합 작업 에이전트
- Day 18-19: Pattern 1, 2 통합
- Day 20-21: 체크포인트

## Pattern 1, 2와의 연결

### Pattern 1 재사용
- OpenAiClient: Function Calling 지원 추가
- 세션 관리: 에이전트 상태 저장

### Pattern 2 통합
```kotlin
val tools = listOf(
    Tool("search_documents", "문서 검색") { query ->
        ragService.query(query)  // Pattern 2 활용
    },
    Tool("get_weather", "날씨 조회") { city ->
        weatherService.get(city)
    }
)
```

**시너지:**
```
사용자: "회사 휴가 정책 확인하고, 내일 날씨 좋으면 연차 신청해줘"

Agent:
1. [RAG] 문서 검색 → "휴가 15일"
2. [Weather API] 날씨 조회 → "맑음"
3. [HR API] 연차 신청 → "신청 완료"
4. "휴가는 15일이고, 내일 맑아서 연차 신청했습니다"
```

## 필요한 새 지식

### OpenAI Function Calling
- Tool schema 정의
- Tool call 파싱
- 결과 전달 형식

### 에이전트 패턴
- ReAct (Reasoning + Acting)
- Tool selection 전략
- Retry 로직

### 실행 제어
- 무한 루프 방지
- 비용 제한
- 타임아웃

## 예상 난관

### 1. Function Calling 형식
**문제:** JSON schema가 복잡함
**해결:** 단순한 도구부터 시작, 예제 활용

### 2. 에이전트 루프 구현
**문제:** 언제 멈춰야 할지 모름
**해결:** 최대 반복 횟수 설정

### 3. 도구 실행 에러
**문제:** 도구가 실패하면?
**해결:** Try-catch로 에러를 LLM에 전달

## 완료 후 결과물

### 다목적 AI 에이전트
```http
POST /api/agent/chat
{
  "message": "내일 서울 날씨 확인하고, 좋으면 맛집 추천해줘",
  "tools": ["weather", "search", "rag"]
}

→ {
  "response": "내일 서울은 맑고 20도입니다. 추천 맛집은...",
  "toolsUsed": [
    {"name": "weather", "input": {"city": "서울", "date": "내일"}},
    {"name": "search", "input": {"query": "서울 맛집"}}
  ],
  "steps": 2
}
```

### 자동화 워크플로우
```
사용자: "매일 아침 8시에 날씨 확인하고 이메일로 보내줘"

Agent:
1. [Scheduler] 매일 8시 등록
2. [Weather] 날씨 조회
3. [Email] 이메일 전송
```

## 실무 활용

**즉시 적용 가능:**
- 고객 지원 자동화 (문서 검색 + 티켓 생성)
- 데이터 분석 (DB 조회 + 시각화)
- 개인 비서 (일정 + 이메일 + 검색)

**복잡한 활용:**
- 자동 코드 리뷰 (코드 분석 + 제안 + PR 코멘트)
- 리서치 에이전트 (웹 검색 + 논문 조회 + 요약)

## 주의사항

### 보안
```kotlin
// 위험: 사용자가 임의의 도구 실행 가능
agent.execute(userInput)

// 안전: 허용된 도구만
val allowedTools = setOf("weather", "search")
agent.execute(userInput, allowedTools)
```

### 비용
- 에이전트는 여러 번 LLM 호출
- 복잡한 작업 = 높은 비용
- 최대 스텝 제한 필수

### 신뢰성
- 도구 실행 실패 가능
- LLM이 잘못된 도구 선택 가능
- 중요한 작업은 사람 확인 필요

## 시작하기

### 사전 준비
- [ ] Pattern 1, 2 완료
- [ ] 테스트용 API 준비 (날씨 등)
- [ ] Function Calling 문서 읽기

### 첫 단계
```bash
cat roadmap.md
```

## 참고 자료

### 공식 문서
- OpenAI Function Calling: https://platform.openai.com/docs/guides/function-calling
- Anthropic Tool Use: https://docs.anthropic.com/en/docs/tool-use

### 에이전트 프레임워크
- LangChain Agents
- AutoGPT
- BabyAGI

**학습 순서:** 직접 구현 → 프레임워크 활용

---

**다음:** `roadmap.md`에서 상세 학습 계획 확인
