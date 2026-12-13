# 삭제·변경 이력 상세

screen_id: ADM-08
status: draft
related_phase: PH-USER-MANAGEMENT

## 목적

관리자가 특정 삭제·변경 건의 상세 이력을 확인한다.

## 접근 규칙

ADMIN만 메뉴와 API에 접근할 수 있다. 이 화면은 복구 버튼을 제공하지 않는다. 과거 상태는 누가 어떻게 변경했는지를 확인하는 추적 용도로만 표시한다.

## 보안

과거 계정 정보는 관리자에게만 공개하며 비밀번호·Secret·토큰 원문은 표시하지 않는다.

## API 연결

GET /admin/platforms/{id}/history, GET /admin/credentials/{id}/history, GET /admin/users/{id}/history · [API 계약](../api.md)
