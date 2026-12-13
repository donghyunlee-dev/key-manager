# 최초·초기화 비밀번호 변경

screen_id: AUTH-02
status: draft
related_phase: PH-AUTH-PASSWORD

## 목적

최초 로그인 또는 관리자 초기화 후 새 비밀번호를 설정한다.

## 구성

새 비밀번호, 확인, 변경, 로그아웃을 제공한다.

## 규칙

최소 8자리이며 문자·숫자·특수문자를 포함한다. 변경 전에는 다른 화면을 사용할 수 없다. 성공 시 모든 세션을 폐기하고 다시 로그인한다. 성공·실패 시도를 감사한다.

## 검증

변경 강제, 정책 검증, 불일치, 감사 기록, 세션 폐기를 검증한다.

## API 연결

POST /auth/password/change, POST /auth/logout · [API 계약](../api.md)
