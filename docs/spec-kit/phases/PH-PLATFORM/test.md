# Platform 관리 검증 계획

phase_id: PH-PLATFORM

## 필수 시나리오

- **PLT-DUP** · 중복 확인 전·취소 시 저장은 0건이다. 확인 후 생성은 1건이고 응답 유실 뒤 같은 키로 재시도하면 같은 ID를 반환한다.
- **PLT-DELETE** · 활성 Credential 존재 및 동시 Credential 생성과의 경합에서 고아 참조가 생기지 않는다.
- **PLT-PERM** · MANAGE·ADMIN만 Platform을 수정·삭제할 수 있다. 버전 누락은 428, 불일치는 412다.

## 보안 시나리오

- 비밀번호·Secret·토큰의 로그 반사 차단
- 세션 만료와 auth_version 변경
- CSRF와 Origin 검증
- 실패 시 부분 성공과 민감값 반환 금지. 명시적 복사 성공 응답은 API 계약대로 요청한 값 하나에 한정

## 통과 조건

모든 필수 테스트 PASS, 실행 명령과 실제 출력 요약 기록, 미해결 이슈 없음 또는 blocked 상태 기록.
