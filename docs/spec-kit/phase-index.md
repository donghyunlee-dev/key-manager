# Phase 상태 목록

| Phase ID | 업무 | 상태 | 선행 | 핵심 산출물 |
|---|---|---|---|---|
| PH-AUTH-LOGIN | 관리자 로그인과 세션 | planned | 없음 | 세션·인증 API·보안 테스트 |
| PH-AUTH-PASSWORD | 최초·초기화 비밀번호 변경 | planned | PH-AUTH-LOGIN | 정책·세션 폐기·감사 |
| PH-AUDIT-PASSWORD | 비밀번호 변경 감사 | planned | PH-AUTH-PASSWORD | 성공·실패 감사 |
| PH-USER-MANAGEMENT | 사용자 관리와 초기 데이터 | planned | PH-AUTH-LOGIN | bootstrap·사용자 CRUD |
| PH-PLATFORM | Platform 관리 | planned | PH-USER-MANAGEMENT | Platform CRUD |
| PH-CREDENTIAL | Credential과 Secret | planned | PH-PLATFORM | Secret adapter·정합성 |
| PH-PERMISSION | READ/WRITE 공유 | planned | PH-CREDENTIAL | 권한·회수·경합 |
| PH-SEARCH-COPY | 검색과 복사 | planned | PH-PERMISSION | 검색·copy·감사 |
| PH-FRONTEND-SHELL | React Shell과 Tailwind | planned | PH-AUTH-LOGIN | 라우팅·공통 UI |
| PH-INTEGRATION | 통합·보안 검증 | planned | 전체 MVP | E2E·배포 전 검수 |

문서 검토가 끝난 Phase만 ready로 전환한다.
