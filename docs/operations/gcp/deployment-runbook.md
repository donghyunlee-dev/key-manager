# GCP VM 배포 Runbook

## 배포 정책

- 소스 기준: GitHub master
- 개발 완료 후 테스트
- 운영 관리자와 승인 검토자 검토
- 승인된 commit만 VM에 배포
- 실패 시 이전 image 또는 이전 commit으로 롤백
- 배포마다 commit SHA, 배포자, 검토자, 시각 기록

## 배포 순서

1. GitHub master의 승인 commit 확인
2. VM에서 소스 갱신
3. 승인 커밋의 H2 테스트, PostgreSQL 통합 테스트, 잠금 파일 기반 프런트 빌드 결과 확인
4. Docker image build
5. 기존 `vault`가 있다면 해당 스키마 PostgreSQL 논리 백업 실행
6. 이전 이미지의 스키마 호환 여부를 기록하고 지정 DB의 `vault`에 PostgreSQL Flyway 마이그레이션 실행
7. 마이그레이션 성공과 이력을 확인한 뒤 새 Compose 애플리케이션 컨테이너 기동
8. health endpoint 확인
9. 지정 테스트 계정·가상 Credential로 Nginx를 통한 로그인·업무 smoke test 후 테스트 데이터를 정리
10. 이전 image를 롤백용으로 보존

운영 Secret과 .env 원문은 Git pull 대상에 포함하지 않는다.

## PostgreSQL 마이그레이션

1. 현재 PostgreSQL 메이저 버전의 검증 DB에서 빈 `vault` 신규 설치와 이전 승인 버전의 스키마 업그레이드를 모두 실행한다. 실제 데이터는 복사하지 않고 검증용 행으로 기존 데이터 보존과 제약을 확인한다.
2. 기존 `vault` 백업을 확인하고 대상 DB·`vault`·마이그레이션 역할을 다시 확인한다. 새 스키마의 최초 준비는 [설정 Runbook](setup-runbook.md#postgresql)을 따른다.
3. 승인 SHA의 `backend/`에서 배포 전용 접속 설정으로 `./gradlew migratePostgresql`을 실행한다. 구현할 이 작업은 PostgreSQL JDBC 대상만 허용하고 `db/migration/postgresql`만 읽는다. Flyway는 `defaultSchema=vault`, `schemas=vault`, `createSchemas=false`, `cleanDisabled=true`, `baselineOnMigrate=false`, `validateOnMigrate=true`를 사용한다.
4. 작업은 적용 전 이력·대기 버전을 확인하고, 마이그레이션 과정에서 기존 파일의 체크섬을 검증한다. 반영 후 다시 검증해 `vault.flyway_schema_history`의 버전과 결과를 기록한다. 실패하면 새 버전 기동과 트래픽 전환을 보류한다.
5. 운영 애플리케이션은 런타임 역할과 `prod` 프로필로 기동한다. 자동 Flyway 실행을 끄고 별도 배포 작업이 완료된 스키마를 사용한다. 스키마 검증이 실패하면 트래픽을 받기 전에 배포를 중단한다.

대상 `vault`에 이력 없이 기존 객체가 있으면 자동 baseline을 수행하지 않는다. 기존 적용 파일을 수정하거나 `clean`으로 덮어쓰지 않으며, 필요한 교정은 검토한 새 마이그레이션으로 한다. [Flyway 검증](https://documentation.red-gate.com/flyway/reference/commands/validate) · [자동 baseline 설정](https://documentation.red-gate.com/fd/flyway-baseline-on-migrate-setting-277578974.html)

## 배포 전 확인

- master commit SHA 기록
- 운영 관리자 승인
- 승인 검토자 승인
- PostgreSQL backup 성공
- Persistent Disk snapshot 상태
- 대상 DB·vault·역할과 DB migration 영향, PostgreSQL 신규 설치·업그레이드 결과
- Secret Manager 환경별 읽기·생성·버전 추가·정리 권한 경계와 정확한 참조 버전 확인
- VM 디스크 여유 공간

## 배포 후 확인

- Docker Compose container 상태
- Nginx 80·443 응답
- Spring Boot health endpoint
- DB 연결, 대상 스키마와 Flyway 이력 버전
- 로그인 성공·실패
- 5회 실패 잠금
- 최초 비밀번호 변경
- 플랫폼 등록과 동일 URL 알럿
- Credential 추가·복사
- 관리자 이력 조회
- 일반 사용자 메뉴 숨김

## 롤백

1. 현재 상태와 배포 commit 기록
2. 이전 commit checkout
3. 이전 image 또는 jar로 Backend 재기동
4. Flyway를 임의로 downgrade하지 않음
5. 이전 이미지가 새 스키마와 호환되면 앱만 복귀. 비호환 변경은 쓰기를 중단하고 수정 배포를 준비하거나, 승인된 복구 지점의 `vault`를 별도 DB에서 검증한 뒤 복구한다. 공유 DB에서는 다른 스키마를 롤백 대상에서 제외한다. 복구 시점 이후 Key Manager 데이터 영향과 Secret 버전 가용성을 확인
6. health·로그인·Credential 복사·감사 smoke test 후 사용자 트래픽 재개
7. result 기록

## 운영 점검

Ubuntu 보안 업데이트, Docker image 취약점, Nginx·Spring·PostgreSQL 로그 rotation, 디스크 사용량, CPU·메모리, 백업 성공 여부, TLS 인증서 만료일을 정기 확인한다.

## 초기 관리자 접근 복구

최초 운영 시작 시 승인된 초기 관리자 bootstrap을 실행하고 최초 변경 후 새 세션으로 관리자 사용 현황에 진입하는지 확인한다. Bootstrap은 기존 계정을 덮어쓰지 않는다. 다른 ADMIN이 없는 상태에서 초기 관리자 계정이 잠기면 운영 관리자와 승인 검토자가 복구를 승인한다. 앱의 제한된 운영 명령으로 지정 ADMIN의 잠금만 해제하고 성공·실패 이벤트와 요청 ID를 기록한다. 비밀번호 초기화가 함께 필요하면 별도 승인된 초기화 절차를 적용한다.

## 배포 승인 증적

승인 SHA와 이미지 식별자, 승인자·실행자, Gradle 테스트와 프런트 빌드 명령·결과, 적용한 Flyway 버전, 백업 가용성과 검증용 smoke test 결과를 기록한다. 운영값과 비밀은 기록에서 제외한다. Compose·Nginx·Flyway 설정과 명령은 구현된 저장소 자산을 기준으로 검증한다.
