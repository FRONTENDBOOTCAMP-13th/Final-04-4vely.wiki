<h2>구분</h2>

항목 | 내용
------ | ---------
우선 순위 | 높음 🔴
담당자 | 이호정
날짜 | 2025. 08. 05 → 2025. 08. 05
이슈 종류 | 버그 🐛

<br>

<aside>

## 1️⃣ 문제 상황

서버 컴포넌트에서 `fetch` 요청에 `revalidate: 0` 또는 `cache: 'no-store'` 옵션을 설정했을 때 다음과 같은 오류 발생

```bash
Dynamic server usage: Route / couldn't be rendered statically because it used revalidate: 0 fetch ...
```

- 해당 경로는 정적으로 렌더링할 수 없으며, 동적 렌더링 설정이 필요하다는 오류

</aside>

<br>

<aside>

## 2️⃣ 해결 과정

- 동적 fetch를 사용하는 경우에는 해당 페이지 또는 컴포넌트에 아래 옵션을 추가해야 함
    
    ```tsx
    export const dynamic = 'force-dynamic'; // 또는 dynamicParams = true
    ```
    
- 또는 `revalidate: 60` 등의 값으로 캐시 주기 설정하여 SSR 정적 생성 허용

<br>

- 문제 상황
    
    ```tsx
    fetch('/api/posts', { cache: 'no-store' });
    ```
    
- 해결 코드
    
    ```tsx
    export const dynamic = 'force-dynamic';
    
    const res = await fetch('/api/posts', { cache: 'no-store' });
    ```

</aside>

<br>

<aside>

## 3️⃣ 참고 자료 정리

[Guides : Caching](https://nextjs.org/docs/app/guides/caching#overview)

</aside>