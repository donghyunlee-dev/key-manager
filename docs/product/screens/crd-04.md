# 공유·권한 관리

screen_id: CRD-04
status: draft
related_phase: PH-CREDENTIAL

## 목적

Credential WRITE 또는 ADMIN이 대상 Credential의 개인 권한을 관리한다.

## 구성

실제 업무 데이터, 권한에 따른 작업, 로딩·빈 상태·오류 상태를 제공한다. Tailwind CSS 로컬 컴포넌트를 사용하며 아이콘에는 접근 가능한 이름과 Tooltip을 제공한다.

## 규칙

Backend에서 인증과 권한을 다시 검증한다. 민감 작업은 필요한 경우 본인 비밀번호를 확인한다. 외부 계정 비밀번호는 화면에 표시하지 않는다. 권한 회수와 세션 만료 시 입력값과 캐시를 폐기한다.

## 검증

정상 흐름, 잘못된 입력, 권한 우회, 동시 변경, 비밀값의 DOM·로그·브라우저 저장소 유출이 없는지 검증한다.

## 추적

- Phase: PH-CREDENTIAL
- API: GET /credentials/{id}/permissions, PUT /credentials/{id}/permissions/{userId}, POST /credentials/{id}/permissions/{userId}/revoke · [API 계약](../api.md)
- Test: Phase의 test.md에 연결
- Result: Phase의 result.md에 기록
