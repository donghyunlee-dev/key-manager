# 계정 생성·관리 프로세스

여기서 계정은 플랫폼에 연결된 외부 서비스 Credential을 의미한다.

관련 화면: CRD-01~06, CRD-04  
관련 Phase: PH-CREDENTIAL, PH-PERMISSION, PH-SEARCH-COPY

## 계정 생성·공유·사용

```mermaid
flowchart TD
    A([PLT-03 플랫폼 상세]) --> B[CRD-01 계정 등록]
    B --> C[계정명·사용자명·Secret 입력]
    C --> D{WRITE 권한인가?}
    D -- 아니오 --> E[SYS-01 접근 불가]
    D -- 예 --> F{필수값·중복 검증}
    F -- 실패 --> G[검증 오류]
    G --> C
    F -- 성공 --> H[Secret Manager에 Secret 저장]
    H --> I{저장 성공?}
    I -- 아니오 --> J[롤백 및 오류]
    I -- 예 --> K[DB에 reference 저장]
    K -.-> L[계정 생성 감사]
    K --> M[계정 목록]
    M --> N{후속 작업}
    N -- 수정 --> O[CRD-02]
    N -- 공유 --> P[CRD-04 권한 관리]
    N -- 사용·복사 --> Q[권한 확인]
    N -- 이력 --> R[CRD-05/06]
    O --> S{WRITE 권한·버전 검증}
    S -- 실패 --> J
    S -- 성공 --> T[메타데이터 또는 Secret version 변경]
    T -.-> U[변경 감사]
    P --> V{READ 또는 WRITE 부여}
    V --> W[권한 저장]
    W -.-> X[권한 감사]
    Q --> Y{READ 이상인가?}
    Y -- 아니오 --> E
    Y -- 예 --> Z[필요한 순간에 Secret 조회]
    Z --> AA[마스킹 표시 또는 명시적 복사]
    AA -.-> AB[조회·복사 감사]
```

## 권한 흐름

```mermaid
flowchart LR
    U[사용자] --> P{Credential Permission}
    P -- READ --> R[조회·복사·접속]
    P -- WRITE --> W[수정·삭제·공유·이력]
    P -- 없음 --> X[403]
    A[ADMIN] --> W
    R --> S[Secret Manager]
    W --> S
    S --> T[Secret 원문은 응답·로그에 남기지 않음]
```

## 핵심 규칙

- DB에는 Secret 원문이 아니라 Secret Manager reference와 필요한 version만 저장한다.
- Secret 조회·복사·실패는 감사 이벤트로 남긴다.
- READ 사용자는 허용된 조회·복사 기능만 이용한다.
- 권한 회수와 세션 만료 시 화면의 민감 입력·캐시를 폐기한다.
- 계정 생성은 Secret 저장과 reference 저장이 모두 성공해야 완료된다.
