# API 계약

## 공통 계약

- Base path: `/api/v1`
- JSON UTF-8, UUID, UTC
- HttpSession Cookie: Secure, HttpOnly, SameSite
- 변경·복사 POST는 CSRF와 Origin 검증
- 민감 응답: `Cache-Control: no-store`
- 오류 응답은 입력값·비밀번호·Secret을 반사하지 않음
- 권한 없음과 대상 없음은 외부에서 구분하지 않음
- 목록은 `{items,nextCursor}`, 기본 20건·최대 50건

## 인증

### POST /auth/login

요청: `{loginId,password}`

성공: `{user,role,mustChangePassword,csrfToken}`

5회 실패 시 사용자 계정을 잠그고 이후 로그인은 차단한다. IP 제한은 적용하지 않는다. 실패·잠금 이벤트를 감사한다.

### GET /session

현재 사용자, 역할, mustChangePassword, 잠금 여부, CSRF 토큰과 세션 상태를 반환한다.

### POST /auth/password/change

요청: `{currentPassword?,newPassword,newPasswordConfirmation}`

최초·초기화 상태에서는 currentPassword를 생략할 수 있다. 성공 시 password_hash 갱신, mustChangePassword 해제, auth_version 증가, 모든 세션 폐기, 감사 기록 후 재로그인을 요구한다.

### POST /me/password

현재 비밀번호, 새 비밀번호, 확인을 요구한다. 성공·실패 시도 모두 감사한다.

### POST /auth/logout

현재 세션을 폐기한다.

## 사용자 관리

관리자 메뉴와 모든 API는 ADMIN 역할을 요구한다.

- GET /admin/users
- POST /admin/users: 신규 사용자는 기본 USER로 등록
- PATCH /admin/users/{id}: 이름·ID·상태 수정
- POST /admin/users/{id}/reset-password: 관리자 비밀번호 초기화
- POST /admin/users/{id}/unlock: 로그인 잠금 해제
- PUT /admin/users/{id}/role: USER↔ADMIN 역할 변경
- POST /admin/users/{id}/status

관리자 사용자 변경은 본인 재인증과 감사가 필요하다. 마지막 활성 ADMIN을 비활성화하거나 강등할 수 없다.

## Platform·Credential

일반 사용자는 플랫폼 목록 조회·등록과 Credential 추가·복사 기능을 사용한다. 수정·삭제·플랫폼 관리 권한 부여는 ADMIN 또는 해당 Platform MANAGE 권한을 확인한다.

- GET /platforms
- POST /platforms
- GET /platforms/{id}
- PATCH /platforms/{id}
- POST /platforms/{id}/delete
- GET /platforms/{id}/permissions
- PUT /platforms/{id}/permissions/{userId}: ADMIN이 MANAGE 권한 부여
- POST /platforms/{id}/permissions/{userId}/revoke
- GET /platforms/{id}/credentials
- POST /platforms/{id}/credentials
- GET /credentials/search
- GET /credentials/{id}
- GET /credentials/{id}/edit
- PATCH /credentials/{id}
- POST /credentials/{id}/delete
- POST /credentials/{id}/copy
- POST /credentials/{id}/launch

Platform 생성 시 동일 URL이 있어도 서버는 저장을 차단하지 않는다. 기존 URL이 있으면 중복 여부를 응답에 포함하고, frontend는 사용자 확인 알럿을 표시한다. 사용자가 확인하면 저장 요청을 완료한다. Platform 식별자는 자동 생성 ID를 사용한다. Credential edit 응답은 외부 비밀번호를 포함하지 않는다.

## 관리자 이력·감사

- GET /admin/audit
- GET /admin/deleted
- GET /admin/users/{id}/history
- GET /admin/credentials/{id}/history
- GET /admin/platforms/{id}/history

이력 API는 ADMIN만 접근하며, 과거 변경 내용과 변경자·변경 시각을 조회하는 용도다. 복구 API는 제공하지 않는다.

## Permission

- GET /credentials/{id}/permissions
- PUT /credentials/{id}/permissions/{userId}
- POST /credentials/{id}/permissions/{userId}/revoke

## 상태 코드

400 입력 오류, 401 인증 실패, 403 CSRF·역할·권한, 404 대상 없음, 409 업무 충돌, 412 버전 불일치, 428 If-Match 누락, 429 제한, 503 Secret·DB·감사 실패.
