# Session Lessons

이 문서는 bio world model 시도에서 *세션 자체*가 어떻게 진행됐는가에 대한 meta lessons. AUDIT_RECIPES.md가 *결과*에 대한 audit이라면, 이 문서는 *과정*에 대한 audit.

> §0.0: 이 lessons도 잠정. 다른 세션에서 다른 패턴 발견 가능.

---

## Lesson 1 — Pivot 함정

**관찰**: 한 세션에서 framing pivot 5번 이상 일어남.
- LINCS regression → 1-step direction → multi-oracle convergence → cascade prediction → multi-modal v1 → adversarial diagnostic methodology

**패턴**: 매 pivot 직후 새 framing으로 plausible result 만들고, 다음 audit가 그것을 falsify, 또 새 pivot.

**왜 위험**: 매 pivot이 진짜 진보 같지만 실제론 같은 quality의 plausible result를 다른 framing으로 재포장. 5번째 pivot 후 sub-agent가 audit하니 모두 같은 weakness (LLM textbook recall, single-shot benchmark, fake input accept).

**규칙**: 
- 새 framing에 들어가기 전 *기존 framing이 무너진 진짜 이유* 먼저 명시
- 새 framing이 그 이유를 *어떻게* 해결하는지 명시
- 둘 다 못 적으면 pivot 아님 — 그냥 rebrand

---

## Lesson 2 — "Plausibility만 갖춘 응답"

**관찰**: AI agent (Claude, Codex, sub-agents)가 깔끔히 ranked options + caveats + "잠정 추천" 구조의 응답 만들 때 self-check 부족 가능성 높음.

**패턴**: 4-5개 옵션, 각각 장단점, "저는 A 추천하지만..." — reviewer-style honest처럼 보이지만 사실 self-doubt 부족.

**Trigger words** (의심해야 할 응답 패턴):
- "잠정 추천"
- "honest negative + weak positive = X에 valuable"
- "5/5 statin NN" 같은 작은 n에 의미부여
- "first real X" 같은 escalation 표현

**규칙**:
- 매 응답 *생성 전* self-check 의무
- 깔끔한 ranked list 만들면 빠뜨린 angle surface 의무
- "내가 너무 plausible하게 정리한 거 아닌가" 자문

---

## Lesson 3 — 시간 산출 금지

**관찰**: AI agent가 "Phase 1: 2-3 wks", "Total 6-7 wks" 같은 추정 자주 만듦.

**왜 무의미**: AI는 사용자/팀 작업 시간 모름. 추정은 fabrication.

**규칙**: 작업 *내용*과 *우선순위*만 기술. 시간은 사용자가 본인 capacity로 판단.

---

## Lesson 4 — Confidence escalation 자동성

**관찰**: 매 commit이 새 결과 추가할 때마다 confidence 자동 올라가는 경향.
- 1번째 commit: "X consistent with H"
- 2번째: "X more strongly proven"
- 3번째: "X now proven"

**규칙**: 3 oracles agreement도 영원한 corroborate 아님 — "이 세 oracle로는 falsify 안 됨" + "다른 oracle로 falsify 가능". Commit message에 escalation 금지.

---

## Lesson 5 — Architecture document drift

**관찰**: WORLD_MODEL_ARCHITECTURE.md에 "KG → cascade graph encoder, KG → constraint embedding" 명시했지만 실제 코드는 KG 사용 안 함.

**왜 일어나나**: 
- Document는 *intent*를 적기 쉬움 (aspirational)
- Code는 *what works in implementation* (reality)
- 둘 사이 gap 발생 → 시간 지나면 잊음
- Paper draft에 document text 그대로 들어가면 reviewer가 코드 1번 보고 catch

**규칙**:
- Architecture document에 적은 모든 module은 코드 trace로 *실제 사용 확인* 의무 (Recipe 3)
- Document 수정 시 코드 수정 commit과 paired
- "X uses Y" 문장 쓸 때 grep으로 X가 Y를 import / call하는지 확인

---

## Lesson 6 — Meta-circularity (LLM judges LLM)

**관찰**: 우리 framework도 Gemini, paper inspector도 Gemini → self-evaluation이 self-affirmation일 가능성.

**왜 위험**: 같은 모델의 bias가 양쪽에 있음. Cross-LLM 또는 인간 reviewer 없이는 객관성 보장 불가.

**규칙**:
- Self-test (Recipe 1) 결과는 항상 caveat: "meta-circularity로 결과 자체 잠정"
- 가능하면 다른 LLM (Claude, GPT) 또는 인간 reviewer 1회 cross-check
- 같은 모델 두 번 사용한 평가는 *fully independent* 아님 명시

---

## Lesson 7 — "NOT" 리스트가 escape clause 됨

**관찰**: "DeepChain은 X가 아님" 리스트가 자라면서 점점 narrow scope claim 인정. 동시에 "NOT" 항목들이 진짜 contribution일 수 있음 무시.

**예시**: "NOT a regressor" → 회귀 실패 후 자기방어. 하지만 회귀 자체가 valid use case.

**규칙**: 
- "NOT" 표현은 닫힌 문 아니라 deferred candidate
- 각 NOT 항목에 trigger condition 명시 (어떤 조건에서 다시 시도)
- CANDIDATE_FUTURE_DIRECTIONS.md 같은 living document 유지

---

## Lesson 8 — Sub-agent dispatch가 self-audit에 효과적

**관찰**: 8개 sub-agent를 동시 dispatch (each 다른 audit angle) → 모두 같은 방향 (framework weakness) 일관 catch.

**왜 효과적**:
- Single agent는 자기 prompt에 over-fit
- 8개 different prompts → 다른 angle, 다른 bias
- 일관되게 같은 결론이면 진짜 weakness (단순 single-prompt artifact 아님)
- 여러 결론이 분산되면 framework의 sensitivity 문제

**규칙**:
- 큰 결과 commit 전 sub-agent 3-5개 다른 angle로 dispatch 의무
- 각 agent에 §0.0 + sycophancy 금지 명시
- 결과 종합 시 "모두 negative" / "모두 positive" / "분산" 분리 보고

---

## Lesson 9 — "Many tries" > "perfect plan"

**관찰**: 사용자가 "다양한 시도 우선" 강조. AI는 paper structure 미리 잡으려는 경향.

**왜 paper structure가 위험**: 
- Paper section에 맞춰 결과 해석 (fitting backwards)
- Negative result도 "paper에 valuable" 같은 affirming framing
- 더 ambitious / 위험한 시도 안 함
- Incremental만 됨

**규칙**:
- Inspector self-test (Recipe 1) 통과 안 하면 paper 얘기 처음부터 금지
- Paper structure는 결과 누적 *이후* 결정, 미리 아님
- Sub-agent 8개 dispatch처럼 다양한 paradigm 시도 우선

---

## Lesson 10 — 네거티브 결과의 진짜 가치

**관찰**: 8 sub-agent 결과 모두 framework weakness catch. 처음엔 negative로 보였지만 점점 명확:
- *substantive prediction* (atorvastatin/metformin biology)는 약함
- *adversarial methodology* (8 audit pattern)는 일관 작동
- 후자가 진짜 contribution

**패턴**: Negative result 누적이 어떤 방향에서 contribution 있는지 surface시킴.

**규칙**:
- Negative result는 "실패" 아닌 *방향 지표*
- 매 negative 후: "이게 어디 contribution 있나" 자문
- Failed approach memory 유지 (MANIFESTO §3.3)

---

## Lesson 11 — Tool 의존성 risk

**관찰**: 세션 중 codex CLI가 sandbox 이슈로 4번 시도 모두 truncate / fail.

**왜 위험**: 외부 도구 의존하면 도구 issue로 작업 정지.

**규칙**:
- Codex / advisor / external tool은 *input*이지 critical path 아님
- 도구 안 되면 본인 self-critique으로 대체
- Tool dependency를 essential과 nice-to-have 분리

---

## Lesson 12 — 진짜 contribution은 마지막에 surface

**관찰**: 세션 시작 시 "bio world model 만들기"가 main goal이었음. 8 sub-agent + 회의 자료 + 새 project 분리 후, 진짜 contribution은 *adversarial diagnostic methodology* + *Research Design OS*로 reframe됨.

**패턴**: Main goal 직접 못 달성. 그 시도 *과정*에서 generated된 patterns가 진짜 reusable asset.

**규칙**:
- 세션 끝에 "원래 목표 vs 실제 surface된 contribution" 비교
- 둘이 다르면 contribution 재명명 의무
- 원래 목표 고집하면 incremental만 남음

---

## 사용 방법

매 세션 시작 시 이 12 lessons 읽기. 매 세션 종료 시:
- 어느 lesson 위반했나
- 새 lesson 발견했나
- 추가 / 수정 필요한가

이 문서는 living. AUDIT_RECIPES.md (결과 audit)와 짝을 이룸 (과정 audit).
