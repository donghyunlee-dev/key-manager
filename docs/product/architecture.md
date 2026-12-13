# 아키텍처 설계

## 최종 실행 구조

인터넷 → HTTPS Nginx → Docker Compose network

- frontend: React build 정적 파일을 Nginx가 제공
- backend: Java 25 Spring Boot API
- database: PostgreSQL
- secret: Google Secret Manager
- host: Compute Engine VM 1대

외부 공개 포트는 80과 443만 사용한다. Spring Boot와 PostgreSQL 포트는 외부에 공개하지 않는다.

## VM 구성

- 리전: asia-northeast3 권장
- 존: 동일 리전의 단일 존
- 운영체제: Ubuntu 24.04 LTS 또는 최신 Ubuntu LTS 이미지
- 머신: e2-small로 시작, 메모리 부족 시 e2-medium으로 상향
- 부팅 디스크: 30GB 이상 balanced persistent disk
- 백업: Persistent Disk snapshot과 PostgreSQL 논리 백업
- 배포: 승인된 GitHub commit을 VM에서 Docker Compose로 교체
- 장애 복구: 이전 이미지와 DB 백업을 이용한 수동 복구

## Backend 경계

keymanager/auth, user, platform, credential, permission, audit, config feature로 분리한다. 각 feature는 domain, application, adapter.in, adapter.out으로 나눈다.

## Frontend 경계

frontend/src/app, modules/auth, modules/user, modules/platform, modules/credential, modules/audit, pages, shared/api, shared/components, shared/hooks, shared/styles로 나눈다.

## 의존성 규칙

- domain은 Spring, JPA, React에 의존하지 않는다.
- application은 외부 시스템의 Port만 사용한다.
- adapter는 Port 구현체다.
- feature 간 직접 DB 접근을 금지한다.
- Secret 원문은 필요한 유스케이스 경계를 넘는 시간을 최소화한다.

## 네트워크 경계

- Nginx만 80·443 listen
- Spring Boot는 Docker 내부 8080
- PostgreSQL은 Docker 내부 5432
- GCP 방화벽은 80·443 허용
- SSH는 IAP 또는 승인된 관리자 IP만 허용
- DB 5432와 Spring Boot 8080은 외부 차단

## 트랜잭션·백업

DB 변경과 audit_log 기록은 하나의 DB transaction으로 처리한다. PostgreSQL 데이터는 정기 논리 백업과 디스크 snapshot을 모두 사용한다. Secret Manager 실패 시 Credential 생성·수정은 실패 처리한다.
