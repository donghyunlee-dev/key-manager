# 개발 운영 지침

## 적용 순서

- `docs/product/`를 제품 요구사항과 설계의 기준으로 사용한다.
- `docs/spec-kit/phases/<PHASE-ID>/`를 하나의 검증 가능한 업무 단위로 사용한다.
- 구현 전에는 Phase의 spec, plan, task, test를 검토하고 상태를 ready로 전환한다.
- 구현 시작 시 status.yaml을 in_progress로 바꾸고 owner, started_at, next_action을 기록한다.
- 테스트와 result.md 기록 없이는 completed로 전환하지 않는다.
- 확정되지 않은 정책은 docs/product/open-decisions.md에 등록하고 임의 구현하지 않는다.

## 결정사항 반영

`open-decisions.md`는 결정 대기 목록을 관리하는 인덱스다. 확정된 결정은 해당 파일에만 업데이트하지 않는다.

확정된 결정은 decision-log.md에 기록하고, 영향을 받는 PRD·아키텍처·도메인·DB·API·보안·UI/UX·화면 ID·Mermaid 프로세스·Phase 문서·요구사항 추적표에 일관되게 반영한다. 관련 없는 문서는 변경하지 않으며, 영향 범위가 불명확하면 구현을 시작하지 않고 검토 상태로 남긴다.

## 기술 기준

- Backend: Java 25, Gradle, Spring Boot
- Frontend: React JavaScript, Vite
- UI: Tailwind CSS와 로컬 공통 컴포넌트
- UI 라이브러리: @windsoft/ui 사용 금지
- Database: 로컬 빠른 테스트는 H2, PostgreSQL 통합 검증과 GCP 운영은 PostgreSQL `vault` 스키마를 사용한다. Flyway SQL은 DB별 경로에 구성한다.
- 설계: SOLID, Clean Architecture, Package by Feature
- 개발: TDD, 명시적인 계약, 최소한의 추상화

## 보안 규칙

- 비밀번호, Secret, 토큰, 해시를 코드·로그·문서·테스트 fixture에 기록하지 않는다. 테스트용 값은 실행 시 생성한다.
- 관리자 초기 계정의 실제 값은 저장소에 넣지 않는다.
- 민감 응답은 no-store로 처리한다. 명시적 복사 응답은 값 하나만 전달하고 DOM이나 저장소에 보존하지 않는다.
- 외부 비밀번호는 애플리케이션 화면에 표시하지 않고 필요한 복사 동작으로만 전달한다.
- 권한 검증은 UI가 아니라 Backend에서 수행한다.

## 작업 기록

작업 시작·중단·검증·완료 시 status.yaml과 result.md를 함께 갱신한다.
중단 시 blocked_by와 next_action을 남긴다.
완료 시 변경 파일, 실행 명령, 실제 결과, 잔여 이슈를 기록한다.
