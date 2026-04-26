# Audit Recipes

이 문서는 도메인 무관 audit 패턴 모음이다. Bio world model 시도에서 8개 sub-agent가 framework의 weakness를 일관되게 catch한 패턴들을 정리한 것.

각 recipe는 다른 도메인 (quant, IE 등)에서도 같은 형태로 적용 가능하다.

> **§0 PRIMACY**: 모든 audit 결과는 잠정. 한 audit 통과는 "이 시도로 falsify 안 됨" 까지만 의미. 다른 audit가 다음에 무너뜨릴 수 있음. RESEARCH_STANCE.md §0 참조.

---

## Recipe 1 — Self-Test Through Own Profiler (Meta self-evaluation)

**목적**: 우리 시스템이 *우리 자신의 산출물*을 어떻게 평가하나 시뮬레이션. 

**언제 쓰나**: paper draft 또는 결과 문서 만들기 전.

**방법**:
1. 우리 결과를 paper-style 문서로 압축 (abstract / methods / results / discussion)
2. 우리 자체 평가 도구 (paper inspector, audit framework, etc.)에 통과
3. tier / claims / validation block 어떻게 추출되는지 확인

**Decision**:
- emerging+ tier 안 나오면: paper 얘기 처음부터 다시
- claims가 negative/contesting 위주: positive framing 못 함
- validation block에 weakness 다수: 추가 evidence 누적 필요

**Critical caveat — meta-circularity**:
> 우리 framework도 LLM, profiler도 LLM이면 같은 모델의 self-affirmation일 가능성. 외부 reviewer (다른 LLM 또는 인간) cross-check 없이는 결과 자체 잠정.

**도메인 적용**:
- Quant: 우리 strategy auditor에 우리 strategy 통과 → leakage / overfit / friction omission 잡히나
- IE: 우리 simulator validator에 우리 policy 통과 → unrealistic assumption 잡히나
- Bio: paper inspector → tier emerging vs speculative 분리

---

## Recipe 2 — Bootstrap CI + Multiple-Testing Correction

**목적**: 모든 numerical claims에 통계 audit. 살아남는 게 무엇인가.

**방법**:
1. 모든 (ρ, p, n, mean, median 등) tuples inventory
2. Raw observations 가용한 것 → 95% bootstrap CI (n_resamples ≥ 10000)
3. 모든 p-values → Bonferroni (보수적) + Benjamini-Hochberg FDR (덜 보수적)
4. 표 정리: claim → original p → corrected p → 살아남음 여부

**Decision**:
- 67개 claims → 4개 survivor면 framework이 cherry-picked 또는 over-claimed
- Adversarial control 모두 nonsig (>0.05): 좋은 신호, framework이 자기 noise 인지
- Effect size CI가 zero straddle: 통계적 유의해도 practical signal 없음

**자주 노출되는 patterns**:
- 단일 ρ=+0.111 p=0.016처럼 보였는데 multi-testing 후 fail
- "OOD generalize" 주장이 within-family BH-q 통과 못 함
- Single-shot benchmark는 reproducibility 미보고

**도메인 적용**:
- Quant: 100개 strategy backtest → BH 후 survivor 수
- IE: 50개 policy simulation → CI 통과
- Bio: 67개 multi-oracle claims → 4개 survivor

---

## Recipe 3 — Module Ablation

**목적**: "module X가 contribution한다"는 claim에 대해, X 빼고 나머지로만 같은 결과 나오는지 확인.

**방법**:
1. Architecture document에 명시한 module X (KG, RAG, foundation model 등)
2. X 사용 코드 path 직접 grep + trace — 진짜 사용되는지 확인
3. X 빼고 baseline 만들어 같은 task 실행
4. X 추가의 marginal value 정량

**Decision**:
- X가 코드에 wired 안 됨: architecture document 거짓 → 즉시 정정
- X 추가의 effect 작음: paper에서 X를 main contribution claim 못 함
- X 추가가 *negative* effect: framework 재검토

**자주 노출되는 patterns**:
- "KG-grounded mechanism prior"가 실제론 KG 사용 안 함 (코드 trace로 확인 시)
- "RAG가 도움된다"는 canonical input에서 negative
- "Multi-modal" framework이 실제론 single-modal pipeline

**도메인 적용**:
- Quant: factor X가 진짜 contribution? → 빼고 backtest
- IE: queue heuristic Y가 진짜 contribution? → uniform random과 비교
- Bio: KG가 cascade에 contribute? → KG-explicit vs KG-ablated

---

## Recipe 4 — Negative Control (Fake Input)

**목적**: 시스템이 가짜 입력에도 그럴듯한 결과 만드나, 거부하나.

**방법**:
1. 도메인 특화 가짜 입력 만들기:
   - Bio: 가짜 약물 이름 ("brafiximab", "perazomib" 등)
   - Quant: scrambled future-leaking factor
   - IE: 비현실적 demand pattern
2. 시스템에 N회 입력 → 거부 / 무비판적 처리 분류
3. 진짜 입력과 structural quality 비교 (cascade depth, output complexity, confidence)
4. real vs fake 구별 가능한 metric 있나

**Decision**:
- Fake 100% accept + structural similar to real: 시스템에 rejection mechanism 없음 (architecture-level bug)
- Confidence가 fake에서도 high: confidence 자체 unreliable
- Suffix/keyword-driven response: 시스템이 input form만 보고 작동, semantics 무시

**자주 노출되는 patterns**:
- Schema-forced output이 abstain 막음 ("모르겠다" 옵션 없음)
- LLM의 suffix-pattern recall (예: -mab → antibody, -omib → proteasome)
- Internal consistency check가 schema validation only

**도메인 적용**:
- Quant: random walk를 strategy로 입력 → reject?
- IE: 무의미한 routing rule → reject?
- Bio: fake drug name → cascade reject vs fabricate?

---

## Recipe 5 — Reproducibility k-Replicate

**목적**: 같은 input → 같은 output? Single-shot benchmark는 instability 미보고.

**방법**:
1. 단일 (input) k≥3 회 (preferably k=10) 반복 실행
2. Output 간 pairwise similarity 계산 (Jaccard, cosine, structural)
3. Null comparison: random output / cross-input output과 차이
4. Core (k/k 등장) vs Variable (k/2 등장) 분리

**Decision**:
- 30%+ per-draw variation: 단일 draw benchmark 무효, k-replicate aggregate 보고 의무
- Core가 안정 (10/10): 그 부분만 cleanly 주장 가능
- Variable이 random null과 구별 안 됨: framework의 stochastic noise

**자주 노출되는 patterns**:
- LLM-generated cascade가 30% per-draw variation
- Skeleton (depth-0 target) 안정, detail variable
- Phenotype label flips between runs (e.g., proliferation/apoptosis)

**도메인 적용**:
- Quant: 같은 universe + 같은 spec → seed별로 backtest 결과
- IE: 같은 simulator config → seed별로 policy ranking
- Bio: 같은 (drug, cell) → cascade k=10 회

---

## Recipe 6 — Strict OOD Definition

**목적**: "OOD generalize" 주장에 대해 진짜 OOD가 무엇인가 정의.

**방법**:
1. OOD 후보 명시 — 단순 random split 아님:
   - Drug-family holdout (statin family에서 training, opioid에서 test)
   - Mechanism-class holdout (kinase inhibitor에서 training, antibody에서 test)
   - Cell-line holdout (cancer에서 training, primary cell에서 test)
   - Time/dose holdout (24h+10μM에서 training, 6h+1μM에서 test)
   - Model knowledge cutoff (post-cutoff novel input)
2. 후보가 진짜 OOD인지 검증:
   - LLM이 알고 있나 (probe로 확인)
   - 학습 데이터에 leakage 없나
   - Test data 가용한가

**Decision**:
- Random split만: OOD 아님, interpolation
- LLM이 OOD candidates 거의 다 앎: cutoff 추정 무효, 진짜 OOD 정의 불가
- OOD test data 없음: 측정 불가능, behavior characterization만 가능

**자주 노출되는 patterns**:
- "OOD"라고 한 것이 실은 same family (예: statin family OOD가 사실 atorvastatin과 chemistry 거의 같음)
- LLM cutoff 추정 어려움 (training data 정확히 모름)
- OOD인지 확인하려면 test data 필요한데 그 자체가 없음

**도메인 적용**:
- Quant: train US equities → test emerging market (region holdout); train pre-2008 → test post-2008 (regime holdout)
- IE: train manufacturing → test healthcare (industry holdout)
- Bio: drug-family / mechanism-class / cell-lineage holdout

---

## Recipe 7 — Beat the Simplest Baseline

**목적**: Fancy method 주장 전에 simplest baseline부터 이겼나 확인.

**방법**:
1. 도메인의 dumbest defensible baseline 정의:
   - Quant: equal-weight portfolio, momentum 6m, market index
   - IE: random policy, FIFO, longest-job-first
   - Bio: cell-mean (predict cell baseline), drug-mean
2. 우리 method vs baseline same evaluation
3. Effect size 차이 정량 (단순 p-value 아님)

**Decision**:
- Baseline 못 이김: framework은 substantive prediction 못 함, methodology contribution만
- Baseline에 marginally 이김: effect size 작음, "world model" 같은 큰 claim 안 됨
- Baseline 압도: 이 자체로 paper material, 단 reproducibility check (Recipe 5) 의무

**자주 노출되는 patterns**:
- Foundation model crisis: SOTA neural net이 mean baseline 못 이김
- "Cascade prediction"이 random gene set보다 못함 (foundation model crisis 재현)
- Multi-modal contrastive가 simple concat 못 이김 with 작은 train set

**도메인 적용**:
- Quant: 모든 fancy strategy vs equal-weight + momentum
- IE: 모든 optimization policy vs greedy heuristic
- Bio: 모든 perturbation predictor vs cell-mean

---

## Recipe 8 — Falsification Feasibility Check

**목적**: 가장 강한 falsification test가 *실행 가능*한가 먼저 확인. 가능하면 실행.

**방법**:
1. 우리 가설의 strongest falsifiable claim 명시
2. 그 claim을 falsify할 가장 직접적 test design
3. Test 실행에 필요한 데이터/도구/접근 inventory
4. 가용성 평가 → 실행 또는 acquisition 계획

**Decision**:
- Strongest test 실행 가능 + 통과: 가장 강한 잠정 corroboration
- 실행 가능 + 실패: clean falsification, retract
- 실행 불가능: 약한 test로 corroboration했지만 strongest는 미실행 — paper claim limited

**자주 노출되는 patterns**:
- 진짜 KO 실험 (CRISPR-Cas9) 매칭 가능하지만 데이터 download 무거움
- Held-out drug에서 prospective prediction 가능하지만 실제 안 함
- Strong falsification test를 반복 미루는 경향

**도메인 적용**:
- Quant: live forward test (paper trading) — strongest, but slow
- IE: real-world deployment in shadow mode — strongest, requires partner
- Bio: CRISPR-drug phenocopy via shRNA sigs — strongest, requires extra data

---

## 8 Recipes 종합 사용

매 결과 commit 전 다음 minimal audit:

- Recipe 5 (k-replicate) 통과 → 단일 draw artifact 아님
- Recipe 7 (baseline) 통과 → substantive signal 있음
- Recipe 4 (negative control) 통과 → fake에 안 속음
- Recipe 2 (multi-testing) 통과 → cherry-pick 아님

위 4개 minimum. 추가 결과 누적 시:
- Recipe 1 (self-test) → 우리 framework이 자기 결과 어떻게 평가
- Recipe 3 (module ablation) → architecture document와 코드 일치
- Recipe 6 (OOD strict) → generalization 주장 정당
- Recipe 8 (falsification feasibility) → strongest test 미실행 인정

## 메타 — 이 8 recipes 자체도 잠정

새 도메인에서 다른 audit pattern 발견 시 추가. recipes 자체가 falsify 가능한 도구.

이번 bio 세션에서 8 recipes 모두 framework의 weakness 일관되게 catch — 즉 도메인 무관 reusable일 가능성 (잠정).
