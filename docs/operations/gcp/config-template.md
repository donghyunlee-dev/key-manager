# GCP VM 설정값 입력표

## 사용자가 정할 값

| 항목 | 권장값 | 설명 |
|---|---|---|
| GCP 프로젝트 ID | 입력 필요 | 전역 고유 ID |
| 결제 계정 | 입력 필요 | 프로젝트에 연결 |
| 리전 | asia-northeast3 | 서울 |
| 존 | asia-northeast3-a 권장 | 리전 내 단일 존 |
| VM 이름 | key-manager-vm | 소문자·숫자·하이픈 |
| 머신 타입 | e2-small | 2 GiB, 부족하면 e2-medium |
| 부팅 디스크 | 30GB balanced persistent disk | OS·Docker·DB 저장 |
| 운영 도메인 | 입력 필요 | HTTPS 인증서에 사용 |
| DB 이름 | keymanager | 기본 postgres DB 사용 금지 |
| DB 사용자 | keymanager-app | postgres 관리자와 분리 |
| 사용자 초기 비밀번호 접미사 | 비공개 설정 | 사용자 등록·초기화에서 서버만 조회하는 운영 비밀값 |
| 런타임 서비스 계정 | key-manager-runtime | Secret Manager 접근 |
| 운영 진입 경로 | 승인 필요 | 네트워크 도달 범위, DNS, TLS |
| 운영 RPO·RTO | 승인 필요 | 허용 손실과 서비스 복귀 시간 |
| 백업 저장 위치·보존 기간 | 승인 필요 | 접근 주체와 Secret 버전 보존 범위 포함 |
| Credential Secret 접두사 | km-prod-credential- | 개발 데이터와 리소스 접근을 분리 |
| 운영 관리자 | 입력 필요 | GCP 운영 권한 |
| 승인 검토자 | 입력 필요 | 운영 관리자와 동일 권한 |

## VM 서비스

| 구성 | 값 |
|---|---|
| Nginx | 80, 443 |
| React | Nginx 정적 파일 |
| Spring Boot | 내부 8080 |
| PostgreSQL | Docker 내부 5432 |
| Docker Compose | 단일 VM |
| Secret Manager | 외부 Credential·DB Secret |
| Cloud Run | 사용하지 않음 |
| Cloud SQL | 사용하지 않음 |
| Artifact Registry | 초기에는 사용하지 않음 |

## 절대 저장하지 않는 값

관리자 초기 비밀번호, DB 비밀번호, 외부 계정 비밀번호, 서비스 계정 JSON key, Secret 원문은 문서·GitHub·스크린샷·VM의 .env 파일에 저장하지 않는다.
