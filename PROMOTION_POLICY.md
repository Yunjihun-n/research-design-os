# Promotion Policy

이 문서는 `research-design-os`에서 무엇이 core doctrine으로 승격될 수 있는지에 대한 규칙이다.

## 1. 기본 정책

아무 에이전트도 core 문서를 직접 수정하지 않는다.

core 문서:

- `MANIFESTO.md`
- `SESSION_PLAYBOOK.md`
- `DOMAIN_TEMPLATE.md`
- `quant/AUDIT_CHECKLIST.md`
- 이후 추가되는 상위 doctrine 문서들

에이전트는 오직:

- `proposals/`
- `harness/`

에서만 작업한다.

## 2. 승격 주체

- 하위 에이전트: 실무 수행
- 메인 에이전트: proposal 정리
- 사용자: 최종 승격 승인

즉 승격 권한은 **사용자에게만** 있다.

## 3. 승격 후보 최소 조건

아래 중 최소 2개 이상을 만족할 때만 proposal 가치가 있다.

- 2개 이상의 독립 세션/프로젝트에서 반복 관찰
- 단순 결과가 아니라 운영 규율에 영향을 줌
- 특정 도메인 로컬 팁을 넘어 다른 분야에도 plausibly 적용 가능
- false positive를 줄이거나 우선순위 결정을 더 잘하게 만듦
- 실패 원인을 더 빠르게 식별하게 만듦

## 4. 승격 금지 사례

다음은 원칙적으로 승격 금지다.

- 단일 프로젝트 로컬 trick
- 아직 반례가 거의 없는 신선한 발견
- 특정 라이브러리/특정 툴에 묶인 구현 팁
- 작성자가 강하게 확신하지만 재관찰이 없는 주장
- 성능 brag

## 5. 승격 상태

모든 proposal은 아래 셋 중 하나를 가진다.

- `hold`
  - 흥미롭지만 아직 이르다
- `review`
  - 사용자 검토 가치가 있다
- `promote`
  - 승격을 강하게 추천하지만, 최종 결정은 사용자 몫

## 6. 문서 수정 절차

1. 하위 에이전트 작업
2. 메인 에이전트 synthesis
3. `proposals/`에 문서 생성
4. 사용자 검토
5. 사용자 승인 후에만 core 문서 수정

## 7. 한 줄 규칙

`proposal은 에이전트가 쓴다. doctrine은 사용자가 승인한다.`
