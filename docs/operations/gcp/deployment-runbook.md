# GCP 배포 Runbook

## 배포 정책

- 소스: GitHub master
- 개발 완료 후 테스트와 승인 검토
- 승인 후 동일 Cloud Run 서비스에 배포
- 운영 관리자와 승인 검토자는 동일한 배포·GCP 접근 권한 보유
- 배포마다 Git commit SHA와 Cloud Run revision 기록
- 실패 시 이전 revision으로 트래픽 되돌림

## GitHub 연결

Console 메뉴: Cloud Build → 트리거 → 저장소 연결

1. GitHub 제공업체 선택
2. GitHub 인증
3. donghyunlee-dev/key-manager 선택
4. 연결 권한 확인
5. 저장소 연결 완료

## 빌드 기준

구현 단계에서 저장소 루트에 cloudbuild.yaml을 추가한다.

1. 소스 checkout
2. Docker image build
3. Artifact Registry push
4. Cloud Run deploy
5. commit SHA 이미지 태그
6. Cloud Run revision health 확인

이미지 주소 형식은 REGION-docker.pkg.dev/PROJECT_ID/key-manager/key-manager:COMMIT_SHA다.

배포 서비스 계정에는 다음 권한이 필요하다.

- Cloud Run 배포 권한
- Service Usage Consumer
- key-manager-runtime에 대한 Service Account User
- Artifact Registry Writer

공식:
https://cloud.google.com/build/docs/deploying-builds/deploy-cloud-run
https://cloud.google.com/run/docs/deploying-source-code

## 트리거 생성

Console 메뉴: Cloud Build → 트리거 → 트리거 만들기

설정:

- 이름: key-manager-master-deploy
- 리전: Cloud Run과 동일
- 이벤트: branch push
- 저장소: donghyunlee-dev/key-manager
- 브랜치 정규식: ^master$
- 구성: Cloud Build 구성 파일
- 파일 위치: /cloudbuild.yaml
- 서비스 계정: key-manager-deployer
- 운영 배포 승인 검토 절차 적용

Cloud Build 트리거 리전은 Cloud Run 서비스 리전과 일치시킨다.

## 수동 배포

Cloud Shell에서 다음을 실행한다.

    gcloud config set project PROJECT_ID
    gcloud run services describe key-manager --region=REGION
    gcloud builds submit --config=cloudbuild.yaml --region=REGION

소스 직접 배포가 필요한 경우 다음을 사용한다.

    gcloud run deploy key-manager --source . --region=REGION

이 방식은 소스와 .gcloudignore 대상 파일을 빌드하므로 .env, private key, local credentials가 업로드되지 않는지 확인한다.

## 배포 전 확인

- master commit SHA 확인
- 테스트 통과
- DB migration과 backup 확인
- Secret version과 runtime 권한 확인
- Cloud Run health check 확인
- 운영 관리자와 승인 검토자 승인 기록

## 배포 후 확인

Console 메뉴: Cloud Run → key-manager → 개정 버전

- 새 revision이 Ready인지 확인
- 트래픽이 새 revision으로 이동했는지 확인
- 로그에서 startup, DB, Secret 접근 실패 확인
- 로그인·최초 비밀번호 변경·플랫폼 등록·Credential 추가·복사 smoke test
- 실패 시 이전 revision으로 트래픽 100% 이동

공식:
https://cloud.google.com/run/docs/rollouts-rollbacks-traffic-migration
