# 선택한 사이트의 계정 확인

screen_id: SRC-01  
status: draft  
related_phase: PH-SEARCH-COPY

첫 화면 상단에서 플랫폼을 이름·도메인으로 찾는다. 플랫폼 행을 선택하면 바로 아래의 [계정 목록](plt-03.md)에 해당 사이트의 계정이 표시된다. 다른 플랫폼을 선택하거나 검색 결과가 바뀌는 동안 이전 요청의 결과가 현재 선택을 덮어쓰지 않도록 한다. 조회할 수 있는 계정이 없을 때는 해당 플랫폼의 빈 목록 상태를 표시한다.

[API 계약](../api.md) · GET /platforms, GET /platforms/{id}/credentials
