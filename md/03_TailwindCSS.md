# Tailwind CSS 완벽 가이드

## 1. Tailwind CSS란 무엇인가요?

### 쉬운 비유로 이해하기

**일반 CSS**가 옷을 **직접 만드는 것**이라면,
**Tailwind CSS**는 **레고 블록처럼 조립하는 것**입니다.

```html
<!-- 일반 CSS 방식 -->
<style>
  .button {
    background-color: blue;
    color: white;
    padding: 10px 20px;
    border-radius: 8px;
  }
</style>
<button class="button">클릭</button>

<!-- Tailwind CSS 방식 - CSS 파일 없이 바로! -->
<button class="bg-blue-500 text-white px-5 py-2 rounded-lg">클릭</button>
```

### 왜 Tailwind를 사용하나요?

| 일반 CSS | Tailwind CSS |
|----------|-------------|
| CSS 파일 따로 만들어야 함 | HTML에서 바로 스타일링 |
| 클래스 이름 고민해야 함 | 이미 정해진 클래스 사용 |
| 사용 안 하는 CSS 쌓임 | 사용한 것만 자동 포함 |
| 반응형 따로 작성 | `md:`, `lg:` 붙이면 끝 |

### 이 문서를 읽기 전에 알아야 할 것

- HTML 기초
- CSS 기초 (padding, margin, flexbox 등의 개념)

---

## 2. 시작하기

### 2.1 Next.js에서는 이미 설정되어 있어요!

Next.js 프로젝트 생성 시 Tailwind를 선택했다면, 바로 사용할 수 있습니다.

### 2.2 클래스 작성하기

```tsx
// 클래스를 공백으로 구분해서 나열합니다
<div className="bg-blue-500 text-white p-4 rounded-lg">
  안녕하세요!
</div>
```

---

## 3. 자주 사용하는 클래스 배우기

### 3.1 색상 (Colors)

Tailwind는 색상 이름 + 농도(100~900)로 색상을 지정합니다:

```tsx
// 📌 배경색 (bg-)
<div className="bg-red-500">빨간 배경</div>
<div className="bg-blue-500">파란 배경</div>
<div className="bg-green-500">초록 배경</div>
<div className="bg-gray-100">연한 회색</div>
<div className="bg-gray-900">진한 회색</div>

// 📌 글자색 (text-)
<p className="text-red-500">빨간 글자</p>
<p className="text-blue-500">파란 글자</p>
<p className="text-gray-500">회색 글자</p>

// 📌 테두리색 (border-)
<div className="border border-red-500">빨간 테두리</div>
```

**색상 농도 설명:**
- `100` ~ `300`: 연한 색 (배경에 좋음)
- `400` ~ `600`: 기본 색 (버튼, 강조에 좋음)
- `700` ~ `900`: 진한 색 (텍스트에 좋음)

### 3.2 간격 (Spacing) - 가장 많이 씀!

숫자가 커질수록 간격이 넓어집니다. **1 = 0.25rem = 4px**

```tsx
// 📌 패딩 (padding) - 안쪽 여백
<div className="p-4">모든 방향 16px</div>
<div className="px-4">좌우 16px</div>
<div className="py-4">상하 16px</div>
<div className="pt-4">위쪽만 16px</div>
<div className="pb-4">아래쪽만 16px</div>
<div className="pl-4">왼쪽만 16px</div>
<div className="pr-4">오른쪽만 16px</div>

// 📌 마진 (margin) - 바깥 여백
<div className="m-4">모든 방향 16px</div>
<div className="mx-4">좌우 16px</div>
<div className="my-4">상하 16px</div>
<div className="mt-4">위쪽만 16px</div>
<div className="mb-4">아래쪽만 16px</div>

// 📌 자주 쓰는 크기
// p-1 = 4px,  p-2 = 8px,   p-3 = 12px
// p-4 = 16px, p-6 = 24px,  p-8 = 32px
```

**암기 팁:**
- `p` = padding (패딩)
- `m` = margin (마진)
- `x` = 좌우 (x축)
- `y` = 상하 (y축)
- `t` = top, `b` = bottom, `l` = left, `r` = right

### 3.3 크기 (Width & Height)

```tsx
// 📌 너비 (width)
<div className="w-full">100% 너비</div>
<div className="w-1/2">50% 너비</div>
<div className="w-1/3">33.33% 너비</div>
<div className="w-64">256px 너비</div>
<div className="w-screen">화면 전체 너비</div>

// 📌 높이 (height)
<div className="h-full">100% 높이</div>
<div className="h-screen">화면 전체 높이</div>
<div className="h-64">256px 높이</div>

// 📌 최대/최소 크기
<div className="max-w-md">최대 너비 448px</div>
<div className="min-h-screen">최소 높이 = 화면 높이</div>
```

### 3.4 글자 스타일 (Typography)

```tsx
// 📌 글자 크기
<p className="text-xs">아주 작은 글자 (12px)</p>
<p className="text-sm">작은 글자 (14px)</p>
<p className="text-base">기본 글자 (16px)</p>
<p className="text-lg">큰 글자 (18px)</p>
<p className="text-xl">더 큰 글자 (20px)</p>
<p className="text-2xl">훨씬 큰 글자 (24px)</p>
<p className="text-3xl">매우 큰 글자 (30px)</p>

// 📌 글자 굵기
<p className="font-normal">보통 (400)</p>
<p className="font-medium">중간 (500)</p>
<p className="font-semibold">좀 굵게 (600)</p>
<p className="font-bold">굵게 (700)</p>

// 📌 글자 정렬
<p className="text-left">왼쪽 정렬</p>
<p className="text-center">가운데 정렬</p>
<p className="text-right">오른쪽 정렬</p>
```

---

## 4. 레이아웃 (Flexbox)

### 4.1 Flex 기초

```tsx
// 📌 flex 시작하기
<div className="flex">
  {/* 자식 요소들이 가로로 배치됨 */}
  <div>항목 1</div>
  <div>항목 2</div>
  <div>항목 3</div>
</div>

// 📌 세로로 배치
<div className="flex flex-col">
  <div>항목 1</div>
  <div>항목 2</div>
  <div>항목 3</div>
</div>
```

### 4.2 정렬하기

```tsx
// 📌 가로 정렬 (justify-content)
<div className="flex justify-start">왼쪽 정렬 (기본값)</div>
<div className="flex justify-center">가운데 정렬</div>
<div className="flex justify-end">오른쪽 정렬</div>
<div className="flex justify-between">양 끝 정렬 (사이 균등)</div>

// 📌 세로 정렬 (align-items)
<div className="flex items-start">위쪽 정렬</div>
<div className="flex items-center">가운데 정렬</div>
<div className="flex items-end">아래쪽 정렬</div>

// 📌 ⭐ 정중앙 배치 (가장 많이 씀!)
<div className="flex justify-center items-center h-screen">
  <p>화면 정중앙에 있어요!</p>
</div>
```

### 4.3 간격 (gap)

```tsx
// 📌 자식 요소들 사이 간격
<div className="flex gap-4">
  <div>항목 1</div>
  <div>항목 2</div>  {/* 각 항목 사이에 16px 간격 */}
  <div>항목 3</div>
</div>

// 📌 가로/세로 다른 간격
<div className="flex gap-x-4 gap-y-2">...</div>
```

---

## 5. 반응형 디자인 (Responsive)

### 5.1 반응형이란?

화면 크기에 따라 다른 스타일을 적용하는 것입니다.

### 5.2 브레이크포인트

Tailwind는 **모바일 우선** 방식입니다:

```
기본        → 모든 화면 크기
sm:        → 640px 이상 (스마트폰 가로)
md:        → 768px 이상 (태블릿)
lg:        → 1024px 이상 (노트북)
xl:        → 1280px 이상 (데스크탑)
2xl:       → 1536px 이상 (큰 모니터)
```

### 5.3 사용법

```tsx
// 📌 기본: 1열 → 태블릿: 2열 → 데스크탑: 3열
<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
  <div>카드 1</div>
  <div>카드 2</div>
  <div>카드 3</div>
</div>

// 📌 모바일에서 숨기고 데스크탑에서만 표시
<div className="hidden lg:block">
  데스크탑에서만 보여요
</div>

// 📌 모바일에서만 보이고 데스크탑에서 숨기기
<div className="block lg:hidden">
  모바일에서만 보여요
</div>

// 📌 글자 크기 반응형
<h1 className="text-2xl md:text-4xl lg:text-6xl">
  반응형 제목
</h1>

// 📌 패딩 반응형
<div className="p-4 md:p-6 lg:p-8">
  화면이 커질수록 여백도 커져요
</div>
```

---

## 6. 상태 스타일 (Hover, Focus 등)

### 6.1 마우스 오버 (hover)

```tsx
// 📌 마우스 올리면 색상 변경
<button className="bg-blue-500 hover:bg-blue-700 text-white p-4">
  마우스 올려보세요
</button>

// 📌 마우스 올리면 크기 변경
<div className="hover:scale-110 transition">
  커져요!
</div>
```

### 6.2 포커스 (focus) - 입력 필드용

```tsx
// 📌 입력 필드 클릭하면 테두리 변경
<input
  className="border border-gray-300 focus:border-blue-500 focus:ring-2 focus:ring-blue-200 p-2 rounded"
  placeholder="클릭해보세요"
/>
```

### 6.3 비활성화 (disabled)

```tsx
<button
  className="bg-blue-500 disabled:bg-gray-400 disabled:cursor-not-allowed text-white p-4"
  disabled
>
  비활성화 버튼
</button>
```

---

## 7. 자주 쓰는 컴포넌트 예제

### 7.1 버튼

```tsx
// 📌 기본 버튼
<button className="bg-blue-500 hover:bg-blue-600 text-white font-medium px-6 py-2 rounded-lg transition">
  클릭
</button>

// 📌 테두리 버튼
<button className="border-2 border-blue-500 text-blue-500 hover:bg-blue-500 hover:text-white font-medium px-6 py-2 rounded-lg transition">
  클릭
</button>
```

### 7.2 카드

```tsx
<div className="bg-white rounded-lg shadow-md p-6 max-w-sm">
  <h2 className="text-xl font-bold mb-2">카드 제목</h2>
  <p className="text-gray-600 mb-4">
    카드 설명 텍스트입니다. 여기에 내용이 들어갑니다.
  </p>
  <button className="bg-blue-500 text-white px-4 py-2 rounded hover:bg-blue-600">
    자세히 보기
  </button>
</div>
```

### 7.3 입력 필드

```tsx
<input
  type="text"
  placeholder="이름을 입력하세요"
  className="w-full px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent"
/>
```

### 7.4 네비게이션 바

```tsx
<nav className="bg-white shadow-md">
  <div className="max-w-6xl mx-auto px-4">
    <div className="flex justify-between items-center h-16">
      {/* 로고 */}
      <a href="/" className="text-xl font-bold text-blue-500">
        Logo
      </a>

      {/* 메뉴 */}
      <div className="flex gap-6">
        <a href="/" className="text-gray-600 hover:text-blue-500">홈</a>
        <a href="/about" className="text-gray-600 hover:text-blue-500">소개</a>
        <a href="/contact" className="text-gray-600 hover:text-blue-500">연락처</a>
      </div>
    </div>
  </div>
</nav>
```

### 7.5 중앙 정렬된 전체 화면 레이아웃

```tsx
<div className="min-h-screen flex items-center justify-center bg-gray-100">
  <div className="bg-white p-8 rounded-lg shadow-md">
    <h1 className="text-2xl font-bold mb-4">환영합니다</h1>
    <p className="text-gray-600">화면 정중앙에 위치해요!</p>
  </div>
</div>
```

---

## 8. 그림자와 모서리

### 8.1 그림자 (shadow)

```tsx
<div className="shadow-sm">아주 연한 그림자</div>
<div className="shadow">기본 그림자</div>
<div className="shadow-md">중간 그림자</div>
<div className="shadow-lg">큰 그림자</div>
<div className="shadow-xl">더 큰 그림자</div>
<div className="shadow-2xl">매우 큰 그림자</div>
```

### 8.2 모서리 둥글기 (rounded)

```tsx
<div className="rounded-sm">약간 둥근 모서리</div>
<div className="rounded">기본 둥근 모서리</div>
<div className="rounded-md">더 둥근 모서리</div>
<div className="rounded-lg">많이 둥근 모서리</div>
<div className="rounded-xl">매우 둥근 모서리</div>
<div className="rounded-full">완전 원형</div>
```

---

## 9. 애니메이션

### 9.1 transition (부드러운 변화)

```tsx
// 📌 모든 변화를 부드럽게
<button className="bg-blue-500 hover:bg-blue-700 transition">
  부드럽게 변해요
</button>

// 📌 변화 속도 조절
<div className="hover:scale-110 transition duration-300">
  0.3초 동안 변해요
</div>
```

### 9.2 기본 애니메이션

```tsx
// 📌 회전 (로딩 스피너에 좋음)
<div className="animate-spin">🔄</div>

// 📌 튀어오르기
<div className="animate-bounce">⬆️</div>

// 📌 깜빡임 (로딩에 좋음)
<div className="animate-pulse bg-gray-200 h-4 w-32 rounded"></div>
```

---

## 10. 다크 모드

### 10.1 설정하기

`tailwind.config.js`에서 다크 모드 활성화:

```javascript
module.exports = {
  darkMode: 'class',  // 클래스 기반 다크 모드
  // ...
}
```

### 10.2 사용하기

```tsx
// 📌 다크 모드에서 다른 스타일 적용
<div className="bg-white dark:bg-gray-900 text-black dark:text-white">
  라이트/다크 모드에 따라 바뀌어요
</div>

// 📌 다크 모드 토글 (html 태그에 'dark' 클래스 추가/제거)
document.documentElement.classList.toggle('dark');
```

---

## 11. 자주 하는 실수와 해결

### 실수 1: className 대신 class 사용

```tsx
// ❌ React에서는 class 사용 불가
<div class="bg-blue-500">...</div>

// ✅ className 사용
<div className="bg-blue-500">...</div>
```

### 실수 2: 클래스 순서 상관없이 덮어씌워지리라 기대

```tsx
// ❌ 나중에 쓴다고 덮어씌워지지 않음
<div className="text-red-500 text-blue-500">
  파란색일까? 빨간색일까? → 결과가 예측 불가!
</div>

// ✅ 조건부로 하나만 선택
<div className={`${isError ? 'text-red-500' : 'text-blue-500'}`}>
  조건에 따라 하나만!
</div>
```

### 실수 3: 동적 클래스 조합

```tsx
// ❌ Tailwind가 인식 못함
const color = 'blue';
<div className={`bg-${color}-500`}>...</div>  // 작동 안 함!

// ✅ 전체 클래스명 사용
const colorClass = {
  blue: 'bg-blue-500',
  red: 'bg-red-500',
};
<div className={colorClass[color]}>...</div>
```

---

## 12. VSCode 확장 프로그램

**Tailwind CSS IntelliSense** 확장을 설치하면:
- 클래스 자동완성
- 클래스 위에 마우스 올리면 실제 CSS 표시
- 잘못된 클래스 경고

---

## 13. 클래스 정리 팁

### 13.1 줄바꿈으로 가독성 높이기

```tsx
<button
  className="
    bg-blue-500 hover:bg-blue-700
    text-white font-bold
    py-2 px-4
    rounded-lg
    transition duration-300
  "
>
  버튼
</button>
```

### 13.2 clsx 또는 cn 함수 사용

```tsx
import { cn } from '@/lib/utils';  // shadcn/ui 사용 시

<button
  className={cn(
    "bg-blue-500 text-white px-4 py-2 rounded",
    isDisabled && "opacity-50 cursor-not-allowed",
    isActive && "ring-2 ring-blue-300"
  )}
>
  버튼
</button>
```

---

## 14. 다음 단계

Tailwind CSS 기초를 익혔다면:

1. **shadcn/ui**로 멋진 컴포넌트 사용하기 → `04_ShadcnUI_RadixUI.md`
2. 공식 Tailwind UI 컴포넌트 참고하기

---

## 참고 자료

- [Tailwind CSS 공식 문서](https://tailwindcss.com/docs)
- [Tailwind CSS Cheat Sheet](https://nerdcave.com/tailwind-cheat-sheet) - 클래스 한눈에 보기
- [Tailwind Play](https://play.tailwindcss.com/) - 브라우저에서 바로 실습
