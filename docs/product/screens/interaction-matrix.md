# 화면 상호작용 매트릭스

| 화면 | 주요 행동 | API 영역 | 성공 결과 | 핵심 실패 |
|---|---|---|---|---|
| AUTH-01 | 로그인 | auth/login, session | 역할별 첫 화면 또는 AUTH-02 이동 | 일반 인증 실패 |
| AUTH-02 | 강제 변경 팝업 | auth/password | 이전 세션 폐기·새 세션으로 메인 진입 | 정책·불일치 |
| USR-02 | 일반 변경 | me/password | 모든 세션 폐기 | 현재 비밀번호 오류 |
| ADM-02 | 사용자 등록 | admin/users | 이름·팀·ID로 초기 자격 증명 자동 생성 | 중복 login_id |
| ADM-03 | 사용자 기준 플랫폼 추가·변경 | admin/users/{id}/platforms, platforms/{id}/permissions | 기본 READ 추가 및 연결 목록 재조회 | 중복·미사용 대상 |
| ADM-04 | 초기화 | admin/users/{id}/reset-password | 대상 세션 폐기 | 관리자 재인증 실패 |
| PLT-02 | 플랫폼 등록 | platforms | 중복 안내 확인 후 신규 생성 | 중복 확인 필요 |
| PLT-01 | 사이트 이름·도메인 검색 | platforms | 플랫폼 선택 후 계정 목록 | 결과 없음·세션 만료 |
| SRC-01 | 플랫폼 선택 | platforms/{id}/credentials | 같은 화면 아래에 권한 있는 계정 표시 | 결과 없음·권한 회수 |
| PLT-04 | 상세 및 계정 관리 | platforms, credentials | 상단 플랫폼 정보와 하단 계정 테이블 수정 | 재인증·버전 충돌 |
| PLT-04 담당 변경 | ADMIN이 활성 공유 사용자에서 선택 | platforms/{id}/owner | 담당 변경, READ를 WRITE로 승격 또는 기존 WRITE 유지, 감사 기록 | 공유 회수·미사용·재인증·버전 충돌 |
| PLT-05 | 플랫폼 전체 삭제 | platforms/{id}/delete | 플랫폼과 하위 계정 숨김 | 재인증 실패·삭제 대상 수 변경 |
| PLT-03 USER | 사이트 열기·아이디 복사·비밀번호 복사 | credentials launch/copy | 외부 폼의 각 필드에 직접 붙여넣기 | 새 탭·클립보드 실패, 권한 회수 |
| PLT-03 ADMIN | 전체 계정 관리 | platforms, credentials | 관리 메타데이터와 수정·삭제·권한 진입 | 역할 불일치·동시 변경 |
| CRD-02 | 수정 | credentials | exact version 갱신 | 412·Secret 실패 |
| ADM-05 | 사용·미사용 전환 | admin/users/{id}/status | 미사용 즉시 접근·노출 차단, 사용 전환 시 기존 권한 적용 | 마지막 활성 ADMIN 보호 |
| CRD-04 | 담당자·ADMIN이 사이트 사용자 추가·권한 변경 | platforms/{id}/permissions | 미등록 활성 USER를 READ로 추가하고 양쪽 목록 재조회, 필요한 경우 권한 변경 | 미사용 대상·동시 변경 |
| ADM-06 | 관리자 첫 화면·사용 현황 | admin/audit/summary, admin/audit | 플랫폼·계정·사용자 요약과 전체 감사, 이벤트 전후 값 확인 | ADMIN 외 접근·요약 또는 목록 실패 |
| ADM-08 | 삭제·변경 이력 조회 | admin/*/{id}/history | 허용된 과거 상태 표시 | ADMIN 외 접근 |

## 화면별 검증 공통

직접 API 호출, 권한 변경 직후 재조회, 세션 만료, 동시 수정, 민감값 DOM·상태·로그 유출을 모두 검증한다.
