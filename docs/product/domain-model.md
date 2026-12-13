# 도메인 모델

## 사용자와 세션

User는 UUID, 이름, 고유 로그인 ID, 비밀번호 해시, USER 또는 ADMIN 역할, ACTIVE 또는 DISABLED 상태, 로그인 실패 수·잠금 시각, must_change_password와 auth_version을 가진다. 비활성 사용자의 로그인·보호 요청을 거부한다. 잠금·해제와 세션 무효화는 [API 계약](api.md)을 따른다.

## Platform과 Credential

Platform은 외부 서비스 이름, HTTPS URL, 설명, 버전과 삭제 메타데이터를 가진다. 플랫폼 전체 삭제는 현재 로그인 비밀번호 재확인 후 플랫폼과 활성 Credential을 함께 소프트 삭제한다. 사이트 WRITE 또는 ADMIN만 실행한다. USER가 플랫폼을 생성하면 본인에게 WRITE를 부여한다. ADMIN이 플랫폼을 만들 때 선택한 활성 USER는 READ를 받는다. 생성자가 미사용 처리되어도 Platform은 유지한다.

Credential은 Platform 소속 외부 업무 계정이다. DB에는 변경 가능한 외부 로그인 ID와 정확한 Secret 버전 참조를 저장한다. Credential 식별자는 불변 UUID다. 계정 등록자를 기록한다. Credential은 소속 사이트의 유효 READ/WRITE 권한을 적용받는다. 접속은 플랫폼 URL을 사용한다. 삭제된 Platform·Credential은 일반 요청에서 제외한다.

## 행위별 권한

사이트 권한은 ACTIVE 상태의 USER에게 부여한다. READ/WRITE는 해당 사이트와 하위 Credential에 적용된다. ADMIN은 전체 플랫폼의 관리 역할이다.

| 행위 | 허용 범위 |
|---|---|
| 신규 Platform 등록 | USER, ADMIN |
| 기존 Platform 목록·상세와 계정 목록 | 사이트 READ/WRITE, ADMIN |
| 사이트 열기·아이디 복사·비밀번호 복사 | 해당 사이트 READ/WRITE인 USER |
| Platform 수정·삭제와 Credential 등록·수정·삭제 | 사이트 WRITE, ADMIN |
| 사이트 사용자 목록·후보 조회·추가·권한 변경·회수 | ADMIN |
| 계정 활동·삭제 목록·과거 값·리소스 이력 | ADMIN |

사이트에 사용자를 추가하면 READ로 시작한다. ADMIN은 기존 사용자 권한을 READ 또는 WRITE로 바꿀 수 있다. 여러 사이트에 등록된 사용자는 사이트마다 다른 권한을 가질 수 있다. ADMIN은 후임 지정 여부와 관계없이 사용자를 미사용 처리할 수 있다. 해당 사용자의 권한은 이후 요청에 적용되지 않고 사이트와 계정은 유지된다. 마지막 활성 ADMIN의 비활성화·강등은 거절한다.

## 감사와 이력

AuditEvent에는 action, outcome, actor, target, request_id, version, reason_code를 기록한다. 변경 이력에는 허용된 업무 메타데이터만 저장한다. 관리자 계정 활동은 성공한 Credential 등록·수정과 서버가 승인한 복사를 조회한다. 당시 작업자와 플랫폼 이름·접속 도메인·마스킹한 계정 라벨을 이벤트에 남긴다. 수정에는 바뀐 항목명, 복사에는 요청한 필드 종류를 기록한다. 내부 인증·권한·운영 이벤트는 계정 활동의 범위에서 제외한다. 삭제된 업무 데이터의 제품 복구는 범위에서 제외한다.
