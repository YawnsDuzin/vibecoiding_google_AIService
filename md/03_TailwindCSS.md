# Tailwind CSS 가이드

## 1. 개요

Tailwind CSS는 유틸리티 우선(Utility-First) CSS 프레임워크입니다. 미리 정의된 클래스를 조합하여 빠르게 UI를 구축할 수 있습니다.

### 주요 특징
- **유틸리티 클래스**: `mt-4`, `text-center` 같은 단일 목적 클래스
- **반응형 디자인**: `md:flex`, `lg:hidden` 같은 브레이크포인트 프리픽스
- **커스터마이징**: `tailwind.config.js`로 자유로운 설정
- **PurgeCSS 내장**: 사용하지 않는 CSS 자동 제거
- **JIT 모드**: 필요한 스타일만 실시간 생성

---

## 2. 설치 및 설정

### Next.js 프로젝트 (자동 설정)

```bash
npx create-next-app@latest my-app
# Tailwind CSS 선택: Yes
```

### 수동 설치

```bash
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

### tailwind.config.js

```javascript
/** @type {import('tailwindcss').Config} */
module.exports = {
  content: [
    "./src/**/*.{js,ts,jsx,tsx,mdx}",
  ],
  theme: {
    extend: {
      colors: {
        primary: "#3B82F6",
        secondary: "#10B981",
      },
      fontFamily: {
        sans: ["Pretendard", "sans-serif"],
      },
    },
  },
  plugins: [],
};
```

### globals.css

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

/* 커스텀 스타일 */
@layer components {
  .btn-primary {
    @apply bg-blue-500 text-white px-4 py-2 rounded hover:bg-blue-600;
  }
}
```

---

## 3. 기본 유틸리티 클래스

### 3.1 레이아웃

```jsx
// Display
<div className="block">Block</div>
<div className="inline-block">Inline Block</div>
<div className="hidden">Hidden</div>
<div className="flex">Flex</div>
<div className="grid">Grid</div>

// Position
<div className="relative">Relative</div>
<div className="absolute top-0 left-0">Absolute</div>
<div className="fixed bottom-4 right-4">Fixed</div>
<div className="sticky top-0">Sticky</div>

// Container
<div className="container mx-auto px-4">컨테이너</div>
```

### 3.2 Flexbox

```jsx
// Flex 컨테이너
<div className="flex">              {/* display: flex */}
<div className="flex-row">          {/* flex-direction: row */}
<div className="flex-col">          {/* flex-direction: column */}

// 정렬
<div className="justify-start">     {/* justify-content: flex-start */}
<div className="justify-center">    {/* justify-content: center */}
<div className="justify-between">   {/* justify-content: space-between */}
<div className="justify-around">    {/* justify-content: space-around */}

<div className="items-start">       {/* align-items: flex-start */}
<div className="items-center">      {/* align-items: center */}
<div className="items-end">         {/* align-items: flex-end */}

// Flex 아이템
<div className="flex-1">            {/* flex: 1 1 0% */}
<div className="flex-grow">         {/* flex-grow: 1 */}
<div className="flex-shrink-0">     {/* flex-shrink: 0 */}

// 실제 예시
<div className="flex items-center justify-between gap-4">
  <span>왼쪽</span>
  <span>오른쪽</span>
</div>
```

### 3.3 Grid

```jsx
// Grid 컨테이너
<div className="grid grid-cols-3">           {/* 3열 */}
<div className="grid grid-cols-12">          {/* 12열 */}
<div className="grid grid-rows-3">           {/* 3행 */}

// Gap
<div className="gap-4">                      {/* gap: 1rem */}
<div className="gap-x-4 gap-y-2">           {/* 가로/세로 다른 간격 */}

// Grid 아이템
<div className="col-span-2">                {/* 2열 차지 */}
<div className="col-span-full">             {/* 전체 열 차지 */}
<div className="col-start-2 col-end-4">     {/* 2~3열 차지 */}

// 실제 예시
<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
  <div>카드 1</div>
  <div>카드 2</div>
  <div>카드 3</div>
</div>
```

---

## 4. 간격 (Spacing)

### 4.1 Margin & Padding

```jsx
// 간격 값: 0, 1, 2, 3, 4, 5, 6, 8, 10, 12, 16, 20, 24, 32, 40, 48, 56, 64
// 1 = 0.25rem = 4px

// Margin
<div className="m-4">              {/* margin: 1rem (전방향) */}
<div className="mt-4">             {/* margin-top: 1rem */}
<div className="mr-4">             {/* margin-right: 1rem */}
<div className="mb-4">             {/* margin-bottom: 1rem */}
<div className="ml-4">             {/* margin-left: 1rem */}
<div className="mx-4">             {/* margin-left/right: 1rem */}
<div className="my-4">             {/* margin-top/bottom: 1rem */}
<div className="mx-auto">          {/* 가로 중앙 정렬 */}

// Padding
<div className="p-4">              {/* padding: 1rem */}
<div className="pt-4">             {/* padding-top: 1rem */}
<div className="px-6 py-4">        {/* 가로 1.5rem, 세로 1rem */}

// 음수 margin
<div className="-mt-4">            {/* margin-top: -1rem */}

// Space Between (자식 요소 간 간격)
<div className="space-x-4">        {/* 가로 간격 1rem */}
<div className="space-y-2">        {/* 세로 간격 0.5rem */}
```

### 4.2 Width & Height

```jsx
// 고정 크기
<div className="w-64">             {/* width: 16rem */}
<div className="h-32">             {/* height: 8rem */}

// 비율
<div className="w-1/2">            {/* width: 50% */}
<div className="w-1/3">            {/* width: 33.333% */}
<div className="w-full">           {/* width: 100% */}

// 뷰포트 기준
<div className="w-screen">         {/* width: 100vw */}
<div className="h-screen">         {/* height: 100vh */}

// Min/Max
<div className="min-w-0">          {/* min-width: 0 */}
<div className="max-w-md">         {/* max-width: 28rem */}
<div className="max-w-screen-xl">  {/* max-width: 1280px */}
<div className="min-h-screen">     {/* min-height: 100vh */}
```

---

## 5. 타이포그래피

```jsx
// 폰트 크기
<p className="text-xs">12px</p>
<p className="text-sm">14px</p>
<p className="text-base">16px (기본)</p>
<p className="text-lg">18px</p>
<p className="text-xl">20px</p>
<p className="text-2xl">24px</p>
<p className="text-3xl">30px</p>
<p className="text-4xl">36px</p>

// 폰트 두께
<p className="font-thin">100</p>
<p className="font-light">300</p>
<p className="font-normal">400</p>
<p className="font-medium">500</p>
<p className="font-semibold">600</p>
<p className="font-bold">700</p>

// 텍스트 정렬
<p className="text-left">왼쪽</p>
<p className="text-center">가운데</p>
<p className="text-right">오른쪽</p>
<p className="text-justify">양쪽 정렬</p>

// 줄 높이
<p className="leading-none">1</p>
<p className="leading-tight">1.25</p>
<p className="leading-normal">1.5</p>
<p className="leading-relaxed">1.625</p>
<p className="leading-loose">2</p>

// 텍스트 색상
<p className="text-gray-500">회색 텍스트</p>
<p className="text-blue-600">파란색 텍스트</p>
<p className="text-red-500">빨간색 텍스트</p>

// 텍스트 장식
<p className="underline">밑줄</p>
<p className="line-through">취소선</p>
<p className="no-underline">밑줄 없음</p>

// 텍스트 변환
<p className="uppercase">대문자</p>
<p className="lowercase">소문자</p>
<p className="capitalize">첫글자 대문자</p>

// 텍스트 오버플로우
<p className="truncate">긴 텍스트...</p>
<p className="overflow-ellipsis">...</p>
```

---

## 6. 색상

### 6.1 기본 색상 팔레트

```jsx
// 회색 계열
<div className="bg-gray-50">   {/* 가장 밝음 */}
<div className="bg-gray-100">
<div className="bg-gray-200">
<div className="bg-gray-300">
<div className="bg-gray-400">
<div className="bg-gray-500">
<div className="bg-gray-600">
<div className="bg-gray-700">
<div className="bg-gray-800">
<div className="bg-gray-900">  {/* 가장 어두움 */}

// 주요 색상들
// red, orange, amber, yellow, lime, green, emerald,
// teal, cyan, sky, blue, indigo, violet, purple,
// fuchsia, pink, rose

<div className="bg-blue-500">파란 배경</div>
<div className="text-blue-500">파란 텍스트</div>
<div className="border-blue-500">파란 테두리</div>

// 검정/흰색
<div className="bg-white">흰색</div>
<div className="bg-black">검정</div>

// 투명도
<div className="bg-blue-500/50">50% 투명도</div>
<div className="bg-black/75">75% 투명도</div>
```

### 6.2 배경색과 그라데이션

```jsx
// 단색 배경
<div className="bg-white">흰색 배경</div>
<div className="bg-slate-100">회색 배경</div>

// 그라데이션
<div className="bg-gradient-to-r from-blue-500 to-purple-500">
  오른쪽 그라데이션
</div>

<div className="bg-gradient-to-br from-pink-500 via-red-500 to-yellow-500">
  대각선 그라데이션 (3색)
</div>

// 방향
// to-t (위), to-tr (오른쪽 위), to-r (오른쪽), to-br (오른쪽 아래)
// to-b (아래), to-bl (왼쪽 아래), to-l (왼쪽), to-tl (왼쪽 위)
```

---

## 7. 테두리와 그림자

### 7.1 테두리 (Border)

```jsx
// 테두리 두께
<div className="border">         {/* 1px */}
<div className="border-2">       {/* 2px */}
<div className="border-4">       {/* 4px */}
<div className="border-t-2">     {/* 위쪽만 2px */}

// 테두리 색상
<div className="border-gray-300">회색 테두리</div>
<div className="border-blue-500">파란 테두리</div>

// 테두리 스타일
<div className="border-solid">실선</div>
<div className="border-dashed">점선</div>
<div className="border-dotted">점</div>

// 모서리 둥글기
<div className="rounded">        {/* 0.25rem */}
<div className="rounded-md">     {/* 0.375rem */}
<div className="rounded-lg">     {/* 0.5rem */}
<div className="rounded-xl">     {/* 0.75rem */}
<div className="rounded-2xl">    {/* 1rem */}
<div className="rounded-full">   {/* 완전 원형 */}
<div className="rounded-t-lg">   {/* 위쪽만 */}
```

### 7.2 그림자 (Shadow)

```jsx
<div className="shadow-sm">작은 그림자</div>
<div className="shadow">기본 그림자</div>
<div className="shadow-md">중간 그림자</div>
<div className="shadow-lg">큰 그림자</div>
<div className="shadow-xl">더 큰 그림자</div>
<div className="shadow-2xl">매우 큰 그림자</div>
<div className="shadow-none">그림자 없음</div>

// 내부 그림자
<div className="shadow-inner">내부 그림자</div>
```

---

## 8. 반응형 디자인

### 8.1 브레이크포인트

```jsx
// 기본 브레이크포인트
// sm: 640px, md: 768px, lg: 1024px, xl: 1280px, 2xl: 1536px

// 모바일 퍼스트 (작은 화면 -> 큰 화면)
<div className="
  w-full          /* 모바일: 전체 너비 */
  md:w-1/2        /* 태블릿: 50% */
  lg:w-1/3        /* 데스크탑: 33% */
">

// 반응형 레이아웃 예시
<div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
  <div>아이템 1</div>
  <div>아이템 2</div>
  <div>아이템 3</div>
  <div>아이템 4</div>
</div>

// 반응형 숨김/표시
<div className="hidden md:block">태블릿 이상에서만 표시</div>
<div className="block md:hidden">모바일에서만 표시</div>

// 반응형 폰트 크기
<h1 className="text-2xl md:text-4xl lg:text-6xl">제목</h1>

// 반응형 패딩
<div className="p-4 md:p-6 lg:p-8">내용</div>
```

---

## 9. 상태 기반 스타일

### 9.1 Hover, Focus, Active

```jsx
// Hover
<button className="bg-blue-500 hover:bg-blue-600">
  호버 시 색상 변경
</button>

// Focus
<input className="border focus:border-blue-500 focus:ring-2 focus:ring-blue-200" />

// Active
<button className="bg-blue-500 active:bg-blue-700">
  클릭 시 색상 변경
</button>

// Disabled
<button className="bg-blue-500 disabled:bg-gray-400 disabled:cursor-not-allowed">
  비활성화
</button>

// 조합
<button className="
  bg-blue-500
  hover:bg-blue-600
  focus:ring-2
  focus:ring-blue-300
  active:bg-blue-700
  transition-colors
">
  버튼
</button>
```

### 9.2 Group & Peer

```jsx
// Group - 부모 상태에 따른 자식 스타일
<div className="group">
  <div className="bg-white group-hover:bg-blue-100">
    부모 호버 시 배경색 변경
  </div>
</div>

// Peer - 형제 요소 상태에 따른 스타일
<input className="peer" placeholder="이메일" />
<span className="hidden peer-focus:block">이메일을 입력하세요</span>

// 체크박스 예시
<label className="flex items-center">
  <input type="checkbox" className="peer hidden" />
  <div className="w-5 h-5 border-2 rounded peer-checked:bg-blue-500 peer-checked:border-blue-500">
    ✓
  </div>
  <span className="ml-2">동의합니다</span>
</label>
```

---

## 10. 애니메이션과 트랜지션

```jsx
// 트랜지션
<button className="
  transition-all          /* 모든 속성 */
  duration-300            /* 300ms */
  ease-in-out            /* 타이밍 함수 */
  hover:scale-105        /* 호버 시 5% 확대 */
">
  버튼
</button>

// 트랜지션 속성
<div className="transition-colors">색상 변화</div>
<div className="transition-opacity">투명도 변화</div>
<div className="transition-transform">변형 변화</div>

// 애니메이션
<div className="animate-spin">회전</div>
<div className="animate-ping">펄스</div>
<div className="animate-pulse">맥박</div>
<div className="animate-bounce">튕김</div>

// Transform
<div className="scale-110">확대</div>
<div className="rotate-45">회전</div>
<div className="translate-x-4">이동</div>
<div className="skew-x-12">기울기</div>

// 실제 예시: 카드 호버 효과
<div className="
  transform
  transition-all
  duration-300
  hover:scale-105
  hover:shadow-xl
">
  카드 내용
</div>
```

---

## 11. 자주 사용하는 패턴

### 11.1 센터 정렬

```jsx
// Flex로 가로세로 중앙
<div className="flex items-center justify-center h-screen">
  <div>중앙에 위치</div>
</div>

// Grid로 중앙
<div className="grid place-items-center h-screen">
  <div>중앙에 위치</div>
</div>
```

### 11.2 카드 컴포넌트

```jsx
<div className="bg-white rounded-lg shadow-md overflow-hidden">
  <img className="w-full h-48 object-cover" src="/image.jpg" alt="이미지" />
  <div className="p-6">
    <h3 className="text-xl font-semibold mb-2">카드 제목</h3>
    <p className="text-gray-600">카드 설명 텍스트입니다.</p>
    <button className="mt-4 bg-blue-500 text-white px-4 py-2 rounded hover:bg-blue-600">
      자세히 보기
    </button>
  </div>
</div>
```

### 11.3 입력 필드

```jsx
<input
  type="text"
  className="
    w-full
    px-4 py-2
    border border-gray-300
    rounded-lg
    focus:outline-none
    focus:ring-2
    focus:ring-blue-500
    focus:border-transparent
    placeholder-gray-400
  "
  placeholder="입력하세요"
/>
```

### 11.4 버튼 스타일

```jsx
// Primary 버튼
<button className="bg-blue-500 hover:bg-blue-600 text-white font-medium px-6 py-2 rounded-lg transition-colors">
  Primary
</button>

// Secondary 버튼
<button className="bg-gray-200 hover:bg-gray-300 text-gray-800 font-medium px-6 py-2 rounded-lg transition-colors">
  Secondary
</button>

// Outline 버튼
<button className="border-2 border-blue-500 text-blue-500 hover:bg-blue-500 hover:text-white font-medium px-6 py-2 rounded-lg transition-colors">
  Outline
</button>
```

---

## 12. Dark Mode

```jsx
// tailwind.config.js에서 다크모드 활성화
module.exports = {
  darkMode: 'class', // 또는 'media'
  // ...
};

// 다크모드 스타일 적용
<div className="bg-white dark:bg-gray-800">
  <h1 className="text-gray-900 dark:text-white">제목</h1>
  <p className="text-gray-600 dark:text-gray-300">내용</p>
</div>

// 다크모드 토글 (클래스 방식)
// HTML의 <html> 태그에 'dark' 클래스 추가/제거
document.documentElement.classList.toggle('dark');
```

---

## 13. VS Code 확장 프로그램

- **Tailwind CSS IntelliSense**: 자동완성, 미리보기
- 설정에서 `"tailwindCSS.experimental.classRegex"` 활용

---

## 참고 자료

- [Tailwind CSS 공식 문서](https://tailwindcss.com/docs)
- [Tailwind CSS Cheat Sheet](https://tailwindcomponents.com/cheatsheet/)
- [Tailwind UI](https://tailwindui.com/)
- [Headless UI](https://headlessui.com/)
