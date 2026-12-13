# Credential 권한 설정

screen_id: CRD-04  
status: draft  
related_phase: PH-PERMISSION

관리자 콘솔의 플랫폼 상세에서 Credential을 선택해 읽기(READ)와 편집(WRITE) 권한을 설정한다. 활성 일반 사용자를 이름·로그인 ID로 찾고, 현재 권한과 변경할 권한을 확인한 뒤 현재 로그인 비밀번호로 재인증한다.

대상 사용자·Credential·권한 변경 결과를 기록한다. 마지막 활성 WRITE 담당자가 없어지는 변경은 먼저 다른 활성 일반 사용자에게 WRITE를 부여하도록 안내한다. 일반 사용자 화면에서는 이 패널을 사용하지 않는다.

[API 계약](../api.md) · GET /credentials/{id}/permissions, PUT /credentials/{id}/permissions/{userId}, POST /credentials/{id}/permissions/{userId}/revoke
