# SpringQuant — OCI 배포 및 운영 기록

[README로 돌아가기](../README.md)

> **운영 종료.** 이 문서는 과거 SpringQuant 애플리케이션을 Oracle Cloud Infrastructure(OCI)에 배포했던 방식을 정리한 기록입니다. 현재 서비스 접속이나 자동 배포가 가능하다는 의미는 아닙니다.

SpringQuant는 백테스트 계산과 금융 도메인 규칙의 검증을 목적으로 제작했습니다. 배포 단계에서는 규모에 맞춰 **Docker나 데이터베이스 없이 Java JAR를 직접 실행**하는 단순한 구성을 사용했습니다.

## 배포 구성

| 항목 | 적용 방식 |
| --- | --- |
| 서버 | OCI Compute, Ubuntu |
| 애플리케이션 | JDK 21 환경에서 Spring Boot JAR 직접 실행 |
| 배포 | 로컬 빌드 후 SCP/FileZilla로 JAR 수동 전송 |
| 프로세스 관리 | `systemd` 서비스 등록 및 `Restart=on-failure` |
| 웹 접근 | Nginx Reverse Proxy → `127.0.0.1:8080` |
| HTTPS | Let's Encrypt / Certbot |
| 상태 확인 | `/actuator/health` HTTP 응답 |
| 기본 보안 | SSH 및 Nginx 로그에 Fail2Ban 적용 |
| 리소스 제한 | JVM 최대 힙 192MB, systemd `MemoryHigh=300M`, `MemoryMax=400M` 설정 |

## 배포 절차

1. 로컬에서 Gradle로 애플리케이션 JAR를 빌드했습니다.
2. SCP 또는 파일 전송 도구로 OCI 인스턴스의 `/home/ubuntu/springquant`에 JAR를 업로드했습니다.
3. 실행 프로필(`backtest`)과 서버 바인딩 주소·포트를 환경 파일로 분리했습니다.
4. `systemd`를 통해 Java 프로세스를 등록해 재시작 정책과 메모리 제한을 설정했습니다.
5. Nginx가 외부 HTTPS 요청을 로컬 애플리케이션 포트로 전달하도록 구성했습니다.
6. `/actuator/health` 확인, `systemd` 상태·로그 확인, Fail2Ban 설정을 통해 기본 운영 상태를 점검했습니다.

```text
Client / Browser
      │ HTTPS
      ▼
Nginx (Reverse Proxy)
      │ localhost:8080
      ▼
Spring Boot (JAR + systemd)
      │
      └── HTTPS → Binance Futures Kline API (외부 시장 데이터 조회)
```

위 구조는 **과거 운영 구성의 요약**으로, README의 주요 아키텍처 도형을 대신하는 별도의 상세 자료입니다. 애플리케이션은 데이터를 요청 시 메모리에서 계산하며 영속 DB를 사용하지 않았습니다.

## 서비스 설정과 확인

```bash
# 배포 시 기록된 주요 환경 설정
SPRING_PROFILES_ACTIVE=backtest
SERVER_ADDRESS=127.0.0.1
SERVER_PORT=8080
```

```bash
# systemd 서비스 및 로그 확인에 사용한 명령어
sudo systemctl status springquant
sudo journalctl -u springquant -f
curl http://127.0.0.1:8080/actuator/health
```

JAR 교체 시에는 서비스 중지 → 파일 교체 → 서비스 재시작 방식으로 수동 반영했습니다. **GitHub Actions/Jenkins 기반 CI/CD는 이 프로젝트의 배포 과정에 포함되지 않았습니다.**

## 운영 범위와 한계

- 소규모 개인 백테스트 서비스에 맞춘 단일 인스턴스 기반 실행 구조입니다.
- `systemd`의 재시작 정책은 프로세스 종료에 대한 대응이며, 무중단 배포나 다중 인스턴스 장애 조치 구조는 아닙니다.
- `/actuator/health` 응답은 기본 실행 상태를 확인하는 용도이며, Binance API의 데이터 정상성이나 전략 계산 결과까지 보장하지 않습니다.
- 운영은 이미 종료됐으며, 과거 배포의 접근 주소나 서버 자격 증명을 저장소에 공개하지 않습니다.