# React Shell과 Tailwind

phase_id: PH-FRONTEND-SHELL
status: draft

## 목표

React Shell과 Tailwind을 독립적으로 구현하고 검증한다.

## 범위

- 관련 화면: AUTH-01, PLT-01, USR-01, SYS-01, SYS-02
- 선행 Phase: PH-AUTH-LOGIN
- 산출물: 역할별 첫 화면·레이아웃·경로 접근, 세션 상태, 공통 UI
- PRD와 domain-model의 관련 규칙
- Backend·Frontend 계약과 보안 검증

## 입력 계약

요청 입력은 명시적으로 검증하며 비밀값은 로그와 오류 응답에 반사하지 않는다. 권한·상태·버전은 보호된 유스케이스 진입 시 다시 확인한다.

## 완료 기준

- 정상·실패·권한 우회·동시성 시나리오를 검증한다.
- 비밀번호와 Secret 원문이 허용된 저장소·복사 응답 외에 보존되지 않는다. 로그인 해시는 승인된 사용자 저장소에만 둔다.
- 관련 Screen/API/Test ID가 result.md에 연결된다.
- test.md의 필수 조건을 모두 통과한다.
