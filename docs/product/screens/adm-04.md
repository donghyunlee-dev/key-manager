# 사용자 비밀번호 초기화

screen_id: ADM-04  
status: draft  
related_phase: PH-USER-MANAGEMENT, PH-AUTH-PASSWORD, PH-AUDIT-PASSWORD

관리자는 비밀번호를 잊었거나 로그인 5회 실패로 잠긴 사용자 상세에서 **비밀번호 초기화**를 누른다. 대상과 현재 관리자 비밀번호를 확인하면 서버가 현재 로그인 ID를 기준으로 초기 비밀번호를 재생성하고 해시를 갱신한다. 비밀번호 또는 확인값은 관리자 양식의 입력 항목에 두지 않는다.

성공 시 기존 사용자 세션을 폐기하고, 잠금과 실패 횟수를 초기화하며, **초기화 후 변경 필요** 상태를 표시한다. 다음 로그인에서 [강제 변경 팝업](auth-02.md)을 완료하면 사용자 업무 화면에 진입한다. 초기화는 기존 사용 여부나 사이트 권한을 바꾸지 않는다.

[API 계약](../api.md) · POST /admin/users/{id}/reset-password
