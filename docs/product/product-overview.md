# 플랫폼 계정 관리 제품 개요

## 목적

외부 업무 계정을 중앙 관리한다. 직원은 플랫폼과 계정을 찾아 비밀번호가 표시되지 않는 앱에서 필요한 값만 복사해 외부 로그인 폼에 붙여넣는다. 관리자는 별도 콘솔에서 사용자·권한·전체 플랫폼과 감사 로그를 관리한다.

## 확정 기준

- Backend: Java 25, Gradle, Spring Boot
- Frontend: React JavaScript, Vite
- UI: Tailwind CSS와 로컬 공통 컴포넌트
- 저장소: PostgreSQL, Flyway
- 인증: HttpSession, CSRF, Secure/HttpOnly/SameSite Cookie
- 비밀 저장: Google Secret Manager

## 핵심 원칙

관리자가 초기 지정한 사용자만 로그인한다. 외부 계정 비밀번호는 Secret Manager에만 저장한다. 애플리케이션은 비밀번호 명시적 복사 동작에서만 일시적으로 제공한다. 모든 민감 변경과 비밀번호 변경 시도는 감사한다.
