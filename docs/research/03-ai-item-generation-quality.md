# AI(LLM) 자동 문항 생성(AQG)의 품질과 신뢰성

검증일: 2026-06-28

```mermaid
flowchart TD
    subgraph INPUT[입력 근거]
        SRC[강의자료/교재 원문]
    end

    subgraph GEN[생성 단계]
        CHUNK[근거 청크 선택<br/>grounded/RAG]
        DRAFT[문항 초안 생성<br/>few-shot + 제약 프롬프트]
        CITE[정답 근거 인용 강제<br/>출처 span 명시]
        DIST[오답지 생성<br/>그럴듯하지만 명백히 오답]
        CHUNK --> DRAFT --> CITE --> DIST
    end

    subgraph VERIFY[자동 검증 단계]
        FAITH[근거 충실성<br/>정답이 인용 span에서 검증되나?]
        ANSW[답변가능성<br/>QA 모델이 근거만으로 정답 도출?]
        DISTV[오답지 타당성<br/>중복정답/명백오답/매력도]
        DEDUP[중복·유사 문항 제거<br/>임베딩 유사도]
        JUDGE[LLM-as-a-judge<br/>난이도·명료성·편향 채점]
    end

    subgraph LOOP[교정 루프]
        REFINE[자기비판→수정→재생성<br/>SRefine/CoVe]
    end

    HUMAN[사람 검수<br/>표시된 문항 우선 검토]
    BANK[(문제은행 채택)]

    SRC --> CHUNK
    DIST --> FAITH
    FAITH --> ANSW --> DISTV --> DEDUP --> JUDGE
    JUDGE -->|불합격| REFINE --> DRAFT
    JUDGE -->|합격| HUMAN --> BANK
    FAITH -.근거 불일치.-> REFINE
```

## 1. 배경과 범위

자동 문항 생성(Automatic Question Generation, AQG)은 오랫동안 규칙·자질 기반, 그리고 신경망 seq2seq 방식으로 연구되어 왔으나, 대형언어모델(LLM)의 등장으로 생성 자체의 진입 장벽이 급격히 낮아졌다. 동시에 환각된 사실, 일관성 없는 해설, 표면적인 오답지 같은 새로운 실패 양상이 부각되었다([Distractor Generation 서베이, Alhazmi et al., EMNLP 2024](https://aclanthology.org/2024.emnlp-main.799/)). 따라서 현재 연구의 무게중심은 "생성할 수 있는가"에서 "신뢰할 만한 품질을 어떻게 보장하는가"로 이동했다.

이 문서는 question-bank의 생성 모드(강의자료 근거로 새 객관식 문항을 저작)에 적용할 수 있도록, 2023~2026년 연구를 중심으로 (1) 생성 기법, (2) 근거 기반·환각 방지, (3) 자동 품질 평가, (4) 오답지 생성·평가, (5) 실패 사례, (6) 적용 가능한 생성→검증 파이프라인을 정리한다. arXiv 선공개 논문은 빠른 동향 파악에는 유용하지만, 제품 결론으로 옮길 때는 자체 샘플 검증과 사람 검토를 함께 둔다.

## 2. LLM 기반 문항 생성의 대표 기법

연구·실무에서 반복적으로 등장하는 세 갈래는 다음과 같다.

근거 문서 기반 생성(grounded generation / RAG). 모델의 파라미터 기억이 아니라 제공된 원문(교재 단락, 강의 슬라이드, 영상 전사 구간)에서만 문항과 정답을 끌어내도록 한다. 교육 맥락에서 RAG는 검색의 사실 신뢰성과 LLM의 표현 유연성을 결합하는 기본 전략으로 자리잡았으며, 응답이 검색된 문서에 포함되는지를 뜻하는 groundedness와 그것이 질문에 제대로 답하는지를 뜻하는 faithfulness를 구분해 다룬다([Math QA에서의 groundedness/faithfulness 트레이드오프, Levonian et al., 2023, arXiv:2310.03184](https://arxiv.org/abs/2310.03184)).

few-shot 프롬프팅. 원하는 형식·난이도·문체의 예시 문항 몇 개를 프롬프트에 넣어 출력 분포를 유도한다. 대학 학칙을 근거로 한 MCQ 생성·평가 연구는 프롬프트 엔지니어링과 검토 단계를 결합해 잘 정형화된 문항을 만드는 접근을 보고한다([Automatic MCQ Generation and Evaluation, COLING 2025](https://aclanthology.org/2025.coling-main.154/)).

제약 기반 생성(constrained generation). 출력 스키마(JSON), 보기 개수, 정답 위치 무작위화, "정답 근거 span을 반드시 인용", "원문에 없는 사실 금지" 같은 제약을 명시한다. 작은 모델로 생성한 뒤 별도 검증 단계를 강제하는 generate-then-validate 류 접근도 같은 철학에 속한다([Generate-Then-Validate, 2025, arXiv:2512.10110](https://arxiv.org/html/2512.10110)).

최근에는 단일 패스 생성보다, 생성 직후 자기비판·수정·비교 피드백을 반복하는 반복 정제(iterative refinement)가 품질을 크게 끌어올린다는 보고가 많다. MCQG-SRefine은 의학 시험 문항 생성에서 자기비판→수정→비교 피드백 루프로 단발 생성 대비 오류와 비일관성을 줄였다([MCQG-SRefine, Yao et al., 2024, arXiv:2410.13191](https://arxiv.org/abs/2410.13191)).

## 3. 환각 방지와 근거 기반(grounding)

핵심 구분은 사실성 환각(모델 내부 지식이 현실과 어긋남)과 충실성 환각(제공된 근거에 없는 내용을 생성함)이다([A Survey on Hallucination in LLMs, Huang et al., 2023, arXiv:2311.05232](https://arxiv.org/abs/2311.05232)). 문제은행 생성에서 가장 위험한 것은 후자다. 원문에 근거가 없는 정답을 만들면 채점 기준 자체가 무너지기 때문이다.

근거를 강제하는 실무 기법은 다음과 같다.

출처 인용 강제. 정답과 각 보기에 대해 근거가 되는 원문 span(문장·줄 번호)을 함께 출력하게 한다. 다만 인용을 붙였다고 충실한 것은 아니다. grounded generation에서 인용의 최대 57%가 사후 합리화(post-rationalization), 즉 답을 먼저 정하고 근거를 끼워 맞춘 것이라는 분석이 있다([Correctness is not Faithfulness in RAG Attributions, 2024, arXiv:2412.18004](https://arxiv.org/abs/2412.18004)). 따라서 인용은 검증의 출발점일 뿐, 인용 span이 실제로 정답을 함의하는지 별도 확인이 필요하다.

검색 기반 격리(RAG). 생성 컨텍스트를 해당 단원의 원문으로 한정하면 모델이 외부 지식으로 표류할 여지를 줄인다. 그럼에도 관련 근거가 주어져도 모델이 비근거 정보나 모순을 끼워 넣는 일이 잦아([Benchmarking LLM Faithfulness in RAG, 2025, arXiv:2505.04847](https://arxiv.org/abs/2505.04847)), 격리만으로는 충분하지 않다.

자기검증(self-verification)과 검증 연쇄. Chain-of-Verification(CoVe)은 초안 생성 후 자기 주장을 검증하는 질문을 만들고 그에 답해 오류·환각을 잡아 수정본을 합성한다([CoVe, Dhuliawala et al., 2023, arXiv:2309.11495](https://arxiv.org/abs/2309.11495)). 정답의 강건성은 self-consistency(다수의 추론 경로를 샘플링해 다수결)로 점검할 수 있다([Self-Consistency, Wang et al., 2022, arXiv:2203.11171](https://arxiv.org/abs/2203.11171)). 문항 생성에 적용하면, 같은 문항을 여러 번 풀려 정답이 흔들리면 모호하거나 근거 부족 문항으로 의심할 수 있다.

## 4. 생성 문항 품질의 자동 평가

자동 평가는 사람 검수 부하를 줄이는 1차 필터다. 주요 축은 다음과 같다.

답변가능성(answerability)과 참조 불요 평가. RQUGE는 참조 질문 없이, QA 모듈이 근거와 후보 질문으로 정답 span을 복원하고 그 의미 유사도로 질문 품질을 채점한다. BLEU·ROUGE 같은 어휘 중첩 지표보다 사람 판단과 상관이 높고 적대적 변형에 강건하다([RQUGE, Mohammadshahi et al., ACL 2023, arXiv:2211.01482](https://arxiv.org/abs/2211.01482)). 생성 문항이 "근거만으로 풀리는가"를 자동 점검하는 데 직접 쓸 수 있다.

근거 충실성(faithfulness) 측정. RAGAS는 faithfulness(답이 근거에 의해 뒷받침되는 정도), context relevance(근거-질문 정합), answer relevance(답-질문 정합)를 자동 산출한다([RAGAS, Es et al., 2023, arXiv:2309.15217](https://arxiv.org/abs/2309.15217)). 생성된 정답·해설이 인용 근거에서 실제로 도출되는지 점수화하는 데 적용 가능하다.

LLM-as-a-judge. LLM으로 다른 LLM의 출력을 채점하는 패러다임으로, 사람 평가의 확장성·비용 한계를 보완한다. 다만 길이 선호, 위치(첫 보기) 선호, 동일 계열 모델 선호 같은 체계적 편향이 알려져 있어 보정이 필요하다([Judging LLM-as-a-Judge / MT-Bench, Zheng et al., 2023, arXiv:2306.05685](https://arxiv.org/abs/2306.05685); [LLMs-as-Judges 서베이, 2024, arXiv:2412.05579](https://arxiv.org/abs/2412.05579)). 신뢰도 확보를 위해 동일 입력에 대한 자기일관성(반복 채점 안정성)을 함께 보는 것이 권고된다. 평가 항목은 보통 정답 정확성, 명료성/모호성, 난이도, 학습목표 정합, 편향 여부로 구성한다.

중복·유사 문항 제거. 문장 임베딩 유사도로 근접 중복(near-duplicate)을 걸러 다양성을 확보한다. 한편 객관식 평가 자체가 위치 편향과 후보 집합의 표면적 단서(shortcut)에 취약하다는 점은 평가 설계 시 함께 고려해야 한다([Multiple-Choice Questions are Efficient and Robust LLM Evaluators, 2024, arXiv:2405.11966](https://arxiv.org/abs/2405.11966)).

## 5. 좋은 오답지(distractor) 생성과 평가

오답지는 객관식 품질을 좌우하는 핵심이다. 서베이는 규칙 기반→자질 기반→신경망 seq2seq→사전학습/LLM 기반으로의 흐름과, 평가가 어휘 중첩에서 그럴듯함(plausibility)·기능성 중심으로 옮겨가는 경향을 정리한다([Distractor Generation 서베이, EMNLP 2024](https://aclanthology.org/2024.emnlp-main.799/)). 대표 데이터셋으로는 빈칸형의 CLOTH, 과학 MCQ의 SciQ 등이 쓰인다.

기법 측면에서, 정답 span을 마스킹해 후보를 채워 넣는 방식(DisGeM, [2024, arXiv:2409.18263](https://arxiv.org/abs/2409.18263)), 학생의 오답 선택을 예측해 실제로 잘 고르게 되는 매력적 오답을 만드는 방식([Plausible Distractors via Student Choice Prediction, 2025, arXiv:2501.13125](https://arxiv.org/abs/2501.13125)), 수학 MCQ에서 흔한 오개념·계산오류 패턴에 일관되게 정렬된 오답을 만드는 방식(LookAlike, [2025, arXiv:2505.01903](https://arxiv.org/abs/2505.01903)) 등이 보고된다.

좋은 오답지의 평가 기준은 대체로 다음을 본다. 그럴듯함(틀렸지만 표면적으로 정답처럼 보임), 비정답성(정답과 동시에 옳을 수 없음, 즉 복수 정답 방지), 변별/매력도(능력 낮은 응시자가 더 자주 고름), 정답과의 구분 가능성(전문가에게는 명백히 오답). 자동 측정으로는 위 student-choice 예측 기반 매력도 추정, 그리고 사람 평가로는 gold 오답지 대비 선택률·품질 평정이 쓰인다.

## 6. 실패 사례와 한계

생성 문항에서 반복적으로 보고되는 실패는 다음과 같다.

정답 오류·복수 정답. 의학 시험 문항을 생성·검토한 연구들은 LLM이 유효한 문항을 만들 수 있음을 보이면서도, 검증 없이 쓰면 위험함을 지적한다([의학 시험 LLM 생성 체계적 리뷰, Artsi et al., 2024, PMC10981304](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10981304/)). 사람이 출제한 문항조차 복수 정답이 흔한 결함이라는 보고도 있어(6년간 14,238문항 중 결함 보정 사유의 약 47%가 복수 정답, [PMC12805726](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12805726/)), 자동 생성에서는 더 엄격한 단일정답 검증이 필요하다.

모호성·풀 수 없는 문항. 라벨 오류, 복수 정답, 모호성, 맥락 누락, 문법 오류로 인해 답할 수 없는 문항이 생성되곤 한다([Generate-Then-Validate, arXiv:2512.10110](https://arxiv.org/html/2512.10110)).

표면적·사소한 문항. 단순 암기·표층 매칭만 요구하는 저난도 문항으로 치우치는 경향. RQUGE류 답변가능성과 별도로 난이도·인지수준(예: Bloom 분류) 점검이 필요하다.

근거 없는 정답과 사후 합리화. 앞서 본 대로 인용을 달아도 상당수가 답을 먼저 정하고 근거를 끼워 맞춘 것이다([Correctness is not Faithfulness, arXiv:2412.18004](https://arxiv.org/abs/2412.18004)).

평가·생성의 편향. 객관식은 위치 편향과 보기 집합의 표면 단서에 취약하며, 모델이 추론 없이 단서를 악용할 수 있다([Which of These Best Describes Multiple Choice Evaluation with LLMs?, Balepur et al., 2025, arXiv:2502.14127](https://arxiv.org/abs/2502.14127)). LLM-as-a-judge의 길이·위치·자기계열 선호 편향도 품질 게이트를 왜곡할 수 있다([arXiv:2306.05685](https://arxiv.org/abs/2306.05685)).

## 7. 이 프로젝트에 권고하는 생성→검증 파이프라인

question-bank는 로컬 CLI와 클라우드 API를 모두 선택지로 두며, 사람 검수를 결합할 수 있으므로 자동화로 후보를 거르고 사람은 "표시된 위험 문항"에 집중하는 구조가 현실적이다. 상단 다이어그램을 단계별로 풀면 다음과 같다.

근거 격리 생성. 한 번에 단원/슬라이드 단위의 원문 청크만 컨텍스트로 주고, 그 안에서만 문항·정답·오답지를 만들게 한다(grounded). 출력은 JSON 스키마로 고정하고, 각 정답·오답에 근거 span(원문 인용 또는 줄 번호)을 필수로 요구한다(제약 기반 + 인용 강제).

자동 검증 게이트(불합격 시 교정 루프).
- 근거 충실성: 정답이 인용 span에서 실제로 도출되는지 별도 LLM/NLI로 판정(인용≠충실성 문제 차단, RAGAS faithfulness 개념 적용).
- 답변가능성: 근거 span만 주고 QA 모델이 정답을 복원하는지 확인. RQUGE 식 점검으로 "근거만으로 풀리는가"를 자동 필터.
- 단일정답 검증: 각 오답지가 동시에 옳지 않은지(복수 정답 방지) 확인. 정답을 가린 채 모델에게 "옳은 보기 모두 고르기"를 시켜 1개만 나오는지 본다.
- 오답지 타당성: 명백 오답이면서 표면적으로 그럴듯한지 채점, 정답과 사실상 동의어/포함관계인 보기 제거.
- 중복 제거: 문장 임베딩 유사도로 기존 문항·신규 후보 간 근접 중복 제거.
- 심사: LLM-as-a-judge로 명료성·난이도·인지수준·편향을 채점하되, 반복 채점 자기일관성과 정답 위치 무작위화로 편향을 완화.

교정 루프. 게이트 불합격 문항은 SRefine/CoVe 식으로 자기비판→수정→재생성을 1~2회 반복. 반복해도 통과 못 하면 폐기한다.

사람 검수 우선순위화. 통과 문항만 사람에게 넘기되, 검증기가 단 신뢰도·플래그(예: 충실성 낮음, 답변가능성 경계값, 오답지 약함)를 함께 제시해 검토 시간을 위험 문항에 집중시킨다. 최종 채택만 문제은행에 반영한다.

운영 권고. (1) 정답 위치는 항상 무작위화해 위치 편향과 단서 누출을 막고, 문제은행 원본과 렌더링 결과가 모두 이 정책을 지키는지 별도 테스트로 확인한다. (2) 생성기와 평가기를 가능하면 다른 모델 계열로 두어 자기계열 선호 편향을 줄인다. (3) 모든 채택 문항에 근거 span을 메타데이터로 저장해 추후 검증·이의제기에 대비한다. (4) 자동 게이트는 사람을 대체하는 것이 아니라 사람의 검토 대상을 줄이고 우선순위를 매기는 장치로 한정한다.

## 참고 자료

- Distractor Generation in Multiple-Choice Tasks: A Survey of Methods, Datasets, and Evaluation (EMNLP 2024). https://aclanthology.org/2024.emnlp-main.799/ , arXiv:2402.01512 https://arxiv.org/abs/2402.01512
- MCQG-SRefine: Multiple Choice Question Generation and Evaluation with Iterative Self-Critique, Correction, and Comparison Feedback (2024). arXiv:2410.13191 https://arxiv.org/abs/2410.13191
- Automatic Multiple-Choice Question Generation and Evaluation Systems Based on LLM (COLING 2025). https://aclanthology.org/2025.coling-main.154/
- Generate-Then-Validate: A Novel Question Generation Approach Using Small Language Models (2025). arXiv:2512.10110 https://arxiv.org/html/2512.10110
- DisGeM: Distractor Generation for Multiple Choice Questions with Span Masking (2024). arXiv:2409.18263 https://arxiv.org/abs/2409.18263
- Generating Plausible Distractors for Multiple-Choice Questions via Student Choice Prediction (2025). arXiv:2501.13125 https://arxiv.org/abs/2501.13125
- LookAlike: Consistent Distractor Generation in Math MCQs (2025). arXiv:2505.01903 https://arxiv.org/abs/2505.01903
- RQUGE: Reference-Free Metric for Evaluating Question Generation by Answering the Question (ACL 2023 Findings). arXiv:2211.01482 https://arxiv.org/abs/2211.01482
- RAGAS: Automated Evaluation of Retrieval Augmented Generation (2023). arXiv:2309.15217 https://arxiv.org/abs/2309.15217
- A Survey on Hallucination in Large Language Models (2023). arXiv:2311.05232 https://arxiv.org/abs/2311.05232
- Chain-of-Verification Reduces Hallucination in Large Language Models (2023). arXiv:2309.11495 https://arxiv.org/abs/2309.11495
- Self-Consistency Improves Chain of Thought Reasoning in Language Models (2022). arXiv:2203.11171 https://arxiv.org/abs/2203.11171
- Correctness is not Faithfulness in RAG Attributions (2024). arXiv:2412.18004 https://arxiv.org/abs/2412.18004
- Benchmarking LLM Faithfulness in RAG with Evolving Leaderboards (2025). arXiv:2505.04847 https://arxiv.org/abs/2505.04847
- Retrieval-augmented Generation to Improve Math Question-Answering: Trade-offs Between Groundedness and Human Preference (2023). arXiv:2310.03184 https://arxiv.org/abs/2310.03184
- Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena (2023). arXiv:2306.05685 https://arxiv.org/abs/2306.05685
- LLMs-as-Judges: A Comprehensive Survey on LLM-based Evaluation Methods (2024). arXiv:2412.05579 https://arxiv.org/abs/2412.05579
- Which of These Best Describes Multiple Choice Evaluation with LLMs? A) Forced B) Flawed C) Fixable D) All of the Above (2025). arXiv:2502.14127 https://arxiv.org/abs/2502.14127
- Multiple-Choice Questions are Efficient and Robust LLM Evaluators (2024). arXiv:2405.11966 https://arxiv.org/abs/2405.11966
- Large language models for generating medical examinations: systematic review (2024). https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10981304/
- Detection of flawed multiple-choice questions in preclinical medical education using item difficulty and discrimination indices: a six-year analysis. https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12805726/
