# 사이트 사용자와 READ/WRITE 권한 설정 구현 계획

phase_id: PH-PERMISSION

## 구현 순서

- [ ] 관련 제품 문서와 결정 ID 확인
- [ ] 실패 테스트 작성 및 실패 확인
- [ ] domain/application 경계 구현
- [ ] adapter와 API 연결
- [ ] Frontend 상태·오류 연결
- [ ] 보안·통합 테스트 실행
- [ ] result.md 기록과 상태 갱신

## 변경 경계

이 Phase의 책임은 권한 부여·회수·경합 보호이다. 다른 Phase의 기능을 선행 구현하지 않는다. 공통 변경이 필요하면 영향과 추적 ID를 기록한다.

## 설계 규칙

SOLID, Clean Architecture, Package by Feature를 적용한다. Controller나 React Page에 업무 규칙을 직접 넣지 않는다.

사이트 상세의 사용자 권한과 ADM-03 하단의 플랫폼 권한을 같은 API로 연결하고, 양쪽 목록에서 READ 추가·변경·회수가 일치하는지 확인한다.
