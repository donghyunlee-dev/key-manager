# 플랫폼 생성·관리 프로세스

관련 화면: PLT-01~05  
관련 Phase: PH-PLATFORM

## 플랫폼 등록부터 삭제까지

```mermaid
flowchart TD
    A([메인 화면]) --> B[PLT-01 플랫폼 목록]
    B --> C{사용자 권한}
    C -- 없음 --> D[SYS-01 접근 불가]
    C -- 허용 --> E[목록 조회]
    E --> F{작업 선택}
    F -- 등록 --> G[PLT-02 등록]
    F -- 상세 --> H[PLT-03 상세·계정 목록]
    F -- 수정 --> I[PLT-04 수정]
    F -- 삭제 --> J[PLT-05 삭제 확인]
    G --> K[이름·URL·설명 입력]
    K --> L{필수값·중복·URL 검증}
    L -- 실패 --> M[입력 오류 표시]
    M --> K
    L -- 성공 --> N[플랫폼 저장]
    N -.-> O[플랫폼 생성 감사]
    O --> E
    I --> P[변경값 제출]
    P --> Q{권한·버전 검증}
    Q -- 실패 --> R[권한 없음 또는 최신 데이터 안내]
    Q -- 성공 --> S[플랫폼 수정]
    S -.-> T[변경 감사]
    T --> H
    J --> U{삭제 권한·연결 계정 확인}
    U -- 실패 --> R
    U -- 성공 --> V[soft delete]
    V -.-> W[삭제 감사]
    W --> E
```

## 플랫폼 상태

```mermaid
stateDiagram-v2
    [*] --> ACTIVE: 등록 성공
    ACTIVE --> ACTIVE: 정보 수정
    ACTIVE --> DELETED: 삭제 승인
    DELETED --> ACTIVE: 관리자 복구
    ACTIVE --> BLOCKED: 운영 정책상 차단
    BLOCKED --> ACTIVE: 차단 해제
```

## 핵심 규칙

- 모든 등록·수정·삭제·복구 요청은 backend가 권한을 재검증한다.
- 연결된 Credential이 있는 플랫폼의 삭제 정책은 미결정 사항 확정 후 구현한다.
- 동시 수정은 version 검증으로 감지하고 최신 데이터 확인을 요구한다.
