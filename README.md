# 키오스크 주문

상품 선택·수량 변경·이용 방식·가상 영수증을 제공하는 오프라인 앱입니다.

## 실행
`index.html` 파일을 브라우저에서 엽니다. 설치 또는 외부 API 키 없이 실행되는 단일 HTML 교육용 앱입니다.

## 2026-12-28 · 사용자 중심 개선

상품 선택·수량 변경·이용 방식·가상 영수증을 제공하는 오프라인 앱입니다.

**[사용 안내 및 직접 검수 도구 열기](guide.html)** — 단계별 시나리오, 검수 체크리스트, 검수 TXT 내려받기.

### 실제 사용 흐름
1. 메뉴 선택
2. 수량 확인
3. 가상 주문 확정
4. 영수증 저장

### 검수할 항목
- [ ] 빈 장바구니
- [ ] 수량 99개 제한
- [ ] 메뉴 필터
- [ ] 가상 영수증 금액

### 사용 범위
실제 결제·주문 접수·재고 시스템과 연결되지 않습니다.

### UI/UX 참고 자료
- [Primer CSS](https://github.com/primer/css) — 디자인 토큰과 명확한 컨트롤 계층 참고 (MIT).
- [Tabler](https://github.com/tabler/tabler) — 반응형 대시보드·카드·상태 표시 패턴 참고.
- [W3C WCAG 2.2: Focus Visible](https://www.w3.org/WAI/WCAG22/Understanding/focus-visible), [Target Size](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum) — 키보드 초점과 조작 대상 크기 참고.

위 자료의 설계 원칙만 참고하여 자체 코드를 작성했으며 원본 UI·이미지·라이브러리 코드의 복제나 새로운 외부 의존성 추가는 하지 않았습니다.

