# Day 1: LLM API 개념 이해

**목표:** LLM API가 어떻게 작동하는지 이해하고 curl로 첫 호출을 성공한다.

**예상 시간:** 4시간

## 오늘 할 일

1. LLM API 작동 원리 이해 (1시간)
2. OpenAI API 문서 읽기 (1시간)
3. curl로 첫 API 호출 (1시간)
4. 응답 분석 및 실험 (1시간)

## 1. LLM API 작동 원리

### 기본 플로우
```
[클라이언트] → HTTP POST → [OpenAI 서버] → [GPT 모델] → 응답 생성 → [클라이언트]
```

### 입력 (Request)
```json
{
  "model": "gpt-4o-mini",
  "messages": [
    {"role": "user", "content": "안녕하세요"}
  ]
}
```

### 출력 (Response)
```json
{
  "id": "chatcmpl-abc123",
  "object": "chat.completion",
  "created": 1234567890,
  "model": "gpt-4o-mini",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "안녕하세요! 무엇을 도와드릴까요?"
      },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 10,
    "completion_tokens": 15,
    "total_tokens": 25
  }
}
```

### 핵심 개념

#### 1. Messages 배열
대화 컨텍스트를 표현:

```json
[
  {"role": "system", "content": "너는 친절한 AI야"},
  {"role": "user", "content": "안녕"},
  {"role": "assistant", "content": "안녕하세요!"},
  {"role": "user", "content": "날씨 알려줘"}
]
```

- **system**: AI의 성격/역할 정의 (선택)
- **user**: 사용자 메시지
- **assistant**: AI의 이전 응답 (대화 이어갈 때)

#### 2. 토큰 (Token)
LLM이 처리하는 텍스트의 단위:

- 영어: 1 토큰 ≈ 4글자
- 한글: 1 토큰 ≈ 1-2글자
- "안녕하세요" ≈ 5-10 토큰

**비용은 토큰 수로 계산됨**

#### 3. 모델 종류
```
gpt-4o-mini    → 빠르고 저렴, 학습용
gpt-4o         → 강력하지만 비쌈
gpt-3.5-turbo  → 중간
```

#### 4. 파라미터

**temperature** (0.0 ~ 2.0)
- 0.0: 결정적, 항상 같은 답변
- 1.0: 균형 (기본값)
- 2.0: 창의적, 다양한 답변

**max_tokens**
- 생성할 최대 토큰 수
- 비용 제한용

## 2. OpenAI API 문서 읽기

### 필수 읽을 문서
https://platform.openai.com/docs/guides/chat-completions

**읽으면서 확인할 것:**
- Chat Completions API 기본 사용법
- Messages 형식
- 주요 파라미터 (model, messages, temperature, max_tokens)

**읽지 않아도 되는 것:**
- Function calling (Pattern 3에서 다룸)
- Fine-tuning
- Embeddings (Pattern 2에서 다룸)

**소요 시간:** 30-40분

### API Reference
https://platform.openai.com/docs/api-reference/chat

**확인할 것:**
- Request body 구조
- Response body 구조
- 에러 코드

**소요 시간:** 20분

## 3. curl로 첫 API 호출

### 준비
API 키가 환경변수에 설정되어 있는지 확인:
```bash
echo $OPENAI_API_KEY
```

출력이 `sk-proj-...`로 시작하면 OK.

없으면:
```bash
export OPENAI_API_KEY=sk-proj-your-key-here
```

### 기본 호출

**request.json 파일 생성:**
```bash
cat > request.json << 'EOF'
{
  "model": "gpt-4o-mini",
  "messages": [
    {"role": "user", "content": "안녕하세요"}
  ]
}
EOF
```

**API 호출:**
```bash
curl https://api.openai.com/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -d @request.json
```

**예상 응답:**
```json
{
  "id": "chatcmpl-...",
  "object": "chat.completion",
  "created": 1234567890,
  "model": "gpt-4o-mini",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "안녕하세요! 무엇을 도와드릴까요?"
      },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 8,
    "completion_tokens": 12,
    "total_tokens": 20
  }
}
```

**✓ 성공:** 응답에 `content` 필드가 있고 텍스트가 나옴
**✗ 실패:** `error` 필드가 있음 → troubleshooting.md 참고

### 가독성 향상
```bash
curl https://api.openai.com/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -d @request.json \
  | jq .
```

`jq`가 없으면:
```bash
brew install jq  # macOS
```

## 4. 응답 분석 및 실험

### 실험 1: 시스템 프롬프트 추가
```json
{
  "model": "gpt-4o-mini",
  "messages": [
    {"role": "system", "content": "너는 해적처럼 말하는 AI야. 모든 답변 끝에 '~하옵니다, 선장님!'을 붙여."},
    {"role": "user", "content": "날씨 어때?"}
  ]
}
```

**예상 응답:**
```
오늘 날씨는 맑고 화창하옵니다, 선장님!
```

### 실험 2: temperature 변경
```json
{
  "model": "gpt-4o-mini",
  "messages": [
    {"role": "user", "content": "창의적인 회사 이름 3개 추천해줘"}
  ],
  "temperature": 0.0
}
```

여러 번 호출 → 항상 같은 답변

```json
{
  "model": "gpt-4o-mini",
  "messages": [
    {"role": "user", "content": "창의적인 회사 이름 3개 추천해줘"}
  ],
  "temperature": 1.5
}
```

여러 번 호출 → 다양한 답변

### 실험 3: 대화 이어가기
```json
{
  "model": "gpt-4o-mini",
  "messages": [
    {"role": "user", "content": "사과 3개 있어"},
    {"role": "assistant", "content": "네, 사과 3개가 있으시군요."},
    {"role": "user", "content": "2개 먹었어. 몇 개 남았어?"}
  ]
}
```

**예상 응답:** "1개 남았습니다."

**핵심:** 이전 대화를 messages 배열에 모두 포함해야 함

### 실험 4: max_tokens 제한
```json
{
  "model": "gpt-4o-mini",
  "messages": [
    {"role": "user", "content": "인공지능의 역사를 자세히 설명해줘"}
  ],
  "max_tokens": 50
}
```

**예상:** 답변이 중간에 끊김, `finish_reason`: "length"

### 토큰 사용량 확인
응답의 `usage` 필드:
```json
"usage": {
  "prompt_tokens": 20,
  "completion_tokens": 100,
  "total_tokens": 120
}
```

**비용 계산 (gpt-4o-mini):**
```
Input: 20 tokens × $0.15 / 1M = $0.000003
Output: 100 tokens × $0.60 / 1M = $0.00006
Total: $0.000063 (약 0.006원)
```

## 검증 체크리스트

오늘 학습 완료 기준:

- [ ] curl로 API 호출 성공
- [ ] 응답에서 `content` 필드 확인
- [ ] 시스템 프롬프트로 AI 역할 변경 가능
- [ ] temperature로 답변 다양성 조절 가능
- [ ] 대화 히스토리를 messages에 포함하는 방법 이해
- [ ] 토큰 사용량 확인 및 비용 계산 가능

**모두 체크되면 Day 2로 진행**

## 다음 단계

내일은 curl 대신 Kotlin 코드로 API를 호출합니다:
```bash
cat day02-first-call.md
```

## 추가 실험 (시간 남으면)

### Claude API 비교
```bash
# Anthropic Claude
curl https://api.anthropic.com/v1/messages \
  -H "Content-Type: application/json" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -d '{
    "model": "claude-3-5-haiku-20241022",
    "max_tokens": 1024,
    "messages": [
      {"role": "user", "content": "안녕하세요"}
    ]
  }'
```

**차이점:**
- 헤더: `x-api-key` vs `Authorization`
- `anthropic-version` 필수
- `max_tokens` 필수

**유사점:**
- messages 구조 동일
- response 형식 비슷

## 오늘 배운 것 정리

**templates/daily-log.md**에 기록:
```markdown
# Day 1: LLM API 개념 이해

## 배운 것
- LLM API는 HTTP POST로 messages를 보내고 응답을 받는다
- 토큰 = 텍스트의 작은 단위, 비용 계산 기준
- messages 배열에 대화 히스토리 포함 필요

## 어려웠던 점
- (작성)

## 내일 할 것
- Kotlin으로 API 호출 구현
```

## 트러블슈팅

### 401 Unauthorized
```json
{
  "error": {
    "message": "Incorrect API key provided",
    "type": "invalid_request_error"
  }
}
```

**해결:**
- API 키 확인: `echo $OPENAI_API_KEY`
- 키 형식: `sk-proj-...`로 시작해야 함
- 공백 제거: `export OPENAI_API_KEY=$(echo $OPENAI_API_KEY | xargs)`

### 429 Rate Limit
```json
{
  "error": {
    "message": "Rate limit exceeded"
  }
}
```

**해결:**
- 무료 플랜 제한: 분당 3회
- 3-5초 기다렸다가 재시도

### curl: command not found
macOS/Linux에는 기본 설치됨.

Windows:
```bash
# Git Bash 사용 또는
# Windows Terminal에서 curl 사용
```
