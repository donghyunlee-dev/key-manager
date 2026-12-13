# 로그인

screen_id: AUTH-01
status: draft
related_phase: PH-AUTH-LOGIN

## 목적

관리자가 초기 생성한 활성 사용자가 로그인한다.

## 구성

로그인 ID, 비밀번호, 로그인 버튼, 공통 오류 메시지를 제공한다. 등록 여부·비활성·비밀번호 오류를 구분하지 않는다.

## 규칙

성공 시 세션을 생성한다. must_change_password가 true이면 AUTH-02만 허용한다. 비밀번호 원문을 로그에 남기지 않는다.

## 검증

정상 로그인, 잘못된 비밀번호, 비활성 사용자, 반복 실패 제한, 세션 회전을 검증한다.

## API 연결

POST /auth/login, GET /session · [API 계약](../api.md)
