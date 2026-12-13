# 사용자 감사 로그

screen_id: ADM-06  
status: draft  
related_phase: PH-USER-MANAGEMENT, PH-AUDIT-PASSWORD

`/admin/audit`에서 ADMIN이 조회한다. 기간, 작업자, 대상 사용자·플랫폼·계정, 행동, 결과를 기준으로 필터링한다. 목록은 시각·작업자·대상·행동·결과를 보여주고, 이벤트 상세에는 요청 ID와 허용된 변경 필드를 표시한다.

Credential 복사와 사이트 열기 이벤트는 서버가 값 전달 또는 URL 이동을 승인했는지를 보여준다. 외부 폼의 붙여넣기와 로그인 결과는 앱에서 확인할 수 없다. 감사 화면은 비밀번호·사용자명·Secret 원문을 표시하지 않는다.

[API 계약](../api.md) · GET /admin/audit
