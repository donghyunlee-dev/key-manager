# 통합·보안 검증 검증 계획

phase_id: PH-INTEGRATION

## 필수 시나리오

- **INT-E2E** · 초기 관리자 → 강제 변경 → 신규 사용자 → Credential 등록·공유·복사 → 권한 회수 후 접근 차단까지 확인한다.
- **INT-DEPLOY** · 승인 SHA를 기준으로 Gradle 테스트, 프런트 잠금 파일 설치·빌드, Compose, Flyway, HTTPS 스모크 테스트를 새 환경에서 실행한다.
- **INT-RECOVERY** · 이전 이미지 호환 여부를 판단하고, 별도 VM으로 승인한 DB 지점을 복구하여 Secret 버전 참조·복사·감사와 합의한 RPO/RTO를 확인한다.

## 보안 시나리오

- 비밀번호·Secret·토큰의 로그 반사 차단
- 세션 만료와 auth_version 변경
- CSRF와 Origin 검증
- 실패 시 부분 성공과 민감값 반환 금지. 명시적 복사 성공 응답은 API 계약대로 요청한 값 하나에 한정

## 통과 조건

모든 필수 테스트 PASS, 실행 명령과 실제 출력 요약 기록, 미해결 이슈 없음 또는 blocked 상태 기록.
