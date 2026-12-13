# GCP 설정값 입력표

## 사용자가 먼저 정할 값

| 항목 | 값 | 설명 |
|---|---|---|
| GCP 프로젝트 이름 | 입력 필요 | Console 표시 이름 |
| GCP 프로젝트 ID | 입력 필요 | 전역 고유 ID, 생성 후 변경 불가 |
| 결제 계정 | 입력 필요 | 프로젝트에 연결할 Billing account |
| 리전 | asia-northeast3 권장 | 모든 주요 리소스를 동일 리전에 배치 |
| Cloud Run 서비스명 | key-manager 권장 | 소문자·숫자·하이픈 |
| Cloud SQL 인스턴스명 | key-manager-db 권장 | 초기 확정 필요 |
| 데이터베이스명 | keymanager 권장 | 기본 postgres DB 사용 금지 |
| DB 사용자명 | keymanager-app 권장 | postgres 관리자와 분리 |
| Artifact Registry 저장소 | key-manager 권장 | Docker 형식 |
| 런타임 서비스 계정 | key-manager-runtime 권장 | Cloud Run 실행 전용 |
| 배포 서비스 계정 | key-manager-deployer 권장 | Cloud Build 배포 전용 |
| GitHub 저장소 | donghyunlee-dev/key-manager | master 브랜치 기준 |
| 운영 도메인 | 입력 필요 | 도메인 연결 시 사용 |

## 권장 초기값

| 설정 | 권장값 |
|---|---|
| Cloud Run 실행 환경 | Second generation |
| Cloud Run 수신 트래픽 | All |
| Cloud Run 인증 | 애플리케이션 로그인 사용, 공개 호출 허용 |
| 최소 인스턴스 | 0 |
| 최대 인스턴스 | 3 |
| CPU | 1 |
| 메모리 | 512MiB부터 시작 |
| 동시성 | 80부터 시작 |
| Cloud SQL 에디션 | Enterprise |
| Cloud SQL preset | Sandbox 또는 승인된 소규모 운영 preset |
| Cloud SQL 가용성 | Single zone |
| Cloud SQL 백업 | 자동 백업 활성화 |
| Secret 복제 | Automatic |
| Secret version | latest 금지, 숫자 version 고정 |

## 절대 기록하지 않는 값

관리자 초기 비밀번호, DB 비밀번호, 외부 계정 비밀번호, 서비스 계정 JSON key, Secret 원문은 문서·GitHub·스크린샷·Cloud Build 로그에 남기지 않는다.
