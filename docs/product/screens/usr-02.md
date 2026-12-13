# 내 비밀번호 변경

screen_id: USR-02
status: draft
related_phase: PH-AUTH-PASSWORD, PH-AUDIT-PASSWORD

## 목적

로그인 후 메인 화면의 사용자 메뉴에서 비밀번호를 변경한다.

## 구성

현재 비밀번호, 새 비밀번호, 확인, 변경 버튼을 제공한다.

## 규칙

성공·실패 시도를 모두 감사한다. 성공 시 모든 세션을 폐기하고 로그인 화면으로 이동한다. 비밀번호 원문과 해시는 기록하지 않는다.

## API 연결

POST /me/password · [API 계약](../api.md)
