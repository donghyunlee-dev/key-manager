# 화면 상호작용 매트릭스

| 화면 | 주요 행동 | API 영역 | 성공 결과 | 핵심 실패 |
|---|---|---|---|---|
| AUTH-01 | 로그인 | auth/login, session | 세션 생성 및 필요 시 AUTH-02 이동 | 일반 인증 실패 |
| AUTH-02 | 비밀번호 변경 | auth/password | 세션 폐기 후 재로그인 | 정책·불일치 |
| USR-02 | 일반 변경 | me/password | 모든 세션 폐기 | 현재 비밀번호 오류 |
| ADM-02 | 사용자 등록 | admin/users | must_change_password 사용자 생성 | 중복 login_id |
| ADM-04 | 초기화 | admin/users/{id}/reset-password | 대상 세션 폐기 | 관리자 재인증 실패 |
| PLT-02 | 플랫폼 등록 | platforms | 중복 안내 확인 후 신규 생성 | 중복 확인 필요 |
| PLT-01 | 목록·검색 | platforms | 권한에 맞는 목록 | 세션 만료 |
| PLT-03 | Credential 사용 | credentials | 메타 조회·복사 | 권한 회수·Secret 실패 |
| CRD-02 | 수정 | credentials | exact version 갱신 | 412·Secret 실패 |
| CRD-04 | 공유 | permissions | 권한 변경·감사 | 마지막 WRITE 보호 |
| ADM-06 | 감사 조회 | admin/audit | 필터 목록 | ADMIN 외 접근 |
| ADM-08 | 삭제·변경 이력 조회 | admin/*/{id}/history | 허용된 과거 상태 표시 | ADMIN 외 접근 |

## 화면별 검증 공통

직접 API 호출, 권한 변경 직후 재조회, 세션 만료, 동시 수정, 민감값 DOM·상태·로그 유출을 모두 검증한다.
