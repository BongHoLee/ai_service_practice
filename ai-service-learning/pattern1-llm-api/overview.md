# Pattern 1: LLM API 직접 호출

가장 기본적인 AI 서비스 패턴. HTTP API를 통해 LLM에 요청을 보내고 응답을 받는다.

## 학습 목표

1주 후 다음을 할 수 있다:
- LLM API에 텍스트를 보내고 응답받기
- 스트리밍 방식으로 실시간 응답 받기
- Spring Boot REST API로 챗봇 서비스 구축
- API 호출 비용 계산 및 최적화

## 왜 이것부터?

- **가장 단순**: HTTP 요청-응답만 이해하면 됨
- **즉시 활용 가능**: 당장 챗봇 만들 수 있음
- **다른 패턴의 기초**: RAG, Agent 모두 이걸 사용함

## 핵심 개념

### LLM API란?
```
클라이언트 → HTTP POST → LLM API 서버 → 응답
```

**입력:**
- 프롬프트 (질문 또는 지시)
- 설정 (모델, 온도, 최대 토큰 등)

**출력:**
- 생성된 텍스트
- 사용한 토큰 수
- 메타데이터

### Chat Completion API
대화형 AI의 표준 방식:

```kotlin
{
  "model": "gpt-4o-mini",
  "messages": [
    {"role": "system", "content": "너는 친절한 어시스턴트야"},
    {"role": "user", "content": "서울 날씨 알려줘"}
  ]
}
```

**역할 (role):**
- `system`: AI의 성격/역할 정의
- `user`: 사용자 메시지
- `assistant`: AI의 이전 응답 (대화 이어가기)

## 6일 학습 계획

### Day 1: 개념 이해 (4시간)
- LLM API 작동 원리
- OpenAI/Claude API 문서 읽기
- curl로 첫 API 호출

**검증:** curl 명령으로 응답 받기

### Day 2: 순수 Kotlin 구현 (5시간)
- WebClient로 API 호출
- JSON 직렬화/역직렬화
- 에러 핸들링

**검증:** Kotlin 스크립트로 대화 가능

### Day 3: Spring Boot 통합 (5시간)
- Configuration 설정
- Service 레이어 구현
- REST Controller 작성

**검증:** Postman으로 자체 API 호출

### Day 4: 스트리밍 응답 (6시간)
- Server-Sent Events (SSE) 이해
- 스트리밍 파싱 구현
- 프론트엔드 연동 준비

**검증:** 실시간으로 글자 출력 확인

### Day 5: 실습 프로젝트 (6시간)
- 대화 히스토리 관리
- 시스템 프롬프트 커스터마이징
- 비용 추적 기능

**검증:** 완전히 동작하는 챗봇 API

### Day 6: 복기 및 최적화 (4시간)
- 코드 리팩토링
- 성능 측정
- 체크포인트 통과

**검증:** checkpoint.md의 모든 항목 통과

## 완료 후 결과물

### 1. ChatService
```kotlin
interface ChatService {
    fun sendMessage(message: String): String
    fun sendMessageStream(message: String): Flux<String>
    fun sendConversation(messages: List<Message>): String
}
```

### 2. REST API
```
POST /api/chat
{
  "message": "안녕하세요"
}

→ {
  "response": "안녕하세요! 무엇을 도와드릴까요?",
  "tokensUsed": 25,
  "cost": 0.00001
}
```

### 3. 스트리밍 API
```
GET /api/chat/stream?message=안녕하세요

→ Server-Sent Events
data: 안녕
data: 하세요
data: !
```

## 필요한 배경 지식

### HTTP/REST API ✓
이미 알고 있음 (백엔드 개발자)

### JSON ✓
이미 알고 있음

### 비동기 프로그래밍 △
WebFlux/Reactor 경험 없어도 OK, 따라하면서 배움

### 새로 배울 것
- LLM의 입출력 형식
- 토큰 개념
- 스트리밍 프로토콜

## 예상 난관

### 1. API 키 관리
**문제:** 환경변수 로드 안 됨
**해결:** troubleshooting.md 참고

### 2. JSON 파싱 에러
**문제:** Kotlin 데이터 클래스 매핑 실패
**해결:** jackson-module-kotlin 설정

### 3. 스트리밍 파싱
**문제:** SSE 형식 이해 어려움
**해결:** Day 4에서 단계별 설명

### 4. 비동기 처리
**문제:** Flux/Mono 낯설음
**해결:** 동기 버전 먼저 완성 후 비동기 추가

## 체크포인트 기준

다음 질문에 모두 YES면 통과:

- [ ] curl 없이 Kotlin 코드로 LLM 호출 가능?
- [ ] Spring Boot API로 클라이언트 요청 처리 가능?
- [ ] 스트리밍 응답을 파싱해서 출력 가능?
- [ ] 대화 히스토리를 유지하며 연속 대화 가능?
- [ ] API 사용 비용을 계산할 수 있는가?

상세한 체크포인트: `checkpoint.md` 참고

## 시간 배분

**하루 5시간 기준:**
- 개념 이해 및 문서 읽기: 1시간
- 코드 작성: 2.5시간
- 테스트 및 디버깅: 1시간
- 복기 및 정리: 0.5시간

**진도가 느리다면:**
- 70% 동작하면 다음 날로
- Day 7 예비일 활용

## 다음 패턴 연결

Pattern 1 완료 후:
- **Pattern 2 (RAG)**: 여기서 만든 ChatService를 그대로 활용
- 검색된 문서를 프롬프트에 추가하는 방식으로 확장
- LLM 호출 부분은 이미 완성되어 있음

## 시작하기

### 사전 준비 확인
```bash
cd ../setup
cat environment-setup.md
```

### Day 1 시작
```bash
cat day01-concept.md
```

## 참고 자료

### 공식 문서
- OpenAI Chat Completions: https://platform.openai.com/docs/guides/chat-completions
- Anthropic Messages API: https://docs.anthropic.com/en/api/messages

### Spring WebFlux
- 공식 가이드: https://docs.spring.io/spring-framework/reference/web/webflux.html

### 읽는 순서
1. OpenAI 개념 문서 (Day 1)
2. API Reference (Day 2에서 필요할 때)
3. Spring WebFlux (Day 4에서 필요할 때)
