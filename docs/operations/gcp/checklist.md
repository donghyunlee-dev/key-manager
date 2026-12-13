# GCP VM 설정 완료 체크리스트

## 프로젝트와 권한

- [ ] GCP 프로젝트 생성 또는 기존 프로젝트 선택
- [ ] 결제 계정 연결
- [ ] 프로젝트 ID·번호 기록
- [ ] Compute Engine, Secret Manager, Logging, Monitoring API 사용 설정
- [ ] 운영 관리자 Google 계정 등록
- [ ] 승인 검토자 Google 계정 등록
- [ ] 두 계정의 VM·Secret·배포 권한 동일 확인
- [ ] 서비스 계정 JSON key 미생성

## VM

- [ ] key-manager-vm 생성
- [ ] asia-northeast3-a 또는 확정 존
- [ ] e2-small 생성
- [ ] Ubuntu 24.04 LTS 설치
- [ ] balanced persistent disk 30GB
- [ ] 고정 외부 IP 예약
- [ ] 승인된 도달 범위에만 HTTPS 및 필요한 HTTP 리디렉션 허용
- [ ] SSH를 IAP 또는 관리자 IP로 제한
- [ ] 8080·5432 외부 차단

## 애플리케이션

- [ ] Docker Engine 설치
- [ ] Docker Compose plugin 설치
- [ ] Nginx 설치 또는 컨테이너 구성
- [ ] React 정적 파일 제공
- [ ] Spring Boot Java 25 컨테이너 내부 8080
- [ ] PostgreSQL 컨테이너 내부 5432
- [ ] 지정 DB의 vault 스키마와 마이그레이션·런타임 역할 준비
- [ ] PostgreSQL 신규 설치·이전 스키마 업그레이드 검증
- [ ] PostgreSQL Flyway 적용·검증 후 vault.flyway_schema_history 확인
- [ ] 런타임 OAuth scope와 환경별 Secret 읽기·생성·갱신·정리 권한 확인
- [ ] 개발·운영 데이터와 런타임 계정 분리
- [ ] .env와 Secret 원문이 Git에 없음

## HTTPS와 백업

- [ ] 도메인 A 레코드 연결
- [ ] Let's Encrypt 인증서 발급
- [ ] 인증서 자동 갱신
- [ ] Persistent Disk snapshot 정책
- [ ] PostgreSQL vault 논리 백업
- [ ] 다른 위치에 백업 보관
- [ ] RPO·RTO 및 복구 지점의 Secret 버전 보존 확인
- [ ] 별도 환경에서 DB 복구 후 Credential 접근·감사 검증

## 기능 검증

- [ ] 로그인 성공·실패
- [ ] 5회 실패 잠금
- [ ] 관리자 비밀번호 초기화 후 일반 사용자 잠금 해제와 초기 관리자 접근 복구
- [ ] 관리자 비밀번호 초기화
- [ ] 최초 로그인 비밀번호 변경
- [ ] 일반 사용자 메뉴 숨김
- [ ] 플랫폼 등록 및 동일 URL 알럿 후 저장
- [ ] Credential 추가·공유·복사 및 회수 후 접근 차단
- [ ] 저장 부분 실패와 재시도 결과 및 브라우저 복사 실패 검증
- [ ] 관리자 이력 조회
- [ ] 복구 API·버튼 없음
- [ ] 이전 commit 또는 image 롤백 확인

## 기록

- [ ] VM 이름·존·외부 IP 기록
- [ ] 운영 관리자·승인 검토자 기록
- [ ] 배포 commit SHA 기록
- [ ] DB backup 결과 기록
- [ ] TLS 갱신 결과 기록
- [ ] 문제와 후속 작업을 Phase result.md에 기록
