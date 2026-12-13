# 본인 비밀번호 확인

screen_id: SEC-01
status: draft
related_phase: PH-AUDIT-PASSWORD

## 목적

Credential 등록·수정·삭제, Platform 삭제 및 기존 사이트 사용자의 권한 변경·회수, 관리자 사용자 변경 전에 현재 로그인 비밀번호를 재확인한다.

## 규칙

확인 창의 입력 이름은 **현재 Key Manager 비밀번호**다. 계정 행에 입력한 외부 비밀번호와 구분하고, 실제 변경 요청의 `reauthPassword`로 함께 검증한다. 성공해도 장기 재인증 권한을 발급하지 않는다. 실패 시 입력값을 폐기하고 감사한다.

## API 연결

각 변경 요청의 reauthPassword 필드 · [API 계약](../api.md)
