# 보안 설계

## 사용자 인증

BCrypt 해시를 사용하고 비밀번호 원문은 저장하지 않는다. 비밀번호는 8자리 이상이며 문자·숫자·특수문자를 각각 하나 이상 포함한다. 로그인·재인증 실패에는 rate limit을 적용한다.

## 세션

로그인 성공 시 세션 ID를 회전한다. 비밀번호 변경, 관리자 초기화, 사용자 비활성화, auth_version 변경 시 대상의 모든 세션을 무효화한다. 보호 요청마다 사용자 상태와 auth_version을 확인한다.

## 초기 관리자

운영자가 제공한 이름·login_id·초기 비밀번호를 안전한 운영 입력 경로로 전달한다. 실제 값은 GitHub, Flyway 파일, 로그, 테스트 fixture에 기록하지 않는다. 초기 생성 결과는 사용자 ID와 감사 결과만 남긴다.

## Secret Manager

Credential별 Secret 하나와 정확한 숫자 version을 사용한다. Secret 이름에는 민감정보를 넣지 않는다. ADC와 전용 runtime service account를 사용하고 JSON key 파일을 발급하지 않는다.

## 감사

로그인, 비밀번호 변경·초기화, Credential 등록·수정·삭제·복사, 공유·회수, Platform 변경, 사용자 상태 변경, 복구를 감사한다. 성공·실패 outcome을 기록하되 비밀번호·해시·Secret·토큰은 기록하지 않는다.

## 브라우저

민감 응답은 no-store, localStorage·sessionStorage 저장 금지, 화면 unmount와 세션 만료 시 상태 폐기, Clipboard 실패 시 평문 대체 표시 금지.
