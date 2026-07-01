# 출처 검증 로그

검증일: 2026-06-28

이 문서는 `docs/research` 문서의 주요 주장과 링크를 웹 검색으로 교차 검증한 기록이다. 목적은 "출처가 있다"가 아니라 "현재 기준으로 신뢰할 수 있는 출처인지, 문서 결론이 과장되지 않았는지"를 확인하는 것이다.

## 1. 검증 방법

- `docs/research` 전체에서 URL을 추출해 HTTP 상태를 확인했다.
- AI Education, 문서 파싱/OCR, 구조화 출력, GitHub Pages/브라우저 저장소, 접근성, 문항 출제 이론은 공식 문서 또는 학술 출처를 우선했다.
- 블로그·벤더 마케팅·가격 집계 사이트는 보조 맥락으로만 취급하고, 핵심 결론의 근거로 쓰지 않도록 정리했다.

## 2. 검증 관점에서 조정한 사항

| 문서 주장 | 검증 결과 | 조치 |
|---|---|---|
| 제품 범위가 "AI 문제 추출 파이프라인 자체"로 좁혀짐 | 제품 범위는 문제 추출과 문제 풀이 사이트 두 목적을 모두 포함한다. | `00-overview.md`를 두 목적 병렬 구조로 정리. |
| 입력 우선순위에서 영상은 후순위로 확정 | 영상, PDF, 직접 주입은 모두 기본 입력 후보로 검토한다. | `00`과 `01`에서 영상/음성 전사 경로를 후보로 포함. |
| OCR/VLM 순위와 가격 비교에 블로그·가격 집계 수치 사용 | 모델 순위와 가격은 변동성이 높고, 일부 링크는 404/502 또는 접근 제한이었다. | `01`에서 특정 순위·가격 결론을 줄이고 공식/논문 출처 중심으로 재작성. |
| FSRS가 SM-2 대비 특정 수치만큼 우수하다고 단정 | 정확한 개선폭은 데이터셋, 목표 보존율, 구현에 따라 달라진다. | `04`에서 Anki 공식 문서와 알고리즘 선택 기준 중심으로 수정. |
| AI Education 관련 별도 리서치 축 없음 | UNESCO 2024, European Commission/OECD 2026, 미국 교육부 2023 자료가 제품 원칙에 직접 관련됨. | `05-ai-education-governance.md` 추가. |

## 3. 신뢰도 높은 핵심 출처

### AI Education

- UNESCO, [Guidance for generative AI in education and research](https://www.unesco.org/en/articles/guidance-generative-ai-education-and-research).
- UNESCO, [AI competency framework for teachers](https://www.unesco.org/en/articles/ai-competency-framework-teachers).
- UNESCO, [AI competency framework for students](https://www.unesco.org/en/articles/ai-competency-framework-students).
- European Commission, [New AI Literacy Framework helps schools prepare learners for the age of artificial intelligence](https://education.ec.europa.eu/node/3537).
- AILit Framework, [AI Literacy Framework for Primary and Secondary Education](https://ailiteracyframework.org/).
- U.S. Department of Education, [Artificial Intelligence and Future of Teaching and Learning](https://www.ed.gov/sites/ed/files/documents/ai-report/ai-report.pdf).

### 문서 파싱/OCR

- IBM Research/arXiv, [Docling Technical Report](https://arxiv.org/abs/2408.09869).
- arXiv, [MinerU: An Open-Source Solution for Precise Document Content Extraction](https://arxiv.org/abs/2409.18839).
- arXiv, [OmniDocBench](https://arxiv.org/abs/2412.07626).
- arXiv, [PaddleOCR-VL](https://arxiv.org/abs/2510.14528).

### 구조화 출력

- OpenAI, [Structured model outputs](https://developers.openai.com/api/docs/guides/structured-outputs).
- Google AI for Developers, [Structured outputs](https://ai.google.dev/gemini-api/docs/structured-output).
- Anthropic, [Strict tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/strict-tool-use).

### 정적 사이트/브라우저/접근성

- GitHub Docs, [About GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/about-github-pages).
- MDN, [Web Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API).
- W3C, [WCAG 2.2](https://www.w3.org/TR/WCAG22/).
- Anki Manual, [Deck options: FSRS](https://docs.ankiweb.net/deck-options.html#fsrs).

### 문항 출제/평가

- NBME, [Item-Writing Guide](https://info.nbme.org/rs/552-QHC-046/images/NBME_Item-Writing-Guide.pdf).
- APA, [Standards for Educational and Psychological Testing](https://www.apa.org/science/programs/testing/standards).
- NCME, [Testing Standards](https://ncme.org/resources/books/testing-standards/).
- BYU Open, [Item Analysis](https://open.byu.edu/Assessment_Basics/item_analsyis).

## 4. 변동성이 높아 재검증이 필요한 영역

- 클라우드 AI API 가격: 모델명, 입력 단위, 이미지/비디오 과금 방식이 자주 바뀐다. 기획서에는 특정 가격보다 "공식 가격표를 배포 전 재확인"을 acceptance criterion으로 둔다.
- OCR/VLM 리더보드: 2025~2026년에 새 문서 파싱 모델이 빠르게 나오고 있다. 모델 선택 전에는 실제 샘플 시험지로 소규모 벤치마크를 다시 돌린다.
- GitHub Pages 제약: 정적 호스팅 자체는 안정적이지만, 저장소 용량·파일 크기·브라우저 저장소 한도는 배포 규모와 사용 환경에 따라 확인한다.
- AI Education 정책: UNESCO, European Commission/OECD 자료는 국제 프레임워크이고, 실제 학교·학원·기업 교육에 적용하려면 관할 지역 개인정보·저작권·평가 정책을 별도 확인한다.

## 5. 링크 상태 메모

검증 중 일부 참고 링크는 HTTP 403, 404, 502 또는 curl 접근 실패를 반환했다. 403은 브라우저 접근이 가능한 경우도 있으나 자동 검증 관점에서는 불안정하므로 핵심 근거에서 제외했다.

- 제거/비중 축소 대상: 제3자 가격 집계, 모델 순위 블로그, Medium 글, 링크가 404인 문서 추출 API 가격 글, 502를 반환한 FSRS 비교 블로그.
- 유지 가능하지만 보조 근거: 플랫폼 UX 비교 블로그, 벤더 마케팅 글, 개인 기술 블로그.
- 핵심 근거로 승격: UNESCO/OECD/미국 교육부, arXiv/ACL/CVPR/PMC, OpenAI/Google/Anthropic/GitHub/MDN/W3C/Anki 공식 문서.
- 자동 링크 체크 재검증: 일부 공식/교육기관 URL은 `curl` 자동 요청에서 타임아웃 또는 `000`을 반환할 수 있다. 브라우저/web 조회와 공식 색인에서 확인되는 경우에는 자동 검증 불안정으로 분리해 기록한다.
