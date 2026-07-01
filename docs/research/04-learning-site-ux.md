# 학습/퀴즈 사이트 UX 벤치마킹

검증일: 2026-06-28

이 문서는 `question-bank`의 문제풀이 사이트가 어떤 학습 경험을 제공해야 하는지 정리한다. 전제는 GitHub Pages 정적 사이트, 바닐라 JavaScript, 서버 DB 없음이다.

```mermaid
flowchart TB
    subgraph BASE["기본 풀이 흐름"]
        N1[JSON 파일/URL/직접 입력]
        N2[브라우저 저장소 기반 문제은행 복원]
        N3[사지선다/주관식 채점]
        N4[세션 오답 다시 풀기]
    end

    subgraph MVP["MVP 권고"]
        A1[즉각 피드백 + 해설]
        A2[진행 표시 + 세션 통계]
        A3[오답노트/북마크 영속 저장]
        A4[오답 우선 복습 큐]
        A5[키보드 접근성]
    end

    subgraph EXT["확장"]
        B1[Leitner 박스]
        B2[SM-2 또는 FSRS 스케줄링]
        B3[데이터 export/import]
        B4[누적 약점 리포트]
    end

    BASE --> MVP --> EXT
```

## 1. 기획 범위

문제풀이 사이트는 다음 범위에서 설계한다.

- 서버 DB, 로그인, 관리자 기능 없이 GitHub Pages 정적 사이트에서 동작한다.
- 사용자는 로컬 JSON 파일, JSON URL, 직접 입력 JSON으로 문제은행을 불러올 수 있어야 한다.
- `single_choice`와 `short_answer`를 우선 지원하고, 확장 문항 유형은 별도 스키마 논의 뒤 추가한다.
- 세션 풀이 결과와 누적 학습 기록은 구분한다.
- 오답 다시 풀기, 진행 통계, 키보드 접근성은 MVP 요구사항으로 다룬다.

`localStorage`, IndexedDB, 오답노트, 누적 통계, 간격반복은 학습 기능의 설계 선택지로 비교한다.

## 2. 학습과학 근거

### 인출연습

문제를 푸는 행위 자체는 인출연습(retrieval practice)이다. 반복해서 읽는 것보다 기억에서 꺼내보는 활동이 장기 보존에 유리하다는 연구가 누적되어 있다. 단, 학습 효과는 피드백과 결합될 때 커진다.

UX 요구사항:

- 제출 전에는 정답과 해설을 숨긴다.
- 제출 후 즉시 정오답과 해설을 보여준다.
- 틀린 문제는 다음 복습 세션에서 다시 나오게 한다.
- 오답의 원인은 해설, 원문 근거, 사용자의 선택 답을 함께 보여줘야 파악할 수 있다.

### 간격반복

간격반복은 같은 문제를 즉시 반복하기보다 시간이 지난 뒤 다시 인출하게 하는 방식이다.

| 방식 | 장점 | 정적 사이트 적용 |
|---|---|---|
| 오답 우선 큐 | 구현이 가장 쉽고 세션 오답 재풀이와 자연스럽게 연결된다. | 영속화하려면 `localStorage`/IndexedDB 필요. |
| Leitner 박스 | 정답이면 다음 박스, 오답이면 첫 박스로 보내는 단순 규칙. | 문제별 박스 번호와 due date만 저장하면 된다. |
| SM-2 | 오래 쓰인 간격반복 알고리즘. 카드별 ease/interval/repetition 상태가 필요하다. | 순수 클라이언트 구현 가능. |
| FSRS | Anki가 지원하는 최신 스케줄러 옵션. 리뷰 이력과 파라미터가 중요하다. | 구현은 가능하지만 초기 MVP에는 과하다. 충분한 리뷰 데이터가 쌓인 뒤 검토한다. |

정적 사이트의 현실적 순서는 오답 우선 큐 → Leitner → SM-2/FSRS 검토다.

## 3. 문제풀이 UX 권고

### 기본 흐름

권장 흐름은 `보기 선택/답 입력 → 제출 → 즉시 피드백 → 다음 문제`다. 자동으로 선택 즉시 채점하면 사용자가 충분히 인출하기 전에 정답을 보게 될 수 있으므로, 명시적 제출 버튼을 유지한다.

### 피드백 표시

- 정답, 내 선택, 해설을 한 화면에서 볼 수 있게 한다.
- 색만으로 정오답을 전달하지 않는다. "정답", "내 선택", "오답" 텍스트 라벨을 함께 둔다.
- 해설에는 가능하면 원문 출처 또는 AI 검증 상태를 함께 표시한다.
- 단답형은 매칭된 키워드와 누락된 키워드를 보여주되, 키워드 매칭이 최종 의미 채점이 아님을 검토 단계에서 구분한다.

### 진행과 통계

MVP 통계:

- 문제 번호 / 전체 문제 수
- 이번 세션 정답률
- 맞힌 문제 수 / 틀린 문제 수
- 필터 적용 시 남은 문제 수

확장 통계:

- 문제별 누적 정오답 수
- 태그/단원별 약점
- 마지막 풀이일과 due date
- 오답노트/북마크 목록

누적 통계는 저장소 설계가 먼저 필요하다.

### 키보드 접근성

모든 인터랙션은 키보드로 가능해야 한다. 단축키를 추가한다면 WCAG 2.2의 keyboard 관련 기준을 고려한다.

- 보기 선택: 숫자키 또는 라디오 버튼 탭 이동.
- 제출/다음: Enter 또는 명확한 버튼 포커스.
- 단답형 입력 중에는 숫자/문자 단축키가 입력을 가로채지 않게 한다.
- 단일 문자 단축키는 끄거나 재매핑하거나 특정 포커스 상태에서만 활성화할 수 있어야 한다.
- 채점 결과는 화면 가까이에 텍스트로 표시하고, 필요하면 `aria-live`로 알린다.

## 4. 정적 사이트 저장소 설계

GitHub Pages는 정적 파일을 제공한다. 서버 DB가 없으므로 학습 기록은 브라우저 저장소 또는 사용자의 파일 export/import로 처리해야 한다.

| 저장 대상 | 기본 설계 | 권고 |
|---|---|---|
| 문제은행 원본 | 파일/URL/직접 입력 JSON | 큰 JSON은 URL hash 직접 저장보다 파일/URL/카탈로그 방식 권장 |
| 세션 답안 | 메모리 또는 `sessionStorage` | 새로고침 후 복원이 필요하면 `sessionStorage` |
| 오답노트/북마크 | 브라우저 저장소 후보 | `localStorage` 또는 IndexedDB |
| 누적 풀이 이력 | 브라우저 저장소 후보 | IndexedDB 우선 검토. 소량이면 `localStorage` |
| 기기 간 이동 | 사용자 파일 기반 | JSON export/import |
| 계정/동기화 | 순수 정적 범위 밖 | BaaS 도입 시 별도 개인정보 검토 |

주의할 점:

- `localStorage`는 동기 API라 큰 데이터를 많이 쓰면 UI를 막을 수 있다.
- 브라우저 저장소는 사용자가 지우거나 시크릿 모드를 쓰면 사라진다.
- 기기 간 자동 동기화는 서버 없는 구조에서는 제공하기 어렵다.

## 5. MVP 우선순위

| 우선순위 | 기능 | 이유 |
|---:|---|---|
| 1 | 세션 풀이 UX: 제출 후 피드백, 해설, 진행 표시 | 기본 풀이 루프의 품질을 좌우한다. |
| 2 | 오답 다시 풀기 | 인출연습과 직접 연결된다. |
| 3 | 오답노트/북마크 영속 저장 | 학습자가 다시 볼 문제를 잃지 않게 한다. |
| 4 | 키보드 접근성 | 반복 풀이 속도와 접근성 모두에 영향이 크다. |
| 5 | export/import | 정적 사이트의 저장소 한계를 보완한다. |
| 6 | Leitner/SM-2 | 누적 이력이 생긴 뒤 간격반복을 도입한다. |
| 7 | FSRS | 충분한 리뷰 이력과 구현 여력이 있을 때 검토한다. |

## 6. 벤치마킹 메모

- Anki는 장기 기억을 위한 간격반복 도구에 가깝다. 강한 게임화보다 due 카드와 리뷰 통계를 중시한다.
- Quizlet류 학습 도구는 진행률, 반복 노출, 다양한 모드를 통해 단기 학습 몰입을 만든다.
- Khan Academy류 학습 UX는 즉각 피드백, 힌트, 숙달도 표시를 강조한다.
- `question-bank`는 시험 대비 문제은행 성격이므로, Anki식 장기 복습과 Quizlet/Khan식 즉시 피드백 사이의 절충이 적합하다.

벤치마킹은 UI 영감일 뿐, 핵심 기능의 근거는 인출연습, 피드백, 간격반복, 접근성 기준에서 가져와야 한다.

## 참고 자료

- GitHub Docs, [About GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/about-github-pages).
- MDN, [Web Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API).
- W3C, [WCAG 2.2](https://www.w3.org/TR/WCAG22/).
- W3C, [Understanding SC 2.1.1 Keyboard](https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html).
- W3C, [Understanding SC 2.1.4 Character Key Shortcuts](https://www.w3.org/WAI/WCAG22/Understanding/character-key-shortcuts.html).
- Anki Manual, [Deck options: FSRS](https://docs.ankiweb.net/deck-options.html#fsrs).
- SuperMemo, [The SM-2 algorithm](https://www.supermemo.com/en/blog/the-true-history-of-spaced-repetition).
- Washington University in St. Louis CTL, [Using retrieval practice to increase student learning](https://ctl.wustl.edu/resources/using-retrieval-practice-to-increase-student-learning/).
