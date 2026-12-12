# 데이터베이스 설계

PostgreSQL, `vault` schema, UUID, UTC timestamptz, snake_case, Flyway를 사용한다. 물리 삭제 cascade는 사용하지 않는다.

## MVP 테이블

users, platform, credential, credential_user_permission, credential_history, audit_log

users는 password_hash, must_change_password, auth_version을 가진다. 감사 로그에는 actor, target, action, outcome, request_id, created_at을 저장하며 비밀번호 원문·해시·재인증 값은 저장하지 않는다.

Credential에는 Secret Manager의 secret_id와 정확한 secret_version만 저장하고 latest는 사용하지 않는다.
