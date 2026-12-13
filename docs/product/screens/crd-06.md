# 계정 사용·공유 이력

screen_id: CRD-06
status: draft
related_phase: PH-AUDIT-PASSWORD

## 목적

관리자가 계정 조회·복사·공유 행위를 추적한다.

## 접근 규칙

ADMIN만 메뉴와 API에 접근할 수 있다. 일반 사용자는 본인이 허용된 계정의 조회·복사 기능만 사용하며 과거 이력은 볼 수 없다.

## 표시 범위

누가, 언제, 어떤 작업을 수행했는지 표시한다. Secret 원문·비밀번호·토큰은 표시하지 않는다.

## API 연결

GET /admin/audit (credentialId 필터) · [API 계약](../api.md)
