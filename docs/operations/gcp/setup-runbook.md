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

VM 런타임 서비스 계정에는 아래 Secret Manager 권한을 적용한다. VM에 cloud-platform OAuth scope를 설정하고 Application Default Credentials를 사용한다. JSON key는 만들지 않는다.

운영 관리자와 승인 검토자는 동일한 VM 관리·Secret 관리·배포 권한을 갖도록 IAM을 구성한다.

## VM 생성

Console 메뉴: Compute Engine → VM 인스턴스 → 인스턴스 만들기

설정:

- 이름: key-manager-vm
- 리전: asia-northeast3
- 존: asia-northeast3-a
- 머신 타입: e2-small
- 부팅 디스크: Ubuntu 24.04 LTS, balanced persistent disk, 30GB
- 방화벽: 승인된 서비스 도달 범위에서 HTTP 리디렉션과 HTTPS 사용
- 외부 IPv4: 승인된 HTTPS 진입 경로가 직접 공개 VM인 경우 고정 외부 IP 예약
- 서비스 계정: key-manager-runtime

생성 후 SSH는 승인된 IP만 허용하거나 IAP 방식으로 제한한다. 공개 SSH 0.0.0.0/0은 사용하지 않는다.

공식:
https://cloud.google.com/compute/docs/instances/create-start-instance
https://cloud.google.com/compute/docs/create-linux-vm-instance

## 방화벽

Console 메뉴: VPC 네트워크 → 방화벽 → 방화벽 규칙 만들기

서비스 도달 범위를 [미확정 정책 목록](../../product/open-decisions.md)의 OPEN-OPS-002에서 승인한 뒤 방화벽을 설정한다. 승인된 진입 경로에만 443을 허용하고, 80은 HTTPS 리디렉션과 인증서 발급 방식에 필요한 범위로 제한한다.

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

기존 GCP 운영 구성의 PostgreSQL에서 승인된 대상 DB에 접속한다. 기본 대상 DB 이름은 `keymanager`이며, 실제 지정된 이름으로 확인한다. VM에서 직접 운영하는 PostgreSQL은 Docker volume으로 유지하고 외부에 5432를 공개하지 않는다.

### vault 스키마 최초 준비

1. DBA가 승인된 DB 이름, 서버, 접속 역할을 확인한다.
2. `keymanager-migrator`와 `keymanager-app` 역할을 준비한다. 마이그레이션 역할의 비밀번호는 배포 주체가 전달하고, 앱 실행 프로세스에는 앱 역할의 설정을 전달한다.
3. 새 대상이라면 DBA가 `vault` 스키마를 만든다. 아래는 예시 역할명이며 대상 DB에 접속한 상태에서 한 번 실행한다.

```sql
CREATE SCHEMA vault AUTHORIZATION "keymanager-migrator";
GRANT USAGE ON SCHEMA vault TO "keymanager-app";
```

4. 이미 `vault`가 있으면 소유자와 Key Manager의 `vault.flyway_schema_history` 존재 여부를 먼저 확인한다. Key Manager가 관리 중인 스키마는 이력을 검증한 뒤 다음 버전부터 적용한다. 이력 없이 객체가 있는 스키마는 담당자가 확인한 뒤 편입 여부를 정한다.
5. PostgreSQL용 마이그레이션에 새 테이블·시퀀스별 앱 역할의 목적별 권한을 반영한다. 테스트 환경도 동일 이름의 역할을 준비하고 같은 SQL을 적용한다. `audit_log`에는 앱의 조회·추가만 허용한다. 다른 스키마 및 Flyway 이력 테이블에는 앱 쓰기 권한을 주지 않는다.

기존 Docker volume을 사용하면 PostgreSQL 초기 비밀번호 설정을 다시 적용하지 않는다. 새 인스턴스를 초기화하는 경우에도 운영 DB 암호는 승인된 시작 과정으로 주입한다. 백업과 마이그레이션은 [배포 Runbook](deployment-runbook.md)을 따른다. [PostgreSQL CREATE SCHEMA](https://www.postgresql.org/docs/18/sql-createschema.html) · [스키마 권한](https://www.postgresql.org/docs/18/ddl-schemas.html)

## Secret Manager

앱 런타임 설정 Secret ID는 `km-prod-db-password`와 `km-prod-initial-password-suffix`다. 배포 주체 전용 DB 마이그레이션 자격 증명은 `km-prod-db-migrator-password`로 구분한다. Credential ID는 `km-prod-credential-<uuid>` 형식을 사용한다. 개발용은 별도 DB·런타임 계정과 `km-dev-` 접두사를 사용한다. 저장 경로는 Cloud 리소스 이름으로 조합하고 Secret ID 자체에는 슬래시를 사용하지 않는다.

| 작업 | 주체 | 권한 범위 |
|---|---|---|
| 기동·사용자 초기화에 필요한 운영 설정 읽기 | VM 런타임 | DB와 초기 비밀번호 접미사 설정 Secret의 `secretmanager.versions.access` |
| PostgreSQL 마이그레이션 암호 읽기 | 승인된 배포 주체 | 마이그레이션 자격 증명 Secret의 읽기 권한 |
| Credential Secret 생성 | VM 런타임 | 프로젝트의 `secretmanager.secrets.create`만 포함한 커스텀 역할. 생성 권한은 새 Secret의 상위 프로젝트에 적용되므로 접두사 조건으로 대체할 수 없다. |
| Credential 버전 추가·조회·조정 메타데이터 | VM 런타임 | 해당 환경 Credential 리소스만 대상으로 `secretmanager.versions.add`, `secretmanager.versions.access`, `secretmanager.versions.get`, `secretmanager.versions.list` |
| 보존 기간이 지난 버전 정리 | 지정 운영 주체 | 승인된 대상에 한해 버전 비활성화·폐기 권한 |

Credential 범위는 리소스 유형과 환경 접두사를 확인하는 IAM Conditions로 제한한다. Secret 생성 권한이 프로젝트에 적용되는 점을 승인 항목에 포함한다. IAM과 앱 모두에서 환경·Credential 식별자가 일치하는지 검증한다. 런타임에는 Secret 전체 삭제, 버전 폐기·비활성화, IAM 변경 권한을 부여하지 않는다. 운영 런타임으로 신규·갱신·조회가 성공하고 개발 Secret 및 정리 작업에 대한 접근이 거부되는지 검증한 뒤 서비스에 연결한다.

[Google Cloud IAM](https://docs.cloud.google.com/secret-manager/docs/access-control) · [Secret Manager v1](https://docs.cloud.google.com/secret-manager/docs/reference/rpc/google.cloud.secretmanager.v1)

## HTTPS

승인된 진입 경로에 운영 도메인을 연결한다. 직접 공개 VM을 승인한 경우 DNS A 레코드를 고정 외부 IP로 연결한다. VM에서 Nginx와 Let's Encrypt 인증서를 설정한다. 인증서 자동 갱신과 만료 모니터링을 확인한다.

## 백업

- Persistent Disk snapshot 정책 생성
- 승인된 PostgreSQL 논리 백업 주기를 설정하고 공유 DB에서는 Key Manager의 `vault` 논리 백업을 별도로 관리
- 백업 파일을 승인된 별도 위치에 암호화해 보관하고 복구 담당자만 접근하도록 한다.
- RPO·RTO와 백업 보존 기간을 확정한다. 보유한 복구 지점의 DB가 참조하는 Credential Secret 버전을 함께 보존한다.
- 월 1회 복구 테스트
- 격리된 복구 환경에서 DB와 정확한 Secret 버전 참조, 읽기·복사, 감사 재개를 검증한다.
- 백업 결과, 복구 시간과 확인한 복구 지점, 참조 검증 및 운영 전환 결정을 기록한다.
