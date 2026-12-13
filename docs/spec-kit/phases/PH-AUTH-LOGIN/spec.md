# 관리자 로그인과 세션

phase_id: PH-AUTH-LOGIN
status: ready

## 목표

저장소의 로컬 실행 기반을 만들고 프로젝트 소유자가 직접 지정한 값으로 첫 ADMIN을 만든 뒤 관리자 로그인과 세션을 검증한다.

## 범위

- 관련 화면: AUTH-01
- 선행 Phase: 없음
- 산출물: Gradle Wrapper·로컬 H2·DB별 Flyway 기반, 로그인 API, 세션 정책, 실패 제한, 초기 관리자 부트스트랩·잠금 복구, 보안 테스트
- PRD와 domain-model의 관련 규칙
- Backend·Frontend 계약과 보안 검증

H2 빠른 테스트와 PostgreSQL의 첫 `vault` 마이그레이션 검증 경로를 제공한다. 구현 시작 기준과 실행 명령은 [개발 착수와 로컬 실행 기준](../../../product/development-readiness.md)을 따른다. AUTH-01 사용자 화면은 PH-FRONTEND-SHELL에서 연결하며, 이 Phase는 서버 요청과 응답을 검증한다.

## 입력 계약

요청 입력은 명시적으로 검증하며 비밀값은 로그와 오류 응답에 반사하지 않는다. 권한·상태·버전은 보호된 유스케이스 진입 시 다시 확인한다.

## 완료 기준

- 정상·실패·권한 우회·동시성 시나리오를 검증한다.
- 비밀번호와 Secret 원문이 허용된 저장소·복사 응답 외에 보존되지 않는다. 로그인 해시는 승인된 사용자 저장소에만 둔다.
- 관련 Screen/API/Test ID가 result.md에 연결된다.
- test.md의 필수 조건을 모두 통과한다.
