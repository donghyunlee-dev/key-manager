# GCP 최초 설정 Runbook

## 범위

한 개의 GCP 프로젝트에 Cloud Run, Cloud SQL for PostgreSQL, Artifact Registry, Secret Manager, Cloud Build를 구성한다. 개발 완료 후 같은 Cloud Run 서비스에 배포한다.

## 시작 전 준비

Google 계정, 프로젝트 생성 또는 IAM 권한, 결제 연결 권한, GitHub 저장소 연결 권한, 운영 관리자 1명과 승인 검토자 1명의 Google 계정을 준비한다.

## 프로젝트와 결제

Console 메뉴: 프로젝트 선택기 → 새 프로젝트

입력:

- 프로젝트 이름: config-template.md 값
- 프로젝트 ID: 전역 고유 ID
- 조직·폴더: 회사 정책이 있으면 지정

생성 후 메뉴: 결제 → 내 프로젝트 → 대상 프로젝트 → 결제 계정 연결

확인:

- 프로젝트 선택기에 대상 프로젝트 표시
- 결제 → 개요에서 결제 사용 상태 확인
- 프로젝트 ID와 프로젝트 번호 기록

공식:
https://cloud.google.com/resource-manager/docs/creating-managing-projects
https://cloud.google.com/billing/docs/how-to/manage-billing-account

## API 활성화

Console 메뉴: API 및 서비스 → 라이브러리

다음 API를 검색해 각각 사용 설정한다.

- Cloud Run Admin API
- Cloud Build API
- Artifact Registry API
- Cloud SQL Admin API
- Secret Manager API
- Compute Engine API
- Service Usage API
- IAM Service Account Credentials API

공식:
https://cloud.google.com/service-usage/docs/enable-disable

## 리전

Cloud Run, Cloud SQL, Artifact Registry, Cloud Build 트리거를 같은 리전에 둔다. 한국 사용자를 기준으로 asia-northeast3 (Seoul)을 권장하지만 최종값은 config-template.md에 확정한다.

## 서비스 계정

Console 메뉴: IAM 및 관리자 → 서비스 계정 → 서비스 계정 만들기

런타임 서비스 계정:

- ID: key-manager-runtime
- 설명: Cloud Run runtime identity

배포 서비스 계정:

- ID: key-manager-deployer
- 설명: Cloud Build deploy identity

JSON key는 만들지 않는다. Cloud Run은 runtime identity로 Google API에 접근하고, 배포자는 별도 deployer identity를 사용한다.

공식:
https://cloud.google.com/run/docs/securing/service-identity

## Artifact Registry

Console 메뉴: Artifact Registry → 저장소 → 저장소 만들기

설정:

- 이름: key-manager
- 형식: Docker
- 모드: Standard
- 위치 유형: Region
- 리전: Cloud Run과 동일
- 암호화: Google-managed encryption key

배포 서비스 계정에 IAM 및 관리자 → IAM → key-manager-deployer → Artifact Registry Writer를 부여한다. 런타임 계정에는 image push 권한을 부여하지 않는다.

공식:
https://cloud.google.com/artifact-registry/docs/repositories/create-repos

## Cloud SQL PostgreSQL

Console 메뉴: Cloud SQL → 인스턴스 → 인스턴스 만들기 → PostgreSQL 선택

초기 설정:

- 에디션: Enterprise
- preset: Sandbox 또는 승인된 소규모 운영 preset
- 인스턴스 ID: key-manager-db
- 리전: Cloud Run과 동일
- 가용성: Single zone
- 자동 백업: 활성화
- 자동 저장용량 증가: 활성화
- 공개 IP: 사용하지 않음 권장
- 삭제 방지: 운영 데이터 생성 후 활성화

인스턴스 생성 후 메뉴: Cloud SQL → 인스턴스 → key-manager-db → 데이터베이스 → 데이터베이스 만들기

- 데이터베이스 이름: keymanager
- 기본 postgres 데이터베이스는 애플리케이션에 사용하지 않는다.

메뉴: Cloud SQL → 인스턴스 → key-manager-db → 사용자 → 사용자 추가

- 인증: Built-in authentication
- 사용자 이름: keymanager-app
- 비밀번호: Secret Manager에만 저장할 임시 입력값

Cloud Run 연결은 Cloud Run 서비스 설정의 컨테이너, 네트워킹, 보안 → 연결 → Cloud SQL 연결에서 key-manager-db를 추가한다.

공식:
https://cloud.google.com/sql/docs/postgres/create-instance
https://cloud.google.com/sql/docs/postgres/create-manage-databases
https://cloud.google.com/sql/docs/postgres/connect-instance-cloud-run

## Secret Manager

Console 메뉴: Secret Manager → Secret 만들기

초기 Secret 이름 예시:

- key-manager/db-password
- key-manager/session-secret
- key-manager/external/credential-id

설정:

- 복제: Automatic
- 암호화: Google-managed encryption
- 변경 시 새 숫자 version 생성
- 실제 외부 비밀번호는 Secret 원문으로만 저장

Secret 선택 후 메뉴: 권한 → 주 구성원 추가

- 주 구성원: key-manager-runtime 서비스 계정
- 역할: Secret Manager Secret Accessor
- Secret 단위로 최소 권한 부여

개발 검증 Secret과 실제 운영 Secret은 이름과 IAM 권한으로 구분한다. Cloud Run 연결 시 숫자 version을 고정하고 latest는 사용하지 않는다.

공식:
https://cloud.google.com/secret-manager/docs/create-secret-quickstart
https://cloud.google.com/secret-manager/docs/access-control
https://cloud.google.com/run/docs/configuring/services/secrets

## Cloud Run 최초 서비스

Console 메뉴: Cloud Run → 서비스 → 서비스 배포

설정:

- 배포 방식: 컨테이너 이미지
- 서비스 이름: key-manager
- 리전: Cloud SQL·Artifact Registry와 동일
- 수신 트래픽: All
- 인증: 애플리케이션 로그인을 사용하므로 공개 호출 허용
- 실행 환경: Second generation
- 서비스 계정: key-manager-runtime
- CPU: 1
- 메모리: 512MiB
- 최소 인스턴스: 0
- 최대 인스턴스: 3
- 동시성: 80
- 컨테이너 포트: 8080

컨테이너, 네트워킹, 보안 → 연결 → Cloud SQL 연결에서 key-manager-db를 추가한다. 비민감 설정만 환경변수로 입력하고 DB 비밀번호·Secret은 Secret 참조로 연결한다.

생성 후 Cloud Run → key-manager → 로그에서 startup, DB, Secret 접근 결과를 확인한다.

공식:
https://cloud.google.com/run/docs/deploying
https://cloud.google.com/run/docs/configuring/services/cloud-sql
