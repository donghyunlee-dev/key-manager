# 데이터베이스 설계

## 공통

PostgreSQL, `vault` schema, UUID PK, UTC timestamptz, snake_case, Flyway를 사용한다. 물리 삭제 cascade를 금지한다.

## users

`id, name, team, login_id, password_hash, role, status, password_state, failed_login_count, locked_at, auth_version, created_at, updated_at`

- 이름·팀·로그인 ID는 필수다. 팀은 소속 표시 문자열이며 권한 데이터와 별개다.
- login_id unique. 사용자 식별 및 사이트 권한 연결은 UUID를 사용한다.
- role: ADMIN 또는 USER
- status: ACTIVE 또는 DISABLED. 상태 변경만으로 플랫폼 권한 행이나 담당자 ID를 갱신하지 않는다.
- 로그인 실패 5회 도달 시 failed_login_count를 기준으로 locked_at을 기록하고 인증을 차단
- 관리자 비밀번호 초기화는 초기 비밀번호 해시 재생성, `RESET_REQUIRED`, failed_login_count=0, locked_at=null, auth_version 증가 및 감사 기록을 같은 트랜잭션에서 적용한다.
- 성공 로그인 시 failed_login_count=0
- password_state는 `ADMIN_REGISTERED`, `RESET_REQUIRED`, `NORMAL`이다. 일반 자격 증명으로 전환되면 `NORMAL`, `mustChangePassword`는 응답에서 이 상태로부터 계산한다.
- 마지막 활성 ADMIN 보호
- password_hash와 인증 입력값은 조회 DTO에 포함하지 않음

## 초기 관리자 데이터

최초 배포 시 운영자가 승인한 이름·로그인 ID·일회성 초기 비밀번호를 런타임으로 받아 bootstrap에서 관리자 1건을 생성한다. 테스트에서는 별도의 테스트 계정을 사용한다. 동일 초기화의 재실행은 기존 계정의 역할·비밀번호를 덮어쓰지 않는다. 초기 관리자가 잠기면 승인된 운영 복구 명령으로 해당 ADMIN만 잠금 해제하고 감사한다. 초기 비밀번호는 해시화하여 저장하고 password_state를 `ADMIN_REGISTERED`로 설정한다. 최초 관리자 팀은 초기 설정값으로 받는다. 원문 계정 정보는 Git, 문서, 애플리케이션 로그, 이미지에 기록하지 않는다.

## platform

`id, name, url, description, owner_user_id, created_by, updated_by, deleted_by, created_at, updated_at, deleted_at, version`

`owner_user_id`는 현재 담당자의 사용자 UUID를 참조하고, `created_by`는 최초 등록자를 보존한다. 등록 호출자를 두 필드에 기록한다. 활성 Platform만 일반 목록에 노출한다. 이름·URL만 필수이며 설명은 비워둘 수 있다. 정규화 URL을 검색할 수 있는 비고유 인덱스를 둔다. 동일 키의 확인·생성은 직렬화한다. 플랫폼 전체 삭제는 하위 활성 Credential의 deleted_at·deleted_by·version과 함께 갱신한다. 삭제 직전 계정 수 확인, 상태 변경, 감사 기록은 같은 DB 트랜잭션을 사용한다.

## platform_permission

`platform_id, user_id, permission, granted_by, granted_at, updated_at, revoked_at`

permission은 READ 또는 WRITE다. 회수되지 않은 동일 플랫폼·사용자 조합은 최대 한 건이다. 사용자 업무 권한은 활성 USER에 적용한다. 로그인과 보호 요청은 사용자 상태 ACTIVE를 확인한다. 사이트 공유 목록·추가 후보·이관 후보 조회는 사용자와 조인해 ACTIVE 조건을 검색·페이지 처리 전에 적용한다. 플랫폼 등록자의 WRITE는 ADMIN이 등록한 경우에도 저장한다. 현재 담당자 또는 ADMIN의 신규 공유는 기본 READ로 만들며 중복 요청은 기존 행의 권한을 유지한다. 플랫폼, `owner_user_id`, 담당자 WRITE, 초기 공유 팀원 READ를 같은 트랜잭션에서 확정한다.

## credential

`id, platform_id, username, secret_id, secret_version, created_by, updated_by, deleted_by, created_at, updated_at, deleted_at, version`

username은 편집 가능한 외부 로그인 ID다. PK와 권한 연결에는 UUID를 사용한다. 같은 플랫폼의 활성 계정에는 같은 username을 하나만 허용한다. FK와 변경 이력은 기존 UUID를 사용한다. PostgreSQL에서 `(platform_id, username) WHERE deleted_at IS NULL` 부분 유일 인덱스로 동시 추가·수정도 차단한다. 비교는 대소문자를 포함해 저장될 외부 ID 값의 정확한 일치 기준을 사용한다. secret_id는 unique이고 secret_version은 양수다. 외부 비밀번호는 Secret Manager의 정확한 버전을 참조한다.

## audit_log

`id, actor_user_id, target_user_id, platform_id, credential_id, action, outcome, reason_code, changed_fields, request_id, version, category, before_state, after_state, context, created_at`

append-only를 원칙으로 하며 runtime role의 UPDATE·DELETE를 금지한다. 계정과 관련된 이벤트에 `actor_name_snapshot, platform_name_snapshot, destination_host, credential_label_snapshot`을 남긴다. 복사는 `context.copiedField`로 구분하고, 수정의 `changed_fields`에는 변경 항목명만 남긴다. 계정 라벨은 마스킹한 외부 로그인 ID와 내부 계정 식별자로 구성한다. 비밀번호·외부 로그인 ID 원문·전체 접속 URL·쿼리는 계정 활동에 포함하지 않는다.

## 인덱스

Platform 이름·도메인과 활성 Credential의 플랫폼별 목록, 관리자 계정 활동의 이벤트 종류·시각·작업자·대상 조회를 기준으로 인덱스를 검증한다. 활성 Credential platform_id, 활성 platform_permission user_id·platform_id, audit actor·created_at, audit credential·created_at, audit category·created_at 인덱스를 생성한다.

## 변경 이력의 원본

플랫폼·Credential·사용자·사이트 권한의 변경과 감사 이벤트를 같은 DB 트랜잭션에서 기록한다. 이력 API와 관리자 감사 상세는 같은 이벤트의 `before_state`·`after_state`를 읽는다. 생성은 이전 값, 사용자 권한 회수는 이후 권한 값을 비울 수 있다. 소프트 삭제에는 삭제 상태의 전후를 남긴다. 플랫폼 전체 삭제는 부모 및 각 하위 계정 이벤트를 같은 `request_id`로 연결한다.

| 대상 | 기록할 데이터 |
|---|---|
| 플랫폼 | 사이트명, 승인된 URL 표시값, 비고, 담당자 사용자 UUID, 삭제 상태 |
| 계정 | 사이트 ID, 마스킹한 외부 로그인 ID, 삭제 상태, 변경 항목명 |
| 사이트 권한 | 사이트 ID, 대상 사용자 ID, READ/WRITE 부여·변경·회수 |
| 사용자 | 이름, 팀, 서비스 로그인 ID, 역할, 사용·잠금·비밀번호 상태 |
| 로그인과 접근 | 결과·사유 코드, 실패 횟수 및 잠금 전후, 복사 항목 또는 접속 목적지 도메인 |

비밀번호·인증 해시·Secret payload 및 참조·토큰·세션 식별자는 이력에 남기지 않는다. 외부 계정 ID 원문과 URL 쿼리도 제외한다. 계정 비밀번호 변경은 필드 변경 사실만 기록한다. 기존 삭제 데이터 목록은 원본의 삭제 메타데이터를 조회한다.

## 쓰기 작업과 감사

`write_operation`은 호출자·작업 유형 및 대상·idempotency_key의 고유 조합, 작업 상태, 관련 공개 응답 메타데이터, 예상 DB 버전, Secret 리소스·관측한 버전 번호, 요청 ID와 타임스탬프를 저장한다. 초기화 시 발급한 Credential ID는 재사용한다. 비밀번호·원문 요청 본문은 저장하지 않는다. 한 Credential에서 미확정 Secret 쓰기는 하나만 처리한다.

익명 로그인 실패 감사의 actor_user_id는 null을 허용한다. 결과·요청 ID·이벤트 종류로 추적하며 제출된 인증 정보를 저장하지 않는다. 사용자 상태 변경과 마지막 활성 ADMIN 보호는 같은 트랜잭션에서 확인하고 적용한다.

## 관리자 사용 현황 집계

활성 플랫폼 수와 활성 Credential 수는 삭제 상태를 기준으로 현재 원본에서 계산한다. 활성 일반 사용자 수는 ACTIVE 상태의 USER를 집계한다. 일별 추이는 선택 시간 범위의 관리자 감사 이벤트를 KST 날짜별로 집계한다. 복사 요청 수는 그중 복사 승인 이벤트만 집계한다. 삭제되거나 이름이 바뀐 대상의 과거 이벤트도 기간 집계에 포함한다. 일별 건수는 플랫폼·계정·공유 권한·로그인·사용자 유형으로 구분한다. 집계에는 Secret 조회가 필요하지 않다. 시각·이벤트 종류를 기준으로 조회 계획을 확인한다.

관리자 등록 사용자의 초기 평문은 저장 시점에만 계산하고 기존 해시 저장 필드에 단방향 해시를 기록한다. 관리자가 사용자 기준 또는 사이트 기준으로 권한을 조회할 때 같은 `platform_permission` 행을 사용한다. 역방향 조회·후보 API는 사용자 ID와 사이트 ID를 조인하며 별도 권한 테이블을 만들지 않는다.

담당 이관 시 플랫폼 행을 잠그고 선택한 사용자의 활성 상태 및 해당 플랫폼의 회수되지 않은 READ/WRITE 행을 확인한다. `owner_user_id`에 선택한 사용자 UUID를 저장하고, 기존 READ 행을 WRITE로 올린다. 기존 WRITE 행은 수정하지 않는다. 플랫폼 버전 변경과 감사 기록을 같은 트랜잭션에 커밋한다. 이관 요청으로 새 공유 행을 만들지 않는다. 이전 담당자의 공유 WRITE 행은 그대로 유지한다. 현재 담당자의 권한을 직접 READ로 변경하거나 회수하는 요청은 이관 전까지 거절한다.
