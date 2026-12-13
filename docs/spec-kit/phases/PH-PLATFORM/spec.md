# Platform 관리

phase_id: PH-PLATFORM
status: draft

## 목표

Platform 관리을 독립적으로 구현하고 검증한다.

## 범위

- 관련 화면: PLT-01, PLT-02, PLT-03, PLT-04, PLT-05
- 선행 Phase: PH-USER-MANAGEMENT
- 산출물: Platform CRUD, 사이트 생성 시 기본 권한, 삭제 제약
- PRD와 domain-model의 관련 규칙
- Backend·Frontend 계약과 보안 검증

## 입력 계약

요청 입력은 명시적으로 검증하며 비밀값은 로그와 오류 응답에 반사하지 않는다. 권한·상태·버전은 보호된 유스케이스 진입 시 다시 확인한다.

## 완료 기준

- 정상·실패·권한 우회·동시성 시나리오를 검증한다.
- 비밀번호와 Secret 원문이 허용된 저장소·복사 응답 외에 보존되지 않는다. 로그인 해시는 승인된 사용자 저장소에만 둔다.
- 관련 Screen/API/Test ID가 result.md에 연결된다.
- test.md의 필수 조건을 모두 통과한다.
