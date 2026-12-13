# 사용자 비밀번호 초기화

screen_id: ADM-04
status: draft
related_phase: PH-USER-MANAGEMENT, PH-AUDIT-PASSWORD

## 목적

관리자가 사용자의 초기 비밀번호를 설정하고 다음 로그인에서 변경을 강제한다.

## 화면 동작

- 관리자 본인 재인증 후 대상 사용자를 선택한다.
- 초기 비밀번호와 확인값을 입력한다.
- 정책 위반이면 필드에 오류를 표시한다.
- 완료 시 대상 사용자의 기존 세션을 폐기하고 변경 필요 상태로 만든다.

## 규칙

ADMIN만 접근할 수 있다. 성공·실패 시도를 감사하되 비밀번호 값은 기록하지 않는다.

## API 연결

POST /admin/users/{id}/reset-password · [API 계약](../api.md)
