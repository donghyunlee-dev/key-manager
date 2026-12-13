# 선택 플랫폼의 계정 목록

screen_id: PLT-03  
status: draft  
related_phase: PH-PLATFORM, PH-SEARCH-COPY

사용자 첫 화면의 플랫폼 테이블 **아래**에 선택한 사이트의 계정을 표시한다. 선택한 사이트명과 접속 도메인을 목록 제목에 표시한다. 조회 권한이 있는 계정만 표시하고, 각 행에 로그인 ID를 표시하고 `capabilities.useCredentials`가 true면 **사이트 열기 · 아이디 복사 · 비밀번호 복사**를 제공한다. 저장된 비밀번호를 표시하는 칸이 있을 때는 고정 `********`를 사용한다.

사이트 열기는 플랫폼 URL을 새 탭에서 연다. 아이디와 비밀번호는 독립적으로 복사한다. 원래 탭은 플랫폼 선택과 계정 목록을 유지하며, 클립보드 쓰기 완료 시 복사 성공을 표시한다. 브라우저가 복사를 차단하면 계정 선택을 유지하고, 별도로 확보한 계정 정보를 외부 사이트에 직접 입력하도록 안내한다.

계정의 추가·수정·삭제는 [플랫폼 상세·수정](plt-04.md)에서 수행한다.

[API 계약](../api.md) · GET /platforms/{id}/credentials, POST /credentials/{id}/copy, POST /credentials/{id}/launch
