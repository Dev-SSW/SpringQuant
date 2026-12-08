# SpringQuant

> 과거 암호화폐 선물 시장 데이터로 매매 전략과 위험관리 규칙을 검증하는 Java/Spring Boot 백테스트 프로젝트입니다.

**개인 프로젝트** · 금융 도메인 · 백테스트 엔진 설계 및 테스트

## 프로젝트 소개

매매 전략을 평가하려면 진입 신호뿐 아니라 **체결 시점, 거래 비용, 가격 급변 시 청산 규칙**을 같은 기준으로 계산해야 합니다. SpringQuant는 과거 캔들 데이터를 순회하며 이러한 거래 과정을 재현하고, 조건별 결과를 비교하기 위해 제작했습니다.

Binance Futures의 과거 캔들을 가져와 Bollinger Band와 SuperTrend 기반 전략을 실행합니다. 수수료·슬리피지·레버리지와 손절·분할 익절·강제청산을 반영하며, 거래 내역과 수익률·승률·최대 낙폭(MDD)을 REST API와 웹 화면에서 확인할 수 있습니다.

**실거래 주문이나 자동 매매는 지원하지 않습니다.** 별도의 DB나 회원 인증 없이 요청마다 백테스트를 실행하고 결과를 반환합니다.

## 주요 기능

| 영역 | 구현 내용 |
| --- | --- |
| 시장 데이터 | Binance Futures Kline API의 페이지 조회 및 미완료 캔들 제외 |
| 매매 전략 | Bollinger Band·SuperTrend, `ST_FLIP`·`MA_BOUNCE`·`BB_PIERCE` 진입 모드 |
| 가상 체결 | 이전 확정 캔들의 신호로 다음 캔들 시가에 체결, 수수료·슬리피지·레버리지 반영 |
| 리스크 관리 | 시가 갭 안전 청산, 손절·강제청산, 단계별 분할 익절, 손절가 승격 |
| 결과 분석 | 거래/청산 이력, 수익률·승률·수수료·MDD, 이벤트 및 실현 잔고 기반 자산 곡선 |
| 시각화 | 캔들·기술 지표·진입/청산 마커와 결과를 웹 화면에 표시 |

## 기술 스택

| 영역 | 기술 |
| --- | --- |
| Backend | Java 21, Spring Boot 4.1.0, Spring Web MVC |
| API · Validation | Spring RestClient, Jakarta Bean Validation, Swagger/OpenAPI |
| Calculation | Java 기반 지표·포지션·손익 계산 모듈 |
| Test | JUnit 5, Mockito, MockMvc, MockRestServiceServer |
| Frontend | HTML, CSS, JavaScript, Lightweight Charts |

## 도메인 모델

![SpringQuant 도메인 모델](docs/images/springquant-domain-model.svg)

영속 데이터베이스를 사용하지 않으므로 ERD 대신 **설정 → 실행 → 결과**의 객체 관계를 나타냈습니다. `BacktestConfig`와 결과 객체는 불변 데이터 중심으로 관리하고, 포지션의 수량·손절가처럼 실행 중 바뀌는 상태는 `OpenPosition`에 모았습니다.

## 핵심 설계와 검증

**미래 데이터 참조 방지.** 이전 확정 캔들(`i-1`)의 지표와 신호로 판단하고, 다음 캔들(`i`)의 시가에서 체결합니다. 미래 캔들의 종가를 미리 알고 거래하는 상황을 방지하기 위한 시점 분리입니다.

**보수적 위험관리.** 보유 포지션의 시가 갭 안전 청산을 먼저 검사하고, 추세 반전 청산과 신규 진입 판단을 거쳐 캔들 내부 위험관리를 수행합니다. 동일 캔들에서 손절·강제청산과 익절 조건이 겹치면 불리한 청산을 먼저 처리합니다. 익절 후 예약된 손절가 승격은 다음 캔들에 적용합니다.

**계산 책임 분리.** `MarketDataClient`로 외부 데이터 조회를 추상화하고, 신호 판단·체결가 계산·포지션 위험관리·결과 집계를 역할별 클래스로 분리했습니다. 핵심 계산은 HTTP 요청 없이 테스트할 수 있습니다.

**성과 지표의 범위.** 자산 곡선과 MDD는 진입 수수료 및 청산 시 **실현 손익이 반영된 잔고**를 기준으로 계산합니다. 미실현 손익을 포함하는 평가자산 기준 최대 낙폭과는 다를 수 있습니다.

## 백테스트 실행 흐름

<details>
<summary><b>캔들별 신호·진입·청산 처리 순서 보기</b></summary>

![SpringQuant 백테스트 실행 흐름](docs/images/springquant-backtest-flow.svg)

</details>

1. 입력값을 검증하고 Binance Futures에서 완료된 과거 캔들을 조회합니다.
2. Bollinger Band·SuperTrend를 계산한 뒤 이전 캔들의 확정 신호를 평가합니다.
3. 다음 캔들에서 시가 안전 청산, 추세 반전, 신규 진입, 강제청산·손절, 분할 익절 순서로 처리합니다.
4. 종료 시 잔여 포지션을 마지막 캔들 종가에 정리하고, 거래·이벤트·자산 곡선을 집계합니다.

## 관련 문서

- [백테스트 설계와 위험관리 규칙](docs/backtest-design.md)
- [백테스트 API 요청·응답 예시](docs/api-usage.md)
- [OCI 배포 기록 (운영 종료)](docs/deployment.md)

> 모든 거래 결과는 과거 OHLC 캔들로 계산한 시뮬레이션입니다. 실제 거래소 체결, 유동성 및 시장 충격을 동일하게 재현하지는 않습니다.