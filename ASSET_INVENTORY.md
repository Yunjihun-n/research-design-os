# Asset Inventory

현재 저장소에서 `Research Design OS`로 승격 가능한 자산 정리.

## 1. 이미 범용적인 자산

### Shared schema

출처:
- [auto_research/shared_schema.py](/home/younjihoon/projects/deepchain/auto_research/shared_schema.py)

살아남는 이유:
- observation / finding / claim 분리
- method context 포함
- failed approach와 accumulated state 표현 가능

재사용 방식:
- quant에서는 `finding = 백테스트 결과`, `claim = 전략 일반화 주장`
- 산업공학에서는 `finding = 시뮬레이션 결과`, `claim = 정책 우위 주장`

### Knowledge state accumulation

출처:
- [auto_research/shared_schema.py](/home/younjihoon/projects/deepchain/auto_research/shared_schema.py)

살아남는 이유:
- 프로젝트가 진행될수록 무엇이 살아남았는지 누적 관리 가능
- 실패한 접근을 버리지 않고 기록 가능

### Multi-agent orchestration

출처:
- [auto_research/core/group_runner.py](/home/younjihoon/projects/deepchain/auto_research/core/group_runner.py)

살아남는 이유:
- 여러 역할을 가진 agent를 한 회의 루프로 묶는 구조
- presenter / critic / planner 식 분업으로 쉽게 일반화 가능

quant/IE 변형:
- strategist
- skeptic
- risk auditor
- experiment planner

### Structured audit mindset

출처:
- [auto_research/paper_profile/audit.py](/home/younjihoon/projects/deepchain/auto_research/paper_profile/audit.py)
- [experiments/RESEARCH_STANCE.md](/home/younjihoon/projects/deepchain/experiments/RESEARCH_STANCE.md)

살아남는 이유:
- claim inflation을 구조적으로 막는 철학이 이미 있음
- deterministic check와 explicit issue list라는 형태가 좋음

quant/IE 변형:
- leakage check
- unrealistic assumption check
- cost omission check
- instability check

## 2. 바이오에서 배운 범용 패턴

### Multi-oracle validation

출처:
- [experiments/multi_oracle/run_5drugs_convergence.py](/home/younjihoon/projects/deepchain/experiments/multi_oracle/run_5drugs_convergence.py)
- [experiments/multi_oracle/diagnose_pan_essential_confound.py](/home/younjihoon/projects/deepchain/experiments/multi_oracle/diagnose_pan_essential_confound.py)

범용 의미:
- 하나의 metric이 아니라 서로 다른 oracle을 교차시켜 positive result를 검증

quant 대응:
- return, drawdown, turnover, capacity, regime robustness

IE 대응:
- cost, service level, queue length, robustness, policy complexity

### Negative control first

출처:
- [experiments/v1/run_negative_control.py](/home/younjihoon/projects/deepchain/experiments/v1/run_negative_control.py)
- [experiments/exp4_negative_control_report.md](/home/younjihoon/projects/deepchain/experiments/exp4_negative_control_report.md)

범용 의미:
- 그럴듯한 결과보다 먼저 `가짜 입력에도 통과하는가`를 확인

quant 대응:
- shuffled labels
- future leakage probe
- random factor survival test

IE 대응:
- random policy baseline
- simulator perturbation
- objective-mismatch stress test

### Reproducibility as first-class metric

출처:
- [experiments/v1/run_cascade_reproducibility.py](/home/younjihoon/projects/deepchain/experiments/v1/run_cascade_reproducibility.py)
- [experiments/exp5_reproducibility_report.md](/home/younjihoon/projects/deepchain/experiments/exp5_reproducibility_report.md)

범용 의미:
- 단일 run 성과를 믿지 말고 반복 안정성을 기록

quant 대응:
- bootstrap across periods
- resampled universes
- seed / split sensitivity

IE 대응:
- scenario sensitivity
- Monte Carlo demand variation
- policy ranking stability

### Claim shrinkage after audit

출처:
- [MEETING_NOTES.md](/home/younjihoon/projects/deepchain/MEETING_NOTES.md)
- [experiments/SESSION_FINDINGS.md](/home/younjihoon/projects/deepchain/experiments/SESSION_FINDINGS.md)

범용 의미:
- 좋은 프레임은 positive claim을 키우는 도구가 아니라 줄이는 도구여야 함

## 3. 격하되지만 버리면 아쉬운 자산

### Cascade / mechanism generation code

출처:
- [experiments/agentic_world_model](/home/younjihoon/projects/deepchain/experiments/agentic_world_model)

현재 평결:
- 그대로는 범용 본체가 아님

남는 가치:
- generator보다 `proposal engine`으로는 재사용 가능
- quant에선 strategy hypothesis generator
- IE에선 policy candidate generator

### Paper inspector

출처:
- [auto_research/paper_profile](/home/younjihoon/projects/deepchain/auto_research/paper_profile)
- [auto_research/paper_ingest](/home/younjihoon/projects/deepchain/auto_research/paper_ingest)

현재 평결:
- 논문 읽기 엔진으로는 유효

남는 가치:
- domain literature memory
- prior-state construction
- claim tiering

## 4. 새 분야에서 우선 제품화할 자산

우선순위 1:
- shared schema
- audit taxonomy
- failed approach memory
- meeting / agent loop

우선순위 2:
- literature ingest
- reporting / dashboard

우선순위 3:
- domain-specific generator

## 5. 퀀트 시작 버전에서 필요한 추가 자산

- `BacktestSpec`
  - universe, horizon, transaction cost, rebalance, constraints
- `StressTestSpec`
  - regime split, crash period, liquidity shock
- `RiskAudit`
  - leakage, overfit, concentration, turnover, slippage omission
- `DecisionRecord`
  - 왜 이 전략 후보를 다음 실행 대상으로 골랐는가

## 6. 산업공학 확장 시 필요한 추가 자산

- `SimulatorSpec`
  - environment, arrival process, service rule, cost objective
- `PolicySpec`
  - dispatching, inventory, routing, scheduling rule
- `RobustnessAudit`
  - demand shift, supply disruption, tail scenario, parameter drift

## 7. 무엇이 진짜 자산인가

한 줄로 정리하면 이렇다.

`우리의 진짜 자산은 특정 바이오 결과가 아니라, 연구 주장과 다음 실행을 더 엄격하게 설계하고 감사하는 구조다.`

## 8. Bio session에서 추출한 reusable asset (2026-04-26 추가)

### 8.1 Audit recipes (결과 audit)

8개 도메인 무관 audit pattern을 sub-agent 8명 동시 dispatch로 검증함. 모두 framework의 weakness 일관 catch. 패턴들은 [AUDIT_RECIPES.md](AUDIT_RECIPES.md)에 정리:

1. Self-test through own profiler (meta self-evaluation)
2. Bootstrap CI + multiple-testing correction
3. Module ablation (architecture document와 코드 일치 확인)
4. Negative control (fake input)
5. Reproducibility k-replicate
6. Strict OOD definition
7. Beat the simplest baseline
8. Falsification feasibility check

매 결과 commit 전 minimum: Recipes 5, 7, 4, 2.

### 8.2 Session lessons (과정 audit)

세션 진행 자체에 대한 12 meta lessons. [SESSION_LESSONS.md](SESSION_LESSONS.md)에 정리:

1. Pivot 함정 (5번 pivot → 같은 weakness)
2. "Plausibility만 갖춘 응답" 패턴
3. 시간 산출 금지
4. Confidence escalation 자동성
5. Architecture document drift (code-doc gap)
6. Meta-circularity (LLM judges LLM)
7. "NOT" 리스트가 escape clause 됨
8. Sub-agent dispatch가 self-audit에 효과적
9. "Many tries" > "perfect plan"
10. 네거티브 결과의 진짜 가치
11. Tool 의존성 risk
12. 진짜 contribution은 마지막에 surface

### 8.3 Stance / discipline source

[experiments/RESEARCH_STANCE.md](/home/younjihoon/projects/deepchain/experiments/RESEARCH_STANCE.md) §0 — "우리는 결코 *증명*하지 않는다" 절대 원칙. 새 도메인 시작 시 §0 dictionary (금지 표현 + 대신 사용) 그대로 적용.
