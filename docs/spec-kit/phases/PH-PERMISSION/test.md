# 관리자 READ/WRITE 권한 설정 검증 계획

phase_id: PH-PERMISSION

## 필수 시나리오

- **PERM-MANAGE** · Platform MANAGE만 가진 사용자는 해당 Credential을 복사·수정·공유할 수 없다. WRITE는 리소스 이력을 읽지 못한다.
- **PERM-OFFBOARD** · 플랫폼의 유일한 MANAGE 및 Credential의 유일한 WRITE 담당자를 후임 없이 미사용 처리할 수 있다. 기존 플랫폼·Credential은 유지되고, ADMIN이 새 활성 담당자에게 각 관리 권한을 부여하면 새 담당자가 접근할 수 있다. 상태 변경과 권한 부여는 각각 감사된다.
- **PERM-REVOKE** · 권한 회수 완료 다음 요청에서는 검색 결과, 직접 조회와 복사에서 해당 Credential을 열 수 없다.

- **PERM-ROLE-SPLIT** · WRITE를 가진 USER가 권한 목록·부여·회수 API에 직접 접근하면 403이다. ADMIN은 이 API를 사용하고 복사·사이트 열기 직접 호출에서는 403을 받는다.

## 보안 시나리오

- 비밀번호·Secret·토큰의 로그 반사 차단
- 세션 만료와 auth_version 변경
- CSRF와 Origin 검증
- 실패 시 부분 성공과 민감값 반환 금지. 명시적 복사 성공 응답은 API 계약대로 요청한 값 하나에 한정

## 통과 조건

모든 필수 테스트 PASS, 실행 명령과 실제 출력 요약 기록, 미해결 이슈 없음 또는 blocked 상태 기록.
