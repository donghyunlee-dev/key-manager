# 비밀번호 생성·변경 프로세스

관련 화면: AUTH-02, USR-02, ADM-04  
관련 Phase: PH-AUTH-PASSWORD, PH-AUDIT-PASSWORD, PH-USER-MANAGEMENT

## 비밀번호 생명주기

```mermaid
flowchart TD
    A([비밀번호가 필요한 상황]) --> B{발생 경로}
    B -- 초기 관리자 생성 --> C[관리자가 초기 정보 지정]
    B -- 관리자 초기화 --> D[관리자가 사용자 초기화 요청]
    B -- 최초 로그인 --> E[must_change_password 상태]
    B -- 계정 메뉴 --> F[사용자가 변경 선택]
    C --> G{정책 검증}
    D --> G
    E --> H[AUTH-02 강제 변경]
    F --> I[USR-02 본인 변경]
    G -- 실패 --> J[정책 오류 표시]
    G -- 성공 --> K[해시 생성 및 저장]
    H --> L[새 비밀번호 입력·확인]
    I --> M[현재·새 비밀번호 입력]
    L --> N{8자 이상·문자·숫자·특수문자?}
    M --> N
    N -- 실패 --> J
    N -- 성공 --> O[현재 비밀번호 검증]
    O -- 실패 --> P[실패 감사 기록]
    O -- 성공 --> K
    K --> Q[must_change_password=false]
    Q --> R[기존 세션 폐기 또는 재발급]
    R -.-> S[성공 감사 기록]
    R --> T([변경 완료])
```

## 변경 처리와 감사

```mermaid
sequenceDiagram
    actor User as 사용자
    participant UI as AUTH02/USR02
    participant API as Password API
    participant DB as User DB
    participant Audit as Audit DB
    participant Session as Session Store

    User->>UI: 새 비밀번호 제출
    UI->>API: POST /password/change
    API->>DB: 정책·현재 비밀번호 검증
    alt 실패
        API->>Audit: 실패 이벤트 저장
        API-->>UI: 검증 오류
    else 성공
        API->>DB: password_hash 갱신
        API->>DB: must_change_password=false
        API->>Audit: 성공 이벤트 저장
        API->>Session: 기존 세션 폐기·재발급
        API-->>UI: 완료
    end
```

## 핵심 규칙

- 원문 비밀번호와 해시를 감사 로그에 저장하지 않는다.
- 성공·실패 변경 시도 모두 감사한다.
- 문자·숫자·특수문자를 각각 하나 이상 포함하고 길이는 8자 이상이다.
- 초기화 후 다음 로그인에도 변경을 유도한다.
