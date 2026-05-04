# 임베딩 기반 추천 문제 기능 구현

## 상태
accepted

## 날짜
2026-05-04

---

## 배경

기존에는 피드백 페이지에서 사용자가 어떤 개념을 놓쳤는지 확인할 수 있었지만, 그 이후 어떤 문제를 풀어야 할지에 대한 가이드가 없었다.

단순 카테고리 기반 추천은 이미 잘 아는 개념의 문제가 추천될 수 있어, **AI 피드백에서 언급하지 못한 키워드를 기반으로 의미적으로 연관된 문제를 추천**하는 기능이 필요했다.

---

## 결정

### 벡터 DB: pgvector (PostgreSQL extension)

| | pgvector | Pinecone | Weaviate |
|---|---|---|---|
| 도입 비용 | 낮음 (기존 PostgreSQL 활용) | 외부 서비스 의존 | 운영 복잡도 높음 |
| 현재 규모 적합성 | ✅ | 과도함 | 과도함 |

현재 DB에 저장된 문제 수(163개) 규모에서 별도 벡터 DB 도입은 과도한 복잡도라 판단해, 기존 PostgreSQL에 pgvector extension을 추가하는 방식을 선택했다.

### 임베딩 모델: Gemini Embedding 2 (768차원)

피드백 생성에 이미 Gemini API를 사용하고 있어 동일한 API 키로 활용 가능한 Gemini Embedding 2를 선택했다. OpenAI 임베딩이 성능상 우위에 있다는 평가도 있으나, 현재 시점에서 별도 API 키 관리 및 추가 비용이 발생하므로 추후 성능 비교 후 도입 여부를 결정할 예정이다.

기본 출력인 3072차원 대신 **768차원**으로 설정해 스토리지 비용을 절감했다. 현재 규모에서 품질 차이가 미미하다고 판단했다.

---

## 임베딩 처리 방식

### 문제 임베딩 (tb_main_quiz.embedding)

문제의 의미적 맥락을 최대한 담기 위해 제목, 내용, 핵심 키워드를 하나의 텍스트로 조합해 임베딩을 생성했다.

    {제목}\n{내용}\n키워드: {keyword1}, {keyword2}, ...

    예시)
    "TCP 3-way Handshake
    TCP 연결 수립 과정인 3-way handshake를 단계별로 설명하고...
    키워드: SYN, ACK, 연결 수립, 패킷"

### 키워드 임베딩 (tb_quiz_keywords.embedding)

키워드에 description이 있는 경우 키워드 + 설명을 조합해 더 풍부한 의미를 담았고, 없는 경우 키워드 텍스트만으로 임베딩을 생성했다.

    description 있는 경우: "{keyword}: {description}"
    description 없는 경우: "{keyword}"

### 배치 처리

163개 문제와 61개 키워드 모두 앱 최초 세팅 시 배치 API를 통해 일괄 처리했다.
Gemini API 무료 티어의 분당 100회 제한을 고려해 요청 간 **700ms 딜레이**를 적용했다.

    POST /embedding/batch          # 문제 임베딩
    POST /embedding/batch/keywords # 키워드 임베딩

이후 새 문제 추가 시에는 저장 시점에 임베딩을 생성해 함께 저장하는 방식으로 운영할 예정이다.

---

## 추천 흐름

    [사전 작업]
    문제(163개) + 키워드(61개) → 임베딩 생성 → DB 저장

    [추천 시점]
    solvedQuizId로 aiFeedback 조회
            ↓
    includedKeywords에서 isIncluded: false 키워드 추출
            ↓
    해당 키워드의 저장된 임베딩 벡터 조회 (API 호출 없음)
            ↓
    벡터 평균 계산 (단 1번)
            ↓
    tb_main_quiz에서 코사인 유사도 검색 Top 5
            ↓
    현재 푼 문제 제외 후 반환

---

<img width="1060" height="698" alt="image" src="https://github.com/user-attachments/assets/acc5636b-1f64-44ad-8b19-8370bdc92c8d" />

<img width="1048" height="651" alt="image" src="https://github.com/user-attachments/assets/4bf2981b-1593-4ee5-8ae9-9a42564eb085" />


## 트레이드오프

### 1. 추천 시점 임베딩 생성 vs 사전 저장

추천 요청마다 missed 키워드를 임베딩 API에 실시간 호출하면 매 요청마다 외부 API 비용과 레이턴시가 발생한다. Gemini 임베딩 무료 티어 기준 분당 100건 제한이 있어, 동시 사용자가 100명을 초과하면 추천 기능이 실패할 수 있다.

반면 키워드를 사전에 임베딩해두면 추천 시점에 API 호출이 전혀 없어 안정적인 응답이 가능하다.

→ **키워드 임베딩 사전 저장 방식 채택**

### 2. 새로고침 시 랜덤 샘플링 vs Top 5 고정

새로고침마다 Top 20을 뽑고 랜덤 5개를 샘플링하면 매번 다른 결과를 제공할 수 있다. 벡터 검색은 deterministic하기 때문에 Top 5 고정 시 새로고침해도 동일한 결과가 반환된다.

다만 현재 문제 수(163개) 기준으로는 Top 5 고정으로도 충분하다고 판단했다.

→ **현재는 Top 5 고정, 추후 문제 수 증가 시 Top 20 랜덤 샘플링 방식으로 개선 예정**

---

## 결과

missed 키워드(TCP 3-way handshake, TLS, HTTP 요청/응답) 기반 추천 결과:

| 순위 | 제목 | 카테고리 | 난이도 |
|------|------|---------|--------|
| 1 | TCP 3-way Handshake | 네트워크 | 상 |
| 2 | HTTPS와 SSL/TLS | 네트워크 | 중 |
| 3 | HTTP 상태 코드 | 네트워크 | 중 |
| 4 | TCP 4-way Handshake | 네트워크 | 상 |
| 5 | HTTP/1.1과 HTTP/2 차이점 | 네트워크 | 중 |

- 추천 조회 시 외부 API 호출 없이 DB 벡터 검색만으로 응답 가능
- 피드백과 추천 문제를 별도 API로 분리해 새로고침, 필터링 등 기능 확장에 유연한 구조 확보

## 참고
- [Gemini Embedding API Docs](https://ai.google.dev/gemini-api/docs/embeddings?hl=ko#generate-embeddings)
