# 도메인 모델

## 사용자와 세션

User는 UUID, 이름, 고유 로그인 ID, 비밀번호 해시, USER 또는 ADMIN 역할, ACTIVE 또는 DISABLED 상태, 로그인 실패 수·잠금 시각, must_change_password와 auth_version을 가진다. 비활성 사용자의 로그인·보호 요청을 거부한다. 잠금·해제와 세션 무효화는 [API 계약](api.md)을 따른다.

## Platform과 Credential

Platform은 외부 서비스 이름, HTTPS URL, 설명, 버전과 삭제 메타데이터를 가진다. 활성 Credential이 있으면 삭제할 수 없다. Platform 생성자에게 최초 MANAGE를 부여한다. 생성자 비활성화 이후에도 Platform은 유지한다. ADMIN은 다른 활성 사용자에게 MANAGE를 부여할 수 있다.

Credential은 Platform 소속 외부 업무 계정이다. DB에는 별칭·로그인 URL 재정의·Secret 참조·정확한 숫자 버전만 저장한다. 새 Credential 생성과 생성자 WRITE는 한 DB 트랜잭션에서 확정한다. 삭제된 Platform·Credential은 일반 요청에서 제외한다.

## 행위별 권한

모든 행은 활성 사용자 및 일반 세션을 전제로 한다. MANAGE, READ, WRITE는 해당 리소스의 유효 권한이다. 비활성 사용자는 권한 계산에서 제외한다.

| 행위 | 허용 범위 |
|---|---|
| Platform 목록·상세·등록 | USER, ADMIN |
| Platform 수정·삭제 | 해당 Platform MANAGE, ADMIN |
| Platform MANAGE 목록·부여·회수 | ADMIN |
| 활성 Platform에 Credential 생성 | USER, ADMIN |
| Credential 조회·목록·검색·복사·접속 | 해당 Credential READ, WRITE, ADMIN |
| Credential 편집·삭제·공유 목록·부여·회수 | 해당 Credential WRITE, ADMIN |
| 전체 감사·삭제 목록·과거 값·리소스 이력 | ADMIN |
| 내 활동 요약 | 본인 |

Platform MANAGE와 Credential 권한은 독립적이다. MANAGE는 Credential 비밀 접근이나 공유 권한을 암묵적으로 부여하지 않는다. ADMIN은 전역 역할이고 개별 Credential 권한 행에는 READ/WRITE만 저장한다. ACL 부여 대상은 활성 사용자다. 활성 Credential의 마지막 활성 WRITE를 회수·강등하거나 해당 사용자를 비활성화하는 변경은 거절하고, 먼저 다른 활성 사용자에게 WRITE를 부여한다. 관리자 비활성화·강등 시 마지막 활성 ADMIN도 보호한다. DB는 여러 동시 요청에서도 이 규칙을 보존한다.

## 감사와 이력

AuditEvent에는 action, outcome, actor, target, request_id, version, reason_code를 기록한다. 변경 이력에는 허용된 업무 메타데이터만 저장한다. 관리자는 과거 변경을 조회할 수 있고, 사용자는 본인이 수행한 작업 유형·시각·결과의 요약을 조회할 수 있다. 삭제된 업무 데이터의 제품 복구는 범위에서 제외한다.
