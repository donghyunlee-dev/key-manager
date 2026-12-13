# 계정 생성·관리 프로세스

관련 화면은 CRD-01~06, PLT-03, SRC-01입니다. [권한표](../domain-model.md) · [API 계약](../api.md) · [트랜잭션 설계](../architecture.md)

```mermaid
flowchart TD
    A[활성 Platform에서 Credential 등록] --> B[권한과 입력과 재인증 확인]
    B --> C[DB 작업 키 확보]
    C --> D[Secret 저장과 정확한 버전 확인]
    D --> E{결과 확인}
    E -- 불명확 --> F[재조정 보류]
    E -- 확인 --> G[DB 참조와 생성자 WRITE와 감사 커밋]
    G --> H{커밋 확인}
    H -- 실패 --> F
    H -- 성공 --> I[계정 목록]
    I --> J[허용된 Credential 복사]
    J --> K[권한 확인과 Secret 조회]
    K --> L[서버 전달 승인 감사]
    L --> M[요청한 값 하나 반환]
    M --> N{클립보드 쓰기 완료}
    N -- 예 --> O[복사 성공 표시]
    N -- 아니오 --> P[오류와 사용자 재시도]
```

쓰기 작업의 불명확한 결과는 재조정 상태로 관리한다. 이전 DB 참조는 새 버전 커밋 전까지 유지한다. 활성 사용자는 Credential을 추가할 수 있다. Credential의 READ·WRITE·ADMIN은 조회·복사·접속을 허용하며 수정·삭제·공유는 WRITE 또는 ADMIN을 요구한다. 과거 이력은 관리자 전용이다. 권한 회수나 세션 만료를 확인하면 UI의 민감 입력을 폐기한다.
