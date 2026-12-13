# 보안 설계

## 사용자 인증

BCrypt 해시를 사용하고 비밀번호 원문은 저장하지 않는다. 비밀번호는 8자리 이상이며 문자·숫자·특수문자를 각각 하나 이상 포함한다. 로그인 실패가 5회 누적되면 해당 계정을 잠금 처리한다. IP 기반 제한은 사용하지 않는다. 잠금 상태에서는 올바른 비밀번호를 입력해도 로그인할 수 없다.

## 관리자 잠금 해제·초기화

ADMIN만 잠긴 사용자의 잠금을 해제할 수 있다. ADMIN은 사용자의 비밀번호를 초기화할 수 있으며 초기화 후 must_change_password=true로 설정하고 기존 세션을 무효화한다. 잠금 해제와 초기화는 각각 성공·실패를 감사한다. 마지막 활성 ADMIN 보호 규칙은 유지한다.

## 세션

- 로그인 성공 시 세션 ID를 회전한다.
- 세션 idle timeout은 30분이다.
- 30분 동안 요청이 없으면 세션을 만료시키고 다음 요청은 재로그인을 요구한다.
- 비밀번호 변경, 관리자 초기화, 사용자 비활성화, auth_version 변경 시 대상의 모든 세션을 무효화한다.
- 보호 요청마다 사용자 상태와 auth_version을 확인한다.

## 초기 관리자

운영자가 제공한 이름·login_id·초기 비밀번호를 안전한 운영 입력 경로로 전달한다. 실제 값은 GitHub, Flyway 파일, 로그, 테스트 fixture에 기록하지 않는다. 초기 생성 결과는 사용자 ID와 감사 결과만 남긴다.

## Secret Manager

개발과 운영이 동일한 GCP 프로젝트와 서비스를 사용한다. Secret Manager도 같은 프로젝트 안에서 사용하며, Secret 이름 규칙과 IAM 권한으로 접근 범위를 구분한다. Spring Boot runtime service account만 Secret 값을 읽을 수 있어야 하며 JSON key 파일을 발급하지 않는다. 개발·배포 과정에서 Secret 원문을 로그와 Git에 기록하지 않는다.

## Secret 운영 원칙

- DB에는 Secret 원문이 아니라 Secret ID와 version만 저장한다.
- 개발 검증용 Secret과 실제 운영 Secret은 이름·권한을 구분한다.
- 배포 전 Secret 존재·권한·version을 확인한다.
- Secret Manager 장애 시 Credential 생성·수정은 실패 처리하고 기존 데이터는 노출하지 않는다.

## 감사

로그인 성공·실패·잠금·잠금 해제, 비밀번호 변경·초기화, Credential 등록·수정·삭제·복사, 공유·회수, Platform 변경, 사용자 상태·역할 변경을 감사한다. 성공·실패 outcome을 기록하되 비밀번호·해시·Secret·토큰은 기록하지 않는다.

## 브라우저

민감 응답은 no-store, localStorage·sessionStorage 저장 금지, 화면 unmount와 세션 만료 시 상태 폐기, Clipboard 실패 시 평문 대체 표시 금지.
