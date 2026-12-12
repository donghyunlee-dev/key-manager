# 개발 운영 지침

- 제품 기준 문서는 `docs/product`에 둔다.
- 하나의 검증 가능한 업무는 `docs/spec-kit/phases/<PHASE-ID>` 한 폴더로 관리한다.
- 각 Phase는 `status.yaml`, `spec.md`, `plan.md`, `task.md`, `test.md`, `result.md`를 가진다.
- 작업 시작 전 모든 업무 문서를 읽고 status를 `in_progress`로 갱신한다.
- 테스트와 result 기록 없이 `completed`로 전환하지 않는다.
- 확정되지 않은 정책은 임의 구현하지 않고 `blocked`로 기록한다.
- Java 25, Gradle, Spring Boot, React JavaScript, Vite, Tailwind CSS를 사용한다.
- `@windsoft/ui`는 사용하지 않는다.
- SOLID, Clean Architecture, Package by Feature, TDD를 적용한다.
- 비밀번호와 Secret은 코드·로그·문서·브라우저 저장소에 기록하지 않는다.
