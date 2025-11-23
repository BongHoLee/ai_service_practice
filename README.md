# AI Service Practice

백엔드 개발자를 위한 AI 서비스 개발 학습 레포지토리

## 프로젝트 목적

이 프로젝트는 백엔드 개발자가 실무에서 바로 활용할 수 있는 AI 서비스 개발 역량을 단계적으로 습득하기 위한 학습 자료입니다. 6-8주 동안 3가지 핵심 패턴을 마스터하여 실제 프로덕션 환경에서 동작하는 AI 기능을 구현할 수 있게 됩니다.

## 핵심 학습 목표

### Pattern 1: LLM API 직접 호출 (Week 1)
- Spring Boot에서 OpenAI/Claude API 통합
- 스트리밍 응답 처리 (Server-Sent Events)
- 대화 히스토리 관리
- API 비용 추적 및 최적화

### Pattern 2: RAG (Retrieval-Augmented Generation) (Week 2-3)
- Vector Database (Qdrant) 통합
- 문서 임베딩 및 의미 검색
- 컨텍스트 기반 LLM 응답 생성
- 출처 표시 및 신뢰도 향상

### Pattern 3: Agent (Function Calling) (Week 4-6)
- 자율적 도구 선택 및 실행
- 다단계 워크플로우 구현
- 복잡한 작업의 자동화

## 기술 스택

- **언어**: Kotlin 1.9+
- **프레임워크**: Spring Boot 3.0+
- **Java 버전**: 17+
- **LLM API**: OpenAI (주), Anthropic Claude (선택)
- **HTTP 클라이언트**: Spring WebFlux (스트리밍용)
- **Vector DB**: Qdrant (Pattern 2)

## 프로젝트 구조

```
ai_service_practice/
├── setup/                    # 환경 설정 및 비용 가이드
├── pattern1-llm-api/        # Week 1: 기본 LLM API 통합
├── pattern2-rag/            # Week 2-3: Vector DB + 검색 + LLM
├── pattern3-agent/          # Week 4-6: 자율적 도구 사용 AI
├── templates/               # 일일 학습 로그 템플릿
└── CLAUDE.md                # Claude Code 작업 가이드

```

## 시작하기

### 1. 환경 설정

```bash
# Kotlin/Gradle 버전 확인
./gradlew --version

# API 키 설정 (.env 파일 생성)
OPENAI_API_KEY=sk-proj-xxxxx
ANTHROPIC_API_KEY=sk-ant-xxxxx  # 선택사항
```

### 2. Pattern 1부터 시작

```bash
cd pattern1-llm-api
cat overview.md
```

### 3. 일일 학습 루틴

1. 해당 일차의 마크다운 파일 읽기
2. 예제 따라 코드 작성 및 실행
3. 완료 기준 검증
4. 일일 로그 작성
5. 막히면 troubleshooting.md 확인

## 학습 철학

**실용주의 우선 접근**

- **70% 동작하면 다음 단계**: 완벽함보다 진행
- **주 단위 결과물**: 매주 동작하는 것 만들기
- **체크포인트 검증**: 다음 패턴으로 넘어가기 전 검증 통과
- **검증 가능성**: "이해했다"가 아닌 "실행하고 확인했다"

## 예상 결과물

### Pattern 1 완료 시
- 동작하는 Spring Boot 채팅 API
- 스트리밍 응답 지원
- 대화 히스토리 관리
- 토큰 사용량 추적

### Pattern 2 완료 시
- 문서 기반 Q&A 시스템
- 의미 검색 엔진
- 출처 표시 기능

### Pattern 3 완료 시
- Function calling 기반 Agent
- 다단계 작업 자동 실행
- 복잡한 워크플로우 처리

## 비용 관리

- OpenAI 신규 가입 시 $5 무료 크레딧 제공
- 학습에는 gpt-4o-mini 사용 권장 (비용 효율적)
- Pattern 1 예상 비용: 주당 $1-2
- 사용량 모니터링: https://platform.openai.com/account/billing

## 참고 자료

- [OpenAI API 문서](https://platform.openai.com/docs)
- [Anthropic Claude API](https://docs.anthropic.com/en/api)
- [Spring WebFlux](https://docs.spring.io/spring-framework/reference/web/webflux.html)
- [Qdrant 문서](https://qdrant.tech/documentation/)

## 주의 사항

- API 키는 절대 커밋하지 마세요 (.gitignore 필수)
- Pattern 2부터는 Docker 필요 (Qdrant vector DB)
- 각 패턴은 이전 패턴 위에 구축됨 - 코드 재사용 가능

## 라이선스

이 프로젝트는 학습 목적으로 자유롭게 사용 가능합니다.
