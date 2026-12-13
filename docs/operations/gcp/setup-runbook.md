# GCP Compute Engine VM 설정 Runbook

## 최종 구성

GCP 프로젝트 1개, Compute Engine VM 1대, Docker Compose 1개로 운영한다.

VM 내부:

- Nginx: HTTPS와 React 정적 파일
- Spring Boot Java 25: 내부 8080
- PostgreSQL: 내부 5432
- Secret Manager: 외부 Secret과 DB 비밀번호 저장

## 프로젝트와 결제

Console 메뉴: 프로젝트 선택기 → 새 프로젝트

프로젝트 이름과 전역 고유 프로젝트 ID를 입력한다. 생성 후 결제 → 내 프로젝트에서 결제 계정을 연결한다.

확인:

- 프로젝트 ID·번호 기록
- 결제 활성 상태
- 운영 관리자와 승인 검토자 Google 계정 준비

공식:
https://cloud.google.com/resource-manager/docs/creating-managing-projects
https://cloud.google.com/billing/docs/how-to/manage-billing-account

## API 활성화

Console 메뉴: API 및 서비스 → 라이브러리

다음 API를 사용 설정한다.

- Compute Engine API
- Secret Manager API
- Cloud Logging API
- Cloud Monitoring API
- IAM Service Account Credentials API
- Cloud Resource Manager API
- Service Usage API

초기 VM 직접 배포에는 Cloud Run, Cloud SQL, Artifact Registry, Cloud Build API를 활성화하지 않는다.

공식:
https://cloud.google.com/service-usage/docs/enable-disable

## 서비스 계정

Console 메뉴: IAM 및 관리자 → 서비스 계정 → 서비스 계정 만들기

입력:

- 이름: key-manager-runtime
- ID: key-manager-runtime
- 설명: VM runtime identity

VM runtime 서비스 계정에 Secret Manager Secret Accessor를 필요한 Secret 단위로 부여한다. JSON key는 만들지 않는다.

운영 관리자와 승인 검토자는 동일한 VM 관리·Secret 관리·배포 권한을 갖도록 IAM을 구성한다.

## VM 생성

Console 메뉴: Compute Engine → VM 인스턴스 → 인스턴스 만들기

설정:

- 이름: key-manager-vm
- 리전: asia-northeast3
- 존: asia-northeast3-a
- 머신 타입: e2-small
- 부팅 디스크: Ubuntu 24.04 LTS, balanced persistent disk, 30GB
- 방화벽: HTTP와 HTTPS 허용
- 외부 IPv4: 운영 도메인을 사용할 경우 고정 외부 IP 예약
- 서비스 계정: key-manager-runtime

생성 후 SSH는 승인된 IP만 허용하거나 IAP 방식으로 제한한다. 공개 SSH 0.0.0.0/0은 사용하지 않는다.

공식:
https://cloud.google.com/compute/docs/instances/create-start-instance
https://cloud.google.com/compute/docs/create-linux-vm-instance

## 방화벽

Console 메뉴: VPC 네트워크 → 방화벽 → 방화벽 규칙 만들기

허용:

- tcp:80 from 0.0.0.0/0
- tcp:443 from 0.0.0.0/0

제한:

- tcp:22는 IAP 또는 관리자 IP만
- tcp:8080 차단
- tcp:5432 차단

## VM 기본 설정

SSH 후 다음을 수행한다.

1. Ubuntu 패키지 업데이트
2. Docker Engine과 Docker Compose plugin 설치
3. 시간대와 로그 rotation 확인
4. 애플리케이션 배포 디렉터리 생성
5. 승인된 GitHub commit checkout
6. 운영 Secret은 Secret Manager에서 읽는 방식으로 구성

Nginx만 외부 80·443을 listen한다.

## PostgreSQL

Docker volume으로 PostgreSQL 데이터를 보존한다.

- DB: keymanager
- 사용자: keymanager-app
- 외부 포트 공개: 금지
- schema: Flyway가 관리
- backup: pg_dump를 별도 위치에 주기 저장

## Secret Manager

Console 메뉴: Secret Manager → Secret 만들기

최소 Secret:

- key-manager/db-password
- key-manager/session-secret
- key-manager/external/credential-id

Secret 선택 → 권한 → 주 구성원 추가에서 key-manager-runtime에 Secret Manager Secret Accessor를 부여한다. VM은 Application Default Credentials를 사용하며 서비스 계정 JSON key 파일은 만들지 않는다.

## HTTPS

운영 도메인의 DNS A 레코드를 VM 고정 외부 IP로 연결한다. VM에서 Nginx와 Let's Encrypt 인증서를 설정한다. 인증서 자동 갱신과 만료 모니터링을 확인한다.

## 백업

- Persistent Disk snapshot 정책 생성
- PostgreSQL 논리 백업 주기 설정
- 백업 파일을 VM 디스크와 다른 위치에 보관
- 월 1회 복구 테스트
- 백업 결과와 복구 결과 기록
