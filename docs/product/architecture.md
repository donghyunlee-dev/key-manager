# 아키텍처 설계

## 실행 구조

```text
Browser
  └─ HTTPS/Nginx
       ├─ React static assets
       └─ /api/v1 → Spring Boot localhost
                         ├─ PostgreSQL
                         └─ Google Secret Manager
```

## Backend 경계

```text
keymanager/
├─ auth
├─ user
├─ platform
├─ credential
├─ permission
├─ audit
└─ config
```

각 Feature는 domain, application, adapter로 분리한다.

- domain: 상태와 불변 규칙
- application: 유스케이스와 트랜잭션 경계
- adapter.in: Controller와 요청 DTO
- adapter.out: JPA, Secret Manager, rate limit
- config: 보안, 세션, 공통 오류, 관측성

Controller는 유스케이스를 호출하고 권한·비즈니스 규칙을 직접 구현하지 않는다.

## Frontend 경계

```text
frontend/src/
├─ app/
├─ modules/auth
├─ modules/user
├─ modules/platform
├─ modules/credential
├─ modules/audit
├─ pages/
├─ shared/api
├─ shared/components
├─ shared/hooks
└─ shared/styles
```

기능 모듈은 API와 화면 상태를 소유한다. shared는 공통 기능만 제공한다. Tailwind class는 공통 컴포넌트에 집중시키고 화면별 임의 스타일 중복을 줄인다.

## 의존성 규칙

- domain은 Spring, JPA, React에 의존하지 않는다.
- application은 외부 시스템의 Port만 사용한다.
- adapter는 Port 구현체다.
- feature 간 직접 DB 접근을 금지한다.
- Secret 값은 application 경계를 넘는 순간을 최소화한다.

## 트랜잭션 원칙

DB 트랜잭션과 Secret Manager 작업은 분산 트랜잭션으로 가장하지 않는다. 실패·타임아웃·재시도 상태를 별도 결과로 기록하고 고아 Secret 정리 대상이 되게 한다.
