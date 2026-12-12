# API 계약 초안

Base path는 `/api/v1`이며 JSON, UUID, UTC, HttpSession Cookie를 사용한다. 변경·복사 POST는 CSRF를 검증하고 민감 응답은 no-store로 처리한다.

## 핵심 API

- POST /auth/login
- GET /session
- POST /auth/logout
- POST /auth/password/change
- POST /me/password
- GET /me
- GET /admin/users
- POST /admin/users
- POST /admin/users/{id}/reset-password
- POST /admin/users/{id}/status
- GET /activity
- GET /admin/audit

변경 필수 사용자는 비밀번호 변경과 로그아웃 외 요청을 사용할 수 없다. 비밀번호 변경 성공·실패 감사는 동일 요청 흐름에서 기록한다.
