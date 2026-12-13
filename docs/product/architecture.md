# 아키텍처 설계

## 최종 실행 구조

승인된 서비스 진입 경로 → HTTPS Nginx → Docker Compose network

- frontend: React build 정적 파일을 Nginx가 제공
- backend: Java 25 Spring Boot API
- database: GCP 운영 PostgreSQL의 `vault` 스키마
- secret: Google Secret Manager
- host: Compute Engine VM 1대

외부 공개 포트는 80과 443만 사용한다. Spring Boot와 PostgreSQL 포트는 외부에 공개하지 않는다.

## 로컬 개발과 테스트

`backend/`는 Java 25·Gradle Wrapper·Spring Boot, `frontend/`는 React·Vite와 npm 잠금 파일을 사용한다. 로컬 앱과 빠른 테스트는 H2 메모리 DB를 부팅하고 H2용 Flyway 스크립트를 실행한다. PostgreSQL 마이그레이션과 동시성·권한 검증은 별도의 PostgreSQL 테스트 프로필에서 실행한다. 테스트는 검증용 입력을 생성하고 Credential의 자동 검증에는 Secret 포트 대역을 사용한다. 운영 Secret Manager 연결은 운영 프로필로 분리한다. [개발 착수와 실행 기준](development-readiness.md)

운영과 PostgreSQL 테스트는 같은 PostgreSQL용 마이그레이션 경로를 사용한다. GCP에서는 지정 DB의 `vault`에 배포 작업이 Flyway를 적용하고, 정상 앱 프로세스는 권한이 제한된 런타임 역할로 기동한다. [DB 환경과 마이그레이션](database.md)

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

공통 인증 이후 USER는 플랫폼 화면, ADMIN은 사용 현황으로 진입한다. 플랫폼 목록·정보 폼·계정 테이블을 같은 화면 구성으로 재사용한다. 플랫폼 담당자와 ADMIN에게 사이트 사용자 테이블과 권한 동작을 제공한다. Backend는 현재 플랫폼 담당자, 계정 READ/WRITE, 전역 ADMIN 역할을 확인하고 목록·상세에 UI 동작 플래그를 반환한다. 서버의 변경·사용 요청은 다시 인가한다.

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
- GCP 방화벽은 승인된 진입 경로의 HTTPS와 필요한 HTTP 통신을 허용
- SSH는 IAP 또는 승인된 관리자 IP만 허용
- DB 5432와 Spring Boot 8080은 외부 차단

## 트랜잭션과 외부 Secret 쓰기

DB 변경, 성공 감사와 해당 변경의 이력은 같은 트랜잭션에서 확정한다. 검증 실패 감사는 롤백되는 업무 트랜잭션 밖에 기록한다. 민감 작업에 필요한 감사 저장이 실패하면 작업 성공이나 복사 값을 반환하지 않는다.

- Credential 생성·수정은 작업 키를 확보하고 활성 외부 로그인 ID 중복을 검사한 뒤 Secret 저장을 진행한다. 동시에 중복 ID가 커밋되면 DB 유일성 제약으로 후속 저장을 차단하고 계정·성공 감사 변경을 롤백한다. 이미 생성된 미참조 Secret은 기존 조정 흐름을 따른다. 계정 추가·수정은 입력한 외부 비밀번호를 저장한다. 작업 단위로 직렬화하고, 새 버전의 번호를 확인한 뒤 DB 트랜잭션에서 권한·리소스 버전을 다시 검사하고 참조와 감사·이력을 함께 확정한다.
- 성공 응답이 유실된 경우 같은 키로 기존 결과를 반환한다. Secret 쓰기 결과를 확인할 수 없으면 재조정 대상으로 전환하고 같은 Credential을 변경하는 추가 Secret 쓰기를 보류한다. 조정 작업은 Secret 메타데이터와 작업의 관측 정보를 대조해 확정 가능한 결과만 반영한다. 비밀 입력이 다시 필요하면 해당 작업을 실패로 닫고 사용자가 새 작업으로 재제출한다.
- 새 버전이 생성된 뒤 DB 커밋이 실패하면 기존 확정 참조를 사용한다. 참조되지 않은 새 버전과 미완료 작업은 조정 대상으로 관리한다. 실행 중인 작업 또는 유지 중인 복구 지점에서 참조할 수 있는 버전을 운영 정리 대상으로 선택하지 않는다.
- 복사는 요청한 아이디를 메타데이터에서, 비밀번호를 Secret에서 읽은 뒤 권한·현재 버전을 다시 확인하고 전달 승인 감사를 커밋한 후 응답한다. 권한 회수와 감사 확정의 순서를 저장소에서 일관되게 결정한다. 이미 전달한 시스템 클립보드 값은 회수가 적용되지 않는다.
- Platform 삭제와 Credential 생성·수정·삭제의 DB 커밋은 같은 플랫폼을 기준으로 직렬화하고, Secret 저장 후 커밋 단계에서도 플랫폼이 활성인지 확인한다. 전체 삭제는 부모와 활성 자식의 삭제 마커를 한 트랜잭션에 반영하고 Secret을 삭제하지 않는다. 마지막 활성 ADMIN의 상태 변경도 직렬화한다.

## 백업과 복구

PostgreSQL 논리 백업과 디스크 스냅샷을 구성한다. 복구 시점의 Credential이 참조하는 Secret 버전의 가용성까지 검증한다. 이전 앱 이미지의 배포는 스키마 호환이나 승인된 DB 복구 절차를 따른다. [배포 Runbook](../operations/gcp/deployment-runbook.md)

## 계정 활동 조회

플랫폼·계정·권한·사용자와 로그인·복사·접속 이벤트는 해당 동작을 처리하는 요청에서 작업자·사이트·계정 표시 정보를 함께 저장한다. 등록·수정은 업무 변경과 한 트랜잭션에서, 복사 승인은 값 반환 전에 기록한다. 사이트와 계정 이름을 나중에 조회해 과거 이름을 덮어쓰지 않는다. 관리자 사용 현황은 전체 감사 유형을 조회한다. 데이터 변경의 허용된 전후 값은 같은 이벤트에 저장한다. 해당 리소스 변경 이력도 이 이벤트를 기준으로 조회한다.

관리자 사용 현황은 별도의 이벤트 수집 없이 기존 계정 활동을 집계한다. 활성 플랫폼·계정 수는 원본 상태에서 읽고, 기간 내 행동 수는 감사 이벤트에서 읽는다. 화면 요약과 활동 목록은 별도 요청으로 처리하며 같은 기간 경계를 전달한다.

사용자 상세에서 반대로 플랫폼 목록과 후보도 조회할 수 있다. 두 화면 모두 동일한 플랫폼 권한 API로 변경한다. 사이트 사용자 목록과 후보 목록은 공유 권한이 있는 공통 플랫폼 화면에서 독립적으로 조회한다. 추가 요청을 성공시킨 후 서버가 반환한 행을 화면에 표시하고 두 목록을 다시 조회한다. 플랫폼 등록과 초기 사용자 권한 부여는 단일 DB 트랜잭션에서 처리한다. 추가 경합 시 기존 권한을 유지하고 추가 이벤트도 한 번만 기록한다.

담당 변경과 사용자 권한 변경은 같은 플랫폼의 DB 쓰기 경계에서 직렬화한다. 이관 대상의 현재 공유 권한과 사용자 활성 상태를 커밋 전에 검증한다. 이관이 확정된 뒤 이전 담당자가 일반 사용자이면 보유한 계정 권한 범위에서만 접근할 수 있으며, 플랫폼·공유 관리 권한은 새 담당자에게 적용된다.
