# 계정 등록

screen_id: CRD-01
status: draft
related_phase: PH-CREDENTIAL

## 목적

활성 사용자와 관리자가 활성 Platform에 Credential을 추가한다.

## 구성

실제 업무 데이터, 권한에 따른 작업, 로딩·빈 상태·오류 상태를 제공한다. Tailwind CSS 로컬 컴포넌트를 사용하며 아이콘에는 접근 가능한 이름과 Tooltip을 제공한다.

## 규칙

Backend에서 인증과 권한을 다시 검증한다. 민감 작업은 필요한 경우 본인 비밀번호를 확인한다. 외부 계정 비밀번호는 화면에 표시하지 않는다. 권한 회수와 세션 만료 시 입력값과 캐시를 폐기한다.

## 검증

정상 흐름, 잘못된 입력, 권한 우회, 동시 변경, 비밀값의 DOM·로그·브라우저 저장소 유출이 없는지 검증한다.

ADMIN이 등록할 때는 활성 일반 사용자 중 최초 WRITE 담당자를 선택한다. USER가 등록할 때는 본인에게 WRITE가 부여된다.

## 추적

- Phase: PH-CREDENTIAL
- API: POST /platforms/{id}/credentials · [API 계약](../api.md)
- Test: Phase의 test.md에 연결
- Result: Phase의 result.md에 기록
