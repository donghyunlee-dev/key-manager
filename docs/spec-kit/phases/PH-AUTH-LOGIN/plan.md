# 관리자 로그인과 세션 구현 계획

phase_id: PH-AUTH-LOGIN

## 구현 순서

- [ ] 관련 제품 문서와 결정 ID 확인
- [ ] Java 25 백엔드와 Gradle Wrapper, 로컬 H2·Flyway와 일회용 PostgreSQL 마이그레이션 검증 준비
- [ ] 실패 테스트 작성 및 실패 확인
- [ ] 실행 시 프로젝트 소유자가 지정한 이름·팀·로그인 ID·일회성 초기 비밀번호로 첫 ADMIN을 생성하는 초기화 경로와 실행 방법 문서화
- [ ] domain/application 경계 구현
- [ ] adapter와 API 연결
- [ ] AUTH-01에서 사용할 세션·오류 응답을 API 테스트에서 확인
- [ ] 보안·통합 테스트 실행
- [ ] result.md 기록과 상태 갱신

## 변경 경계

이 Phase의 책임은 백엔드 실행 기반, 로그인 API, 세션 정책, 실패 제한, 보안 테스트이다. 다른 Phase의 기능을 선행 구현하지 않는다. 공통 변경이 필요하면 영향과 추적 ID를 기록한다.

## 설계 규칙

SOLID, Clean Architecture, Package by Feature를 적용한다. Controller나 React Page에 업무 규칙을 직접 넣지 않는다.

사용자 관리 Phase에 앞서 인증 검증에 필요한 초기 관리자 bootstrap과 잠금 복구 명령의 계약을 검증한다. 사용자 CRUD는 후속 Phase에서 구현한다. 배포용 초기 값은 승인된 런타임 입력을 사용하고 테스트 값은 실행 시 생성한다.
