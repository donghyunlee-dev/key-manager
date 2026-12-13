# 사용자 활성·비활성·잠금 해제

screen_id: ADM-05
status: draft
related_phase: PH-USER-MANAGEMENT, PH-AUTH-LOGIN

## 목적

관리자가 사용자의 활성 상태와 5회 로그인 실패 잠금 상태를 관리한다.

## 화면 동작

- 잠긴 사용자는 잠금 상태와 잠금 해제 버튼을 표시한다.
- 관리자가 본인 재인증 후 잠금을 해제할 수 있다.
- 비활성 사용자는 활성화할 수 있다.
- 마지막 활성 ADMIN의 비활성화·강등은 허용하지 않는다.

## 규칙

ADMIN만 접근할 수 있다. 잠금 해제·상태 변경 성공과 실패를 감사한다. IP 기반 제한 기능은 제공하지 않는다.

## API 연결

POST /admin/users/{id}/status, POST /admin/users/{id}/unlock · [API 계약](../api.md)
