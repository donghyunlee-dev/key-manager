# 아키텍처

```text
Browser → HTTPS/Nginx
          ├─ React static
          └─ /api → Spring Boot
                       ├─ PostgreSQL
                       └─ Google Secret Manager
```

## Backend

Package by Feature를 적용한다.

```text
backend/src/main/java/.../keymanager/
├─ auth/ user/ platform/ credential/ permission/ audit/ config
```

각 Feature는 domain, application, adapter 책임을 분리하고 Secret Manager는 Port/Adapter로 격리한다.

## Frontend

React 템플릿의 app, modules, pages, shared 구조를 유지한다. `@windsoft/ui`를 제거하고 Tailwind utility와 로컬 공통 컴포넌트를 사용한다.

## 보안

세션 회전, CSRF, 실패 제한, 비활성 사용자 차단, 인증 버전 검증, 민감 응답 no-store, 비밀값 로그 차단을 적용한다.
