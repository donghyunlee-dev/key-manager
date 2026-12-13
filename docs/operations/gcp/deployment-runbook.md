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
3. 승인 커밋에 기록된 Gradle Wrapper·Java 25 백엔드 테스트와 잠금 파일 기반 프런트 빌드를 실행
4. Docker image build
5. PostgreSQL logical backup 실행
6. 이전 이미지의 마이그레이션 호환 여부를 기록하고 Flyway migration 실행
7. 새 Compose container 기동
8. health endpoint 확인
9. 지정 테스트 계정·가상 Credential로 Nginx를 통한 로그인·업무 smoke test 후 테스트 데이터를 정리
10. 이전 image를 롤백용으로 보존

운영 Secret과 .env 원문은 Git pull 대상에 포함하지 않는다.

## 배포 전 확인

- master commit SHA 기록
- 운영 관리자 승인
- 승인 검토자 승인
- PostgreSQL backup 성공
- Persistent Disk snapshot 상태
- DB migration 영향
- Secret Manager 환경별 읽기·생성·버전 추가·정리 권한 경계와 정확한 참조 버전 확인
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
5. 이전 이미지가 새 스키마와 호환되면 앱만 복귀. 비호환 변경은 쓰기를 중단하고 승인된 복구 지점으로 DB를 복구하거나 수정 배포를 진행. DB 복구 시 복구 시점 이후 데이터 영향과 Secret 버전 가용성을 확인
6. health·로그인·Credential 복사·감사 smoke test 후 사용자 트래픽 재개
7. result 기록

## 운영 점검

Ubuntu 보안 업데이트, Docker image 취약점, Nginx·Spring·PostgreSQL 로그 rotation, 디스크 사용량, CPU·메모리, 백업 성공 여부, TLS 인증서 만료일을 정기 확인한다.

## 초기 관리자 접근 복구

최초 운영 시작 시 승인된 초기 관리자 bootstrap을 실행하고 최초 변경 후 새 세션으로 관리자 사용 현황에 진입하는지 확인한다. Bootstrap은 기존 계정을 덮어쓰지 않는다. 다른 ADMIN이 없는 상태에서 초기 관리자 계정이 잠기면 운영 관리자와 승인 검토자가 복구를 승인한다. 앱의 제한된 운영 명령으로 지정 ADMIN의 잠금만 해제하고 성공·실패 이벤트와 요청 ID를 기록한다. 비밀번호 초기화가 함께 필요하면 별도 승인된 초기화 절차를 적용한다.

## 배포 승인 증적

승인 SHA와 이미지 식별자, 승인자·실행자, Gradle 테스트와 프런트 빌드 명령·결과, 적용한 Flyway 버전, 백업 가용성과 검증용 smoke test 결과를 기록한다. 운영값과 비밀은 기록에서 제외한다. Compose·Nginx·Flyway 설정과 명령은 구현된 저장소 자산을 기준으로 검증한다.
