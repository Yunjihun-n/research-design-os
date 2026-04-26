# Quant Adapter

이 디렉토리는 `Research Design OS`의 첫 비바이오 도메인 어댑터다.

핵심 질문은 이쪽이다.

- 어떤 전략/가설이 out-of-sample에서 살아남는가
- 무엇이 alpha처럼 보이지만 사실은 leakage/overfit/regime artifact인가
- 다음 백테스트보다 먼저 어떤 audit를 해야 하는가

## 첫 목표

첫 목표는 “수익 나는 전략 자동 생성”이 아니다.
첫 목표는 아래다.

- strategy hypothesis를 구조화한다
- backtest spec을 명시한다
- failure mode checklist를 만든다
- 결과를 claim language로 축소한다

## 시간 운영 원칙

퀀트에서는 특히 `인간 일정 감각`을 버린다.

- feature sanity check, baseline 확인, sign test는 먼저 `30분 이내 quick check`로 본다
- 긴 백필, 대규모 백테스트, multi-seed 실험은 `background 몇 시간`으로 분리한다
- "이건 며칠 걸린다"는 표현보다 "지금 세션에서 무엇을 바로 죽일 수 있는가"가 더 중요하다

즉 우선순위는:

1. quick check로 가장 싼 kill gate를 본다
2. 살아남은 것만 full run으로 보낸다
3. full run이 도는 동안 다음 가설을 설계한다

## 기본 산출물

- `SESSION_0001.md`
- `AUDIT_CHECKLIST.md`
- `BACKTEST_SPEC.md`

## 첫 질문

- universe는 무엇인가
- horizon은 무엇인가
- transaction cost 가정은 무엇인가
- leakage 가능성이 어디 있는가
- 어떤 regime split에서 먼저 깨볼 것인가
