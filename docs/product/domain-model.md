# 도메인 모델

## User

- id: UUID
- name: 표시 이름
- login_id: 로그인에 사용하는 고유 식별자
- password_hash: 로그인 비밀번호 해시
- role: USER 또는 ADMIN
- status: ACTIVE 또는 DISABLED
- must_change_password: 최초·초기화 후 변경 필수 여부
- auth_version: 세션 무효화용 증가값

## Platform

외부 서비스의 이름과 기본 HTTPS URL을 관리한다. Platform은 Credential의 상위 집합이며 플랫폼 관리 권한은 Credential 공유 권한과 별도다. 삭제된 Platform은 이력 추적 대상으로만 남고 복구하지 않는다.

## PlatformPermission

관리자가 활성 사용자에게 부여하는 플랫폼 단위 관리 권한이다.

- platform_id
- user_id
- level: MANAGE
- granted_by
- granted_at
- revoked_at

플랫폼 생성자는 기본 관리 권한을 가지며, 비활성화되어도 Platform은 삭제되지 않는다. ADMIN은 다른 활성 사용자에게 MANAGE 권한을 부여하거나 회수한다.

## Credential

Platform 아래의 외부 업무 계정이다. 애플리케이션 DB에는 메타데이터와 Secret Manager 참조만 저장한다. 삭제된 Credential은 과거 이력 추적 대상으로만 남긴다.

## Permission

Credential과 User의 연결이다.

- READ: 조회·ID/PW 복사·접속
- WRITE: READ + 수정·삭제·공유·이력 조회
- ADMIN: 모든 Credential 관리

Credential의 생성자는 자동 WRITE를 받지만 별도 권한 종류가 아니다.

## AuditEvent

업무 결과를 추적하는 불변 기록이다. 비밀값 대신 action, outcome, actor, target, request_id, version, reason_code를 저장한다. 이력은 ADMIN만 조회한다.

## 불변 규칙

- 비활성 User는 로그인과 모든 보호 요청이 거부된다.
- 삭제된 Platform과 Credential은 일반 목록·검색에 나타나지 않는다.
- 플랫폼 관리 권한은 ADMIN이 부여·회수하며 비활성 사용자에게 부여할 수 없다.
- 일반 사용자는 플랫폼 조회·등록, Credential 추가·복사 중심의 업무만 수행한다.
- 과거 이력은 복구가 아닌 추적 목적으로만 사용한다.
- 이력과 과거 계정 정보는 ADMIN만 조회한다.
- 마지막 활성 WRITE 권한은 일반 사용자가 회수할 수 없다.
- Secret version은 정확한 숫자를 참조하며 latest를 사용하지 않는다.
- 비밀번호 변경 시도는 성공 여부와 무관하게 감사한다.
