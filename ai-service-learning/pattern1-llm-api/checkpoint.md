# Pattern 1 체크포인트

Pattern 1을 완료하고 Pattern 2로 넘어가기 전에 반드시 통과해야 하는 항목들.

## 통과 기준

**모든 항목을 실제로 실행하고 결과를 확인해야 합니다.**
"이해했다"가 아닌 "실행하고 확인했다"가 기준입니다.

---

## Level 1: 기본 (필수)

### 1.1 curl로 OpenAI API 직접 호출

**실행:**
```bash
curl https://api.openai.com/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -d '{
    "model": "gpt-4o-mini",
    "messages": [{"role": "user", "content": "안녕하세요"}]
  }'
```

**통과 조건:**
- [ ] 응답에 `choices[0].message.content` 필드가 있음
- [ ] 텍스트 응답이 나옴
- [ ] `usage` 필드에 토큰 수가 표시됨

---

### 1.2 Kotlin 코드로 API 호출

**실행:**
```kotlin
val client = OpenAiClient(...)
val response = client.sendMessage("안녕하세요")
println(response)
```

**통과 조건:**
- [ ] curl 없이 Kotlin 코드만으로 응답 받음
- [ ] 응답 텍스트가 출력됨
- [ ] 에러가 발생하지 않음

---

### 1.3 시스템 프롬프트로 역할 변경

**실행:**
```kotlin
val response = client.sendMessageWithSystem(
    systemPrompt = "너는 해적이야. 해적처럼 말해.",
    userMessage = "안녕"
)
println(response)
```

**통과 조건:**
- [ ] 응답이 시스템 프롬프트를 따름 (해적 말투)
- [ ] 다른 시스템 프롬프트로도 테스트 성공

---

### 1.4 대화 히스토리 유지

**실행:**
```kotlin
val messages = listOf(
    Message("user", "내 이름은 철수야"),
    Message("assistant", "안녕하세요, 철수님!"),
    Message("user", "내 이름이 뭐라고?")
)
val response = client.sendConversation(messages)
println(response)
```

**통과 조건:**
- [ ] 응답에 "철수"가 포함됨
- [ ] AI가 이전 대화를 기억함

---

## Level 2: Spring Boot (필수)

### 2.1 REST API 서버 실행

**실행:**
```bash
./gradlew bootRun
```

**통과 조건:**
- [ ] 서버가 에러 없이 시작됨
- [ ] `http://localhost:8080`에 접속 가능
- [ ] 로그에 "Started Application in X seconds" 출력

---

### 2.2 헬스 체크 API

**실행:**
```bash
curl http://localhost:8080/api/chat/health
```

**통과 조건:**
- [ ] 200 OK 응답
- [ ] JSON 형식으로 응답
- [ ] `{"status":"OK"}` 포함

---

### 2.3 단순 메시지 API

**실행:**
```bash
curl -X POST http://localhost:8080/api/chat \
  -H "Content-Type: application/json" \
  -d '{"message": "안녕하세요"}'
```

**통과 조건:**
- [ ] 200 OK 응답
- [ ] `response` 필드에 텍스트
- [ ] `tokensUsed` 필드가 숫자
- [ ] `cost` 필드가 숫자

---

### 2.4 시스템 프롬프트 포함 API

**실행:**
```bash
curl -X POST http://localhost:8080/api/chat \
  -H "Content-Type: application/json" \
  -d '{
    "message": "날씨 어때?",
    "systemPrompt": "너는 기상 캐스터야",
    "temperature": 0.7
  }'
```

**통과 조건:**
- [ ] 응답이 기상 캐스터 역할을 함
- [ ] temperature 파라미터가 적용됨

---

## Level 3: 스트리밍 (필수)

### 3.1 스트리밍 응답 받기

**실행:**
```bash
curl -N http://localhost:8080/api/chat/stream?message=긴+이야기+하나+들려줘
```

**통과 조건:**
- [ ] 응답이 즉시 시작됨 (전체 대기 안 함)
- [ ] `data:` 형식으로 청크가 출력됨
- [ ] 글자가 하나씩 또는 단어씩 나옴

---

### 3.2 브라우저에서 실시간 확인

**실행:**
test-streaming.html 파일을 브라우저에서 열고 메시지 전송

**통과 조건:**
- [ ] 글자가 실시간으로 나타남
- [ ] ChatGPT처럼 타이핑 효과
- [ ] 에러가 발생하지 않음

---

## Level 4: 세션 관리 (필수)

### 4.1 세션 생성

**실행:**
```bash
curl -X POST http://localhost:8080/api/sessions \
  -H "Content-Type: application/json" \
  -d '{
    "systemPrompt": "너는 친절한 선생님이야",
    "temperature": 0.7
  }'
```

**통과 조건:**
- [ ] 200 OK 응답
- [ ] `sessionId`가 반환됨 (UUID 형식)
- [ ] 설정이 저장됨

---

### 4.2 세션에 메시지 전송

**실행:**
```bash
# 위에서 받은 sessionId 사용
curl -X POST http://localhost:8080/api/sessions/{sessionId}/messages \
  -H "Content-Type: application/json" \
  -d '{"message": "안녕하세요"}'
```

**통과 조건:**
- [ ] 응답 받음
- [ ] 시스템 프롬프트가 적용됨
- [ ] 토큰 및 비용 정보 포함

---

### 4.3 대화 히스토리 확인

**실행:**
```bash
# 같은 세션에 두 번째 메시지
curl -X POST http://localhost:8080/api/sessions/{sessionId}/messages \
  -H "Content-Type: application/json" \
  -d '{"message": "내가 방금 뭐라고 했어?"}'
```

**통과 조건:**
- [ ] AI가 "안녕하세요"라고 했다고 대답
- [ ] 이전 대화를 기억함

---

### 4.4 세션 조회

**실행:**
```bash
curl http://localhost:8080/api/sessions/{sessionId}
```

**통과 조건:**
- [ ] 전체 대화 히스토리가 반환됨
- [ ] `messages` 배열에 모든 대화 포함
- [ ] `totalTokensUsed`, `totalCost` 정보 포함

---

### 4.5 세션 삭제

**실행:**
```bash
curl -X DELETE http://localhost:8080/api/sessions/{sessionId}
```

**통과 조건:**
- [ ] 204 No Content 응답
- [ ] 삭제 후 조회 시 404 에러

---

## Level 5: 실전 시나리오 (권장)

### 5.1 고객 지원 챗봇

**시나리오:**
1. 세션 생성 (시스템 프롬프트: 고객지원 담당자)
2. "제품이 고장났어요" → 응답 확인
3. "재시작 해봤는데 안돼요" → 컨텍스트 유지 확인
4. 세션 조회로 전체 대화 확인

**통과 조건:**
- [ ] 3턴 이상 대화 성공
- [ ] 컨텍스트가 유지됨
- [ ] 역할(고객지원)을 잘 수행함

---

### 5.2 코드 리뷰 봇

**시나리오:**
1. 세션 생성 (시스템 프롬프트: Kotlin 코드 리뷰어, temperature: 0.3)
2. 코드 전송
3. 개선 사항 받기
4. "다른 방법은?" → 추가 제안

**통과 조건:**
- [ ] 코드 리뷰 진행됨
- [ ] 낮은 temperature로 일관된 답변
- [ ] 추가 질문에도 답변

---

## Level 6: 성능 및 비용 (권장)

### 6.1 응답 시간

**측정:**
```kotlin
val time = measureTimeMillis {
    client.sendMessage("안녕하세요")
}
println("응답 시간: ${time}ms")
```

**통과 조건:**
- [ ] 평균 응답 시간 5초 이내
- [ ] 스트리밍 첫 청크 1초 이내

---

### 6.2 비용 계산

**실행:**
```kotlin
val session = sessionChatService.createSession()
repeat(10) {
    sessionChatService.sendMessage(session.sessionId, "테스트 $it")
}
val finalSession = sessionChatService.getSession(session.sessionId)
println("총 비용: $${finalSession.totalCost}")
```

**통과 조건:**
- [ ] 비용이 정확히 계산됨
- [ ] 10회 대화가 $0.01 미만
- [ ] 토큰 수와 비용이 비례함

---

## 최종 체크리스트

### 이론
- [ ] LLM API의 작동 원리 이해
- [ ] 토큰 개념 이해
- [ ] 메시지 역할(system/user/assistant) 이해
- [ ] temperature, max_tokens 파라미터 이해

### 실습
- [ ] curl로 API 호출 가능
- [ ] Kotlin 코드로 API 호출 가능
- [ ] Spring Boot REST API 구축 가능
- [ ] 스트리밍 응답 구현 가능
- [ ] 세션 관리 구현 가능

### 코드
- [ ] 모든 테스트 통과
- [ ] 빌드 성공
- [ ] 로컬에서 서버 실행 가능
- [ ] API 엔드포인트 모두 동작

### 문서
- [ ] 코드에 주석 달림
- [ ] README 작성 (선택)
- [ ] 학습 일지 작성

---

## 통과 후

**축하합니다! Pattern 1 완료!**

### 다음 단계
```bash
cd ../pattern2-rag
cat overview.md
```

### 재학습이 필요하면
- 이해가 부족한 Day로 돌아가기
- troubleshooting.md 참고
- 코드를 직접 다시 작성해보기

---

## 자가 평가

각 Level별 점수:
- Level 1 (기본): ___ / 4
- Level 2 (Spring Boot): ___ / 4
- Level 3 (스트리밍): ___ / 2
- Level 4 (세션): ___ / 5
- Level 5 (실전): ___ / 2
- Level 6 (성능): ___ / 2

**총점: ___ / 19**

**16점 이상:** Pattern 2 진행 가능
**12-15점:** 부족한 부분 보완 후 진행
**12점 미만:** Pattern 1 복습 권장
