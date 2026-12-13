# 삭제 데이터 이력

screen_id: ADM-07
status: draft
related_phase: PH-USER-MANAGEMENT

## 목적

관리자가 삭제된 플랫폼·Credential의 과거 상태와 삭제 행위를 추적한다. 사용자의 비활성화는 사용자 변경 이력에서 확인한다.

## 접근 규칙

ADMIN만 메뉴와 API에 접근할 수 있다. 이 화면은 복구 기능을 제공하지 않으며 목록과 변경 이력 확인만 지원한다.

## 보안

비밀번호·Secret·토큰 원문은 표시하지 않는다. 과거 계정 정보는 관리자에게만 제한적으로 공개한다.

## API 연결

GET /admin/deleted · [API 계약](../api.md)
