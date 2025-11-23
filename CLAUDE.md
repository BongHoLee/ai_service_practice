# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 레포지토리 개요

백엔드 개발자를 위한 AI 서비스 개발 학습 레포지토리. 6-8주 동안 3가지 핵심 패턴(LLM API 직접 호출, RAG, Agent)을 마스터하는 구조화된 학습 플랜을 제공한다. Spring Boot와 Kotlin을 활용한 실습 중심 학습 자료로 구성되어 있다.

## 레포지토리 구조

```
ai-service-learning/
├── setup/                    # 환경 설정 및 비용 가이드
├── pattern1-llm-api/        # Week 1: 기본 LLM API 통합
├── pattern2-rag/            # Week 2-3: Vector DB + 검색 + LLM
├── pattern3-agent/          # Week 4-6: 자율적 도구 사용 AI
└── templates/               # 일일 학습 로그 템플릿
```

## 학습 철학

실용주의 우선 접근:
- **70% 동작하면 다음 단계**: 완벽함보다 진행
- **주 단위 결과물**: 매주 동작하는 것 만들기
- **체크포인트 검증**: 다음 패턴으로 넘어가기 전 검증 통과
- **검증 가능성**: "이해했다"가 아닌 "실행하고 확인했다"

## 기술 스택

### 구현 대상 스택
- **언어**: Kotlin 1.9+
- **프레임워크**: Spring Boot 3.0+
- **Java 버전**: 17+
- **LLM API**: OpenAI (주), Anthropic Claude (선택)
- **HTTP 클라이언트**: Spring WebFlux (스트리밍용)
- **Vector DB**: Qdrant (Pattern 2)

### 주요 의존성
```kotlin
// build.gradle.kts
dependencies {
    implementation("org.springframework.boot:spring-boot-starter-web")
    implementation("org.springframework.boot:spring-boot-starter-webflux")
    implementation("com.fasterxml.jackson.module:jackson-module-kotlin")
    implementation("io.projectreactor.kotlin:reactor-kotlin-extensions")
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-reactor")
}
```

## 개발 명령어

### 환경 설정 검증
```bash
# Kotlin/Gradle 버전 확인
./gradlew --version

# 환경 테스트 실행
./gradlew test --tests EnvironmentTest
./gradlew test --tests HttpClientTest
```

### 각 패턴 시작하기
```bash
# Pattern 1: LLM API
cd ai-service-learning/pattern1-llm-api && cat overview.md

# Pattern 2: RAG
cd ai-service-learning/pattern2-rag && cat overview.md

# Pattern 3: Agent
cd ai-service-learning/pattern3-agent && cat overview.md
```

### 환경 변수 설정
시작 전 API 키 설정 필수:
```bash
# .env 파일 (.gitignore에 반드시 추가)
OPENAI_API_KEY=sk-proj-xxxxx
ANTHROPIC_API_KEY=sk-ant-xxxxx  # 선택사항
```

Spring Boot 설정:
```yaml
# application.yml
openai:
  api-key: ${OPENAI_API_KEY}
  model: gpt-4o-mini

anthropic:
  api-key: ${ANTHROPIC_API_KEY:}
  model: claude-3-5-haiku-20241022
```

## 아키텍처 패턴

### Pattern 1: LLM API 직접 호출
```
사용자 요청 → HTTP API → LLM Service → OpenAI/Claude API → 응답
```

구현할 핵심 컴포넌트:
- `ChatService`: 핵심 LLM 상호작용
- REST Controller: API 엔드포인트
- 스트리밍 지원: Server-Sent Events (SSE)
- 대화 히스토리 관리

### Pattern 2: RAG (Retrieval-Augmented Generation)
```
사용자 질문 → 벡터 검색 → 검색된 문서 → LLM (컨텍스트 포함) → 답변
```

추가 컴포넌트:
- 임베딩 서비스 (OpenAI Embeddings API)
- Vector DB 클라이언트 (Qdrant)
- 문서 청킹 전략
- 검색 서비스

Pattern 1을 확장하여 LLM 호출 전 문서 검색 추가.

### Pattern 3: Agent (Function Calling)
```
사용자 작업 → Agent → 도구 선택 → 도구 실행 → 결과 → LLM → 다음 액션
```

자율적 의사결정 및 다단계 워크플로우 추가.

## 개발 워크플로우

### 일일 학습 루틴
1. 해당 일차의 마크다운 파일 읽기
2. 예제 따라 코드 작성 및 실행
3. 완료 기준 검증
4. 일일 로그 작성 (templates/daily-log.md)
5. 막히면 troubleshooting.md 확인

### 진행 게이트
각 패턴마다 checkpoint.md에 검증 기준 존재. 모든 항목 통과 후 다음 패턴으로 이동.

Pattern 1 체크포인트 예시:
- curl 없이 Kotlin 코드로 LLM 호출 가능한가?
- Spring Boot API로 클라이언트 요청 처리 가능한가?
- 스트리밍 응답을 파싱해서 출력 가능한가?
- 대화 히스토리를 유지하며 연속 대화 가능한가?
- API 사용 비용을 계산할 수 있는가?

## 코드 컨벤션

### Kotlin 코드 작성 시:
- API 요청/응답 모델에 data class 사용
- 스트리밍에는 WebFlux의 reactive stream 구현
- 적절한 예외 타입으로 에러 핸들링
- API 키 및 설정에 configuration properties 사용
- 환경 검증 및 API 연결성 테스트 작성

### API 응답 형식
Pattern 1 예시:
```kotlin
data class ChatResponse(
    val response: String,
    val tokensUsed: Int,
    val cost: Double
)
```

## 비용 관리

학습자는 API 비용 추적 필요:
- OpenAI 신규 가입 시 $5 무료 크레딧 제공
- 학습에는 gpt-4o-mini 사용 (비용 효율적)
- Pattern 1 예상 비용: 주당 $1-2
- 사용량 모니터링: https://platform.openai.com/account/billing

## 중요 사항

- 학습 자료는 한국어로 작성
- 이론보다 실제 구현에 집중
- 각 패턴은 이전 패턴 위에 구축됨 - 코드 재사용 가능
- Pattern 2에는 Docker 필요 (Qdrant vector DB)
- API 키는 절대 커밋 금지 (.gitignore 필수)

## 패턴 완료 결과물

### Pattern 1
동작하는 Spring Boot API:
- `/api/chat` - 표준 채팅 엔드포인트
- `/api/chat/stream` - SSE 기반 스트리밍 채팅
- 대화 히스토리 지원
- 토큰 사용량 추적

### Pattern 2
문서 기반 Q&A 시스템:
- `/api/rag/upload` - 문서 인덱싱
- `/api/rag/query` - 의미 검색 + LLM 답변
- 응답에 출처 표시

### Pattern 3
Function calling 및 다단계 작업 실행이 가능한 Agent 시스템.

## 참고 자료

각 패턴의 overview.md 파일에 구체적인 문서 링크 포함:
- OpenAI API 문서: https://platform.openai.com/docs
- Anthropic Claude API: https://docs.anthropic.com/en/api
- Spring WebFlux: https://docs.spring.io/spring-framework/reference/web/webflux.html
- Qdrant: https://qdrant.tech/documentation/
