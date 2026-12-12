# 플랫폼 계정 관리 제품 개요

## 목적

외부 업무 계정을 중앙 관리하고 권한이 있는 직원이 필요한 계정을 검색해 ID와 비밀번호를 사용할 수 있도록 한다.

## 확정 기준

- Backend: Java 25, Gradle, Spring Boot
- Frontend: React JavaScript, Vite
- UI: Tailwind CSS와 로컬 공통 컴포넌트
- 저장소: PostgreSQL, Flyway
- 인증: HttpSession, CSRF, Secure/HttpOnly/SameSite Cookie
- 비밀 저장: Google Secret Manager

## 핵심 원칙

관리자가 초기 지정한 사용자만 로그인한다. 외부 계정 비밀번호는 Secret Manager에만 저장한다. 애플리케이션은 비밀번호 보기 기능을 제공하지 않고 복사만 제공한다. 모든 민감 변경과 비밀번호 변경 시도는 감사한다.
