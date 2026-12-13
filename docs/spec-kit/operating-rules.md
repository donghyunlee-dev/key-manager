# 에이전트 하네스 운영 규칙

## 업무 단위

하나의 Phase는 하나의 검증 가능한 업무다. 화면이나 API 하나가 아니라 독립적으로 시작·검증·완료할 수 있는 사용자 가치와 기술 결과를 포함한다.

## 문서 세트

모든 Phase는 다음 파일을 가진다.

- status.yaml: 현재 상태와 인수인계
- spec.md: 범위·계약·완료 기준
- plan.md: 구현 순서와 변경 경계
- task.md: 체크 가능한 작업
- test.md: 실패부터 시작하는 검증
- result.md: 실제 결과와 잔여 이슈

## 상태 전이

```text
planned → ready → in_progress → verification → completed
                   └→ blocked
planned → cancelled
completed → superseded
```

## 시작 규칙

owner 없이 in_progress로 전환하지 않는다. 시작 시 started_at, updated_at, next_action을 기록한다.

## 완료 규칙

모든 필수 task가 완료되고 test.md의 검증이 통과하며 result.md에 명령·결과·변경 파일이 기록되어야 completed로 전환한다.

## 중단 규칙

정책 미정, 외부 권한 부재, 재현되지 않는 실패는 blocked_by에 구체적으로 기록한다. 다음 에이전트가 재현할 수 있도록 마지막 실행과 상태를 result.md에 남긴다.

## 추적 규칙

PRD → 결정 ID → Phase ID → Screen/API/Test ID → 코드 변경 → result.md 순서로 추적한다.
