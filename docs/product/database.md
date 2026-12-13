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

사용자가 전달하는 이름·일반 이니셜 계정 ID·초기 비밀번호를 사용해 테스트용 관리자 1건을 생성한다. 초기 비밀번호는 해시화하여 저장하고 must_change_password=true로 설정한다. 원문 계정 정보는 Git, 문서, 애플리케이션 로그, 이미지에 기록하지 않는다.

## platform

`id, name, url, description, created_by, updated_by, deleted_by, created_at, updated_at, deleted_at, version`

활성 Platform만 일반 목록에 노출한다. 활성 Credential이 있으면 삭제를 거부한다.

## platform_permission

`platform_id, user_id, level, granted_by, granted_at, revoked_at`

level은 MANAGE만 사용한다. ADMIN이 활성 사용자에게 부여·회수하며, platform 생성자는 기본 관리 권한을 가진다. 생성자가 비활성화되어도 Platform은 유지되고, 권한 공백은 ADMIN이 다른 사용자에게 MANAGE를 부여해 해결한다.

## credential

`id, platform_id, name, login_url_override, secret_id, secret_version, created_by, updated_by, deleted_by, created_at, updated_at, deleted_at, version`

활성 별칭은 Platform 내에서 유일하게 한다. secret_id는 unique, secret_version은 양수다.

## credential_user_permission

`credential_id, user_id, permission, granted_by, granted_at, updated_at, revoked_at`

활성 권한은 revoked_at이 null인 행이다. 마지막 활성 WRITE 회수는 보호한다.

## credential_history

변경 필드와 메타데이터만 JSONB로 보존한다. 비밀번호와 Secret payload는 저장하지 않는다. `credential_id, version` unique.

## audit_log

`id, actor_user_id, target_user_id, platform_id, credential_id, action, outcome, reason_code, changed_fields, request_id, version, created_at`

append-only를 원칙으로 하며 runtime role의 UPDATE·DELETE를 금지한다.

## 인덱스

활성 Credential platform_id, 활성 permission user_id·credential_id, audit actor·created_at, audit credential·created_at, history credential·version, 활성 별칭 partial unique index를 생성한다.
