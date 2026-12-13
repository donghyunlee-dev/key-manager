# 플랫폼 계정 관리 제품 개요

## 목적

사용자는 사이트를 빠르게 찾아 계정을 등록하고 사용한다. 플랫폼 목록에서 이름이나 도메인으로 사이트를 찾고, 선택한 플랫폼의 계정을 목록 아래에서 확인한다. 사이트를 열고 필요한 계정의 아이디와 비밀번호를 각각 복사해 로그인 폼에 붙여넣는다.

관리자는 로그인 직후 사용 현황에서 현재 플랫폼·계정 수와 최근 활동 추이를 보고, 계정 활동에서 **누가, 언제, 어느 사이트의 어떤 계정을 등록·수정·복사했는지** 확인한다. 복사 기록은 앱이 복사값을 제공하도록 승인한 시점이다.

## 확정 기준

- Backend: Java 25, Gradle, Spring Boot
- Frontend: React JavaScript, Vite
- UI: Tailwind CSS와 로컬 공통 컴포넌트
- 저장소: PostgreSQL, Flyway
- 인증: HttpSession, CSRF, Secure/HttpOnly/SameSite Cookie
- 비밀 저장: Google Secret Manager

## 핵심 원칙

관리자가 초기 지정한 사용자만 로그인한다. 외부 계정 비밀번호는 Secret Manager에만 저장한다. 애플리케이션은 비밀번호 명시적 복사 동작에서만 일시적으로 제공한다. 모든 민감 변경과 비밀번호 변경 시도는 감사한다.
