# Credential 권한 설정

screen_id: CRD-04  
status: draft  
related_phase: PH-PERMISSION

관리자 콘솔의 플랫폼 상세에서 Credential을 선택해 읽기(READ)와 편집(WRITE) 권한을 설정한다. 활성 일반 사용자를 이름·로그인 ID로 찾고, 현재 권한과 변경할 권한을 확인한 뒤 현재 로그인 비밀번호로 재인증한다.

대상 사용자·Credential·권한 변경 결과를 기록한다. 담당자가 미사용 상태가 되면 관리자는 이 화면에서 새 활성 담당자에게 WRITE를 부여한다. 일반 사용자 화면에서는 이 패널을 사용하지 않는다.

[API 계약](../api.md) · GET /credentials/{id}/permissions, PUT /credentials/{id}/permissions/{userId}, POST /credentials/{id}/permissions/{userId}/revoke
