# 문항 출제(Item Writing) 이론

검증일: 2026-06-28

```mermaid
mindmap
  root((문항 출제 이론))
    인지수준 설계
      개정 Bloom 6단계
      기억·이해·적용·분석·평가·창안
      객관식은 5단계까지
      행동동사로 목표 정렬
    선택지 설계
      그럴듯한 오답
      오개념 기반 distractor
      동질성·평행 구조
      매력도 5% 이상
      위 모두·없음 회피
    작성 규칙
      stem에 정보 집중
      cover-the-options 원칙
      절대어·모호어 금지
      부정문 남용 금지
      문법·길이 단서 제거
    사후 검증
      난이도 p-value
      변별도 point-biserial
      오답지 분석
      기능·비기능 distractor
    유형별 채점
      단답·서술형 루브릭
      키워드 매칭 한계
      의미 기반 채점
    품질 체크리스트
```

## 1. 개요와 권위 있는 기준

문항 출제는 단순히 질문을 만드는 작업이 아니라 측정 타당도와 공정성을 확보하는 설계 행위다. 미국에서 사실상 표준 역할을 하는 문헌은 두 가지다. 하나는 AERA, APA, NCME가 공동 발간하는 Standards for Educational and Psychological Testing으로, 타당도·공정성·신뢰도·문항 개발 전반의 원칙을 제시한다([NCME Testing Standards](https://ncme.org/resources/books/testing-standards/), [APA Standards](https://www.apa.org/science/programs/testing/standards)). 다른 하나는 NBME(National Board of Medical Examiners)의 Item-Writing Guide로, 객관식 한 정답형(one-best-answer) 문항의 실무 규칙을 구체적으로 정리한 자료다([NBME Item-Writing Guide](https://info.nbme.org/rs/552-QHC-046/images/NBME_Item-Writing-Guide.pdf)).

이 문서는 위 기준과 관련 연구를 토대로, question-bank 프로젝트에서 추출·생성된 문항의 품질을 판단할 때 쓸 수 있는 이론과 체크리스트를 정리한다.

## 2. 인지 수준 설계: 개정 Bloom's Taxonomy

개정 Bloom's taxonomy는 인지 과정을 기억(Remember), 이해(Understand), 적용(Apply), 분석(Analyze), 평가(Evaluate), 창안(Create)의 여섯 단계로 구분한다([Colorado College](https://www.coloradocollege.edu/other/assessment/how-to-assess-learning/learning-outcomes/blooms-revised-taxonomy.html), [Assessment Systems](https://assess.com/blooms-taxonomy-cognitive-levels-assessment/)). 낮은 단계는 사전 지식과 이해를 점검하거나 내용을 복습·요약하는 데 적합하고, 높은 단계는 비판적 사고와 문제 해결을 유도한다([eLearning Industry](https://elearningindustry.com/how-to-write-multiple-choice-questions-based-on-revised-bloom-s-taxonomy)).

문항 설계에서 핵심은 측정하려는 학습 목표의 인지 수준과 문항의 인지 수준을 일치시키는 것이다. 각 단계마다 적절한 행동동사가 다르므로, 목표 진술의 동사가 곧 문항이 요구하는 인지 활동을 규정한다([Valamis](https://www.valamis.com/hub/blooms-taxonomy)).

| 인지 단계 | 대표 동사 | 문항 구현 방식 |
|---|---|---|
| 기억 | 정의하다, 나열하다, 식별하다 | 용어·사실·정의를 직접 회상하게 하는 단답·재인 문항 |
| 이해 | 설명하다, 요약하다, 분류하다 | 개념을 다른 말로 바꾸거나 예시를 고르게 하는 문항 |
| 적용 | 계산하다, 적용하다, 사용하다 | 새로운 상황·데이터에 규칙·절차를 써서 답을 구하는 문항 |
| 분석 | 비교하다, 구분하다, 추론하다 | 사례·자료를 제시하고 원인·관계·구성요소를 파악하게 하는 문항 |
| 평가 | 판단하다, 비판하다, 정당화하다 | 기준에 비추어 선택지의 적절성을 판단하게 하는 문항 |
| 창안 | 설계하다, 구성하다, 생성하다 | 새 산출물을 만들게 하는 과제(객관식으로는 구현 어려움) |

객관식은 기억부터 평가까지 다섯 단계는 측정할 수 있으나, 무에서 새 산출물을 만드는 창안 단계는 측정하기 어렵다는 점이 일관되게 지적된다([eLearning Industry](https://elearningindustry.com/how-to-write-multiple-choice-questions-based-on-revised-bloom-s-taxonomy)). 실무적으로 적용·분석 이상의 문항은 흔히 시나리오(임상 비네트, 데이터 표, 코드 조각 등)를 제시한 뒤 그 상황에 지식을 적용하도록 만든다. NBME가 권하는 "긴 stem, 짧은 선택지" 구조가 이 방식의 전형이다([Ben White](https://www.benwhite.com/medicine/how-to-write-and-maybe-understand-a-usmle-style-question/)).

다만 Bloom 분류를 문항에 적용하는 일은 평정자 간 일치가 낮을 수 있고 분류 가정 자체에 한계가 있다는 비판도 있으므로, 단계 라벨은 절대 기준이 아니라 설계 가이드로 다루는 편이 안전하다([CBE-Life Sciences Education / PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC9727608/)).

## 3. 선택지(오답지·distractor) 설계 원칙

좋은 오답지는 충분한 지식이 없는 응시자에게 그럴듯하게 보여야 한다. 즉 distractor의 품질은 매력도(attractiveness)로 평가되며, 잘 기능하는 오답지는 일정 비율 이상의 저성취 응시자를 끌어들인다. 통상 한 오답지는 응시자의 5% 이상을 끌어와야 기능하는 것으로 본다([Frontiers: Distractor Development](https://www.frontiersin.org/journals/psychology/articles/10.3389/fpsyg.2019.00825/full), [PMC: Functioning Distractors](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2713226/)).

설계 원칙은 다음과 같다.

- 오개념 기반 작성: 그럴듯한 오답을 만드는 가장 견고한 방법은 학습자가 실제로 저지르는 오개념과 흔한 실수를 활용하는 것이다. 학생 서술형 응답이나 오류 패턴에서 distractor 후보를 끌어내는 접근이 권장된다([Frontiers: Distractor Development](https://www.frontiersin.org/journals/psychology/articles/10.3389/fpsyg.2019.00825/full), [arXiv: Plausible Distractors](https://arxiv.org/html/2501.13125v2)).
- 동질성과 평행 구조: 선택지는 길이·문법·구체성·범주가 서로 비슷해야 한다. 정답만 길거나 정교하면 단서가 된다([Ben White](https://www.benwhite.com/medicine/how-to-write-and-maybe-understand-a-usmle-style-question/)).
- 단서 제거: 정답이 stem의 단어를 반복하거나, 문법적으로 stem과만 호응하거나, 절대어("항상", "절대")를 담으면 test-wise한 응시자가 내용 지식 없이 답을 골라낸다([PMC: Item-Writing Flaws](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10711986/)).
- "위 모두/위 없음" 주의: none of the above, all of the above 같은 선택지는 부분 지식만으로 정답·오답을 가려낼 수 있게 해 변별을 왜곡하므로 피하는 것이 권장된다([Ben White](https://www.benwhite.com/medicine/how-to-write-and-maybe-understand-a-usmle-style-question/)).
- 선택지 배열: 가장 매력적인 오답의 위치와 정답과의 거리(배열상 인접성)가 응답 행동에 영향을 준다는 연구가 있다. 정답 위치는 무작위화하되, 수치형은 크기순 정렬 등 일관된 규칙을 쓰는 편이 좋다([Frontiers: Position of Distractors](https://www.frontiersin.org/journals/education/articles/10.3389/feduc.2021.731763/full)).

오답지 수에 관해서는, 기능하지 않는 오답지를 억지로 채우기보다 그럴듯한 오답 2~3개로 충분한 경우가 많다는 점을 기억할 만하다. 비기능 distractor는 실질적으로 문항을 쉽게 만든다([PMC: Functioning Distractors](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2713226/)).

## 4. 문항 작성 모범 규칙과 흔한 오류

NBME는 기술적 결함(technical item flaws)을 두 부류로 나눈다. 하나는 testwiseness 단서로, 내용 지식 없이도 정답을 집어낼 수 있게 하는 결함이다. 다른 하나는 irrelevant difficulty로, 측정하려는 능력과 무관한 이유로 문항을 어렵게 만드는 결함이다([NBME Item-Writing Guide](https://www.nbme.org/sites/default/files/2021-02/NBME_Item%20Writing%20Guide_R_6.pdf), [aamc/AMSER 요약본](https://aarad.memberclicks.net/assets/Alliances/AMSER/Educator_Resources/Student_Evaluation/2003-item-writing-guidelines-NBME-short-format.pdf)).

핵심 설계 원칙은 cover-the-options 규칙이다. 잘 만든 문항은 선택지를 가린 상태에서도 stem만 읽고 답할 수 있어야 한다. 이는 stem에 필요한 정보가 모두 들어 있고 질문이 명확함을 보증한다([Ben White](https://www.benwhite.com/medicine/how-to-write-and-maybe-understand-a-usmle-style-question/)).

### Do (권장)

- 사소한 사실보다 중요한 개념과 지식의 적용에 초점을 둔다([PMC: Dental Faculty Flaws](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7482711/)).
- 정보를 stem에 집중시키고 선택지는 짧고 평행하게 둔다([Ben White](https://www.benwhite.com/medicine/how-to-write-and-maybe-understand-a-usmle-style-question/)).
- stem은 완결된 질문으로 끝낸다(예: "가장 가능성 높은 진단은?").
- 선택지의 길이·문법·범주를 동질하게 맞춘다.
- 정답 위치를 무작위화한다.

### Don't (회피)

- 절대어(always, never, all)와 모호어(usually, often)를 선택지에 쓰지 않는다([NBME Item-Writing Guide](https://info.nbme.org/rs/552-QHC-046/images/NBME_Item-Writing-Guide.pdf)).
- 부정문(except, NOT)을 lead-in에 남용하지 않는다([PMC: Dental Faculty Flaws](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7482711/)).
- 정답을 체계적으로 더 길게 만들지 않는다.
- stem의 단어를 정답에서 반복하지 않는다(문법·어휘 단서).
- none/all of the above를 사용하지 않는다.
- 중의적 표현과 일부러 헷갈리게 하는 red herring을 넣지 않는다.

이러한 결함은 단순한 미관 문제가 아니다. 특정 유형의 결함은 문항 난이도와 변별도를 실제로 왜곡해 측정의 질을 떨어뜨린다는 실증 연구가 있다([PMC: Impact of Item-Writing Flaws](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10711986/), [PMC: Detecting Flawed MCQs](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12805726/)).

## 5. 문항 분석(item analysis) 지표

문항은 출제 후 응답 데이터로 검증한다. 핵심 지표는 난이도, 변별도, 오답지 기능이다.

### 난이도(p-value)

p-value는 해당 문항을 맞힌 응시자 비율이다. 값이 높을수록 쉬운 문항이고 낮을수록 어려운 문항이다([BYU Item Analysis](https://open.byu.edu/Assessment_Basics/item_analsyis), [Marshall: Point-Biserial](https://jcesom.marshall.edu/media/24104/Item-Stats-Point-Biserial.pdf)). 적정 범위는 평가 목적에 따라 다르다. 규준참조(NRT)에서는 변별을 극대화하기 위해 0.4~0.6 부근 문항이 많고, 준거참조(CRT)에서는 숙달 확인이 목적이므로 0.9 이상 문항도 흔하다([Professional Testing](https://www.proftesting.com/test_topics/steps_9.php)).

### 변별도(discrimination, point-biserial)

변별도는 문항이 고성취자와 저성취자를 얼마나 잘 가르는지를 나타낸다. 가장 널리 쓰는 지표는 point-biserial 상관으로, 개별 문항 정답 여부와 총점 사이의 상관이다([Marshall: Point-Biserial](https://jcesom.marshall.edu/media/24104/Item-Stats-Point-Biserial.pdf)). 일반적 해석은 다음과 같다.

| 변별도(D 또는 point-biserial) | 해석 |
|---|---|
| 음수 | 오채점·오개념 의심. 즉시 검토 대상 |
| 0.0 ~ 0.1 | 약함(아주 쉽거나 어려운 문항에서는 용인) |
| 0.1 ~ 0.3 | 보통, 수용 가능 |
| 0.3 이상 | 양호 |

(출처: [Professional Testing](https://www.proftesting.com/test_topics/steps_9.php))

중요한 상호작용이 있다. p-value가 극단적으로 높거나 낮으면(아주 쉽거나 아주 어려우면) 변별도가 구조적으로 낮아진다. 모두가 맞히거나 모두가 틀리는 문항은 응시자를 가를 수 없기 때문이다([BYU Item Analysis](https://open.byu.edu/Assessment_Basics/item_analsyis)). 따라서 변별도는 항상 난이도와 함께 해석해야 한다.

### 오답지 분석(distractor analysis)

오답지 분석은 각 오답지가 실제로 기능하는지를 본다([Assessment Systems: Distractor Analysis](https://assess.com/distractor-analysis-test-items/)). 점검 포인트는 다음과 같다([Professional Testing](https://www.proftesting.com/test_topics/steps_9.php)).

- 선택 비율: 어떤 오답지도 거의 선택되지 않으면 비기능 distractor이며 문항을 인위적으로 쉽게 만든다(통상 5% 미만이면 의심).
- 오답지 변별: 정답은 point-biserial이 양수여야 하고, 오답지는 음수여야 정상이다. 어떤 오답지가 양의 변별을 보이면 그 오답지가 부분 정답이거나 정답이 모호하다는 신호다.
- 오채점 신호: 특정 오답지의 선택률이 정답률보다 높으면 오채점(mis-key)이나 복수 정답을 의심한다.

이런 사후 지표는 결함 문항을 자동으로 선별하는 데 활용된다. 난이도와 변별도 지표만으로도 결함 있는 문항을 상당히 식별할 수 있다는 연구가 있다([PMC: Detecting Flawed MCQs](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12805726/), [PMC: Distractor Efficiency vs Difficulty](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11040895/)).

## 6. 단답형·서술형 채점과 키워드 자동 채점 유의점

구성형 문항(단답형·서술형)은 회상과 산출을 요구하므로 단서 노출이 적고 추측 효과가 작다는 장점이 있으나, 채점의 신뢰도 확보가 과제다.

채점의 기본은 명시적 루브릭이다. 루브릭은 무엇을 어떤 근거로 평가할지를 구조화해 채점자 주관과 응답 다양성으로 인한 편차를 줄이고, 채점을 투명하고 재현 가능하게 만든다([Emergent Mind: Rubric-Based Scoring](https://www.emergentmind.com/topics/rubric-based-automated-scoring), [Cornell CTI: Using rubrics](https://teaching.cornell.edu/teaching-resources/assessing-student-learning/using-rubrics)).

자동 채점, 특히 키워드 매칭 방식에는 분명한 한계가 있다.

- 단순 키워드 매칭은 내용·일관성·언어 사용을 종합적으로 평가하지 못하고 표면적 일치에 의존한다([arXiv: One-shot ASAG](https://arxiv.org/pdf/2305.18638)).
- 같은 점수대 응답이라도 표현(의미)이 제각각이라 키워드 목록으로는 정답 변형을 놓치기 쉽다([PMC: ASAG as Tool](https://pmc.ncbi.nlm.nih.gov/articles/PMC7334737/)).
- 자동 채점은 루브릭에 근거한 의미 의존적 판단과 정렬되어야 신뢰도와 공정성을 확보한다. 표현(wording) 차이에 약하다는 점이 반복 보고된다([arXiv: Autoscoring Meta-analysis](https://arxiv.org/pdf/2603.04820)).

실무 권고는 자동 채점을 단독 판정자가 아니라 인간 채점의 보조로 쓰는 것이다. 자동 모델은 채점자 간 신뢰도가 낮은 응답이나 재검토가 필요한 응답을 골라내는 데 효과적이다([PMC: ASAG as Tool](https://pmc.ncbi.nlm.nih.gov/articles/PMC7334737/)).

이 프로젝트에 적용하면, 단답형 자동 채점은 정답의 동의어·표기 변형·대소문자·공백·순서를 허용하는 정규화 규칙을 두고, 부분 점수가 필요한 서술형은 키워드 단독 채점 대신 의미 기반 판정이나 인간 검토를 병행하는 설계가 바람직하다.

## 7. 문항 품질 체크리스트

추출·생성된 문항을 자동 또는 수동으로 검증할 때 쓰는 항목이다. 각 항목은 통과/실패로 판정한다.

AI가 추출·생성한 문항에는 이 체크리스트를 더 엄격히 적용한다. 자동 생성 문항은 겉보기 문장이 자연스러워도 단일정답성, 근거 충실성, 오답지 동질성, 정답 위치 단서가 쉽게 깨질 수 있다. 따라서 체크리스트 통과 전까지는 "검토 완료 문항"이 아니라 "후보 문항"으로 본다.

### A. 내용·정합성

- [ ] 측정하려는 학습 목표가 명확하고, 문항의 인지 수준(기억~평가)이 그 목표와 일치한다.
- [ ] 사소한 암기가 아니라 중요한 개념을 다룬다.
- [ ] 정답이 정확히 하나이며 명백히 옳다(복수 정답·정답 부재가 없다).
- [ ] stem만 읽고도 무엇을 묻는지 알 수 있다(cover-the-options).

### B. stem(문두)

- [ ] 필요한 정보가 stem에 모두 들어 있고 군더더기가 없다.
- [ ] 완결된 질문 또는 명확한 빈칸으로 끝난다.
- [ ] 부정문(NOT, except)을 쓰지 않거나, 부득이하면 강조 표시한다.
- [ ] 중의적 표현·red herring이 없다.

### C. 선택지·오답지

- [ ] 선택지 길이·문법·구체성·범주가 동질하다(정답만 길지 않다).
- [ ] 오답지가 오개념·흔한 실수에 기반해 그럴듯하다.
- [ ] 절대어(항상/절대/모두)와 모호어(보통/자주)가 없다.
- [ ] none of the above / all of the above를 쓰지 않는다.
- [ ] 정답이 stem의 단어를 반복하지 않는다(문법·어휘 단서 없음).
- [ ] 정답 위치가 무작위화되어 있고, 수치형은 일관된 순서로 정렬되어 있다.

### D. 사후 검증(응답 데이터 확보 시)

- [ ] 난이도 p-value가 평가 목적 범위 안에 있다(NRT 0.4~0.6 권장, CRT는 더 높음).
- [ ] 변별도(point-biserial)가 양수이며 가급적 0.3 이상이다. 음수면 즉시 검토한다.
- [ ] 각 오답지가 5% 이상 선택된다(비기능 distractor 점검).
- [ ] 정답의 point-biserial은 양수, 오답지는 음수다. 어긋나면 오채점·모호성을 의심한다.

### E. 단답형·서술형 추가 항목

- [ ] 정답 판정 루브릭(정답·동의어·표기 변형 허용 범위)이 명시되어 있다.
- [ ] 자동 채점 시 정규화(대소문자·공백·순서·동의어) 규칙이 있다.
- [ ] 부분 점수가 필요한 서술형은 키워드 단독 채점에 의존하지 않고 의미 기반 판정 또는 인간 검토를 병행한다.

## 참고 자료

- [NBME Item-Writing Guide: Constructing Written Test Questions](https://info.nbme.org/rs/552-QHC-046/images/NBME_Item-Writing-Guide.pdf)
- [NBME Item-Writing Guidelines (AMSER short-format 요약본)](https://aarad.memberclicks.net/assets/Alliances/AMSER/Educator_Resources/Student_Evaluation/2003-item-writing-guidelines-NBME-short-format.pdf)
- [Checklist for Writing Multiple-Choice Items (Univ. of Florida)](https://cpe.pharmacy.ufl.edu/wordpress/files/2022/09/Checklist-for-Writing-MCQs.pdf)
- [Standards for Educational and Psychological Testing (NCME)](https://ncme.org/resources/books/testing-standards/)
- [The Standards for Educational and Psychological Testing (APA)](https://www.apa.org/science/programs/testing/standards)
- [How to Write a USMLE-style Question (Ben White)](https://www.benwhite.com/medicine/how-to-write-and-maybe-understand-a-usmle-style-question/)
- [How To Write MCQs Based On Revised Bloom's Taxonomy (eLearning Industry)](https://elearningindustry.com/how-to-write-multiple-choice-questions-based-on-revised-bloom-s-taxonomy)
- [Bloom's Revised Taxonomy (Colorado College)](https://www.coloradocollege.edu/other/assessment/how-to-assess-learning/learning-outcomes/blooms-revised-taxonomy.html)
- [Bloom's Taxonomy Cognitive Levels in Assessment (Assessment Systems)](https://assess.com/blooms-taxonomy-cognitive-levels-assessment/)
- [Bloom's Taxonomy Explained (Valamis)](https://www.valamis.com/hub/blooms-taxonomy)
- [Probing Internal Assumptions of the Revised Bloom's Taxonomy (PMC)](https://pmc.ncbi.nlm.nih.gov/articles/PMC9727608/)
- [Multiple-Choice Item Distractor Development Using Topic Modeling (Frontiers)](https://www.frontiersin.org/journals/psychology/articles/10.3389/fpsyg.2019.00825/full)
- [The Position of Distractors in Multiple-Choice Test Items (Frontiers)](https://www.frontiersin.org/journals/education/articles/10.3389/feduc.2021.731763/full)
- [Generating Plausible Distractors via Student Choice Prediction (arXiv)](https://arxiv.org/html/2501.13125v2)
- [Assessment of Functioning and Non-functioning Distractors (PMC)](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2713226/)
- [Knowledge of Dental Faculty on MCQ Item-Writing Flaws (PMC)](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7482711/)
- [Impact of Specific Item-Writing Flaws on Performance and Psychometrics (PMC)](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10711986/)
- [Detection of Flawed MCQs Using Difficulty and Discrimination Indices (PMC)](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12805726/)
- [Distractor Analysis for Test Items (Assessment Systems)](https://assess.com/distractor-analysis-test-items/)
- [Impact of Distractor Efficiency on Difficulty and Discrimination (PMC)](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11040895/)
- [Preliminary Item Statistics Using Point-Biserial and P-values (Marshall)](https://jcesom.marshall.edu/media/24104/Item-Stats-Point-Biserial.pdf)
- [Item Statistics and Analysis (BYU Open)](https://open.byu.edu/Assessment_Basics/item_analsyis)
- [Steps in Item Analysis (Professional Testing)](https://www.proftesting.com/test_topics/steps_9.php)
- [Exploring Automatic Short Answer Grading as a Tool to Assist Human Rating (PMC)](https://pmc.ncbi.nlm.nih.gov/articles/PMC7334737/)
- [Rubric-Based Automated Scoring (Emergent Mind)](https://www.emergentmind.com/topics/rubric-based-automated-scoring)
- [Using rubrics (Cornell Center for Teaching Innovation)](https://teaching.cornell.edu/teaching-resources/assessing-student-learning/using-rubrics)
- [Short Answer Grading Using One-shot Prompting and Text Similarity (arXiv)](https://arxiv.org/pdf/2305.18638)
