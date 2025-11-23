# Pattern 2: RAG 학습 로드맵

2-3주 동안의 상세 학습 계획 (개요)

## 전체 구조

```
Week 1: 기초 (임베딩 + 벡터 DB)
  └─ 문서를 벡터로 저장하고 검색하기

Week 2: 통합 (RAG 파이프라인)
  └─ 검색과 LLM 연결하기

Week 3: 실전 (프로젝트)
  └─ 완전한 문서 Q&A 시스템
```

---

## Week 1: 임베딩 및 벡터 DB

### Day 1: 임베딩 개념 및 API
**목표:** 텍스트를 벡터로 변환할 수 있다

**배울 것:**
- 임베딩이란?
- OpenAI Embeddings API 사용
- 벡터 유사도 계산

**실습:**
```kotlin
val embedding = embeddingClient.getEmbedding("안녕하세요")
println(embedding)  // [0.1, 0.2, ..., 0.5] (1536개)
```

**검증:**
- [ ] 텍스트를 벡터로 변환 가능
- [ ] 두 벡터의 유사도 계산 가능

---

### Day 2: 임베딩 비교 및 검색
**목표:** 벡터 유사도로 관련 문서 찾기

**배울 것:**
- 코사인 유사도
- Top-K 검색
- 메모리 기반 검색

**실습:**
```kotlin
val docs = listOf("사과", "바나나", "자동차")
val embeddings = docs.map { embeddingClient.getEmbedding(it) }

val query = embeddingClient.getEmbedding("과일")
val results = findTopK(query, embeddings, k=2)
// → ["사과", "바나나"]
```

**검증:**
- [ ] 유사도 기반 검색 구현
- [ ] 의미적으로 비슷한 문서 찾기

---

### Day 3-4: Qdrant 설정 및 사용
**목표:** 벡터 DB에 저장하고 검색하기

**배울 것:**
- Docker로 Qdrant 실행
- Collection 생성
- 벡터 저장 및 검색

**실습:**
```bash
# Qdrant 실행
docker run -p 6333:6333 qdrant/qdrant

# Kotlin에서 사용
qdrantClient.createCollection("documents")
qdrantClient.upsert("doc1", embedding, metadata)
val results = qdrantClient.search(queryEmbedding, limit=5)
```

**검증:**
- [ ] Qdrant 실행 성공
- [ ] 벡터 저장 가능
- [ ] 벡터 검색 가능

---

### Day 5-7: 문서 인덱싱
**목표:** 실제 문서를 청킹하여 벡터 DB에 저장

**배울 것:**
- PDF 파싱
- 청킹 전략 (고정 크기, 문장 단위 등)
- 메타데이터 관리

**실습:**
```kotlin
val pdf = pdfParser.parse("document.pdf")
val chunks = chunker.split(pdf, chunkSize=500)

chunks.forEach { chunk ->
    val embedding = embeddingClient.getEmbedding(chunk.text)
    qdrantClient.upsert(
        id = chunk.id,
        vector = embedding,
        metadata = mapOf(
            "page" to chunk.page,
            "source" to "document.pdf"
        )
    )
}
```

**검증:**
- [ ] PDF 파싱 가능
- [ ] 문서를 청크로 분할
- [ ] 모든 청크를 벡터 DB에 저장

---

## Week 2: RAG 파이프라인

### Day 8-10: 검색 + LLM 통합
**목표:** 검색 결과를 LLM에 전달하여 답변 생성

**배울 것:**
- RAG 프롬프트 설계
- 검색 결과 포맷팅
- Pattern 1의 ChatService 확장

**실습:**
```kotlin
fun ragQuery(question: String): String {
    // 1. 질문을 벡터로 변환
    val queryEmbedding = embeddingClient.getEmbedding(question)

    // 2. 관련 문서 검색
    val documents = qdrantClient.search(queryEmbedding, limit=3)

    // 3. 프롬프트 생성
    val context = documents.joinToString("\n") { it.text }
    val prompt = """
        다음 문서를 참고하여 질문에 답변해주세요.

        문서:
        $context

        질문: $question

        답변:
    """.trimIndent()

    // 4. LLM 호출 (Pattern 1의 OpenAiClient 재사용)
    return openAiClient.sendMessage(prompt)
}
```

**검증:**
- [ ] 질문에 대한 관련 문서 검색
- [ ] 검색 결과를 프롬프트에 포함
- [ ] LLM이 문서 기반으로 답변

---

### Day 11-13: REST API 구축
**목표:** RAG를 REST API로 제공

**배울 것:**
- 문서 업로드 API
- 검색 API
- 소스 표시 (어느 문서에서 나온 답변인지)

**실습:**
```kotlin
@RestController
@RequestMapping("/api/rag")
class RagController(private val ragService: RagService) {

    @PostMapping("/documents")
    fun uploadDocument(@RequestParam file: MultipartFile): DocumentResponse {
        return ragService.indexDocument(file)
    }

    @PostMapping("/query")
    fun query(@RequestBody request: RagQueryRequest): RagResponse {
        return ragService.query(request.question, request.documentId)
    }
}
```

**검증:**
- [ ] PDF 업로드 API 동작
- [ ] 질문 API로 답변 받기
- [ ] 답변과 출처 함께 반환

---

### Day 14: 성능 최적화
**목표:** 검색 품질 및 속도 개선

**배울 것:**
- 청킹 크기 최적화
- 유사도 threshold 설정
- 캐싱 전략
- 검색 결과 리랭킹

**실습:**
```kotlin
// 1. 청킹 크기 비교
val sizes = listOf(200, 500, 1000)
sizes.forEach { size ->
    measureSearchQuality(chunkSize = size)
}

// 2. Threshold 설정
val results = qdrantClient.search(query, minScore = 0.7)

// 3. 캐싱
@Cacheable("embeddings")
fun getEmbedding(text: String): List<Double> {
    // ...
}
```

**검증:**
- [ ] 최적의 청킹 크기 결정
- [ ] 검색 품질 향상
- [ ] 응답 속도 개선

---

## Week 3: 실전 프로젝트

### Day 15-17: 문서 기반 Q&A 시스템
**목표:** 실무에서 사용 가능한 완전한 시스템

**기능:**
- [ ] 다중 문서 관리
- [ ] 문서별 검색
- [ ] 대화 히스토리 (Pattern 1 세션 활용)
- [ ] 답변 신뢰도 표시
- [ ] 소스 링크

**예시:**
```
사용자: "회사 휴가 정책이 뭐야?"
시스템: "연차는 15일입니다. (출처: 인사규정.pdf, 3페이지, 신뢰도: 95%)"

사용자: "병가도 있어?"
시스템: "네, 병가는 10일입니다. (출처: 인사규정.pdf, 4페이지, 신뢰도: 92%)"
```

---

### Day 18-19: 평가 및 개선
**목표:** 시스템 품질 측정 및 개선

**배울 것:**
- RAG 평가 지표
- 검색 정확도 측정
- 답변 품질 평가

**실습:**
```kotlin
// 테스트 케이스
val testCases = listOf(
    Question("휴가는 몇 일?", expectedAnswer="15일"),
    Question("병가는?", expectedAnswer="10일")
)

testCases.forEach { test ->
    val answer = ragService.query(test.question)
    val score = evaluateAnswer(answer, test.expectedAnswer)
    println("Score: $score")
}
```

**검증:**
- [ ] 테스트 케이스 80% 이상 통과
- [ ] 평균 응답 시간 3초 이내
- [ ] 출처가 정확함

---

### Day 20-21: 체크포인트
**목표:** Pattern 2 완료

**최종 검증:**
- [ ] 문서 업로드 → 인덱싱 성공
- [ ] 의미 기반 검색 정확도 80% 이상
- [ ] LLM이 문서 기반으로 답변
- [ ] 출처 표시 정확
- [ ] REST API 완전 동작

---

## 기술 스택

### 필수
- OpenAI Embeddings API
- Qdrant (벡터 DB)
- Spring Boot (Pattern 1에서 계속)
- Kotlin

### 라이브러리
- Apache PDFBox (PDF 파싱)
- Qdrant Java Client
- Jackson (JSON)

### 도구
- Docker (Qdrant 실행)
- Postman (API 테스트)

---

## 비용 예상

### OpenAI Embeddings
- text-embedding-3-small: $0.02 / 1M 토큰
- 1000개 문서 임베딩: 약 $0.10
- 검색 (매번 질문 임베딩): 무시 가능

### LLM (Pattern 1과 동일)
- gpt-4o-mini: $0.15 / $0.60 per 1M

**2-3주 예상 비용: $1-3**

---

## Pattern 3 연결

Pattern 2 완료 후 Pattern 3 (Agent)에서:
- RAG를 도구로 사용
- Agent가 필요 시 문서 검색
- 자율적으로 RAG 활용

**예시:**
```
사용자: "우리 회사 휴가 정책 알려주고, 내 남은 연차 확인해줘"
Agent:
  1. [RAG] 휴가 정책 검색 → "15일"
  2. [API] 사용자 DB에서 남은 연차 조회 → "7일"
  3. [응답] "휴가는 15일이고, 7일 남았습니다"
```

---

## 시작하기

Pattern 2는 개요만 작성됨. Pattern 1 완료 후:

1. Docker 설치 확인
2. 테스트용 PDF 준비
3. Pattern 1 코드 백업

**상세 일차별 가이드는 Pattern 1 완료 후 작성 예정**

---

## 참고

Pattern 1과 동일한 형식으로 상세 가이드 작성 예정:
- day01-embedding.md
- day02-vector-similarity.md
- day03-qdrant-setup.md
- ...

**지금은 overview를 참고하여 학습 흐름 파악**
