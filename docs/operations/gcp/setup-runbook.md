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

Docker volume으로 PostgreSQL 데이터를 보존한다.

- DB: keymanager
- 사용자: keymanager-app
- 외부 포트 공개: 금지
- schema: Flyway가 관리
- backup: pg_dump를 별도 위치에 주기 저장
- PostgreSQL 최초 초기화 시 운영 DB 암호를 Secret Manager에서 승인된 시작 프로세스로 읽어 컨테이너의 제한된 임시 메모리 파일로 전달한다. 파일은 초기화 후 제거한다. 애플리케이션 접속 역할과 migration·복구 역할을 분리한다. 기존 volume 재사용 시 초기화 값을 다시 적용하지 않으며 비밀번호 변경은 별도 절차로 수행한다.

## Secret Manager

운영 설정 Secret ID는 `km-prod-db-password`와 초기 비밀번호 접미사를 위한 `km-prod-initial-password-suffix`, Credential ID는 `km-prod-credential-<uuid>` 형식을 사용한다. 개발용은 별도 DB·런타임 계정과 `km-dev-` 접두사를 사용한다. 저장 경로는 Cloud 리소스 이름으로 조합하고 Secret ID 자체에는 슬래시를 사용하지 않는다.

| 작업 | 주체 | 권한 범위 |
|---|---|---|
| 기동·사용자 초기화에 필요한 운영 설정 읽기 | VM 런타임 | DB와 초기 비밀번호 접미사 설정 Secret의 `secretmanager.versions.access` |
| Credential Secret 생성 | VM 런타임 | 프로젝트의 `secretmanager.secrets.create`만 포함한 커스텀 역할. 생성 권한은 새 Secret의 상위 프로젝트에 적용되므로 접두사 조건으로 대체할 수 없다. |
| Credential 버전 추가·조회·조정 메타데이터 | VM 런타임 | 해당 환경 Credential 리소스만 대상으로 `secretmanager.versions.add`, `secretmanager.versions.access`, `secretmanager.versions.get`, `secretmanager.versions.list` |
| 보존 기간이 지난 버전 정리 | 지정 운영 주체 | 승인된 대상에 한해 버전 비활성화·폐기 권한 |

Credential 범위는 리소스 유형과 환경 접두사를 확인하는 IAM Conditions로 제한한다. Secret 생성 권한이 프로젝트에 적용되는 점을 승인 항목에 포함한다. IAM과 앱 모두에서 환경·Credential 식별자가 일치하는지 검증한다. 런타임에는 Secret 전체 삭제, 버전 폐기·비활성화, IAM 변경 권한을 부여하지 않는다. 운영 런타임으로 신규·갱신·조회가 성공하고 개발 Secret 및 정리 작업에 대한 접근이 거부되는지 검증한 뒤 서비스에 연결한다.

[Google Cloud IAM](https://docs.cloud.google.com/secret-manager/docs/access-control) · [Secret Manager v1](https://docs.cloud.google.com/secret-manager/docs/reference/rpc/google.cloud.secretmanager.v1)

## HTTPS

승인된 진입 경로에 운영 도메인을 연결한다. 직접 공개 VM을 승인한 경우 DNS A 레코드를 고정 외부 IP로 연결한다. VM에서 Nginx와 Let's Encrypt 인증서를 설정한다. 인증서 자동 갱신과 만료 모니터링을 확인한다.

## 백업

- Persistent Disk snapshot 정책 생성
- PostgreSQL 논리 백업 주기 설정
- 백업 파일을 승인된 별도 위치에 암호화해 보관하고 복구 담당자만 접근하도록 한다.
- RPO·RTO와 백업 보존 기간을 확정한다. 보유한 복구 지점의 DB가 참조하는 Credential Secret 버전을 함께 보존한다.
- 월 1회 복구 테스트
- 격리된 복구 환경에서 DB와 정확한 Secret 버전 참조, 읽기·복사, 감사 재개를 검증한다.
- 백업 결과, 복구 시간과 확인한 복구 지점, 참조 검증 및 운영 전환 결정을 기록한다.
