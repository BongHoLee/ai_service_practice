# Pattern 2: RAG (Retrieval-Augmented Generation)

검색 증강 생성. 문서를 검색하여 LLM에 제공하는 패턴.

## 학습 목표

2-3주 후 다음을 할 수 있다:
- 문서를 벡터로 변환하여 저장
- 의미 기반 검색 구현
- 검색 결과를 LLM에 전달하여 답변 생성
- 실무 수준의 문서 기반 Q&A 시스템 구축

## 왜 RAG인가?

### LLM의 한계
```
사용자: "우리 회사 휴가 정책이 뭐야?"
LLM: "죄송하지만 그 정보는 모릅니다."
```

LLM은:
- 학습 데이터에 없는 정보는 모름
- 최신 정보 모름
- 특정 회사/도메인 지식 없음

### RAG의 해결책
```
1. 사용자 질문: "휴가 정책이 뭐야?"
2. 벡터 검색: 회사 문서에서 관련 부분 찾기
3. LLM에 전달: "다음 문서를 참고해서 답변해줘: [검색 결과]"
4. LLM 응답: "회사 휴가 정책은 연차 15일..."
```

**핵심:** LLM에게 필요한 정보를 제공하면 정확한 답변 가능

## RAG 작동 원리

### 1단계: 문서 준비 (Indexing)
```
문서들 → 청크로 분할 → 임베딩 (벡터 변환) → 벡터 DB 저장
```

**예시:**
```
"회사 휴가 정책.pdf" → 페이지별 분할 → 각 페이지를 벡터로 변환 → Qdrant에 저장
```

### 2단계: 검색 (Retrieval)
```
사용자 질문 → 임베딩 → 벡터 DB에서 유사한 문서 검색 → Top K 결과 반환
```

**예시:**
```
"휴가 몇 일?" → 벡터 변환 → 유사도 계산 → "휴가 정책" 페이지 반환
```

### 3단계: 생성 (Generation)
```
질문 + 검색 결과 → LLM → 답변
```

**예시:**
```
프롬프트: "다음 문서를 보고 답변해줘.

문서: [회사 휴가 정책: 연차 15일, 월차 1일...]

질문: 휴가 몇 일?"

LLM 응답: "연차 15일입니다."
```

## 핵심 개념

### 임베딩 (Embedding)
텍스트를 숫자 벡터로 변환:

```
"휴가 정책" → [0.1, 0.3, -0.2, ..., 0.5]  (1536 차원)
"연차 규정" → [0.12, 0.28, -0.18, ..., 0.48]  (유사한 벡터)
"날씨 예보" → [-0.5, 0.1, 0.8, ..., -0.3]  (다른 벡터)
```

**의미가 비슷하면 벡터도 비슷함**

### 벡터 DB
벡터를 효율적으로 저장하고 검색:

- **전통적 DB**: "휴가"라는 단어가 포함된 문서 검색
- **벡터 DB**: "휴가", "연차", "쉬는 날"처럼 의미가 비슷한 문서 검색

**주요 벡터 DB:**
- Qdrant (추천, 쉬움)
- Pinecone (클라우드)
- Weaviate
- ChromaDB

### 청킹 (Chunking)
긴 문서를 작은 조각으로 분할:

```
100페이지 PDF → 200개 청크 (각 500자)
```

**왜?**
- LLM의 컨텍스트 제한
- 정확한 검색
- 비용 절감

## 학습 계획 (2-3주)

### Week 1: 임베딩 및 벡터 DB
- Day 1-2: 임베딩 API 사용
- Day 3-4: 벡터 DB (Qdrant) 설정
- Day 5-7: 문서 저장 및 검색

### Week 2: RAG 파이프라인
- Day 8-10: 문서 청킹 전략
- Day 11-13: 검색 + LLM 통합
- Day 14: 성능 최적화

### Week 3: 실전 프로젝트
- Day 15-17: 문서 기반 Q&A 시스템
- Day 18-19: 평가 및 개선
- Day 20-21: 체크포인트

## Pattern 1과의 연결

**재사용:**
- `OpenAiClient`: 그대로 사용
- `ChatService`: 확장 사용
- 세션 관리: 그대로 활용

**추가:**
- 임베딩 클라이언트
- 벡터 DB 통합
- 검색 서비스

**구조:**
```kotlin
// Pattern 1
user question → LLM → response

// Pattern 2
user question → search documents → LLM (question + documents) → response
                ↑ 이 부분만 추가
```

## 필요한 새 지식

### API
- OpenAI Embeddings API
- 벡터 DB API (Qdrant)

### 개념
- 벡터 유사도 (코사인 유사도)
- 청킹 전략
- 검색 품질 평가

### 도구
- Qdrant (벡터 DB)
- PDF 파싱 라이브러리

## 예상 난관

### 1. 임베딩 이해
**문제:** 벡터가 뭔지 헷갈림
**해결:** 단순히 "의미를 숫자로 표현"으로 이해, 수학 불필요

### 2. 벡터 DB 설정
**문제:** Docker 등 새로운 도구
**해결:** Docker Compose로 간단히 실행

### 3. 검색 품질
**문제:** 관련 없는 문서가 검색됨
**해결:** 청킹 전략, 필터링, threshold 조정

## 완료 후 결과물

### 문서 기반 Q&A API
```http
POST /api/rag/upload
multipart/form-data
- file: company-policy.pdf

→ {
  "documentId": "doc-123",
  "chunks": 150,
  "status": "indexed"
}

POST /api/rag/query
{
  "question": "휴가 정책이 뭐야?",
  "documentId": "doc-123"
}

→ {
  "answer": "연차는 15일입니다.",
  "sources": [
    {"page": 3, "content": "연차: 15일"},
    {"page": 4, "content": "월차: 1일"}
  ]
}
```

## 실무 활용

**즉시 적용 가능한 곳:**
- 사내 문서 검색
- 고객 지원 (FAQ, 매뉴얼)
- 법률 문서 분석
- 연구 논문 Q&A

## 시작하기

### 사전 준비
- [ ] Pattern 1 완료
- [ ] Docker 설치 (Qdrant용)
- [ ] 테스트용 PDF 문서 준비

### 첫 단계
```bash
cat roadmap.md
```

## 참고 자료

### 공식 문서
- OpenAI Embeddings: https://platform.openai.com/docs/guides/embeddings
- Qdrant: https://qdrant.tech/documentation/

### 개념
- RAG 논문: "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks"
- 벡터 검색 개념: Qdrant 블로그

---

**다음:** `roadmap.md`에서 상세 학습 계획 확인
