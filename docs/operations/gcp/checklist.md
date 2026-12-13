# GCP 설정 완료 체크리스트

## 프로젝트

- [ ] 프로젝트 생성 또는 기존 프로젝트 선택
- [ ] 결제 계정 연결
- [ ] 프로젝트 ID·번호 기록
- [ ] 필수 API 사용 설정
- [ ] 리전 확정

## 운영 권한

- [ ] 운영 관리자 Google 계정 등록
- [ ] 승인 검토자 Google 계정 등록
- [ ] 두 계정의 배포 권한 동일 확인
- [ ] 두 계정의 GCP 서비스 접근 권한 동일 확인
- [ ] 애플리케이션 ADMIN 역할과 GCP 권한 분리
- [ ] 서비스 계정 JSON key 미생성

## 저장소와 빌드

- [ ] Artifact Registry Docker 저장소 생성
- [ ] key-manager-deployer 생성
- [ ] Cloud Build GitHub 연결
- [ ] cloudbuild.yaml 작성
- [ ] master push 트리거 생성
- [ ] Cloud Build 로그에 Secret 원문 없음
- [ ] 이미지가 commit SHA 태그로 저장됨

## 데이터베이스

- [ ] Cloud SQL PostgreSQL 인스턴스 생성
- [ ] 자동 백업 활성화
- [ ] 삭제 방지 검토
- [ ] keymanager 데이터베이스 생성
- [ ] keymanager-app 사용자 생성
- [ ] DB 비밀번호를 Secret Manager에 저장
- [ ] Cloud Run에 Cloud SQL 연결
- [ ] Flyway migration 실행 계획 확인

## Secret Manager

- [ ] runtime 서비스 계정 생성
- [ ] 필요한 Secret 생성
- [ ] runtime 계정에 Secret Accessor 부여
- [ ] Secret 숫자 version 확인
- [ ] Cloud Run Secret 참조 연결
- [ ] latest version 미사용
- [ ] Secret 원문이 Git·로그·스크린샷에 없음

## Cloud Run

- [ ] key-manager 서비스 생성
- [ ] 리전 통일
- [ ] runtime 서비스 계정 지정
- [ ] 8080 포트 확인
- [ ] Cloud SQL 연결 확인
- [ ] 최소·최대 인스턴스 설정
- [ ] health endpoint 확인
- [ ] 세션 idle timeout 30분은 애플리케이션 설정으로 확인

## 기능 검증

- [ ] 로그인 성공·실패
- [ ] 5회 실패 잠금
- [ ] 관리자 잠금 해제
- [ ] 관리자 비밀번호 초기화
- [ ] 최초 로그인 비밀번호 변경
- [ ] 일반 사용자 메뉴 숨김
- [ ] 플랫폼 등록 및 동일 URL 알럿 후 저장
- [ ] Credential 추가
- [ ] Credential 복사 감사
- [ ] 관리자 이력 조회
- [ ] 복구 API·버튼 없음
- [ ] 이전 revision 롤백 확인

## 기록

- [ ] 프로젝트 ID·리전·서비스명 기록
- [ ] 운영 관리자·승인 검토자 기록
- [ ] 배포 commit SHA 기록
- [ ] Cloud Run revision 기록
- [ ] DB migration 결과 기록
- [ ] 문제와 후속 작업을 Phase result.md에 기록
