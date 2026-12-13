# 로그인 프로세스

관련 화면: AUTH-01, AUTH-02  
관련 Phase: PH-AUTH-LOGIN, PH-AUTH-PASSWORD  
관련 API: POST /api/v1/auth/login, GET /api/v1/auth/me

## 사용자 흐름

```mermaid
flowchart TD
    A([사이트 접속]) --> B[로그인 화면 AUTH-01]
    B --> C[로그인 ID와 비밀번호 입력]
    C --> D{입력 형식 검증}
    D -- 실패 --> E[필드 오류 표시]
    E --> C
    D -- 통과 --> F[POST /auth/login]
    F --> G{사용자 존재·활성 상태인가?}
    G -- 아니오 --> H[일반 인증 실패 메시지]
    H -.-> I[실패 감사 기록]
    H --> C
    G -- 예 --> J{비밀번호 일치?}
    J -- 아니오 --> H
    J -- 예 --> K[세션 생성 및 세션 ID 재발급]
    K -.-> L[로그인 성공 감사 기록]
    K --> M{must_change_password인가?}
    M -- 예 --> N[AUTH-02 비밀번호 변경]
    N --> O{변경 완료}
    O -- 아니오 --> N
    O -- 예 --> P[메인 화면]
    M -- 아니오 --> P
```

## 서버 검증 순서

```mermaid
sequenceDiagram
    actor User as 사용자
    participant UI as React 화면
    participant API as Auth API
    participant Auth as 인증 서비스
    participant DB as 사용자 DB
    participant Audit as 감사 기록

    User->>UI: ID·비밀번호 제출
    UI->>API: POST /auth/login
    API->>Auth: 인증 요청
    Auth->>DB: 사용자 조회
    DB-->>Auth: 상태·해시·must_change_password
    Auth->>Auth: 활성 상태와 해시 검증
    alt 실패
        Auth->>Audit: 실패 기록(원문 제외)
        Auth-->>API: 401 또는 429
    else 성공
        Auth->>Audit: 성공 기록
        Auth-->>API: 사용자 요약·변경 필요 여부
        API-->>UI: 세션 쿠키와 이동 정보
    end
```

## 핵심 규칙

- 비활성 사용자는 인증할 수 없다.
- 실패 사유로 계정 존재 여부를 추측할 수 있는 메시지를 사용하지 않는다.
- must_change_password 사용자는 비밀번호 변경 외 업무 API를 사용할 수 없다.
- 비밀번호와 세션 값은 로그·화면·브라우저 저장소에 남기지 않는다.
