# Phase 상태 목록

| Phase ID | 업무 | 상태 | 선행 | 핵심 산출물 |
|---|---|---|---|---|
| PH-AUTH-LOGIN | 관리자 로그인과 세션 | ready | 없음 | 로컬 H2·Flyway·세션·인증 API·초기 관리자 부트스트랩과 잠금 복구 |
| PH-FRONTEND-SHELL | 로그인 화면과 역할별 React 화면 틀 | planned | PH-AUTH-LOGIN | 로그인 화면·라우팅·공통 UI |
| PH-AUTH-PASSWORD | 최초·초기화 비밀번호 변경 | planned | PH-FRONTEND-SHELL | 강제 변경 팝업과 세션 전환·일반 변경·감사 |
| PH-USER-MANAGEMENT | 사용자 관리와 초기 데이터 | planned | PH-AUTH-PASSWORD | 사용자 등록·역할 변경·비밀번호 초기화·이력 |
| PH-AUDIT-PASSWORD | 비밀번호 변경 감사 | planned | PH-AUTH-PASSWORD, PH-USER-MANAGEMENT | 변경·초기화 감사 통합 |
| PH-PLATFORM | Platform 관리 | planned | PH-USER-MANAGEMENT | Platform CRUD |
| PH-CREDENTIAL | Credential과 Secret | planned | PH-PLATFORM | Secret adapter·정합성 |
| PH-PERMISSION | 사이트 사용자와 권한 | planned | PH-PLATFORM | 기본 READ 추가·권한 변경·사용자 상세의 플랫폼 연결 |
| PH-SEARCH-COPY | 검색과 복사 | planned | PH-PERMISSION, PH-CREDENTIAL | 사이트 검색·선택 플랫폼 계정 목록, 복사·접속, 관리자 사용 현황·최근 활동 |
| PH-INTEGRATION | 통합·보안 검증 | planned | 전체 MVP | E2E·재현 배포·DB와 Secret 참조 복구 |

문서 검토가 끝난 Phase만 ready로 전환한다.
