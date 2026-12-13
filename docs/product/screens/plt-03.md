# 플랫폼 상세·계정 목록

screen_id: PLT-03  
status: draft  
related_phase: PH-PLATFORM, PH-SEARCH-COPY

## 사용자 화면

플랫폼 이름·도메인, 계정 추가와 계정 검색을 제공한다. 각 계정 행에는 별칭, 실제로 열릴 도메인과 **사이트 열기 · 아이디 복사 · 비밀번호 복사**를 표시한다. WRITE 권한이 있는 계정은 수정·삭제를 행 메뉴에서 실행한다.

사이트 열기 버튼은 선택한 계정의 유효 URL을 새 탭에서 연다. 클릭으로 앱의 새 탭을 열고 권한 확인을 마친 뒤 외부 페이지로 이동한다. 아이디와 비밀번호는 각각 클릭해 복사하며, 사용자가 열린 사이트의 각 입력란에 직접 붙여넣는다. 새 탭 열기 또는 복사 실패 시 선택했던 계정 위치를 유지한다. 복사 완료 이후에만 성공을 표시한다.

## 관리자 콘솔

`/admin/platforms/:id`에서 플랫폼의 모든 Credential 관리용 메타데이터와 수정·삭제·권한 관리 동작을 제공한다. 복사와 사이트 열기 동작은 사용자 화면에 있다. Platform MANAGE 권한 관리는 플랫폼 상세에서, Credential READ/WRITE 설정은 계정의 CRD-04에서 실행한다.

## 검증

권한 범위와 사용 영역을 바꿨을 때 행·행동이 바뀌는지 확인한다. 사용자 역할로 새 탭의 테스트 로그인 폼에 두 필드를 붙여넣고, 관리자 역할로는 동일 계정의 관리 기능과 감사만 표시되는지 확인한다.

[API 계약](../api.md) · GET /platforms/{id}, GET /platforms/{id}/credentials, POST /credentials/{id}/copy, POST /credentials/{id}/launch
