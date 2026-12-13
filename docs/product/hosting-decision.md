# 최종 호스팅 환경 결정

## 최종 선택

Compute Engine VM 1대를 최종 운영 환경으로 선택한다.

VM 내부에 다음을 Docker Compose로 구성한다.

- Nginx
- React 정적 파일
- Java 25 Spring Boot Backend
- PostgreSQL
- 운영 로그와 백업 작업

Google Secret Manager는 VM과 분리된 관리형 Secret 저장소로 사용한다.

## 선택 기준

이번 프로젝트의 기준은 다음과 같다.

- 사내 소규모 서비스
- 사용자와 요청량이 많지 않음
- 개발·운영을 하나의 GCP 프로젝트로 구성
- 최소한의 GCP 리소스
- 낮고 예측 가능한 초기 비용
- 운영자가 직접 이해하고 복구할 수 있는 구조
- 기존 초안의 VM·Nginx·Spring·React 방향 유지

## 비교

| 항목 | Compute Engine VM 1대 | Cloud Run + Cloud SQL |
|---|---|---|
| 초기 리소스 수 | VM 1대 + 디스크 + Secret Manager | Cloud Run + Cloud SQL + Artifact Registry + Secret Manager |
| 애플리케이션 운영 | OS와 Docker를 직접 관리 | Google이 실행 환경 관리 |
| 데이터베이스 | VM 내부 PostgreSQL | Cloud SQL 별도 운영 |
| 초기 설정 | Nginx·Docker·백업 설정 필요 | 서비스·DB 연결·IAM 설정 필요 |
| 트래픽이 적을 때 | VM은 계속 실행 비용 발생 | Cloud Run은 scale-to-zero 가능 |
| 고정 비용 | e2-small 기준 VM·디스크·네트워크 | Cloud SQL 인스턴스 비용이 계속 발생 |
| 장애 영향 | VM 1대 장애 시 서비스와 DB 동시 영향 | Cloud SQL과 Cloud Run을 분리 가능 |
| 현재 프로젝트 적합성 | 최소 리소스·기존 설계와 일치 | 운영 리소스가 늘어남 |

## 비용 판단

Google 공식 가격표 기준으로 e2-small은 2 GiB 메모리의 shared-core VM이며 기본 가격은 시간당 약 0.01675 USD로 표시된다. 실제 금액은 리전, 디스크, 외부 IP, 백업, 네트워크에 따라 달라진다.

Cloud Run은 요청 기반 과금에서 scale-to-zero가 가능하고 무료 구간이 있지만, PostgreSQL을 Cloud SQL로 분리하면 Cloud SQL 인스턴스 비용이 상시 발생한다. Cloud SQL의 shared-core db-f1-micro도 시간당 과금과 저장공간·백업 비용이 별도로 발생한다.

따라서 이 서비스는 초기에는 애플리케이션과 PostgreSQL을 VM 1대에 함께 두어 GCP 리소스 수와 초기 고정비를 줄인다. 메모리 부족이 확인되면 e2-medium으로 상향한다.

## 선택에 따른 제한

- VM 1대가 단일 장애 지점이다.
- PostgreSQL 백업과 Persistent Disk snapshot을 반드시 구성한다.
- VM OS와 Docker 보안 업데이트를 운영 작업으로 관리한다.
- 무중단 배포는 초기 범위에 포함하지 않고, 승인된 시간에 재기동 배포한다.
- VM 복구는 애플리케이션 메뉴가 아니라 운영 절차로 수행한다.

## 전환 조건

다음 상황이 발생하면 Cloud Run + Cloud SQL 또는 별도 DB로 재검토한다.

- 동시 사용자가 증가해 VM 자원이 지속적으로 부족함
- 무중단 배포가 필요함
- VM 장애 허용 시간이 짧아짐
- DB 백업·복구 운영을 관리형 서비스로 이전해야 함
- 서비스가 사내 업무를 넘어 외부 고객용으로 확대됨

## 공식 참고

- Compute Engine VM 가격: https://cloud.google.com/products/compute/pricing/general-purpose
- Compute Engine VM 생성: https://cloud.google.com/compute/docs/instances/create-start-instance
- Cloud Run 가격: https://cloud.google.com/run/pricing
- Cloud SQL 가격: https://cloud.google.com/sql/pricing
- Cloud Run Java Spring Boot: https://cloud.google.com/run/docs/quickstarts/build-and-deploy/deploy-java-service
