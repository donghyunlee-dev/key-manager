# 개발 착수 전 점검

## 문서 준비

- [x] 제품 개요
- [x] PRD
- [x] 아키텍처
- [x] 데이터베이스
- [x] API 초안
- [x] 보안 기준
- [x] 화면 ID 문서
- [x] Phase 업무 세트
- [ ] 미확정 정책 인터뷰
- [ ] API·DB 최종 승인
- [ ] 첫 Phase ready 전환

## 개발 전 필수 결정

- 초기 관리자 bootstrap 방식
- login_id의 업무적 의미와 입력 규칙
- 세션 timeout과 실패 제한 수치
- 감사 보존 기간과 관리자 접근 범위
- GCP 테스트 프로젝트와 Secret Manager 권한
- Platform 관리권 승계 정책
- 복구 후 권한 정책

## 착수 조건

미확정 정책이 구현 계약에 영향을 주지 않거나 모두 결정되고, PH-AUTH-LOGIN이 ready 상태이며, test.md의 성공 기준이 승인되어야 한다.
