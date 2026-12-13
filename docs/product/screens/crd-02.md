# 계정 인라인 수정

screen_id: CRD-02  
status: draft  
related_phase: PH-CREDENTIAL

Credential WRITE 또는 ADMIN이 플랫폼 상세 테이블의 계정 행 우측 **수정** 아이콘을 누른다. 기존 로그인 ID를 입력칸에 표시해 변경할 수 있게 한다. 비밀번호 입력칸은 비어 있으며 새로 입력한 문자를 마스킹한다. 기존 비밀번호나 `********` 표시값을 입력칸에 넣지 않는다.

수정 모드의 우측 아이콘은 **취소 · 저장**이다. 취소하면 편집값을 폐기하고 이전 행 표시로 돌아간다. 저장은 로그인 ID와 새로 입력한 외부 비밀번호를 확인한 후 **현재 Key Manager 비밀번호**를 별도로 받는다. 성공하면 동일한 계정 행의 ID 표시와 버전을 갱신한다. 로그인 ID를 바꿔도 내부 계정 UUID와 기존 권한은 유지한다.

[API 계약](../api.md) · GET /credentials/{id}/edit, PATCH /credentials/{id}
