# AI Education/거버넌스 리서치

검증일: 2026-06-28

이 문서는 `question-bank`가 AI를 이용해 문제를 추출·생성할 때 따라야 할 교육적·윤리적 기준을 정리한다. 핵심 결론은 "AI가 만든 문제를 빠르게 많이 만드는 것"보다 "학습자가 AI 산출물을 검토하고 근거를 확인할 수 있게 만드는 것"이 우선이라는 점이다.

## 1. 주요 기준 문서

| 문서 | 검증한 핵심 내용 | 프로젝트 적용 |
|---|---|---|
| UNESCO, Guidance for generative AI in education and research (2023, 2026-01-16 업데이트 페이지) | 생성형 AI는 인간 중심 접근, 정책·규제, 데이터 보호, 교사·학습자의 역량 개발과 함께 다뤄야 한다. | AI 추출/생성 결과를 최종 정답으로 자동 채택하지 않고 검토 상태를 표시한다. |
| UNESCO, AI Competency Framework for Teachers (2024, 2026-01-16 업데이트 페이지) | 교사용 프레임워크는 15개 역량을 5개 차원으로 정리한다: 인간 중심 사고, AI 윤리, AI 기초·응용, AI 교수법, 전문성 개발. | 교사/출제자 화면이 생기면 프롬프트보다 검증 루브릭, 편향 점검, 근거 확인 흐름을 먼저 제공한다. |
| UNESCO, AI Competency Framework for Students (2024) | 학생용 프레임워크는 12개 역량을 4개 차원으로 정리한다: 인간 중심 사고, AI 윤리, AI 기술·응용, AI 시스템 설계. | 학습자는 문제의 출처, AI 생성 여부, 검증 여부를 확인하고 정정 제안을 할 수 있어야 한다. |
| European Commission/OECD, AI Literacy Framework for Primary and Secondary Education (2026-06-18) | 초·중등 AI literacy 공통 프레임워크를 제시하며, AI를 책임 있게 이해·사용·관리·형성하는 역량을 강조한다. | 단순 "AI 자동화"가 아니라 AI 리터러시를 기르는 UX를 고려한다. 예: 근거 보기, 오류 신고, 신뢰도 표시. |
| U.S. Department of Education, Artificial Intelligence and Future of Teaching and Learning (2023) | AI는 교육자의 판단을 대체하기보다 보조해야 하며, 투명성·안전성·효과성 검토가 필요하다. | 자동 생성 문제는 인간 검토 전까지 "후보 문항" 상태로 둔다. |

## 2. 제품 원칙

### 원칙 1: AI 산출물은 검토 전까지 후보로 취급한다

문제 추출과 문항 생성은 실패 양상이 다르다. 추출은 원문 누락·오인식·구조화 오류가 문제이고, 생성은 근거 없는 정답·복수 정답·오답지 품질 저하가 문제다. 두 경우 모두 AI 출력은 "검토 완료 문항"이 아니라 "검토가 필요한 후보"로 저장한다.

구현 요구사항:

- 문항 메타데이터에 `source`, `sourcePage` 또는 `sourceSpan`, `generatedBy`, `verifiedAt`, `reviewStatus` 같은 필드를 둘 수 있게 스키마 확장 후보를 남긴다.
- 학습 화면에서 검증되지 않은 문항을 사용할 경우 "AI 추출/생성 후보" 상태를 표시한다.
- 정답과 해설에는 원문 근거를 연결한다. 근거 없는 해설은 자동 채택하지 않는다.

### 원칙 2: 학습자는 AI를 비판적으로 사용할 수 있어야 한다

AI literacy 프레임워크는 학생을 수동 소비자가 아니라 책임 있는 사용자·공동 설계자로 본다. 이 프로젝트에서도 학습자는 문제를 풀기만 하는 사용자가 아니라, 오류를 발견하고 근거를 확인하는 사용자로 봐야 한다.

구현 요구사항:

- 문항 상세에 "근거 보기"와 "오류 신고/메모"를 둔다.
- 정답 공개 후에도 해설이 어떤 원문 근거에 연결되는지 확인할 수 있게 한다.
- AI 생성 문항은 난이도, 인지수준, 검증 상태를 표시해 학습자가 맥락을 파악하게 한다.

### 원칙 3: 교사/관리자 기능은 자동화보다 검수 흐름이 우선이다

교사용 AI 역량 프레임워크는 AI의 교육적 사용과 윤리적 판단을 함께 다룬다. 따라서 향후 관리자/출제자 화면을 만든다면 "한 번에 대량 생성"보다 검수 대기열, 원문 대조, 품질 체크리스트, 승인/반려 기록이 우선이다.

구현 요구사항:

- 생성 결과를 바로 배포하지 않고 draft → reviewed → published 상태로 이동시킨다.
- 문항 품질 체크리스트(02)와 생성 검증 게이트(03)를 관리자 검수 화면의 필드로 연결한다.
- 검토자가 정정한 내용을 다음 추출/생성 프롬프트 개선 자료로 남긴다.

### 원칙 4: 개인정보와 학습 데이터는 처리 위치를 명확히 한다

GitHub Pages 정적 사이트는 서버 DB가 없으므로 기본적으로 학습 기록을 서버에 저장하지 않는다. 하지만 클라우드 AI API를 추출/생성에 쓰면 업로드 자료가 외부 서비스로 전송된다. 이 차이를 UI와 문서에서 분리해 설명해야 한다.

구현 요구사항:

- 로컬 추출, 클라우드 추출, 브라우저 학습 기록 저장 위치를 문서와 UI에서 구분한다.
- 클라우드 API 사용 시 업로드되는 자료 범위, 모델 제공자, 보존 정책 확인 필요성을 표시한다.
- 학습 기록을 `localStorage` 또는 IndexedDB에 저장할 경우 export/import와 초기화 기능을 제공한다.

### 원칙 5: AI 사용은 접근성과 공정성 기준을 낮추지 않는다

AI가 생성한 문항은 특정 표현, 문화권, 배경지식, 언어 수준에 편향될 수 있다. 또한 학습 사이트 자체는 키보드 접근성, 명도 대비, 스크린리더 피드백을 유지해야 한다.

구현 요구사항:

- LLM-as-a-judge는 편향될 수 있으므로 단독 판정자로 쓰지 않는다.
- 문항 검증 체크리스트에 모호한 배경지식 요구, 문화적 편향, 불필요하게 어려운 표현을 포함한다.
- UX 구현은 WCAG 기준을 기능 요구사항으로 취급한다.

## 3. `question-bank`에 반영할 요구사항 후보

| 요구사항 | 우선순위 | 이유 |
|---|---:|---|
| 문항별 출처/페이지/span 메타데이터 | 높음 | AI 추출·생성 결과의 근거 확인에 필요 |
| 검증 상태(`draft`, `needs_review`, `verified`) | 높음 | AI 후보와 확정 문항을 분리 |
| 검토자 메모와 오류 신고 | 중간 | 학습자가 AI 산출물을 비판적으로 검토하는 루프 제공 |
| 로컬/클라우드 처리 위치 표시 | 높음 | 개인정보·자료 보안에 직접 관련 |
| 학습 기록 export/import | 중간 | 정적 사이트에서 기기 간 동기화 부재를 완화 |
| 편향·접근성 체크리스트 | 중간 | AI Education 거버넌스 요구를 품질 게이트로 연결 |

## 4. 참고 자료

- UNESCO, [Guidance for generative AI in education and research](https://www.unesco.org/en/articles/guidance-generative-ai-education-and-research), 2023.
- UNESCO, [AI competency framework for teachers](https://www.unesco.org/en/articles/ai-competency-framework-teachers), 2024.
- UNESCO, [AI competency framework for students](https://www.unesco.org/en/articles/ai-competency-framework-students), 2024.
- UNESCO, [Artificial intelligence in education](https://www.unesco.org/en/digital-education/artificial-intelligence).
- European Commission, [New AI Literacy Framework helps schools prepare learners for the age of artificial intelligence](https://education.ec.europa.eu/node/3537), 2026.
- AILit Framework, [AI Literacy Framework for Primary and Secondary Education](https://ailiteracyframework.org/), 2026.
- U.S. Department of Education, [Artificial Intelligence and Future of Teaching and Learning](https://www.ed.gov/sites/ed/files/documents/ai-report/ai-report.pdf), 2023.
