# 통합·보안 검증 검증 계획

phase_id: PH-INTEGRATION

## 필수 시나리오

- **INT-E2E** · 초기 관리자 → 강제 변경 → 신규 사용자 등록 → USER의 Credential 등록 → ADMIN의 권한 부여 → 허용된 USER의 복사 → ADMIN 권한 회수 후 접근 차단까지 확인한다. 별도 시나리오에서는 담당자 미사용 처리 후 새 담당자에게 권한을 부여한다.
- **INT-DEPLOY** · 승인 SHA를 기준으로 Gradle 테스트, 프런트 잠금 파일 설치·빌드, Compose, Flyway, HTTPS 스모크 테스트를 새 환경에서 실행한다.
- **INT-RECOVERY** · 이전 이미지 호환 여부를 판단하고, 별도 VM으로 승인한 DB 지점을 복구하여 Secret 버전 참조·복사·감사와 합의한 RPO/RTO를 확인한다.

- **INT-ROLE-SPLIT** · ADMIN이 사용자 등록, 권한 부여와 감사 조회를 콘솔 안에서 마친다. USER는 플랫폼에서 등록·탐색·외부 폼 사용을 완료한다. 사용자와 관리자의 상호 금지 동작을 화면·직접 URL·직접 API에서 확인한다.

## 보안 시나리오

- 비밀번호·Secret·토큰의 로그 반사 차단
- 세션 만료와 auth_version 변경
- CSRF와 Origin 검증
- 실패 시 부분 성공과 민감값 반환 금지. 명시적 복사 성공 응답은 API 계약대로 요청한 값 하나에 한정

## 통과 조건

모든 필수 테스트 PASS, 실행 명령과 실제 출력 요약 기록, 미해결 이슈 없음 또는 blocked 상태 기록.
