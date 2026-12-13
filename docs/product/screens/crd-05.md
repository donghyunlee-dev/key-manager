# 계정 변경 이력

screen_id: CRD-05
status: draft
related_phase: PH-AUDIT-PASSWORD

## 목적

관리자가 계정의 변경 이력을 추적한다.

## 접근 규칙

ADMIN만 메뉴와 API에 접근할 수 있다. 일반 사용자는 과거 계정 정보와 변경 이력을 볼 수 없다.

## 표시 범위

누가, 언제, 어떤 계정의 어떤 항목을 변경했는지 표시한다. Secret 원문과 비밀번호는 표시하지 않는다. 이력은 복구가 아니라 추적 용도다.

## API 연결

GET /admin/credentials/{id}/history · [API 계약](../api.md)
