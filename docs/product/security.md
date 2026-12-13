# 보안 설계

## 사용자 인증

BCrypt 해시를 사용하고 비밀번호 원문은 저장하지 않는다. 비밀번호는 8자리 이상이며 문자·숫자·특수문자를 각각 하나 이상 포함한다. 로그인 실패가 5회 누적되면 계정을 잠금 처리한다. IP 기반 제한은 사용하지 않는다.

## VM 보안

- Ubuntu LTS 보안 업데이트를 정기 적용한다.
- 외부 공개 포트는 80·443만 허용한다.
- SSH는 IAP 또는 승인된 관리자 IP만 허용한다.
- PostgreSQL과 Spring Boot 포트는 외부에 노출하지 않는다.
- Docker socket을 애플리케이션 컨테이너에 마운트하지 않는다.
- 운영 관리자와 승인 검토자의 GCP 권한은 동일하게 부여하고 변경 이력을 남긴다.

## 세션

세션 idle timeout은 30분이다. 비밀번호 변경·초기화·사용자 비활성화·auth_version 변경 시 대상 세션을 무효화한다.

## Secret Manager

VM runtime 서비스 계정에 Secret Manager Secret Accessor를 필요한 Secret 단위로 부여한다. DB 비밀번호, Spring session secret, 외부 Credential Secret은 Secret Manager에서 읽고 Git·이미지·VM 환경 파일에 평문으로 저장하지 않는다. JSON key 파일은 만들지 않는다.

## 감사

로그인·잠금·잠금 해제, 비밀번호 변경·초기화, Credential 등록·수정·삭제·복사, 공유·회수, Platform 변경, 사용자 상태·역할 변경을 audit_log에 기록한다. 비밀번호·해시·Secret·토큰은 기록하지 않는다.

## 백업

PostgreSQL 논리 백업을 VM 디스크와 다른 위치에 보관하고 Persistent Disk snapshot을 운영한다. 애플리케이션 복구 메뉴는 제공하지 않으며 장애 복구 목적의 운영 절차로만 수행한다.
