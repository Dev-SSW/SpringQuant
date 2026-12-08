# SpringQuant — 설계와 백테스트 계산 규칙

[README로 돌아가기](../README.md)

## 1. 구성과 책임

![SpringQuant 아키텍처](images/springquant-architecture.svg)

- `BacktestController`: `POST /api/backtests` 요청과 Bean Validation
- `BacktestService`: `MarketDataClient`로 과거 캔들 조회, `BacktestEngine` 실행, 차트 응답 구성
- `MarketDataClient`: 시장 데이터 인터페이스. 현재 구현은 `BinanceFuturesMarketDataClient`
- `BollingerBandCalculator`, `SuperTrendCalculator`: 기술 지표 계산
- `BacktestEngine`: 캔들 순회, 진입·청산·포지션 잔고 관리
- `EntrySignalEvaluator`: 세 가지 진입 모드와 추세 반전 청산 신호 판별
- `PositionRiskProcessor`: 강제청산·손절·분할 익절 조건 처리
- `BacktestResult`: 완료된 거래·이벤트를 토대로 수익률·승률·MDD 집계

외부 API와 시뮬레이션 계산은 분리되어 있습니다. 요청별로 과거 데이터를 가져와 메모리에서 계산하고, 결과를 JSON으로 반환하며 **영속 데이터베이스는 사용하지 않습니다**.

## 2. 시점 분리와 Look-ahead Bias 방지

![SpringQuant 실행 흐름](images/springquant-backtest-flow.svg)

```text
signalCandle     = candles[i - 1]
BollingerBand     = bands[i - 1]
SuperTrend        = superTrends[i - 1]
executionCandle  = candles[i]
```

완료된 `i-1` 캔들의 신호로 진입 방향을 결정하고, `i` 캔들의 시가를 기준으로 체결가를 계산합니다. 이전 캔들의 정보만으로 다음 캔들에서 실행한다는 가정을 코드상 명확히 둡니다.

`MarketDataClient`는 Binance Futures `/fapi/v1/klines`를 페이지 단위(최대 1,000개)로 요청하고, 응답 당시 종료되지 않은 캔들을 제외합니다.

## 3. 전략과 진입 규칙

| 진입 모드 | 구현된 신호 |
| --- | --- |
| `ST_FLIP` | SuperTrend 추세 전환 신호를 LONG/SHORT로 변환 |
| `MA_BOUNCE` | SuperTrend 방향에 따라 Bollinger 중심선 터치 후 종가 회복/이탈 확인 |
| `BB_PIERCE` | SuperTrend 방향에 따라 볼린저 하단 또는 상단 접근 조건 확인 |

설정에 따라 추세당 1회 진입을 제한하며, 진입 시 증거금 사용 비율·레버리지·슬리피지·수수료를 적용합니다. 유지증거금 설정에 따라 청산가가 손절가보다 먼저 도달할 수 있는 진입은 거부할 수 있습니다.

## 4. 리스크 처리 순서

백테스트 엔진은 현재 캔들에서 시가 안전 청산을 먼저 확인한 뒤, SuperTrend 반전 청산·새 진입·캔들 내부 위험관리를 수행합니다.

- **시가 갭:** 새 캔들 시가가 이미 손절·청산 기준을 넘어섰으면 시가 기준의 불리한 체결을 고려합니다.
- **추세 반전:** 보유 방향과 반대되는 SuperTrend 반전 신호가 확정되면 다음 캔들 시가에서 청산합니다.
- **강제청산 및 손절:** 캔들 고가·저가가 불리한 청산 범위에 도달했다면 분할 익절보다 먼저 처리합니다.
- **분할 익절:** 지정한 목표 수익률과 청산 비율에 따라 수량을 순차 청산합니다. 비율의 합은 1.0이어야 합니다.
- **손절가 승격:** 익절로 승격 조건이 성립하면 예약한 뒤 다음 캔들에서 적용합니다.
- **종료 시점:** 백테스트 종료 시 잔여 포지션을 마지막 캔들 종가로 청산합니다.

OHLC 데이터에는 한 캔들 내부에서 고가·저가가 형성된 순서가 없습니다. 따라서 **동일 캔들에서 불리한 청산과 익절이 모두 가능한 경우 불리한 조건을 먼저 처리**합니다. 이는 실제 틱 데이터의 체결 순서를 정확히 복원한다는 뜻이 아닙니다.

## 5. 실행 상태와 결과 객체

![SpringQuant 도메인 모델](images/springquant-domain-model.svg)

| 구분 | 주요 객체 | 역할 |
| --- | --- | --- |
| 설정 | `BacktestConfig`, `RiskManagementConfig`, `LiquidationConfig`, `TakeProfitLevel` | 전략·수수료·레버리지·위험관리 값과 제약 |
| 실행 | `BacktestEngine`, `OpenPosition`, `PositionRiskProcessor` | 캔들 순회 및 남은 수량·손절가·분할 익절 상태 |
| 결과 | `BacktestTrade`, `BacktestExit`, `BacktestEvent`, `BacktestResult`, `EquityPoint` | 청산 이력·수익 지표·이벤트·잔고 변화 |

설정과 결과 모델은 주로 불변 객체로 다루고, 실행 중 변경되는 상태를 `OpenPosition` 내부에 모았습니다. 리스크 규칙은 별도 계산/처리 클래스로 나눠 테스트합니다.

## 6. 자산 곡선 및 MDD의 범위

`EquityCurveCalculator`는 시작 잔고에서 **진입 수수료와 개별 청산의 실현 손익**을 반영해 시간순 잔고를 기록합니다. 같은 시각에 여러 거래 이벤트가 발생하면 그 시각의 마지막 잔고를 사용합니다. `DrawdownCalculator`는 이 잔고 곡선을 기준으로 최대 낙폭을 계산합니다.

**한계:** 포지션 보유 중의 미실현 손익을 매 캔들 평가하는 mark-to-market 자산 곡선이 아닙니다. 따라서 평가손익 기준의 최대 낙폭과 차이가 있습니다.

## 테스트 및 현재 한계

```bash
./gradlew test
```

| 대상 | 확인 항목 |
| --- | --- |
| `BacktestEngineTest` | 추세 반전 청산·분할 청산·갭 손절·슬리피지 |
| `PositionRiskProcessorTest` | 동일 캔들 내 강제청산·손절 우선 처리 |
| `StopPromotionProcessorTest` | 익절 후 손절가 승격 예약 및 다음 캔들 적용 |
| `BollingerBandCalculatorTest`, `SuperTrendCalculatorTest` | 지표값 및 초기 계산 불가 구간 |
| `EquityCurveCalculatorTest`, `DrawdownCalculatorTest` | 거래별 수수료·실현 손익 반영, MDD |
| `BinanceFuturesMarketDataClientTest` | 캔들 응답 파싱·미완료 캔들 제외 (`MockRestServiceServer`) |
| `BacktestControllerTest`, `BacktestServiceTest` | API 입력 검증·오류 응답·서비스 조합 |

이 저장소는 실거래 주문·사용자 계정·DB 결과 저장·실시간 트레이딩을 지원하지 않습니다. 과거 OHLC 캔들 기반 계산이므로 호가 잔량, 시장 충격, 펀딩비, 틱 단위 체결 순서를 모두 재현하는 시스템은 아닙니다. 현 시점 구현에 없는 검증 성과나 수익률을 주장하지 않습니다.