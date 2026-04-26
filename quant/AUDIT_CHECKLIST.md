# Quant Audit Checklist

백테스트 결과를 보기 전에 먼저 확인한다.

## 1. Leakage

- future information이 feature에 섞였는가
- label construction이 미래를 암묵적으로 새지 않는가
- universe selection이 hindsight를 쓰는가

## 2. Multiple Testing

- 전략 후보를 몇 개 만졌는가
- 이 성과는 몇 번의 시도 중 살아남은 것인가
- 같은 아이디어를 다른 파라미터로 여러 번 튜닝했는가

## 3. Regime Dependence

- 특정 상승장/하락장에만 먹히는가
- crisis period에서 무너지는가
- 최근 몇 년 구간만 좋아 보이는가

## 4. Friction Omission

- turnover를 반영했는가
- slippage를 반영했는가
- liquidity constraint를 반영했는가

## 5. Baseline

- 단순 benchmark보다 정말 나은가
- factor exposure 설명만으로 충분하지 않은가
- 더 단순한 규칙이 같은 성과를 내지 않는가

## 6. Stability

- re-sample / subperiod / universe change 후에도 유지되는가
- seed나 split에 민감한가

## 7. Claim Language

먼저 아래를 구분한다.

- 무엇이 살아남았는가
- 무엇이 깨졌는가
- 깨진 것이 `headline claim / current implementation / current setting / whole idea` 중 어디까지인가
- 따라서 `축소 / 보류 / 폐기` 중 무엇을 선택하는가

금지:

- "works"
- "validated"
- "robust alpha"
- "dead"
- "no edge at all"  # 범위 명시 없이 전체 매장
- "alpha proven"

권장:

- "이 백테스트 설정에서 살아남음"
- "이 regime split들에서는 아직 falsify되지 않음"
- "거래 비용 가정에 민감할 가능성 있음"
- "gross edge는 보이지만 fee 포함 net claim은 죽음"
- "현재 실행 가정은 kill, signal existence는 defer 후 재평가"
