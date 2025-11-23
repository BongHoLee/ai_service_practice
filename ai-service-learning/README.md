# AI 서비스 개발 학습 플랜

백엔드 개발자를 위한 실전 AI 서비스 개발 가이드

## 학습 목표

6-8주 동안 3가지 핵심 패턴을 마스터하여 실무에서 바로 적용 가능한 AI 서비스를 개발할 수 있다.

## 전제 조건

- Spring Boot, Kotlin 경험
- 데이터 처리 경험
- 매일 4-6시간 학습 가능

## 학습 패턴

### Pattern 1: LLM API 직접 호출 (1주)
가장 기본적인 패턴. OpenAI/Claude API를 직접 호출하여 요청-응답 처리.

**완료 후 가능한 것:**
- LLM API 호출 및 응답 처리
- 스트리밍 응답 구현
- Spring Boot 기반 REST API 서비스 구축

### Pattern 2: RAG (2-3주)
Vector DB + 검색 + LLM 조합. 실무에서 가장 많이 사용되는 패턴.

**완료 후 가능한 것:**
- 문서 임베딩 및 벡터 DB 저장
- 의미 기반 검색 구현
- 검색 결과를 활용한 답변 생성

### Pattern 3: Agent (2-3주)
자율적으로 도구를 사용하는 AI. 가장 복잡한 패턴.

**완료 후 가능한 것:**
- Function Calling 구현
- 다단계 도구 사용 플로우 구축
- 복잡한 작업 자동화

## 진행 상황 추적

### Week 1: LLM API 직접 호출
- [ ] Day 1: LLM API 개념 이해
- [ ] Day 2: 첫 API 호출 구현
- [ ] Day 3: Spring Boot 통합
- [ ] Day 4: 스트리밍 응답 구현
- [ ] Day 5: 실습 프로젝트 (챗봇 API)
- [ ] Day 6: 복기 및 체크포인트 통과

### Week 2-3: RAG
- [ ] 개요 학습 완료
- [ ] 실습 진행 중
- [ ] 체크포인트 통과

### Week 4-6: Agent
- [ ] 개요 학습 완료
- [ ] 실습 진행 중
- [ ] 체크포인트 통과

## 시작하기

### 1. 환경 설정
```bash
cd setup
cat environment-setup.md
```

### 2. 비용 확인
```bash
cat setup/cost-guide.md
```

### 3. Pattern 1 시작
```bash
cd pattern1-llm-api
cat overview.md
```

## 학습 원칙

1. **70% 동작하면 다음 단계**: 완벽함보다 진행
2. **주 단위 결과물**: 매주 동작하는 것 만들기
3. **패턴별 완전 이해**: 넘어가기 전에 체크포인트 통과
4. **검증 가능**: "이해했다"가 아닌 "실행하고 확인했다"

## 매일 학습 루틴

1. 해당 일차의 md 파일 읽기
2. 코드 따라 작성하고 실행
3. 검증 항목 확인
4. `templates/daily-log.md` 작성
5. 막히면 `troubleshooting.md` 참고

## 파일 구조

```
ai-service-learning/
├── README.md                          # 이 파일
├── setup/                             # 시작 전 준비
│   ├── environment-setup.md
│   └── cost-guide.md
├── pattern1-llm-api/                  # Week 1
│   ├── overview.md
│   ├── day01-concept.md
│   ├── day02-first-call.md
│   ├── day03-spring-integration.md
│   ├── day04-streaming.md
│   ├── day05-practice.md
│   ├── day06-review.md
│   ├── checkpoint.md
│   └── troubleshooting.md
├── pattern2-rag/                      # Week 2-3
│   ├── overview.md
│   └── roadmap.md
├── pattern3-agent/                    # Week 4-6
│   ├── overview.md
│   └── roadmap.md
└── templates/
    └── daily-log.md
```

## 다음 단계

Pattern 1부터 시작하세요:
```bash
cd pattern1-llm-api && cat overview.md
```
