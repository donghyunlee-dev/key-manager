# 개발 착수 전 점검

## 문서 준비

- [x] 제품 개요
- [x] PRD
- [x] 아키텍처
- [x] 데이터베이스
- [x] 보안 기준
- [x] 화면 ID 문서
- [x] Phase 업무 세트
- [x] 로그인·잠금·관리자 정책 인터뷰
- [x] 사용자 메뉴·역할 정책 인터뷰
- [x] 세션 유휴 시간 인터뷰
- [x] 감사 보존 정책 범위 제외
- [x] 플랫폼 관리 권한 승계 정책
- [x] 동일 URL 플랫폼 중복 등록 정책
- [x] 복구 기능 제외 및 관리자 이력 정책
- [x] 단일 GCP 프로젝트 운영 정책
- [x] Compute Engine VM 최종 선택
- [x] GCP 운영 관리자·승인 검토자 권한 정책
- [x] PH-AUTH-LOGIN의 인증 API·사용자 DB·부트스트랩 검증 계약 점검
- [x] 첫 Phase를 ready로 전환
- [ ] PH-AUTH-LOGIN 구현 및 로컬 검증
- [ ] 운영 배포 전 VM 사양·리전·도메인 입력값 확정 및 운영 Secret 권한·복구 검증

## 최종 운영 기준

Compute Engine VM 1대에 Docker Compose로 Nginx, React 정적 파일, Spring Boot Backend, PostgreSQL을 운영한다. 개발 완료 후 검증하고 승인된 commit을 동일 VM에 배포한다. Secret Manager는 외부 계정 Secret과 운영 설정값을 저장하는 용도로 사용한다.

## 비용·운영 판단

Cloud Run은 scale-to-zero 장점이 있지만 Cloud SQL이 별도 상시 비용과 설정을 요구한다. 현재는 소규모 사내 서비스이며 트래픽이 작으므로 VM 1대에 애플리케이션과 PostgreSQL을 함께 구성해 초기 리소스 수와 고정비를 줄인다. 단일 VM 장애 위험은 Persistent Disk 백업과 DB 논리 백업으로 보완한다.

## 첫 개발 작업

[PH-AUTH-LOGIN](../spec-kit/phases/PH-AUTH-LOGIN/spec.md)에서 프로젝트 소유자가 이름·팀·로그인 ID·일회성 초기 비밀번호를 직접 지정해 첫 ADMIN을 만드는 초기화 경로와 로그인·세션 API를 먼저 구현한다. 실제 입력은 실행 시에만 전달한다. 아래 백엔드 명령을 지원하는 파일은 이 Phase에서 추가한다.

| 대상 | 구현 시 제공할 기준 |
|---|---|
| 백엔드 | `backend/`의 Java 25 Spring Boot 프로젝트와 Gradle Wrapper. `backend/`에서 `./gradlew test` 또는 Windows의 `.\gradlew.bat test`로 검증한다. |
| 로컬 H2 | `local`과 `test`는 H2 메모리 DB에서 H2용 Flyway SQL을 실행한다. 기본 개발·테스트는 Docker와 GCP 자격 증명 없이 실행한다. |
| PostgreSQL 검증 | 루트 `compose.local.yaml`의 일회용 `db` 서비스를 `docker compose -f compose.local.yaml up -d db`로 띄우고 `backend/`의 `./gradlew postgresIntegrationTest` 또는 Windows의 `.\gradlew.bat postgresIntegrationTest`를 실행한다. 운영용 PostgreSQL 마이그레이션을 검증한다. |
| 로컬 앱 | `backend/`에서 `./gradlew bootRun --args="--spring.profiles.active=local"` 또는 Windows의 `.\gradlew.bat bootRun --args="--spring.profiles.active=local"`로 실행한다. 로컬 DB는 H2를 사용하고 초기 관리자 테스트 입력값은 시작 시 주입한다. |
| 프런트엔드 | PH-FRONTEND-SHELL에서 `frontend/`, npm 잠금 파일, `npm ci`와 `npm run build` 경로를 제공한다. |
| 로컬 Secret | 운영 접두사·비밀번호·GCP 키 없이 임시 값을 실행 시 생성한다. Credential 저장을 구현하는 Phase의 자동 검증에는 Secret 포트 대역을 사용한다. |

Java 25를 지원하는 안정 버전을 선택하고 Gradle Wrapper·의존성 설정·npm 잠금 파일에 기록한다. 첫 ADMIN으로 제한 세션 로그인, 초기화 재실행, 로그아웃과 5회 실패 잠금을 검증한다. 이어서 PH-FRONTEND-SHELL에서 브라우저 로그인 화면을 연결하고 PH-AUTH-PASSWORD에서 관리자가 직접 최초 비밀번호를 바꿔 일반 세션을 받는 흐름을 완성한다. 그다음 사용자 등록·역할 변경을 개발하고 플랫폼·계정·공유 기능으로 진행한다.

## 운영 승인

GCP 프로젝트·결제, VM 사양·리전·도메인과 운영 Secret 권한은 운영 구성과 배포 승인 단계에서 확정한다. 첫 로컬 개발은 H2와 테스트 입력으로 진행한다. 운영 승인 전에 실제 PostgreSQL의 빈 스키마 설치와 이전 버전에서의 업그레이드를 모두 검증한다. GCP 지정 DB에는 PostgreSQL용 스크립트를 `vault`에 적용한다. 운영 배포 전에 승인 커밋 재현성, 초기 관리자 접근 복구, DB 복구 후 Secret 참조 가용성을 검증한다. [미확정 정책 목록](open-decisions.md)
