# 개발 착수 전 점검

## 문서 준비

- [x] 제품 개요
- [x] PRD
- [x] 아키텍처
- [x] 데이터베이스
- [x] 보안 기준
- [x] 화면 ID 문서
- [x] Phase 업무 세트
- [x] 로그인·잠금·관리자 정책 인터뷰
- [x] 사용자 메뉴·역할 정책 인터뷰
- [x] 세션 유휴 시간 인터뷰
- [x] 감사 보존 정책 범위 제외
- [x] 플랫폼 관리 권한 승계 정책
- [x] 동일 URL 플랫폼 중복 등록 정책
- [x] 복구 기능 제외 및 관리자 이력 정책
- [x] 단일 GCP 프로젝트 운영 정책
- [x] Compute Engine VM 최종 선택
- [x] GCP 운영 관리자·승인 검토자 권한 정책
- [ ] VM 사양·리전·도메인 입력값 확정
- [ ] API·DB·권한표·Secret 수명주기 검토와 승인
- [ ] 인증 비밀번호 기준 결정 및 초기 관리자 경로 확인
- [ ] 첫 Phase ready 전환

## 최종 운영 기준

Compute Engine VM 1대에 Docker Compose로 Nginx, React 정적 파일, Spring Boot Backend, PostgreSQL을 운영한다. 개발 완료 후 검증하고 승인된 commit을 동일 VM에 배포한다. Secret Manager는 외부 계정 Secret과 운영 설정값을 저장하는 용도로 사용한다.

## 비용·운영 판단

Cloud Run은 scale-to-zero 장점이 있지만 Cloud SQL이 별도 상시 비용과 설정을 요구한다. 현재는 소규모 사내 서비스이며 트래픽이 작으므로 VM 1대에 애플리케이션과 PostgreSQL을 함께 구성해 초기 리소스 수와 고정비를 줄인다. 단일 VM 장애 위험은 Persistent Disk 백업과 DB 논리 백업으로 보완한다.

## 착수 조건

VM 사양·리전·도메인과 인증 비밀번호 기준을 확정한다. API·DB·권한표·Secret 수명주기와 PH-AUTH-LOGIN 검증 기준을 승인한 뒤 첫 Phase를 ready로 전환한다. 운영 승인에서는 배포 재현성과 초기 관리자 접근 복구, DB 복구 시 필요한 Secret 참조와 서비스 복귀를 검증한다. 승인 대기 항목은 [미확정 정책 목록](open-decisions.md)에서 관리한다.
