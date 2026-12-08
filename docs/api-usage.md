# SpringQuant — 실행 및 API 사용

[README로 돌아가기](../README.md)

## 애플리케이션 실행

JDK 21이 필요하며 Gradle Wrapper를 사용합니다.

```bash
./gradlew bootRun
# 테스트
./gradlew test
# Swagger UI 활성화
./gradlew bootRun --args='--spring.profiles.active=backtest'
```

Windows에서는 `gradlew.bat`을 사용합니다. 화면은 `http://localhost:8080`이며 `SERVER_PORT`로 기본 포트를 바꿀 수 있습니다. Binance Futures HTTP API 조회와 웹 차트의 외부 라이브러리 로딩에는 인터넷 연결이 필요합니다.

기본 설정에서 OpenAPI·Swagger UI는 비활성화되어 있습니다. `backtest` 프로필에서는 `http://localhost:8080/swagger-ui/index.html` 및 `/v3/api-docs`를 사용할 수 있습니다.

## 백테스트 요청

```http
POST /api/backtests
Content-Type: application/json
```

아래는 예시 입력입니다. 시작과 종료 시각은 각각 **2024-01-01 00:00 UTC**, **2024-02-01 00:00 UTC**입니다. 실거래 또는 수익률 보장 사례가 아닙니다.

```json
{
  "symbol": "BTCUSDT",
  "interval": "1h",
  "startTimeMs": 1704067200000,
  "endTimeMs": 1706745600000,
  "initialBalance": 10000,
  "feeRate": 0.0004,
  "slippageRate": 0.0002,
  "leverage": 2,
  "marginUsageRate": 0.1,
  "bollingerPeriod": 20,
  "bollingerMultiplier": 2.0,
  "bollingerWidthMinPercent": 0,
  "superTrendLength": 10,
  "superTrendFactor": 3.0,
  "entryMode": "MA_BOUNCE",
  "maTolerancePercent": 0.15,
  "bbTolerancePercent": 0.15,
  "oneEntryPerTrend": true,
  "riskManagement": {
    "stopLossPercent": 2.0,
    "takeProfitLevels": [
      { "targetPercent": 1.0, "closeRatio": 0.5 },
      { "targetPercent": 2.0, "closeRatio": 0.3 },
      { "targetPercent": 3.0, "closeRatio": 0.2 }
    ],
    "stopPromotionMode": "BE_AFTER_TP1"
  },
  "liquidation": {
    "maintenanceMarginRate": 0.005,
    "maintenanceAmount": 0,
    "rejectEntryIfLiquidationBeforeStop": true,
    "stopBufferPercent": 0
  }
}
```

## 파라미터 단위와 검증

| 항목 | 단위·의미 |
| --- | --- |
| `startTimeMs`, `endTimeMs` | Unix 밀리초, 시작보다 종료가 뒤여야 함 |
| `feeRate`, `slippageRate`, `maintenanceMarginRate` | 소수 비율, 예: `0.0004` = 0.04% |
| `marginUsageRate`, `closeRatio` | 소수 비율, 예: `0.1` = 10% |
| `stopLossPercent`, `targetPercent` 등 `Percent` 필드 | 퍼센트 값, 예: `2.0` = 2% |
| `takeProfitLevels` | 목표 오름차순, `closeRatio`의 합은 1.0 |
| `entryMode` | `ST_FLIP`, `MA_BOUNCE`, `BB_PIERCE` |
| `stopPromotionMode` | `BE_AFTER_TP1` 등 (전체 값은 소스 Enum 참고) |

전체 필드와 검증은 [`BacktestRequest`](../src/main/java/io/github/devssw/springquant/backtest/api/BacktestRequest.java), [`BacktestConfig`](../src/main/java/io/github/devssw/springquant/backtest/model/BacktestConfig.java)를 확인합니다.

## 응답 구조

요청이 유효하면 `200 OK`와 함께 [`BacktestResponse`](../src/main/java/io/github/devssw/springquant/backtest/api/BacktestResponse.java)를 반환합니다.

| 주요 필드 | 의미 |
| --- | --- |
| `symbol`, `interval`, `startTimeMs`, `endTimeMs` | 조회 조건 |
| `chartPoints` | OHLC와 볼린저밴드·SuperTrend 값(초기 계산 불가 구간은 `null`) |
| `result` | 초기/최종 자산, 수익률·승률, 수수료, MDD |
| `result.trades` | 완료 거래, 진입·청산과 분할 청산 이력 |
| `result.events` | 진입·청산·손절가 승격 등 이벤트 |
| `result.equityCurve` | 실현 손익과 수수료를 반영한 잔고 곡선 |

요청값 검증 실패 및 잘못된 JSON 형식은 `400 Bad Request`로 반환하며, 오류 응답에는 `timestamp`, `status`, `error`, `message`, `path`, `fieldErrors`가 포함될 수 있습니다.

## 테스트

`./gradlew test` 실행 후 `build/reports/tests/test/index.html`에서 테스트 리포트를 확인할 수 있습니다. API 테스트는 MockMvc를, 시장 데이터 클라이언트 테스트는 `MockRestServiceServer`를 사용하여 외부 API 호출 없이 검증합니다.