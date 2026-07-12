# 데이터 모델과 검증 규칙

## 1. 설계 목표

데이터 모델은 추출, 생성, 검수, 풀이를 하나의 문제은행 형식으로 연결해야 한다. 스키마는 JSON으로 표현하고, 문법 검증과 의미 검증을 분리한다.

## 2. 최상위 문제은행

```json
{
  "bankId": "digital-logic-2026",
  "title": "디지털 논리회로 문제은행",
  "version": "1.0.0",
  "language": "ko",
  "sources": [],
  "questions": []
}
```

| 필드 | 필수 | 설명 |
|---|---:|---|
| `bankId` | 예 | 문제은행 식별자 |
| `title` | 예 | 사용자에게 표시할 제목 |
| `version` | 예 | 문제은행 데이터 버전 |
| `language` | 권장 | 주 언어 |
| `sources` | 권장 | 원본 자료 목록 |
| `questions` | 예 | 문항 목록 |

## 3. 원본 자료

```json
{
  "sourceId": "src-001",
  "kind": "pdf",
  "title": "중간고사 대비 자료",
  "locator": {
    "fileName": "midterm.pdf",
    "pageCount": 24
  },
  "processingMode": "local",
  "createdAt": "2026-07-02"
}
```

| 필드 | 설명 |
|---|---|
| `sourceId` | 문항이 참조할 원본 식별자 |
| `kind` | `pdf`, `image`, `video`, `audio`, `text` |
| `locator` | 파일명, 페이지 수, 시간 길이 등 원본 위치 정보 |
| `processingMode` | `local`, `cloud`, `manual` |

## 4. 문항

```json
{
  "id": "q001",
  "type": "single_choice",
  "stem": "다음 중 카르노맵 간소화 결과로 옳은 것은?",
  "choices": [
    { "id": "A", "text": "A + B" },
    { "id": "B", "text": "A'B" },
    { "id": "C", "text": "AB + C" },
    { "id": "D", "text": "0" }
  ],
  "answer": ["A"],
  "explanation": "해설 문장",
  "sourceRefs": [
    {
      "sourceId": "src-001",
      "page": 3,
      "region": "x,y,w,h",
      "span": "원문 근거"
    }
  ],
  "reviewStatus": "needs_review",
  "generation": {
    "mode": "extraction",
    "generatedBy": "local-parser",
    "confidence": 0.82,
    "needsReviewReasons": ["table_or_diagram"]
  },
  "metadata": {
    "subject": "디지털 논리회로",
    "unit": "카르노맵",
    "difficulty": "medium",
    "cognitiveLevel": "apply",
    "tags": ["boolean-algebra", "k-map"]
  }
}
```

## 5. 문항 유형

### `single_choice`

- 보기 수는 기본 4개로 둔다.
- `answer`는 보기 `id` 배열이다.
- MVP에서는 한 정답형을 기본으로 삼고, 복수정답형은 별도 유형으로 분리한다.
- 보기 순서는 풀이 시 무작위화하되, 수치형 선택지는 일관된 정렬 규칙을 쓸 수 있다.

### `short_answer`

- `answer`, `acceptedKeywords`, `grading.keywordGroups` 중 하나 이상을 둔다.
- 정규화 규칙은 대소문자, 공백, 문장부호, 표기 변형을 다룬다.
- 키워드 매칭은 보조 판정이며, 의미 판단이 필요한 응답은 검토 대상으로 남긴다.

## 6. 검증 규칙

### 문법 검증

- JSON 파싱 가능
- 필수 필드 존재
- 문항 `id` 중복 없음
- 보기 `id` 중복 없음
- 정답이 보기 `id`와 일치
- `reviewStatus`가 허용 값 안에 있음

### 의미 검증

- stem만 읽고 질문 의도가 명확함
- 정답이 하나로 확정됨
- 해설이 정답을 뒷받침함
- 오답지가 정답과 동의어 또는 부분정답이 아님
- AI 산출 문항에는 원문 근거가 연결됨
- 원문 근거가 정답과 해설을 실제로 지지함

### 학습 기록 검증

- 문제은행 버전과 학습 기록의 기준 버전이 일치
- 삭제되거나 은퇴한 문항 기록은 보존하되 풀이 큐에서는 제외
- export/import 시 사용자 데이터와 문제은행 데이터를 구분

## 7. 관련 리서치

- [추출 파이프라인 기술](../research/01-extraction-pipeline.md)
- [문항 출제 이론](../research/02-item-writing-theory.md)
- [AI 문항 생성 품질](../research/03-ai-item-generation-quality.md)
