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

## 결정사항 문서 반영 규칙

제품 정책, 개발 순서, 사용 흐름, 검증 기준의 결정과 수정사항을 이 GitHub 저장소의 관련 문서에 기록한다. 검토 결과를 확인할 수 있도록 문서 변경을 커밋으로 남긴다.

open-decisions.md는 미결정 항목과 결정 상태를 추적하는 인덱스다. 결정사항을 open-decisions.md에만 기록해서는 안 된다.

결정이 확정되면 다음 순서로 반영한다.

- decision-log.md에 결정 ID, 결정 내용, 상태, 영향을 기록한다.
- 영향을 받는 PRD, 아키텍처, 도메인, DB, API, 보안, UI/UX 문서를 갱신한다.
- 관련 화면 ID, Mermaid 프로세스, Phase의 spec/plan/task/test를 갱신한다.
- open-decisions.md에서 미결정 항목을 제거하거나 확정·범위 제외로 이동한다.
- requirements-traceability.md에 관련 결정과 검증 기준을 연결한다.
- 모든 변경은 하나의 논리적 문서 변경 단위로 추적 가능한 커밋에 남긴다.

영향 문서를 판단하기 어려우면 결정사항을 먼저 구현하지 않고 blocked 또는 review_pending으로 남긴다.

## 상태 전이

planned → ready → in_progress → verification → completed
                   └→ blocked
planned → cancelled
completed → superseded

## 시작 규칙

owner 없이 in_progress로 전환하지 않는다. 시작 시 started_at, updated_at, next_action을 기록한다.

## 완료 규칙

모든 필수 task가 완료되고 test.md의 검증이 통과하며 result.md에 명령·결과·변경 파일이 기록되어야 completed로 전환한다.

## 중단 규칙

정책 미정, 외부 권한 부재, 재현되지 않는 실패는 blocked_by에 구체적으로 기록한다. 다음 에이전트가 재현할 수 있도록 마지막 실행과 상태를 result.md에 남긴다.

## 추적 규칙

PRD → 결정 ID → 영향 설계 문서 → Phase ID → Screen/API/Test ID → 코드 변경 → result.md 순서로 추적한다.
