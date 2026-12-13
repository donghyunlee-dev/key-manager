# 플랫폼 상세·수정

screen_id: PLT-04  
status: draft  
related_phase: PH-PLATFORM, PH-CREDENTIAL

플랫폼 목록 행의 우측 수정 아이콘으로 진입한다. 사용자 경로는 `/platforms/:id/edit`, 관리자 경로는 `/admin/platforms/:id`다. 상세 화면은 위에서 아래로 플랫폼 정보, 계정 관리 테이블, 플랫폼 삭제 영역으로 구성한다.

## 플랫폼 정보

`사이트명`, `사이트 URL`, `비고` 세 필드를 제공한다. 비고는 담당자, 전화번호, 설명을 입력할 수 있는 여러 줄 텍스트 영역이다. 플랫폼 MANAGE 또는 ADMIN은 플랫폼 정보를 수정·저장할 수 있다. 해당 권한이 없으면 플랫폼 정보는 읽기 전용이며, 계정 동작은 각 계정 권한에 따라 제공한다.

## 계정 관리 테이블

- 상단의 **계정 추가**를 누르면 테이블 맨 아래에 로그인 ID·비밀번호 입력 행을 연다.
- 저장된 행에는 로그인 ID와 고정 `********`를 표시한다. 수정·삭제 가능한 행은 우측에 해당 아이콘을 표시한다.
- 수정 아이콘을 선택하면 같은 행에서 로그인 ID를 편집하고 비밀번호 입력은 빈 상태로 시작한다. 우측 아이콘은 **취소 · 저장**으로 바뀐다. 취소하면 이전 표시로 돌아간다.
- 저장·삭제 확인은 [본인 비밀번호 확인](sec-01.md)에서 현재 Key Manager 로그인 비밀번호를 받는다.
- ADMIN은 기존 권한 관리 화면에서 Platform MANAGE 및 Credential READ/WRITE를 설정할 수 있다.

## 삭제 영역

플랫폼 MANAGE 또는 ADMIN에게 화면 하단의 [플랫폼 삭제](plt-05.md) 버튼을 표시한다.

[API 계약](../api.md) · GET/PATCH /platforms/{id}, GET/POST /platforms/{id}/credentials, PATCH /credentials/{id}
