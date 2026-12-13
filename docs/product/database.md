# 데이터베이스 설계

## 공통

PostgreSQL, `vault` schema, UUID PK, UTC timestamptz, snake_case, Flyway를 사용한다. 물리 삭제 cascade를 금지한다.

## users

`id, name, login_id, password_hash, role, status, must_change_password, failed_login_count, locked_at, auth_version, created_at, updated_at`

- login_id unique
- role: ADMIN 또는 USER
- status: ACTIVE 또는 DISABLED
- 로그인 실패 5회 도달 시 failed_login_count를 기준으로 locked_at을 기록하고 인증을 차단
- 관리자 잠금 해제 시 failed_login_count=0, locked_at=null
- 성공 로그인 시 failed_login_count=0
- 마지막 활성 ADMIN 보호
- password_hash와 인증 입력값은 조회 DTO에 포함하지 않음

## 초기 관리자 데이터

최초 배포 시 운영자가 승인한 이름·로그인 ID·일회성 초기 비밀번호를 런타임으로 받아 bootstrap에서 관리자 1건을 생성한다. 테스트에서는 별도의 테스트 계정을 사용한다. 동일 초기화의 재실행은 기존 계정의 역할·비밀번호를 덮어쓰지 않는다. 초기 관리자가 잠기면 승인된 운영 복구 명령으로 해당 ADMIN만 잠금 해제하고 감사한다. 초기 비밀번호는 해시화하여 저장하고 must_change_password=true로 설정한다. 원문 계정 정보는 Git, 문서, 애플리케이션 로그, 이미지에 기록하지 않는다.

## platform

`id, name, url, description, created_by, updated_by, deleted_by, created_at, updated_at, deleted_at, version`

활성 Platform만 일반 목록에 노출한다. 이름·URL만 필수이며 설명은 비워둘 수 있다. 정규화 URL을 검색할 수 있는 비고유 인덱스를 둔다. 동일 키의 확인·생성은 직렬화한다. 플랫폼 전체 삭제는 하위 활성 Credential의 deleted_at·deleted_by·version과 함께 갱신한다. 삭제 직전 계정 수 확인, 상태 변경, 감사 기록은 같은 DB 트랜잭션을 사용한다.

## platform_permission

`platform_id, user_id, level, granted_by, granted_at, revoked_at`

level은 MANAGE만 사용한다. ADMIN이 활성 사용자에게 부여·회수하며, platform 생성자는 기본 관리 권한을 가진다. 생성자가 비활성화되어도 Platform은 유지되고, 권한 공백은 ADMIN이 다른 사용자에게 MANAGE를 부여해 해결한다.

## credential

`id, platform_id, username, secret_id, secret_version, created_by, updated_by, deleted_by, created_at, updated_at, deleted_at, version`

username은 편집 가능한 외부 로그인 ID다. PK와 권한 연결에는 UUID를 사용한다. username에 유일성 제약을 부여하지 않는다. secret_id는 unique이고 secret_version은 양수다. 외부 비밀번호는 Secret Manager의 정확한 버전을 참조한다.

## credential_user_permission

`credential_id, user_id, permission, granted_by, granted_at, updated_at, revoked_at`

유효 권한은 revoked_at이 null이고 대상이 활성 USER인 행이다. 동일 Credential·사용자에는 회수되지 않은 권한 행이 최대 하나다. 미사용 처리 시 기존 권한 행과 Credential은 유지하고 미사용 사용자의 권한은 계산에서 제외한다. 활성 WRITE 담당자가 없어도 ADMIN이 새 담당자를 지정할 수 있다.

## credential_history

허용한 변경 필드와 전후 메타데이터만 JSONB로 보존한다. `credential_id, version` unique. 허용 메타데이터는 Platform ID, 마스킹한 로그인 ID, 삭제 상태다. 로그인 ID가 변경되면 변경 항목 표시와 마스킹한 값만 남긴다. 비밀번호·외부 로그인 ID 원문·Secret 참조 및 payload는 이력에 저장하지 않는다.

## audit_log

`id, actor_user_id, target_user_id, platform_id, credential_id, action, outcome, reason_code, changed_fields, request_id, version, created_at`

append-only를 원칙으로 하며 runtime role의 UPDATE·DELETE를 금지한다. 계정 활동용 등록·수정·복사 승인 이벤트에 `actor_name_snapshot, platform_name_snapshot, destination_host, credential_label_snapshot`을 남긴다. 복사는 `copied_field`로 구분하고, 수정의 `changed_fields`에는 변경 항목명만 남긴다. 계정 라벨은 마스킹한 외부 로그인 ID와 내부 계정 식별자로 구성한다. 비밀번호·외부 로그인 ID 원문·전체 접속 URL·쿼리는 계정 활동에 포함하지 않는다.

## 인덱스

Platform 이름·도메인과 활성 Credential의 플랫폼별 목록, 관리자 계정 활동의 이벤트 종류·시각·작업자·대상 조회를 기준으로 인덱스를 검증한다. 활성 Credential platform_id, 활성 permission user_id·credential_id, audit actor·created_at, audit credential·created_at, history credential·version 인덱스를 생성한다.

## Platform·사용자 변경 이력

`platform_history`와 `user_history`는 ID, 대상 ID, 변경자, 변경 시각, request_id와 허용 필드의 변경 전후 값을 보존한다. Platform은 이름·URL·설명·삭제 상태, 사용자는 표시 이름·로그인 ID·역할·활성 상태를 대상으로 한다. Credential·Platform 삭제 목록은 각 원본의 삭제 메타데이터에서 조회한다. 사용자 이력에는 비활성화 및 재활성화가 포함된다.

## 쓰기 작업과 감사

`write_operation`은 호출자·작업 유형 및 대상·idempotency_key의 고유 조합, 작업 상태, 관련 공개 응답 메타데이터, 예상 DB 버전, Secret 리소스·관측한 버전 번호, 요청 ID와 타임스탬프를 저장한다. 초기화 시 발급한 Credential ID는 재사용한다. 비밀번호·원문 요청 본문은 저장하지 않는다. 한 Credential에서 미확정 Secret 쓰기는 하나만 처리한다.

익명 로그인 실패 감사의 actor_user_id는 null을 허용한다. 결과·요청 ID·이벤트 종류로 추적하며 제출된 인증 정보를 저장하지 않는다. 사용자 상태 변경과 마지막 활성 ADMIN 보호는 같은 트랜잭션에서 확인하고 적용한다.

## 관리자 사용 현황 집계

활성 플랫폼 수와 활성 Credential 수는 삭제 상태를 기준으로 현재 원본에서 계산한다. 일별 추이는 선택 시간 범위의 Credential 등록·수정·복사 승인 감사 이벤트를 KST 날짜별로 집계한다. 삭제되거나 이름이 바뀐 계정의 과거 이벤트도 기간 집계에 포함한다. 집계에는 Secret 조회가 필요하지 않다. 시각·이벤트 종류를 기준으로 조회 계획을 확인한다.
