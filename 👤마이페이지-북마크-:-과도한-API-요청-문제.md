<h2>구분</h2>

항목 | 내용
------ | ---------
우선 순위 | 보통 🟡
담당자 | 노현수
날짜 | 2025. 08. 05 → 2025. 08. 05
이슈 종류 | 버그 🐛

<br>

<aside>

## 1️⃣ 문제 상황

북마크 항목을 보여주는데, 북마크 목록 API 요청 1회 + 북마크 목록 별 상품 or 게시물 상세정보 조회 API 요청 n회으로 인해서 탭 전환을 조금만 빠르게 하면 100/10초 API 요청 제한을 넘어버리는 문제 발생.

</aside>

<br>

<aside>

## 2️⃣ 해결 과정

캐싱 시스템 도입과, 페이지네이션 최적화를 통해 현재 페이지의 북마크 항목만 API 요청하여 API 요청 부하를 획기적으로 감소.

</aside>

<br>

<aside>

## 3️⃣ 참고 자료 정리

```tsx
// 북마크 상세 정보 캐시 구현
const detailCache = new Map<string, ProductDetail | PostDetail>();

async function getProductDetailCached(productId: number): Promise<ProductDetail | null> {
  const cacheKey = `product-${productId}`;
  
  if (detailCache.has(cacheKey)) {
    const cached = detailCache.get(cacheKey);
    return cached && 'mainImages' in cached ? (cached as ProductDetail) : null;
  }
  
  const detail = await getProductDetail(productId);
  if (detail) {
    detailCache.set(cacheKey, detail);
  }
  return detail;
}
```

```tsx
// 서버 사이드에서 페이지네이션 처리
const startIndex = (page - 1) * limit;
const endIndex = startIndex + limit;
const pageBookmarks = allBookmarks.slice(startIndex, endIndex);

// 클라이언트 사이드에서 페이지 변경 처리
const handlePageChange = (page: number) => {
  setIsPageLoading(true);
  setCurrentPage(page);
  
  // 스크롤을 즉시 최상단으로 이동
  window.scrollTo({ top: 0, behavior: 'auto' });
  
  // URL 업데이트
  const params = new URLSearchParams(searchParams);
  if (page === 1) {
    params.delete('page');
  } else {
    params.set('page', page.toString());
  }
  const queryString = params.toString();
  router.push(`/my-page/bookmarks/products${queryString ? `?${queryString}` : ''}`);
};
```

</aside>