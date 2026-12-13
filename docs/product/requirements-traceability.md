# 요구사항 추적표

| 요구사항 | 제품 문서 | 화면 | Phase | 검증 |
|---|---|---|---|---|
| 관리자 지정 사용자만 로그인 | prd, security | AUTH-01 | PH-AUTH-LOGIN | 정상·실패·비활성 로그인 |
| 최초 로그인 비밀번호 변경 | prd | AUTH-02 | PH-AUTH-PASSWORD | 변경 전 접근 차단 |
| 메인 화면 비밀번호 변경 | prd | USR-02 | PH-AUDIT-PASSWORD | 변경·세션 폐기 |
| 모든 변경 시도 감사 | security | USR-02, ADM-04 | PH-AUDIT-PASSWORD | 성공·실패 audit |
| Platform 1:N Credential | domain, database | PLT-03 | PH-PLATFORM, PH-CREDENTIAL | CRUD·삭제 제약 |
| 개인 READ/WRITE 공유 | domain | CRD-04 | PH-PERMISSION | 우회·회수·마지막 WRITE |
| Secret Manager 저장 | architecture, security | CRD-01, CRD-02 | PH-CREDENTIAL | DB 평문 부재 |
| 검색·복사 | api, ui-ux | SRC-01, PLT-03 | PH-SEARCH-COPY | 권한 필터·감사 |
| Soft Delete·복구 | database, api | ADM-07, ADM-08 | PH-USER-MANAGEMENT | 복구·권한 미복원 |

## 완료 판단

요구사항은 관련 문서, 구현 Phase, 테스트 결과가 모두 연결되어야 완료로 판단한다.
