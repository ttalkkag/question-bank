# 기획서 초안

이 디렉토리는 `question-bank` 제품을 새로 구현하기 위한 기획 초안이다. 기준 자료는 `docs/research`이며, 제품 범위는 "학습 자료에서 문제를 추출·생성하는 파이프라인"과 "추출된 문제은행으로 학습자가 문제를 풀고 검토하는 정적 사이트"를 함께 포함한다.

## 문서 구성

- [01 제품 범위와 성공 기준](01-product-scope.md)
- [02 사용자 흐름](02-user-flows.md)
- [03 데이터 모델과 검증 규칙](03-data-model.md)
- [04 추출·생성 파이프라인](04-extraction-generation-pipeline.md)
- [05 학습 사이트 UX](05-learning-site-ux.md)
- [06 품질·거버넌스·로드맵](06-quality-governance-roadmap.md)

## 핵심 결정

- 배포 대상은 GitHub Pages 정적 사이트다.
- 입력은 PDF/이미지, 영상/음성, 직접 텍스트를 모두 기본 후보로 둔다.
- 문제 추출과 문제 생성은 같은 결과 스키마로 모으되, 프롬프트와 검증 기준은 분리한다.
- AI 산출물은 검토 전까지 후보 문항으로 취급한다.
- 학습자는 문제를 푸는 사용자이면서 오류와 근거를 확인하는 검토자다.
- 장기 학습 기능은 세션 풀이와 누적 복습 데이터를 분리해 설계한다.

## 관련 리서치

- [리서치 개요](../research/00-overview.md)
- [추출 파이프라인 기술](../research/01-extraction-pipeline.md)
- [문항 출제 이론](../research/02-item-writing-theory.md)
- [AI 문항 생성 품질](../research/03-ai-item-generation-quality.md)
- [학습 사이트 UX](../research/04-learning-site-ux.md)
- [AI Education/거버넌스](../research/05-ai-education-governance.md)
- [출처 검증 로그](../research/06-source-audit.md)
