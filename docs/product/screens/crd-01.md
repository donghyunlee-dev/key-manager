# 계정 인라인 등록

screen_id: CRD-01  
status: draft  
related_phase: PH-CREDENTIAL

플랫폼 상세의 계정 테이블 상단 **계정 추가**를 누르면 맨 아래에 로그인 ID와 비밀번호 입력 행이 생긴다. 로그인 ID는 텍스트, 비밀번호는 마스킹 입력으로 받는다. 우측에 **취소 · 저장** 아이콘을 제공한다. 취소하면 행과 입력값을 폐기한다.

저장 시 현재 Key Manager 비밀번호를 확인한다. 성공하면 입력 행을 저장된 계정 행으로 바꾼다. USER가 생성하면 최초 WRITE를 함께 부여한다. ADMIN은 등록한 뒤 권한 설정 화면에서 담당자를 지정할 수 있다.

[API 계약](../api.md) · POST /platforms/{id}/credentials
