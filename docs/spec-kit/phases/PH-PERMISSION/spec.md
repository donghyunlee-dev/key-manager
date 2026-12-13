# 사이트 사용자와 READ/WRITE 권한 설정

phase_id: PH-PERMISSION
status: draft

## 목표

플랫폼 담당자·ADMIN의 사이트 공유, 계정 READ/WRITE 및 담당 이관 설정을 검증한다.

## 범위

- 관련 화면: PLT-04, CRD-04, ADM-03
- 선행 Phase: PH-PLATFORM
- 산출물: 미등록 사용자 후보, 기본 READ 추가·기존 권한 변경, 사이트 단위 인가, 사용자 상세의 플랫폼 권한 연결
- PRD와 domain-model의 관련 규칙
- Backend·Frontend 계약과 보안 검증

## 입력 계약

요청 입력은 명시적으로 검증하며 비밀값은 로그와 오류 응답에 반사하지 않는다. 권한·상태·버전은 보호된 유스케이스 진입 시 다시 확인한다.

## 완료 기준

- 정상·실패·권한 우회·동시성 시나리오를 검증한다.
- 비밀번호와 Secret 원문이 허용된 저장소·복사 응답 외에 보존되지 않는다. 로그인 해시는 승인된 사용자 저장소에만 둔다.
- 관련 Screen/API/Test ID가 result.md에 연결된다.
- test.md의 필수 조건을 모두 통과한다.
