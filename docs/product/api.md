# API 계약

## 공통 계약

- Base path는 `/api/v1`이다. 본문은 JSON UTF-8, 식별자는 UUID, 응답 시간은 UTC ISO 8601이다. 생성은 201, 조회·본문이 있는 변경은 200, 본문이 없는 성공은 204로 반환한다.
- 로그인 세션은 Secure, HttpOnly, SameSite=Lax의 host-only 쿠키를 사용한다. 인증된 POST·PUT·PATCH는 세션 CSRF 토큰과 동일 Origin을 검증한다. 로그인은 세션 토큰 없이 동일 Origin을 검증한다.
- 인증·세션·복사 응답과 민감한 관리 응답은 `Cache-Control: no-store`를 적용한다. 오류 본문은 `{code,requestId,fieldErrors?}`이며 입력값이나 Secret을 반사하지 않는다.
- 보호된 개별 리소스는 존재하지 않거나 행위 권한이 없으면 같은 404 응답을 사용한다. 특정 역할 전용 엔드포인트의 역할 실패, CSRF·Origin 실패 및 강제 변경 세션의 비허용 호출은 403이다.
- 목록은 `{items,nextCursor}`, 기본 20건·최대 50건이다. 커서는 불투명하며 정렬·필터를 유지한다. 가시성과 검색 필터를 적용한 뒤 고유 ID를 타이브레이커로 사용한다.
- Platform과 Credential 상세·변경 응답은 버전 기반 ETag를 제공한다. 수정·삭제 요청에 `If-Match`를 적용한다. 누락은 428, 불일치는 412다.
- 생성 및 Credential 변경에는 클라이언트가 논리 작업별로 생성한 `Idempotency-Key`가 필요하다. 키는 사용자와 작업 경로 범위에서 처리한다. 같은 키의 완료 요청은 인증·행위 권한 확인 후 원래 결과를, 진행 중 요청은 `409 OPERATION_PENDING`을 반환한다. 최종 실패 또는 변경된 입력으로 새 작업을 제출할 때는 새 키를 사용한다. 응답이 유실되면 같은 키로 재전송하며, 이 재응답에서 리소스 버전은 최초 결과를 따른다. 저장한 재응답에는 비밀번호를 포함하지 않는다.

## 인증과 세션

| 메서드 및 경로 | 요청·응답 |
|---|---|
| POST /auth/login | `{loginId,password}` → `{user,role,mustChangePassword,csrfToken}`와 교체된 세션 쿠키. 일반 실패·비활성·잠금은 동일 401이다. 활성 계정의 연속 실패 5회에서 잠근다. |
| GET /session | 인증 상태에서 `{user,role,mustChangePassword,csrfToken}`. 인증되지 않았거나 폐기된 세션은 401이다. |
| POST /auth/password/change | 강제 변경 세션에서 `{newPassword,newPasswordConfirmation}`. 성공 시 해시 갱신, 강제 변경 해제, auth_version 증가, 감사와 세션 폐기 후 204. UI는 재로그인한다. |
| POST /me/password | 일반 세션에서 `{currentPassword,newPassword,newPasswordConfirmation}`. 성공 시 같은 세션 폐기 규칙을 적용한다. |
| POST /auth/logout | 현재 세션을 폐기하고 쿠키를 삭제한다. |

강제 변경 세션은 `GET /session`, `POST /auth/password/change`, `POST /auth/logout`만 호출할 수 있다. 보호 요청에서 사용자 활성 상태와 auth_version을 확인한다. 관리자 초기화, 비활성화, 역할 변경은 대상 세션을 무효화한다. 로그인 실패 잠금은 신규 로그인을 차단한다. 비밀번호 변경·초기화의 성공·실패를 감사한다.

## 사용자 관리

모든 경로는 ADMIN 전용이다. 개별 변경 요청은 요청 본문의 `reauthPassword`로 관리자의 현재 비밀번호를 다시 확인한다. 마지막 활성 ADMIN의 비활성화와 강등을 거절한다.

| 메서드 및 경로 | 요청·응답 |
|---|---|
| GET /admin/users | `q,status,role,cursor,limit` → 사용자 목록 |
| POST /admin/users | `{name,loginId,initialPassword,initialPasswordConfirmation,reauthPassword}` → USER로 생성. 다음 로그인에서 비밀번호 변경을 강제한다. |
| PATCH /admin/users/{id} | `{name?,loginId?,reauthPassword}` → 사용자 요약 |
| POST /admin/users/{id}/reset-password | `{initialPassword,initialPasswordConfirmation,reauthPassword}` → 204. 다음 로그인에서 변경을 강제한다. |
| POST /admin/users/{id}/unlock | `{reauthPassword}` → 실패 횟수와 잠금 시각을 초기화한다. |
| PUT /admin/users/{id}/role | `{role,reauthPassword}` → 사용자 요약 |
| POST /admin/users/{id}/status | `{status,reauthPassword}` → 사용자 요약. `DISABLED`는 관리자 화면의 ‘미사용’에 해당한다. 기존 세션을 폐기한다. |

사용자 요약은 `id,name,loginId,role,status,locked,mustChangePassword`를 포함하며 비밀번호 값과 해시는 제외한다. 일반 사용자의 미사용 처리는 기존 권한이나 후임 지정 여부에 관계없이 처리한다. 플랫폼과 Credential은 유지되고 새 담당자 권한은 별도 권한 API로 부여한다.

## Platform과 Credential

행위별 권한은 [도메인 권한표](domain-model.md)를 따른다. 작업별 현재 비밀번호 재확인은 아래에서 `reauthPassword`를 명시한 요청에 적용한다.

| 메서드 및 경로 | 요청·응답 |
|---|---|
| GET /platforms | `q,cursor,limit` → 이름·도메인으로 검색한다. ADMIN은 전체 활성 플랫폼, USER는 현재 사이트 READ/WRITE가 있는 활성 플랫폼을 조회한다. |
| GET /platforms/{id} | `{id,name,url,description,version}`과 ETag. 사이트 WRITE·ADMIN의 응답에 `activeCredentialCount`를 포함한다. |
| POST /platforms | `{name,url,description?,confirmDuplicate?,initialUserIds?}` → 생성된 Platform. ADMIN은 초기 사용자 ID를 전달할 수 있다. 플랫폼과 초기 READ 권한을 같은 DB 트랜잭션에서 확정한다. USER 생성자는 본인 WRITE를 자동으로 받는다. 동일 정규화 URL 검사 및 저장을 같은 작업으로 직렬화한다. 동일 URL이 존재하고 확인이 없으면 저장 없이 `409 DUPLICATE_URL_CONFIRMATION_REQUIRED`. UI 확인 후 `confirmDuplicate:true`와 새 작업 키로 제출한다. |
| PATCH /platforms/{id} | `{name?,url?,description?}`와 If-Match → 갱신된 Platform |
| POST /platforms/{id}/delete | `{reauthPassword,expectedActiveCredentialCount}`와 If-Match → 플랫폼과 활성 Credential을 소프트 삭제하고 204. 알려준 계정 수와 달라졌으면 409다. |
| GET /platforms/{id}/permissions | `cursor,limit` → 현재 사이트의 활성 사용자 목록 `items:[{userId,name,loginId,permission}]`. ADMIN 전용 |
| GET /platforms/{id}/permission-candidates | `q,cursor,limit` → 현재 사이트에 권한이 없는 활성 USER의 `id,name,loginId`. ADMIN 전용 |
| POST /platforms/{id}/permissions | `{userId}` → 새 등록은 201, 기존 사용자는 200. 두 응답 모두 `{userId,name,loginId,permission}`. ADMIN 전용. 이미 등록된 사용자는 현재 권한을 반환한다. |
| PUT /platforms/{id}/permissions/{userId} | `{permission:"READ"\|"WRITE",reauthPassword}` → 기존 사이트 사용자의 변경된 권한. ADMIN 전용 |
| POST /platforms/{id}/permissions/{userId}/revoke | `{reauthPassword}` → 204. ADMIN 전용 |
| GET /platforms/{id}/credentials | `cursor,limit` → ADMIN은 등록자 필드가 포함된 사이트의 활성 Credential 전체를 조회한다. USER는 현재 사이트 READ/WRITE가 필요하다. 삭제된 플랫폼은 404다. |
| POST /platforms/{id}/credentials | `{username,password,reauthPassword}` → 생성된 Credential. 사이트 WRITE 또는 ADMIN이 등록한다. 등록자를 기록하며 사이트 권한은 유지한다. |
| GET /credentials/{id} | Credential 요약과 ETag |
| GET /credentials/{id}/edit | 사이트 WRITE 또는 ADMIN. Credential 요약과 ETag |
| PATCH /credentials/{id} | `{username,password,reauthPassword}`와 If-Match → 수정된 Credential. `password`는 새로 입력한 외부 계정 비밀번호이며 변경 없는 외부 ID도 함께 제출한다. |
| POST /credentials/{id}/delete | `{reauthPassword}`와 If-Match → 204 |
| POST /credentials/{id}/copy | `{field:"USERNAME"\|"PASSWORD"}` → `{value}` |
| POST /credentials/{id}/launch | 본문 없음 → `{url}` |

복사와 접속은 USER의 해당 사이트 READ/WRITE를 요구한다. ADMIN 세션에서 이 전용 경로를 직접 호출하거나 USER가 사이트 권한 관리 경로를 직접 호출하면 403이다. 관리자 계정 목록에는 `createdByUserId,createdByName`을 포함하고 비밀번호는 제외한다.

기존 사이트 후보는 권한 보유자를 제외한 뒤 검색과 페이지 처리를 한다. 추가 요청은 ACTIVE USER만 받으며, 같은 사용자에 대한 재요청·경합은 기존 권한을 그대로 반환한다. 권한 변경은 이미 등록된 대상에게 적용한다. `initialUserIds` 지정은 ADMIN 전용이며 일반 사용자 요청에서 전달하면 403이다. 관리자가 지정한 초기 대상은 저장 시 모두 활성 USER인지 검증하고 중복 ID는 한 번만 처리한다. 유효하지 않은 선택이 있으면 플랫폼과 권한을 함께 거절한다.

Credential 요약은 `id,platformId,username,version`을 포함한다. `username`은 외부 로그인 ID이고 수정할 수 있다. 계정의 PK와 권한 연결에는 별도의 UUID를 사용한다. 비밀번호는 명시적 복사 성공 응답의 `value`에만 포함되고 Secret ID·버전은 내부 값이다. `reauthPassword`는 현재 Key Manager 로그인 비밀번호다.

플랫폼 폼의 비고는 API의 `description`에 여러 줄 텍스트로 전달한다. 입력 URL은 HTTPS와 유효한 호스트를 요구하고 사용자 정보가 포함된 URL은 거부한다. 중복 조회용 URL 키는 스킴·호스트 소문자화, 기본 443 생략, 빈 경로의 `/` 치환을 적용하고 경로·쿼리는 보존한다. 비교에는 fragment를 사용하지 않는다. launch는 플랫폼의 승인된 HTTPS URL을 사용한다. 감사에는 앱의 목적지 이동 승인 결과를 기록한다. 새 탭은 이 URL로 이동하고 계정 정보는 사용자가 직접 붙여넣는다.

복사 요청은 권한 확인, 요청한 값 조회, 서버 감사 기록 순서로 처리한다. 아이디는 승인된 조회 메타데이터에서 읽고, 비밀번호 복사에만 정확한 Secret 버전 조회를 수행한다. 감사 커밋 후에만 `{value}`를 반환한다. 계정 활동에는 서버의 전달 승인을 아이디 또는 비밀번호 복사 요청으로 기록한다. UI 성공 표시는 클립보드 쓰기가 완료된 뒤에 표시한다. 브라우저 실패 시 원문 없이 오류를 표시하고 사용자가 복사 버튼으로 다시 시도한다.

## 이력과 감사

아래 목록은 커서 계약을 따른다. Credential·Platform·User 과거 상태는 ADMIN 전용이며 허용 필드의 변경 전후 값만 조회한다. 계정 활동의 반환 필드는 아래의 별도 계약을 따른다.

| 메서드 및 경로 | 범위 |
|---|---|
| GET /admin/audit/summary | ADMIN 사용 현황 전용. `from,to` 범위의 일별 활동과 현재 활성 플랫폼·계정 수를 반환한다. |
| GET /admin/audit | 관리자 계정 활동 전용. `action,actorUserId,platformId,credentialId,from,to,cursor,limit`로 필터링하고 최신순으로 반환한다. |
| GET /admin/deleted | ADMIN 삭제된 Platform·Credential. `type,from,to,cursor,limit` |
| GET /admin/users/{id}/history | ADMIN 사용자 상태·역할·기본 정보 변경 이력 |
| GET /admin/credentials/{id}/history | ADMIN Credential 변경 이력. 계정 활동은 해당 Credential로 필터링한 감사 조회를 사용한다. |
| GET /admin/platforms/{id}/history | ADMIN Platform 변경 이력 |

`GET /admin/audit`는 `CREDENTIAL_REGISTERED`, `CREDENTIAL_UPDATED`, `CREDENTIAL_COPY_APPROVED`만 조회한다. 조회 범위는 `from` 포함, `to` 제외이며 같은 시각에는 이벤트 ID로 최신순 정렬을 확정한다. 각 항목은 `action,createdAt,actorUserId,actorName,platformId,platformName,destinationHost,credentialId,credentialLabel,requestId`와 해당 동작의 `changedFields?` 또는 `copiedField?`를 반환한다. 사이트·작업자 이름과 계정 라벨은 이벤트 당시 값을 사용한다. 계정 라벨은 마스킹한 외부 로그인 ID와 내부 계정 식별자를 사용한다. 전체 외부 로그인 ID를 마스킹 없이 기록하지 않는다. 복사 필드는 `USERNAME` 또는 `PASSWORD`이며 실제 값은 반환하지 않는다. 내부 실패 이벤트와 외부 로그인 결과는 이 화면의 조회 범위에서 제외한다. 복구 API는 제공하지 않는다.

## 관리자 사용 현황 집계

`GET /admin/audit/summary` 요청의 `from,to`는 UTC ISO 8601이며, 관리 화면은 오늘을 포함한 최근 7일 또는 30일의 KST 날짜 구간을 전달한다. 현재일은 요청 직전 시각까지 포함한다. 서버는 `from < to`와 최대 30개 KST 날짜 범위를 검증한다. 응답은 `{asOf,from,to,timeZone,activePlatformCount,activeCredentialCount,copyRequestCount,dailyActivity}`이다. `asOf`는 활성 수치 조회 시각이다.

- 활성 플랫폼은 `deleted_at`이 없는 플랫폼, 활성 Credential은 해당 활성 플랫폼 아래에서 `deleted_at`이 없는 계정이다.
- `timeZone`은 `Asia/Seoul`이다. 각 `dailyActivity` 항목은 날짜 `date`와 `registered,updated,copyApproved`를 포함하고, 활동이 없는 날짜는 값 0을 반환한다. `copyRequestCount`는 해당 기간의 `copyApproved` 합계다.
- 등록·수정 성공 및 복사 승인 이벤트를 집계한다. 동일 계정의 아이디와 비밀번호 복사를 별도로 요청하면 각각 1건씩 센다. 요약과 최근 활동은 같은 기간 경계를 사용한다. 사이트·계정·작업자·활동 필터는 `GET /admin/audit` 목록에만 적용한다.

## 실패 응답

400 입력 오류, 401 세션·로그인 실패, 403 역할·강제 변경·CSRF·Origin 또는 재인증 실패, 404 보호 리소스 접근 불가, 409 업무 충돌, 412 버전 불일치, 428 버전 헤더 누락, 503 DB·Secret·감사 의존성 실패. 이용자에게는 구조화한 오류 코드와 요청 ID를 반환한다.
