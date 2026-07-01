# AI 기반 문제 추출 파이프라인 기술 리서치

검증일: 2026-06-28

이 문서는 PDF, 이미지, 영상/음성, 직접 입력 텍스트에서 문제은행 데이터를 만드는 기술 선택지를 정리한다. 전제는 개인~소규모 운영, GitHub Pages 정적 배포, 로컬 AI CLI와 클라우드 AI API를 모두 후보로 두는 구조다.

```mermaid
flowchart TD
    A[입력 자료] --> P1[PDF/이미지]
    A --> P2[영상/음성]
    A --> P3[직접 텍스트 주입]

    P1 --> B[전처리: 렌더링/페이지 분할/영역 크롭]
    P2 --> V[전사 + 슬라이드/키프레임 추출]
    P3 --> T[정규화 파서]

    B --> E{추출 엔진}
    V --> E
    T --> S[공통 JSON 스키마]

    E --> E1[전통 OCR]
    E --> E2[전용 문서 파서]
    E --> E3[VLM/멀티모달 LLM]

    E1 --> M[Markdown/텍스트 중간본]
    E2 --> M
    E3 --> M
    M --> S
    S --> G[스키마/결정 규칙 검증]
    G --> C[원문 참조/다중 실행/사람 검수]
    C --> O[문제은행 JSON]
```

## 1. 추출 문제를 둘로 나눈다

문제은행 데이터 생성에는 서로 다른 두 작업이 섞인다.

- 추출(extraction): 원본 자료에 이미 있는 문제, 보기, 정답, 해설, 표, 그림을 손실 없이 구조화한다. 이 모드에서는 보이지 않는 내용을 추측하면 안 된다.
- 생성(generation): 강의자료나 교재 본문을 근거로 새 문제를 만든다. 이 모드는 [03 AI 문항 생성 품질](03-ai-item-generation-quality.md)의 근거 기반 생성·검증 게이트가 필요하다.

`question-bank`의 파이프라인은 두 작업을 같은 출력 스키마로 수렴시킬 수 있지만, 프롬프트와 검증 기준은 분리해야 한다.

## 2. PDF/이미지 추출 엔진 비교

### 전통 OCR

Tesseract 같은 전통 OCR은 깨끗한 인쇄 텍스트를 텍스트로 바꾸는 데 유용한 기준선이다. 그러나 문제은행 자료는 표, 수식, 회로도, 카르노맵, 다단 레이아웃, 한글/영문 혼합 표기를 포함하므로 단순 OCR만으로는 구조 보존을 보장하기 어렵다.

권고: 전통 OCR은 "빠른 초벌 텍스트" 또는 로컬 fallback으로 사용하고, 표·수식·그림이 있는 페이지는 전용 문서 파서나 VLM 검증을 거친다.

### 전용 문서 파서

전용 문서 파서는 PDF의 레이아웃, 표, 수식, 이미지 영역을 감지해 Markdown/HTML/JSON 같은 LLM-ready 형식으로 변환한다.

| 도구/연구 | 검증한 특징 | 적용 판단 |
|---|---|---|
| Docling | IBM Research의 오픈소스 문서 변환 도구. 기술 보고서는 PDF 등 문서를 구조화된 표현으로 변환하는 파이프라인을 설명한다. | 로컬 처리와 재현성이 중요할 때 1차 파서 후보. |
| MinerU | PDF에서 Markdown을 추출하는 오픈소스 솔루션으로, 문서 내용 추출 정확도를 목표로 한다. | 수식·표·레이아웃 보존이 필요한 시험지 후보. |
| OmniDocBench | 다양한 PDF 문서 파싱을 평가하기 위한 벤치마크. 텍스트, 표, 수식, 레이아웃 이해를 따로 평가해야 함을 보여준다. | 자체 샘플 시험지 벤치마크 설계의 기준. |
| PaddleOCR-VL | 경량 VLM 기반 문서 파싱 모델. 다국어 문서 요소 인식과 구조 보존을 목표로 한다. | CJK/한글 혼합 자료에서 실험 후보. |

수치가 붙은 리더보드나 블로그 순위는 빠르게 바뀌므로 그대로 제품 결론으로 쓰지 않는다. 실제 결정은 프로젝트 샘플 자료(PDF 5~10개, 회로/표/수식 포함)로 도구별 추출 정확도, 누락률, 처리시간, 수동 수정량을 재측정해야 한다.

### VLM/멀티모달 LLM

Claude, GPT, Gemini 계열 같은 범용 VLM은 이미지와 문서를 보고 "추출 + 구조화 + 설명"을 한 번에 처리할 수 있다. 강점은 회로도, 카르노맵, 표 의미 해석처럼 단순 OCR이 약한 부분을 보완하는 것이다. 약점은 누락, 추측, 숫자·기호 환각, 같은 페이지 재실행 시 결과 흔들림이다.

권고:

- VLM을 전체 문서의 유일한 추출기로 쓰기보다, 전용 파서가 만든 중간본을 원본 이미지와 대조해 구조화·검증하는 단계에 둔다.
- 회로도/카르노맵/복잡 표는 페이지 전체보다 해당 영역을 크롭해 보내고, 출력에는 `sourcePage`, `sourceRegion`, `confidence`, `needsReview`를 포함한다.
- "보이는 대로만 옮기고, 불확실하면 빈 값 또는 `needsReview`로 표시"하는 추출 프롬프트를 생성 프롬프트와 분리한다.

## 3. 영상/음성 입력 경로

영상은 PDF보다 한 단계 더 나누어 처리한다.

1. 음성 전사: 강의 음성을 Whisper류 ASR 또는 클라우드 STT로 텍스트화한다.
2. 시각 자료 추출: 슬라이드 전환 지점, 칠판/화면 캡처, 중요한 키프레임을 이미지로 뽑는다.
3. 동기화: 전사 텍스트의 시간 구간과 슬라이드/프레임 이미지를 연결한다.
4. 문제 생성: 영상에 원문 문제 자체가 있으면 추출, 설명형 강의면 근거 기반 생성으로 처리한다.

영상에서 바로 "문제"를 뽑는 것은 위험하다. 강의 내용은 보통 서술·예시·풀이 과정을 포함하므로, 생성 모드로 취급하고 근거 span을 시간 구간(`startTime`, `endTime`)과 연결하는 편이 안전하다.

## 4. 직접 텍스트 주입 경로

사용자가 텍스트로 문제를 붙여넣는 경로는 OCR 불확실성이 없지만 형식이 다양하다.

정규화 규칙:

- 문항 경계: `1.`, `문제 1`, `[1]`, `Q1` 등 번호 패턴을 흡수한다.
- 보기 경계: `①②③④`, `A) B)`, `1) 2)`, `가나다라`를 공통 `choices[]`로 바꾼다.
- 수식 표기: `A'`, `~A`, `!A`, `/A`는 불대수 보수 후보로 해석하되, 모호하면 `needsReview`로 표시한다.
- 표: 진리표는 Markdown 표 또는 구조화 배열로 보존한다.
- 정답: 정답 번호가 보기 id와 일치하는지 결정 규칙으로 검증한다.

직접 주입도 PDF/영상 경로와 같은 JSON 스키마로 수렴시켜야 build·검증·학습 UI를 공유할 수 있다.

## 5. 구조화 출력과 스키마 검증

LLM 출력은 정규식으로 JSON을 잘라내지 말고 구조화 출력이나 스키마 검증을 사용한다. OpenAI는 JSON Schema 기반 Structured Outputs와 `strict: true`를 공식 지원하고, Google Gemini도 `responseSchema` 기반 구조화 출력을 제공한다. Anthropic은 tool use의 입력 스키마와 strict tool use로 구조화된 응답을 유도할 수 있다.

문제은행용 최소 스키마 후보:

```json
{
  "id": "q001",
  "type": "single_choice",
  "stem": "문제 지문",
  "choices": [
    { "id": "A", "text": "보기 A" }
  ],
  "answer": ["A"],
  "explanation": "해설",
  "source": {
    "kind": "pdf",
    "page": 3,
    "region": "x,y,w,h"
  },
  "reviewStatus": "needs_review"
}
```

스키마는 구문을 보장할 뿐 값의 진실성을 보장하지 않는다. 따라서 다음 결정 규칙을 별도로 둔다.

- `single_choice`는 보기 수와 정답 id 범위를 검사한다.
- `short_answer`는 정답 후보, 허용 키워드, 정규화 규칙을 검사한다.
- 수식 구분자와 괄호가 균형을 이루는지 검사한다.
- 표가 있으면 행·열 수와 헤더를 검사한다.
- 원문 참조가 없는 AI 생성/추출 문항은 자동 채택하지 않는다.

## 6. 로컬 CLI vs 클라우드 API

| 기준 | 로컬 CLI/오픈소스 파서 | 클라우드 AI API |
|---|---|---|
| 프라이버시 | 자료가 로컬 환경 밖으로 나가지 않음 | 자료가 외부 서비스로 전송됨. 제공자 정책 확인 필요 |
| 비용 | 하드웨어·설치 비용 이후 반복 비용 낮음 | 토큰/페이지/이미지/영상 과금. 공식 가격표 재확인 필요 |
| 품질 | 도구별 편차가 있고 셋업 필요 | 최신 VLM 품질에 빠르게 접근 가능 |
| 재현성 | 버전 고정과 샘플 벤치마크 가능 | 모델 업데이트로 결과가 변할 수 있음 |
| 자동화 | 에이전트 CLI와 로컬 검증 루프에 적합 | 대량 처리, 관리형 OCR/문서 AI에 적합 |

권고:

- 기본 경로는 로컬 파서 + 로컬/CLI 검증 루프로 둔다.
- 클라우드 API는 로컬에서 실패한 페이지, 시각 이해가 중요한 페이지, 영상 키프레임처럼 비용 대비 가치가 높은 케이스에 선택적으로 사용한다.
- 어떤 경로를 쓰든 최종 채택 전 검증 규칙은 동일해야 한다.

## 7. 신뢰성 확보 절차

### 1차: 결정적 검증

- JSON Schema/Zod 검증
- 보기/정답/해설 필드 존재 여부
- 정답 id 범위
- 중복 보기와 빈 stem 검사
- build 스크립트 통과 여부

### 2차: 원문 대조

- 문항별 `sourcePage` 또는 `sourceSpan` 확인
- 원문 이미지/전사 텍스트와 stem·보기·정답 대조
- 수식, 표, 회로도, 숫자 값은 별도 플래그로 검토

### 3차: 다중 실행/모델 교차 확인

- 같은 페이지를 독립 실행해 stem, 보기, 정답이 일치하는지 비교한다.
- 불일치 항목은 `needsReview`로 보낸다.
- 생성 문항은 [03](03-ai-item-generation-quality.md)의 근거 충실성·단일정답성 검증을 통과해야 한다.

### 4차: 사람 검수

- 전체 문항을 사람이 모두 보는 방식은 비용이 크다.
- 검증 실패, 원문 참조 없음, 모델 간 불일치, 수식/표/그림 포함, 낮은 confidence 항목을 우선 검토한다.

## 8. 이 프로젝트의 권고 파이프라인

1. 입력 수집: PDF/이미지, 영상, 직접 텍스트를 `source` 단위로 등록한다.
2. 전처리: PDF는 페이지 이미지와 텍스트 레이어를 분리하고, 영상은 전사와 키프레임을 생성한다.
3. 1차 추출: 로컬 문서 파서 또는 직접 주입 파서로 Markdown/중간 JSON을 만든다.
4. 구조화: LLM/VLM으로 공통 문제은행 스키마에 맞춘다.
5. 결정 검증: 스키마와 프로젝트 규칙을 통과시킨다.
6. 원문 대조: 페이지/span/시간 구간과 문항을 연결한다.
7. 검토 큐: 저신뢰 문항만 사람이 확인한다.
8. 배포: 검증된 문제은행 JSON만 `public/data` 또는 외부 JSON URL로 제공한다.

## 참고 자료

- IBM Research, [Docling Technical Report](https://arxiv.org/abs/2408.09869).
- MinerU, [An Open-Source Solution for Precise Document Content Extraction](https://arxiv.org/abs/2409.18839).
- CVPR 2025, [OmniDocBench: Benchmarking Diverse PDF Document Parsing](https://arxiv.org/abs/2412.07626).
- PaddleOCR-VL, [Boosting Multilingual Document Parsing via a 0.9B Ultra-Compact Vision-Language Model](https://arxiv.org/abs/2510.14528).
- OpenAI, [Structured model outputs](https://developers.openai.com/api/docs/guides/structured-outputs).
- Google AI for Developers, [Structured output](https://ai.google.dev/gemini-api/docs/structured-output).
- Anthropic, [Strict tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/strict-tool-use).
- OpenAI, [Whisper: Robust Speech Recognition via Large-Scale Weak Supervision](https://arxiv.org/abs/2212.04356).
- GitHub, [About GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/about-github-pages).
- MDN, [Web Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API).
