# 요구사항 추적표

| 요구사항 | 제품 문서 | 화면 | Phase | 검증 |
|---|---|---|---|---|
| 관리자 지정 사용자만 로그인 | prd, security | AUTH-01 | PH-AUTH-LOGIN | 정상·실패·비활성 로그인 |
| 최초·초기화 비밀번호 변경 팝업 | DEC-AUTH-014, prd, api | AUTH-02 | PH-AUTH-PASSWORD | PWD-FORCED |
| 메인 화면 비밀번호 변경 | prd | USR-02 | PH-AUTH-PASSWORD | PWD-SELF, PWD-AUDIT |
| 모든 변경 시도 감사 | security | USR-02, ADM-04 | PH-AUDIT-PASSWORD | 성공·실패 audit |
| Platform 1:N Credential | domain, database | PLT-03 | PH-PLATFORM, PH-CREDENTIAL | CRUD·삭제 제약 |
| 담당자·ADMIN의 사이트 공유와 READ 기본 부여 | DEC-ACL-001, domain-model, api | PLT-04, CRD-04 | PH-PERMISSION | PERM-ADD-READ, PERM-SHARE-OWNER, PERM-OFFBOARD |
| Secret Manager 저장 | architecture, security | CRD-01, CRD-02 | PH-CREDENTIAL | DB 평문 부재 |
| 사이트 검색 후 하단 계정 목록과 복사 | DEC-UX-003, api, ui-ux | PLT-01, SRC-01, PLT-03 | PH-SEARCH-COPY | SEARCH-PLATFORM, SEARCH-CREDENTIAL, COPY-EXTERNAL-FORM |
| 관리자 감사 활동과 계정 이력 조회 | DEC-UX-003, api, database | ADM-06, CRD-06 | PH-CREDENTIAL, PH-SEARCH-COPY | CRD-ACTIVITY, COPY-AUDIT, INT-ACCOUNT-ACTIVITY, INT-AUDIT-HISTORY |
| 관리자 전용 삭제·변경 이력 | DEC-AUTH-012, database, api | ADM-07, ADM-08, CRD-05, CRD-06 | PH-USER-MANAGEMENT, PH-CREDENTIAL | ADMIN 조회·일반 권한 차단·민감 필드 제외 |
| 사이트 권한을 하위 계정에 적용 | DEC-ACL-001, domain-model | PLT-03, PLT-04, CRD-04 | PH-PLATFORM, PH-PERMISSION | PERM-SITE-SCOPE |
| 플랫폼 등록의 담당자 WRITE 및 초기 사용자 READ 부여 | DEC-ACL-003, api, database | PLT-02, PLT-04 | PH-PLATFORM, PH-PERMISSION | PLT-INITIAL-USERS, INT-SITE-MEMBERS |
| Secret 부분 실패 조정 | DEC-CRD-001, architecture, database | CRD-01, CRD-02 | PH-CREDENTIAL | CRD-REF, CRD-RETRY |
| 서버 승인과 클립보드 완료·차단 시 수동 입력 안내 | DEC-CRD-002, api, ui-ux | PLT-03, SRC-01 | PH-SEARCH-COPY | COPY-AUDIT, COPY-CLIPBOARD, COPY-EXTERNAL-FORM |
| 초기 관리자와 세션 수명주기 | DEC-AUTH-007, DEC-AUTH-008, DEC-AUTH-010 | AUTH-01, AUTH-02, ADM-05 | PH-AUTH-LOGIN, PH-AUTH-PASSWORD | AUTH-LOCAL, AUTH-BOOTSTRAP, AUTH-LOCK, AUTH-SESSION |
| 사용자와 관리자 화면 분리 | DEC-UX-002, ui-ux, api | AUTH-01, PLT-01, PLT-03, ADM-01, ADM-06 | PH-FRONTEND-SHELL, PH-INTEGRATION | UI-ROLE-SPLIT, INT-ROLE-SPLIT |
| 외부 로그인 수동 붙여넣기 | DEC-UX-002, ui-ux, api | PLT-03, SRC-01 | PH-SEARCH-COPY | COPY-EXTERNAL-FORM |
| 사용·미사용 전환, 기존 공유 복원과 담당 이관 | DEC-ACL-002, DEC-ACL-004, api, domain-model | ADM-05, PLT-04, CRD-04 | PH-USER-MANAGEMENT, PH-PERMISSION | USR-DISABLE, PERM-OFFBOARD, PERM-REACTIVATE, PERM-OWNER-TRANSFER |
| 관리자 첫 화면의 사용 현황 | DEC-UX-004, ui-ux, api, database | AUTH-01, ADM-06 | PH-FRONTEND-SHELL, PH-SEARCH-COPY, PH-INTEGRATION | UI-ROLE-SPLIT, ACTIVITY-SUMMARY, INT-ACCOUNT-ACTIVITY |
| 사용자 세로 목록과 계정 인라인 관리 | DEC-UX-005, DEC-CRD-003, ui-ux, api | PLT-01, PLT-03, PLT-04, CRD-01~03 | PH-PLATFORM, PH-CREDENTIAL | PLT-STACK, CRD-INLINE, INT-PLATFORM-DETAIL |
| 플랫폼 전체 소프트 삭제 | DEC-PLT-003, api, database | PLT-04, PLT-05 | PH-PLATFORM | PLT-DELETE |
| 플랫폼·계정·공유·로그인·사용자 감사 이력 | DEC-AUD-002, api, database, security | ADM-06, ADM-08, CRD-05, CRD-06 | PH-INTEGRATION | INT-AUDIT-HISTORY |
| 사용자 등록과 초기화 | DEC-AUTH-014, api, database | ADM-02, ADM-04, AUTH-02 | PH-USER-MANAGEMENT, PH-AUTH-PASSWORD | USR-REGISTER, USR-RESET, PWD-FORCED |
| 전체 관리자 역할 부여 | DEC-AUTH-009, api | ADM-03 | PH-USER-MANAGEMENT | USR-ROLE, USR-LAST-ADMIN |
| 기존 플랫폼 사용자 접근 순서 | DEC-ACL-001, DEC-AUTH-014, api | AUTH-01, AUTH-02, ADM-03, PLT-03 | PH-INTEGRATION | INT-E2E, INT-USER-OWNER |
| 사용자 기준 플랫폼 연결 | DEC-UX-007, api, database | ADM-03, CRD-04 | PH-PERMISSION, PH-INTEGRATION | USR-PLATFORM, INT-USER-PLATFORM |
| 플랫폼 담당 이관과 계정 WRITE 경계 | DEC-ACL-001, DEC-ACL-004, api, database | PLT-04, CRD-04, ADM-03 | PH-PLATFORM, PH-PERMISSION | PERM-SHARE-OWNER, PERM-OWNER-TRANSFER |
| 플랫폼 조회 권한과 화면 동작 | api, domain-model | PLT-01, PLT-03, PLT-04 | PH-PLATFORM, PH-FRONTEND-SHELL | PLT-CAPABILITIES |
| 같은 플랫폼의 활성 외부 로그인 ID 유일성 | DEC-CRD-004, database, api | CRD-01, CRD-02 | PH-CREDENTIAL | CRD-USERNAME-UNIQUE |
| DB 엔진별 Flyway와 PostgreSQL 스키마 배포 | DEC-DB-001, database, architecture, 운영 Runbook | SYS-02 | PH-AUTH-LOGIN, PH-INTEGRATION | AUTH-LOCAL, AUTH-POSTGRES, INT-DB-MIGRATION |
| 운영 배포 및 데이터 복구 | DEC-OPS-002, DEC-OPS-003, 운영 Runbook | SYS-02 | PH-INTEGRATION | INT-DEPLOY, INT-RECOVERY |

## 완료 판단

요구사항은 관련 문서, 구현 Phase, 테스트 결과가 모두 연결되어야 완료로 판단한다.
