# 도메인 모델

## 사용자와 세션

User는 UUID, 이름, 고유 로그인 ID, 비밀번호 해시, USER 또는 ADMIN 역할, ACTIVE 또는 DISABLED 상태, 로그인 실패 수·잠금 시각, must_change_password와 auth_version을 가진다. 비활성 사용자의 로그인·보호 요청을 거부한다. 잠금·해제와 세션 무효화는 [API 계약](api.md)을 따른다.

## Platform과 Credential

Platform은 외부 서비스 이름, HTTPS URL, 설명, 버전과 삭제 메타데이터를 가진다. 플랫폼 전체 삭제는 현재 로그인 비밀번호 재확인 후 플랫폼과 활성 Credential을 함께 소프트 삭제한다. 플랫폼 MANAGE 또는 ADMIN만 실행한다. Platform 생성자에게 최초 MANAGE를 부여한다. 생성자 비활성화 이후에도 Platform은 유지한다. ADMIN은 다른 활성 사용자에게 MANAGE를 부여할 수 있다.

Credential은 Platform 소속 외부 업무 계정이다. DB에는 변경 가능한 외부 로그인 ID와 정확한 Secret 버전 참조를 저장한다. Credential 식별자는 불변 UUID다. Credential을 생성한 USER에게는 WRITE를 같은 DB 트랜잭션에서 부여한다. ADMIN은 생성 뒤 필요한 활성 USER에게 WRITE를 부여한다. 접속은 플랫폼 URL을 사용한다. 삭제된 Platform·Credential은 일반 요청에서 제외한다.

## 행위별 권한

모든 행은 활성 사용자 및 일반 세션을 전제로 한다. MANAGE, READ, WRITE는 해당 리소스의 유효 권한이다. 비활성 사용자는 권한 계산에서 제외한다.

| 행위 | 허용 범위 |
|---|---|
| Platform 목록·상세·등록 | USER, ADMIN |
| Platform 수정·삭제 | 해당 Platform MANAGE, ADMIN |
| Platform MANAGE 목록·부여·회수 | ADMIN |
| 활성 Platform에 Credential 생성 | USER, ADMIN |
| Credential 업무 조회·목록 | USER 중 해당 Credential READ 또는 WRITE, ADMIN은 관리용 메타데이터 조회 |
| Credential 아이디·비밀번호 복사와 사이트 열기 | USER 중 해당 Credential READ 또는 WRITE |
| Credential 편집·삭제 | USER 중 해당 Credential WRITE, ADMIN |
| Credential READ/WRITE 목록·부여·회수 | ADMIN |
| 계정 활동·삭제 목록·과거 값·리소스 이력 | ADMIN |

Platform MANAGE와 Credential 권한은 독립적이다. MANAGE는 Credential 비밀 접근이나 공유 권한을 암묵적으로 부여하지 않는다. ADMIN은 전역 역할이고 개별 Credential 권한 행에는 READ/WRITE만 저장한다. Credential ACL 부여 대상은 ACTIVE 상태의 USER다. ADMIN은 후임 지정 여부에 관계없이 사용자를 미사용(DISABLED) 처리할 수 있다. 해당 사용자의 권한은 이후 요청에서 효력을 잃고 Platform과 Credential은 유지된다. 담당자가 비어 있는 동안에는 ADMIN이 관리할 수 있고 새 활성 사용자에게 MANAGE 또는 WRITE를 부여할 수 있다. 마지막 활성 ADMIN의 비활성화·강등은 거절한다.

## 감사와 이력

AuditEvent에는 action, outcome, actor, target, request_id, version, reason_code를 기록한다. 변경 이력에는 허용된 업무 메타데이터만 저장한다. 관리자 계정 활동은 성공한 Credential 등록·수정과 서버가 승인한 복사를 조회한다. 당시 작업자와 플랫폼 이름·접속 도메인·마스킹한 계정 라벨을 이벤트에 남긴다. 수정에는 바뀐 항목명, 복사에는 요청한 필드 종류를 기록한다. 내부 인증·권한·운영 이벤트는 계정 활동의 범위에서 제외한다. 삭제된 업무 데이터의 제품 복구는 범위에서 제외한다.
