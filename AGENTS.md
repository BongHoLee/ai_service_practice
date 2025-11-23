# Repository Guidelines

이 리포지토리는 백엔드 개발자를 위한 AI 서비스 개발 학습 플랜을 담고 있습니다. Kotlin, Spring Boot를 기반으로 LLM API, RAG, Agent 세 가지 패턴을 단계적으로 학습하는 것이 목표입니다.

## Project Structure & Module Organization

- `ai-service-learning/`: 학습 자료의 루트 디렉터리이자 진입점입니다.
- `setup/`: 환경 설정 및 비용 가이드 (`environment-setup.md`, `cost-guide.md`).
- `pattern1-llm-api/`: 1주차 LLM API 직접 호출 패턴 자료.
- `pattern2-rag/`: RAG 패턴 개요와 로드맵.
- `pattern3-agent/`: 에이전트 패턴 개요와 로드맵.
- `templates/`: `daily-log.md` 등 공통 템플릿.

코드를 추가할 때는 각 패턴 내부에 Gradle 표준 구조(예: `pattern1-llm-api/app/src/main/kotlin`, `src/test/kotlin`)를 사용하는 것을 권장합니다.

## Build, Test, and Development Commands

- 루트 이동: `cd ai-service-learning`
- 패턴 시작: `cd ai-service-learning/pattern1-llm-api && cat overview.md`
- 패턴 디렉터리에 Gradle 프로젝트가 있을 때:
  - `./gradlew bootRun` — Spring Boot 애플리케이션 실행
  - `./gradlew test` — 자동화 테스트 실행

문서에 기재하는 명령어는 항상 실제로 실행해 보고, 복사·붙여넣기만으로 동작하도록 유지합니다.

## Coding Style & Naming Conventions

- **언어:** 학습용 문서는 기본적으로 한국어를 사용하며, 새로운 문서도 동일하게 유지합니다.
- **Markdown:** `#`/`##` 헤딩과 fenced 코드 블록을 사용하고, 단계별 목록을 명확히 작성합니다.
- **파일명:** `day01-concept.md`, `day02-first-call.md`와 같은 기존 일자·주제 기반 패턴을 따릅니다.
- **Kotlin 코드:** 4칸 들여쓰기, `PascalCase` 클래스명, `camelCase` 함수/변수명을 사용하고, 설정은 가능하면 `application.yml`로 관리합니다.

## Testing Guidelines

- 튜토리얼 문서에는 반드시 "검증" 또는 "체크포인트" 섹션을 두어, 어떤 명령/결과를 통해 완료 여부를 확인하는지 명시합니다.
- Kotlin/Spring 모듈의 테스트는 `src/test/kotlin`에 위치시키고 JUnit 5를 사용하며, 테스트 클래스 이름은 `*Test` 접미사를 사용합니다.
- 예제 코드는 컴파일 가능한 형태로 유지하고, 네트워크·API 호출 시 API 키 미설정 등 기본적인 오류를 방어하도록 작성합니다.

## Commit & Pull Request Guidelines

- 커밋 메시지는 짧고 명확하게 작성합니다. 예: `docs: add pattern1 streaming guide`, `feat: add chat controller`.
- 서로 관련 있는 변경만 한 커밋에 묶고, 문서 수정과 대규모 리팩토링을 한 커밋에 섞지 않습니다.
- PR에는 다음 내용을 포함합니다.
  - 변경 요약 및 영향을 받는 패턴(Pattern 1/2/3)
  - 새로 필요한 명령어나 환경 설정이 있다면 명시
  - 새로운 엔드포인트를 추가했다면 예시 요청/응답 또는 간단한 스크린샷
