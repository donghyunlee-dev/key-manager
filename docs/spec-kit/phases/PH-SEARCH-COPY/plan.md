# 검색과 복사 구현 계획

phase_id: PH-SEARCH-COPY

## 구현 순서

- [ ] 관련 제품 문서와 결정 ID 확인
- [ ] 실패 테스트 작성 및 실패 확인
- [ ] domain/application 경계 구현
- [ ] adapter와 API 연결
- [ ] Frontend 상태·오류 연결
- [ ] 보안·통합 테스트 실행
- [ ] result.md 기록과 상태 갱신

## 변경 경계

이 Phase의 책임은 사이트 검색·선택 플랫폼 계정 목록, 복사·접속, 관리자 사용 현황 집계와 최근 계정 활동이다. 다른 Phase의 기능을 선행 구현하지 않는다. 공통 변경이 필요하면 영향과 추적 ID를 기록한다.

## 설계 규칙

SOLID, Clean Architecture, Package by Feature를 적용한다. Controller나 React Page에 업무 규칙을 직접 넣지 않는다.
