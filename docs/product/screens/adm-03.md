# 사용자 수정

screen_id: ADM-03
status: draft
related_phase: PH-USER-MANAGEMENT

## 목적

ADMIN이 대상 사용자의 이름·로그인 ID 또는 역할을 수정한다.

## 구성

이름·로그인 ID 변경과 역할 변경은 별도 동작으로 제출한다. 각 동작은 본인 재인증을 요구하며 마지막 활성 ADMIN의 강등을 거절한다.

## 규칙

Backend에서 인증과 권한을 다시 검증한다. 민감 작업은 필요한 경우 본인 비밀번호를 확인한다. 외부 계정 비밀번호는 화면에 표시하지 않는다. 권한 회수와 세션 만료 시 입력값과 캐시를 폐기한다.

## 검증

정상 흐름, 잘못된 입력, 권한 우회, 동시 변경, 비밀값의 DOM·로그·브라우저 저장소 유출이 없는지 검증한다.

## 추적

- Phase: PH-USER-MANAGEMENT
- API: PATCH /admin/users/{id}, PUT /admin/users/{id}/role · [API 계약](../api.md)
- Test: Phase의 test.md에 연결
- Result: Phase의 result.md에 기록
