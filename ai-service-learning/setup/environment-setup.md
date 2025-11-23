# 개발 환경 설정

Pattern 1 시작 전 필수 준비 사항

## 1. 필수 도구

### Kotlin & Spring Boot
이미 있다고 가정. 버전 확인:
```bash
./gradlew --version
```

필요한 최소 버전:
- Kotlin: 1.9+
- Spring Boot: 3.0+
- Java: 17+

### HTTP 클라이언트 라이브러리
Spring Boot 프로젝트에 추가할 의존성:

**build.gradle.kts**
```kotlin
dependencies {
    implementation("org.springframework.boot:spring-boot-starter-web")
    implementation("org.springframework.boot:spring-boot-starter-webflux") // 스트리밍용
    implementation("com.fasterxml.jackson.module:jackson-module-kotlin")
    implementation("io.projectreactor.kotlin:reactor-kotlin-extensions")
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-reactor")
}
```

## 2. API 키 발급

### OpenAI API 키
1. https://platform.openai.com 접속
2. 계정 생성 / 로그인
3. API Keys 메뉴에서 새 키 생성
4. 키 복사 (다시 볼 수 없으니 안전한 곳에 저장)

**비용:** 신규 가입 시 $5 무료 크레딧 제공

### Anthropic API 키 (선택)
1. https://console.anthropic.com 접속
2. 계정 생성 / 로그인
3. API Keys에서 새 키 생성
4. 키 복사

**비용:** 종량제, 무료 크레딧 없음

### 추천: OpenAI부터 시작
- 무료 크레딧 있음
- 문서 잘 되어 있음
- 대부분의 예제가 OpenAI 기준

## 3. 환경 변수 설정

프로젝트 루트에 `.env` 파일 생성:
```bash
# .env
OPENAI_API_KEY=sk-proj-xxxxxxxxxxxxxxxxxxxxxxxxxx
ANTHROPIC_API_KEY=sk-ant-xxxxxxxxxxxxxxxxxxxxxxxxxx  # 선택사항
```

**.gitignore에 추가 필수:**
```
.env
```

**Spring Boot에서 사용:**

`application.yml`:
```yaml
openai:
  api-key: ${OPENAI_API_KEY}
  model: gpt-4o-mini

anthropic:
  api-key: ${ANTHROPIC_API_KEY:}
  model: claude-3-5-haiku-20241022
```

또는 `application.properties`:
```properties
openai.api-key=${OPENAI_API_KEY}
openai.model=gpt-4o-mini

anthropic.api-key=${ANTHROPIC_API_KEY:}
anthropic.model=claude-3-5-haiku-20241022
```

## 4. 프로젝트 생성

### Spring Initializr 사용
```bash
curl https://start.spring.io/starter.tgz \
  -d dependencies=web,webflux \
  -d language=kotlin \
  -d type=gradle-project-kotlin \
  -d bootVersion=3.2.0 \
  -d groupId=com.example \
  -d artifactId=ai-service \
  -d packageName=com.example.aiservice \
  -d javaVersion=17 \
  | tar -xzvf -

cd ai-service
```

### 또는 기존 프로젝트 활용
기존 Spring Boot 프로젝트가 있다면 의존성만 추가하면 됨.

## 5. 환경 검증

### 테스트 스크립트 작성
**src/test/kotlin/EnvironmentTest.kt**
```kotlin
package com.example.aiservice

import org.junit.jupiter.api.Test
import org.springframework.beans.factory.annotation.Value
import org.springframework.boot.test.context.SpringBootTest

@SpringBootTest
class EnvironmentTest {

    @Value("\${openai.api-key}")
    private lateinit var openaiApiKey: String

    @Test
    fun `환경변수가 제대로 로드되는지 확인`() {
        println("OpenAI API Key 로드됨: ${openaiApiKey.take(10)}...")
        assert(openaiApiKey.isNotEmpty())
        assert(openaiApiKey.startsWith("sk-"))
    }
}
```

### 실행
```bash
./gradlew test --tests EnvironmentTest
```

**예상 출력:**
```
OpenAI API Key 로드됨: sk-proj-xx...
BUILD SUCCESSFUL
```

## 6. HTTP 클라이언트 테스트

### 간단한 API 호출 테스트
**src/test/kotlin/HttpClientTest.kt**
```kotlin
package com.example.aiservice

import org.junit.jupiter.api.Test
import org.springframework.beans.factory.annotation.Value
import org.springframework.boot.test.context.SpringBootTest
import org.springframework.web.reactive.function.client.WebClient

@SpringBootTest
class HttpClientTest {

    @Value("\${openai.api-key}")
    private lateinit var apiKey: String

    @Test
    fun `OpenAI API 연결 테스트`() {
        val client = WebClient.builder()
            .baseUrl("https://api.openai.com/v1")
            .defaultHeader("Authorization", "Bearer $apiKey")
            .build()

        val response = client.get()
            .uri("/models")
            .retrieve()
            .bodyToMono(String::class.java)
            .block()

        println("API 응답: ${response?.take(100)}...")
        assert(response?.contains("gpt") == true)
    }
}
```

```bash
./gradlew test --tests HttpClientTest
```

**예상 출력:**
```
API 응답: {"object":"list","data":[{"id":"gpt-4o"...
BUILD SUCCESSFUL
```

## 7. 체크리스트

다음 항목이 모두 확인되면 Pattern 1 시작 가능:

- [ ] Kotlin & Spring Boot 프로젝트 실행 가능
- [ ] OpenAI API 키 발급 완료
- [ ] 환경 변수 설정 및 로드 확인
- [ ] WebClient 의존성 추가 완료
- [ ] HTTP 클라이언트 테스트 통과
- [ ] `.env` 파일이 `.gitignore`에 추가됨

## 다음 단계

환경 설정이 완료되면:
```bash
cd ../pattern1-llm-api
cat overview.md
```

## 트러블슈팅

### API 키가 로드되지 않음
```bash
# .env 파일이 프로젝트 루트에 있는지 확인
ls -la .env

# Spring Boot가 .env를 자동으로 읽지 않음
# 해결: gradle.properties에 추가하거나 환경변수로 export
export OPENAI_API_KEY=sk-proj-xxxxx
./gradlew bootRun
```

### WebClient 의존성 에러
```
Unresolved reference: webflux
```
해결: `build.gradle.kts`에 `spring-boot-starter-webflux` 추가 후:
```bash
./gradlew clean build
```

### OpenAI API 호출 실패 (401)
- API 키가 유효한지 확인
- 요금 미납이 아닌지 확인: https://platform.openai.com/account/billing
- 키 앞에 "Bearer " 빼먹지 않았는지 확인
