# 에이전트 하네스 운영 규칙

## 상태

planned → ready → in_progress → verification → completed

예외 상태: blocked, cancelled, superseded

## 작업 시작

Phase 문서 전체를 읽고 status.yaml에 owner, started_at, updated_at, next_action을 기록한다.

## 작업 완료

변경 파일, 실행 명령, 테스트 결과, 미해결 이슈를 result.md에 기록한 뒤 completed로 전환한다.

## 인수인계

중단 시 blocked_by, last_result, next_action을 기록한다. 다음 에이전트는 해당 결과를 읽고 작업을 이어간다.

## 추적

PRD → Phase ID → Screen/API/Test ID → 변경 파일 → result.md 순서로 역추적 가능해야 한다.
