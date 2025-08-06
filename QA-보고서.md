## 대분류

- UI: 사용자 인터페이스 관련
- TypeScript: 코드 로직 및 기능 관련

## 중분류

- 반응형: 화면 크기 별 대응
- API: 서버 통신 관련
- 작동 방식: 기능 동작 방식
- 공통: 공통 컴포넌트
- button: 버튼 관련
- 글 간격: 텍스트 레이아웃
- Zustand: 상태 관리
- 키워드: 검색/키워드 관련

## 상태

- 수정 전
- 수정 중
- 수정 완료

---

## 그린메이트의 QA 테스트 보고서를 기술합니다. 

- QA 보고서 작성방식
1. 자세한 설명이 필요한 이슈는 [이슈 페이지](https://www.notion.so/QA-24573873401a806cbcabd67921961b11) 내 `오류 캡처본` 또는 `오류 녹화본`을 첨부합니다.
2. QA 담당자 검토 후 `검토상태 → 완료` 로 변경, 개발 담당자에 수정 및 반영 요청 바랍니다.

<br>

파일/페이지 | 오류 내용 | 대분류 | 중분류 | 검토 상태 |   QA 담당자   | QA 일시 | 개발 담당자 | 반영 상태
-- | -- | -- | -- | -- | -- | -- | -- | --
Card.tsx | 커뮤니티 인기글 하트 아이콘 크기 변경 | UI | 반응형, button | 완료 | 이호정 | 2025년 8월 5일 | 이호정 | 수정 완료
getReviewPopPosts.ts | 홈 리뷰 글 판단 기준 강화 | TypeScript | API, 작동 방식 | 완료 | 이호정 | 2025년 8월 5일 | 이호정 | 수정 완료
Card.tsx | card 컴포넌트 cursor-pointer 삭제 및 그림자 수정 | UI | 공통 | 완료 | 이호정 | 2025년 8월 5일 | 이호정 | 수정 완료
Header.tsx, Footer.tsx | Dialog 열릴 때 Header의 레이아웃 시프트 현상 + Footer Dialog 열릴 때 너비 부족 | UI | 공통 | 완료 | 노현수 | 2025년 8월 5일 | 이호정 | 수정 완료
getCommunityPopPosts.ts, CommunityPop.tsx | 홈 페이지 - 커뮤니티 인기글 조회수 → 북마크 수 순서대로 정렬 변경 | TypeScript | API | 완료 | 이호정 | 2025년 8월 5일 | 이호정 | 수정 완료
HomeHero.tsx | Hero 배너: 초기 진입시 캐러셀 자동 전환 불가 현상 (PC) | UI | 작동 방식 | 완료 | 이호정 | 2025년 8월 4일 | 이호정 | 수정 완료
my-page/ | 마이 페이지 내 개선사항 | TypeScript | 작동 방식 | 완료 | 노현수 | 2025년 8월 5일 | 노현수 | 수정 완료
마이페이지 | 마이 페이지 탭 이상 현상 발생(탭이 일시적으로 사라졌다가 나타남) | UI | 반응형 | 완료 | 이호정 | 2025년 8월 4일 | 노현수 | 수정 완료
authStore.ts | 자동 로그인 체크를 하지 않고 로그인 시, 탭을 닫으면 토큰 무효화 및 로그아웃 처리 | TypeScript | Zustand | 완료 | 노현수 | 2025년 8월 4일 | 노현수 | 수정 완료
Header.tsx, Dialog.tsx | 헤더 fixed, 고정 높이, z-index로 인한 Dialog 위치 및 배경 오버레이 문제 | UI | 공통 | 완료 | 노현수 | 2025년 8월 4일 | 노현수 | 수정 완료
/my-page/profile | 소셜 로그인 후 사용자 정보 확인 시 누락된 필드와 비밀번호 변경 필드 접근 가능한 문제 | TypeScript | API | 완료 | 노현수 | 2025년 8월 4일 | 노현수 | 수정 완료
page/order-list | 배송 상태 관리 자동화 | TypeScript | API | 완료 | 노현수 | 2025년 8월 4일 | 노현수 | 수정 완료
ClientDetail.tsx | 커뮤니티 상세페이지 글 간격 | UI | 글 간격 | 완료 | 박준환 | 2025년 8월 5일 | 박준환 | 수정 완료
커뮤니티 페이지 | 커뮤니티 페이지 alert창 컴포넌트 사용, 다른 사람 게시물 삭제 및 수정 버튼들 비활성화, 카드 그리드 자연스럽게 | UI | 공통 | 완료 | 박준환 | 2025년 8월 5일 | 박준환 | 수정 완료  
CategoryFilter.tsx | 쇼핑하기 메인 페이지 상품 정렬 적용 필요 | TypeScript | 작동 방식 | 완료 | 이호정 | 2025년 8월 4일 | 남상호 | 수정 완료
ShopClientContent.tsx | 모바일 상품 카드 크기가 의도와 맞지 않는 현상 | UI | 반응형 | 완료 | 남상호 | 2025년 8월 4일 | 남상호 | 수정 완료
ShopClientContent.tsx | 모바일-태블릿 필터 ui 깨지는 것 수정 | UI | button | 완료 | 남상호 | 2025년 8월 4일 | 남상호 | 수정 완료
ProductDetailClient.tsx | 상품 상세 페이지의 설명에 대한 가독성 향상 | UI | 반응형 | 완료 | 남상호 | 2025년 8월 4일 | 남상호 | 수정 완료
ReviewItem.tsx | 리뷰 내용 가독성 향상 | UI | 반응형 | 완료 | 남상호 | 2025년 8월 4일 | 남상호 | 수정 완료
CartClient.tsx | 개별 삭제 모달 속 버튼들의 위치 수정 | UI | button | 완료 | 남상호 | 2025년 8월 4일 | 남상호 | 수정 완료
reviewServerFunctions.ts | 리뷰 작성자의 마스킹 해제 | TypeScript | API | 완료 | 남상호 | 2025년 8월 4일 | 남상호 | 수정 완료
OrderClient.ts | 모바일 결제 오류 수정 | TypeScript | API | 완료 | 남상호 | 2025년 8월 4일 | 남상호 | 수정 완료
/shop, /order, /cart | 콘솔 로그 지우기 | TypeScript | 작동 방식, API | 완료 | 남상호 | 2025년 8월 5일 | 남상호 | 수정 완료
CategoryFilter.tsx | 정렬 수정 | TypeScript | 작동 방식 | 완료 | 남상호 | 2025년 8월 5일 | 남상호 | 수정 완료
CategoryFilter.tsx | 필터링 수정 | TypeScript | 작동 방식 | 완료 | 남상호 | 2025년 8월 5일 | 남상호 | 수정 완료
ProductDetailClient.tsx | 상품 상세 페이지 Description 글꼴 크기 변경 | UI | 글 간격 | 완료 | 남상호 | 2025년 8월 5일 | 남상호 | 수정 완료
OrderClient.ts | 배송지 정보 이름 부분 정규식 수정 | UI | 키워드 | 완료 | 남상호 | 2025년 8월 5일 | 남상호 | 수정 완료


</ul></body></html><!--EndFragment-->
</body>
</html>