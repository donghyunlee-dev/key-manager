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

실패: 동일한 인증 오류, rate limit 적용, 비밀번호 미기록.

### GET /session

현재 사용자, 역할, mustChangePassword, CSRF 토큰과 세션 상태를 반환한다.

### POST /auth/password/change

요청: `{currentPassword?,newPassword,newPasswordConfirmation}`

최초·초기화 상태에서는 currentPassword를 생략할 수 있다. 성공 시 password_hash 갱신, mustChangePassword 해제, auth_version 증가, 모든 세션 폐기, 감사 기록 후 재로그인을 요구한다.

### POST /me/password

현재 비밀번호, 새 비밀번호, 확인을 요구한다. 성공·실패 시도 모두 감사한다.

### POST /auth/logout

현재 세션을 폐기한다.

## 사용자 관리

- GET /me
- PATCH /me
- GET /admin/users
- POST /admin/users
- PATCH /admin/users/{id}
- POST /admin/users/{id}/reset-password
- POST /admin/users/{id}/status

관리자 사용자 변경은 본인 재인증과 감사가 필요하다. 마지막 활성 ADMIN을 비활성화하거나 강등할 수 없다.

## Platform·Credential

- GET /platforms
- POST /platforms
- GET /platforms/{id}
- PATCH /platforms/{id}
- POST /platforms/{id}/delete
- GET /platforms/{id}/credentials
- POST /platforms/{id}/credentials
- GET /credentials/search
- GET /credentials/{id}
- GET /credentials/{id}/edit
- PATCH /credentials/{id}
- POST /credentials/{id}/delete
- POST /credentials/{id}/copy
- POST /credentials/{id}/launch

Credential edit 응답은 외부 비밀번호를 포함하지 않는다. copy는 권한 검증 → 정확한 Secret version access → 감사 commit → 필요한 값 반환 순서다.

## Permission·History·Audit

- GET /credentials/{id}/permissions
- PUT /credentials/{id}/permissions/{userId}
- POST /credentials/{id}/permissions/{userId}/revoke
- GET /credentials/{id}/history
- GET /credentials/{id}/activity
- GET /activity
- GET /admin/audit
- GET /admin/deleted
- POST /admin/deleted/{type}/{id}/restore

## 상태 코드

400 입력 오류, 401 인증 실패, 403 CSRF·역할·권한, 404 대상 없음, 409 업무 충돌, 412 버전 불일치, 428 If-Match 누락, 429 제한, 503 Secret·DB·감사 실패.
