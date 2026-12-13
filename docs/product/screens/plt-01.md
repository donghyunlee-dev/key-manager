# 플랫폼 목록

screen_id: PLT-01  
status: draft  
related_phase: PH-PLATFORM, PH-FRONTEND-SHELL

## 사용자 화면

`/platforms`는 일반 사용자가 로그인한 뒤 첫 화면이다. 플랫폼 검색과 추가 버튼, 플랫폼 이름과 도메인 목록을 제공한다. 플랫폼을 선택하면 계정 목록을 연다. 수정·삭제 권한이 있는 플랫폼에만 해당 행 동작을 표시한다.

## 관리자 콘솔

`/admin/platforms`에서 전체 플랫폼을 찾고 관리한다. 이름·도메인과 관리 메뉴를 제공한다. 삭제 이력은 관리자 상세 흐름에서 진입한다.

[API 계약](../api.md) · GET /platforms, POST /platforms
