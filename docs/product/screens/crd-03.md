# 계정 삭제 확인

screen_id: CRD-03  
status: draft  
related_phase: PH-CREDENTIAL

사이트 WRITE 또는 ADMIN이 플랫폼 상세 테이블의 계정 행 우측 **삭제** 아이콘을 누른다. 대상 로그인 ID를 확인하고 현재 Key Manager 로그인 비밀번호로 재인증한다. 삭제 요청에는 계정 상세 응답의 ETag를 `If-Match`로 전달한다. 성공하면 대상 Credential의 삭제 시각과 삭제자를 기록하고 계정 목록에서 숨긴다.

취소나 재인증 실패 시 행을 유지한다. 동시 수정으로 버전이 달라진 경우 최신 행을 표시하고 삭제를 다시 확인한다.

[API 계약](../api.md) · POST /credentials/{id}/delete
