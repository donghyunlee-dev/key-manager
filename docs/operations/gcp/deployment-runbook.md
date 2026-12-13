# GCP VM 배포 Runbook

## 배포 정책

- 소스 기준: GitHub master
- 개발 완료 후 테스트
- 운영 관리자와 승인 검토자 검토
- 승인된 commit만 VM에 배포
- 실패 시 이전 image 또는 이전 commit으로 롤백
- 배포마다 commit SHA, 배포자, 검토자, 시각 기록

## 배포 순서

1. GitHub master의 승인 commit 확인
2. VM에서 소스 갱신
3. Backend test와 Frontend build 확인
4. Docker image build
5. PostgreSQL logical backup 실행
6. Flyway migration 실행
7. 새 Compose container 기동
8. health endpoint 확인
9. Nginx를 통한 로그인·업무 smoke test
10. 이전 image를 롤백용으로 보존

운영 Secret과 .env 원문은 Git pull 대상에 포함하지 않는다.

## 배포 전 확인

- master commit SHA 기록
- 운영 관리자 승인
- 승인 검토자 승인
- PostgreSQL backup 성공
- Persistent Disk snapshot 상태
- DB migration 영향
- Secret Manager 권한
- VM 디스크 여유 공간

## 배포 후 확인

- Docker Compose container 상태
- Nginx 80·443 응답
- Spring Boot health endpoint
- DB 연결
- 로그인 성공·실패
- 5회 실패 잠금
- 최초 비밀번호 변경
- 플랫폼 등록과 동일 URL 알럿
- Credential 추가·복사
- 관리자 이력 조회
- 일반 사용자 메뉴 숨김

## 롤백

1. 현재 상태와 배포 commit 기록
2. 이전 commit checkout
3. 이전 image 또는 jar로 Backend 재기동
4. Flyway를 임의로 downgrade하지 않음
5. 데이터 변경 배포는 backup 복구 가능성 먼저 검토
6. health와 smoke test
7. result 기록

## 운영 점검

Ubuntu 보안 업데이트, Docker image 취약점, Nginx·Spring·PostgreSQL 로그 rotation, 디스크 사용량, CPU·메모리, 백업 성공 여부, TLS 인증서 만료일을 정기 확인한다.
