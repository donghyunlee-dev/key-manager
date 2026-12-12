# 본인 비밀번호 확인

screen_id: SEC-01
status: draft
related_phase: PH-AUDIT-PASSWORD

## 목적

Credential, 공유, 삭제, 관리자 민감 작업을 실행하기 전에 현재 로그인 비밀번호를 재확인한다.

## 규칙

실제 변경 요청과 함께 Backend에서 검증한다. 성공해도 장기 재인증 권한을 발급하지 않는다. 실패 시 입력값을 폐기하고 감사한다.
