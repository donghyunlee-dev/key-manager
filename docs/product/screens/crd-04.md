# 사이트 사용자와 권한

screen_id: CRD-04  
status: draft  
related_phase: PH-PERMISSION

전체 플랫폼에서 사이트를 선택하면 PLT-04의 계정 관리 테이블 바로 아래에 **사이트 사용자** 테이블을 표시한다. 이 영역은 ADMIN만 사용할 수 있다. 행에는 이름, 로그인 ID, 현재 사이트 권한 READ/WRITE를 표시한다.

## 사용자 추가

1. 테이블 상단 **사용자 추가**를 누르면 이름·로그인 ID로 찾을 수 있는 작은 선택 창을 연다. 서버는 활성 USER 중 현재 사이트에 권한이 없는 사용자만 반환한다.
2. 사용자를 선택해 추가하면 READ로 즉시 저장한다. 권한 선택 입력은 추가 창에 두지 않는다.
3. 서버 성공 응답을 받은 사용자 행을 즉시 반영하고 사이트 사용자 목록과 후보 목록을 재조회한다. 목록 필터를 유지하고 추가한 사용자에 초점을 돌린다. 다른 관리자가 먼저 추가했으면 현재 권한을 반환하고 두 목록을 다시 조회한다.

후보가 모두 등록되어 있으면 추가할 사용자가 없음을 표시한다. 미사용 계정은 후보에 표시하지 않는다.

## 권한 변경

권한을 바꿀 사용자 행을 선택하고 **권한 변경**을 누른다. 해당 행의 현재 권한을 기준으로 READ 또는 WRITE를 고르고 저장한다. 취소하면 읽기 상태로 돌아간다. 저장과 제거에는 현재 Key Manager 로그인 비밀번호를 확인한다. 완료 후 재조회해 확정된 권한을 표시한다. READ는 사이트와 하위 계정을 사용하고, WRITE는 사이트와 하위 계정을 관리한다.

[플랫폼 상세](plt-04.md) · [API 계약](../api.md) · GET/POST /platforms/{id}/permissions, GET /platforms/{id}/permission-candidates, PUT /platforms/{id}/permissions/{userId}, POST /platforms/{id}/permissions/{userId}/revoke
