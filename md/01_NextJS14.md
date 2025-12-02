# Next.js 14 (App Router) 완벽 가이드

## 1. Next.js란 무엇인가요?

### 쉬운 비유로 이해하기

**React**가 레고 블록이라면, **Next.js**는 레고 블록으로 집을 짓는 **설명서와 도구 세트**입니다.

React만으로도 웹사이트를 만들 수 있지만, 직접 해야 할 것들이 많습니다:
- 페이지 간 이동 (라우팅)
- 서버에서 데이터 가져오기
- 검색 엔진 최적화 (SEO)
- 성능 최적화

Next.js는 이 모든 것을 **자동으로** 처리해줍니다!

### 왜 Next.js를 사용하나요?

| 문제 | React만 사용할 때 | Next.js 사용할 때 |
|------|------------------|------------------|
| 페이지 라우팅 | 직접 react-router 설치 및 설정 | 폴더/파일만 만들면 자동 생성 |
| SEO | 검색 엔진이 내용을 읽기 어려움 | 서버에서 HTML을 미리 만들어 제공 |
| 성능 | 모든 코드를 한번에 로드 | 필요한 코드만 자동으로 분리 로드 |
| API 서버 | 별도 서버 필요 | 같은 프로젝트에서 API 생성 가능 |

### 이 문서를 읽기 전에 알아야 할 것

- HTML, CSS 기초
- JavaScript 기초 (변수, 함수, 배열, 객체)
- React 기초 (컴포넌트, props, useState)

---

## 2. 개발 환경 준비하기

### 2.1 Node.js 설치 확인

터미널(명령 프롬프트)을 열고 아래 명령어를 입력하세요:

```bash
node --version
```

`v18.0.0` 이상이 나와야 합니다. 설치되어 있지 않다면 [nodejs.org](https://nodejs.org)에서 LTS 버전을 설치하세요.

### 2.2 새 프로젝트 만들기

```bash
# my-first-app이라는 이름의 새 프로젝트 생성
npx create-next-app@latest my-first-app
```

설치 중 여러 가지 질문이 나옵니다. 아래처럼 선택하세요:

```
✔ Would you like to use TypeScript? → Yes (타입스크립트 사용)
✔ Would you like to use ESLint? → Yes (코드 검사 도구)
✔ Would you like to use Tailwind CSS? → Yes (스타일링 도구)
✔ Would you like to use `src/` directory? → Yes (소스 폴더 분리)
✔ Would you like to use App Router? → Yes (최신 라우터 사용)
✔ Would you like to customize the default import alias? → No (기본 설정 사용)
```

### 2.3 프로젝트 실행하기

```bash
# 프로젝트 폴더로 이동
cd my-first-app

# 개발 서버 실행
npm run dev
```

브라우저에서 `http://localhost:3000`을 열면 Next.js 환영 페이지가 보입니다!

---

## 3. 프로젝트 구조 이해하기

```
my-first-app/
├── src/
│   └── app/                    ← ⭐ 가장 중요! 여기서 페이지를 만듭니다
│       ├── layout.tsx          ← 모든 페이지에 공통으로 적용되는 레이아웃
│       ├── page.tsx            ← 홈페이지 (localhost:3000)
│       ├── globals.css         ← 전체 스타일
│       └── about/
│           └── page.tsx        ← /about 페이지
├── public/                     ← 이미지, 아이콘 등 정적 파일
├── package.json                ← 프로젝트 설정 및 의존성
└── next.config.js              ← Next.js 설정
```

### 핵심 개념: 파일 기반 라우팅

Next.js에서는 **폴더와 파일 이름이 곧 URL 주소**가 됩니다!

| 파일 위치 | URL 주소 |
|-----------|----------|
| `app/page.tsx` | `localhost:3000/` (홈) |
| `app/about/page.tsx` | `localhost:3000/about` |
| `app/blog/page.tsx` | `localhost:3000/blog` |
| `app/blog/first-post/page.tsx` | `localhost:3000/blog/first-post` |

---

## 4. 첫 번째 페이지 만들기

### 4.1 홈페이지 수정하기

`src/app/page.tsx` 파일을 열고 아래 내용으로 바꿔보세요:

```tsx
// src/app/page.tsx

// 이 함수가 홈페이지 화면을 그립니다
export default function HomePage() {
  return (
    <main>
      <h1>안녕하세요! 제 첫 번째 Next.js 사이트입니다</h1>
      <p>환영합니다!</p>
    </main>
  );
}
```

**코드 설명:**
- `export default` - 이 컴포넌트를 다른 곳에서 사용할 수 있게 내보냅니다
- `function HomePage()` - 페이지를 그리는 함수입니다. 이름은 자유롭게 지어도 됩니다
- `return (...)` - 화면에 보여줄 HTML을 반환합니다
- `<main>`, `<h1>`, `<p>` - HTML 태그들입니다

저장하면 브라우저가 **자동으로 새로고침**됩니다! (이것을 "핫 리로딩"이라고 합니다)

### 4.2 새로운 페이지 추가하기: About 페이지

1. `src/app/` 폴더 안에 `about` 폴더를 만듭니다
2. `about` 폴더 안에 `page.tsx` 파일을 만듭니다

```tsx
// src/app/about/page.tsx

export default function AboutPage() {
  return (
    <main>
      <h1>소개 페이지</h1>
      <p>저는 웹 개발을 배우고 있는 초보 개발자입니다.</p>
      <p>Next.js로 첫 번째 웹사이트를 만들고 있어요!</p>
    </main>
  );
}
```

이제 `http://localhost:3000/about`에 접속하면 소개 페이지가 보입니다!

---

## 5. 페이지 간 이동하기 (Link 컴포넌트)

### 5.1 기본 링크 사용하기

HTML에서는 `<a>` 태그를 사용하지만, Next.js에서는 `<Link>` 컴포넌트를 사용합니다.

**왜 `<a>` 대신 `<Link>`를 쓰나요?**
- `<a>` 태그: 페이지 전체를 새로 로드 (느림)
- `<Link>` 컴포넌트: 필요한 부분만 로드 (빠름)

```tsx
// src/app/page.tsx

// Link 컴포넌트를 가져옵니다
import Link from 'next/link';

export default function HomePage() {
  return (
    <main>
      <h1>홈페이지</h1>

      {/* 다른 페이지로 이동하는 링크들 */}
      <nav>
        <Link href="/about">소개 페이지로 이동</Link>
        <br />
        <Link href="/contact">연락처 페이지로 이동</Link>
      </nav>
    </main>
  );
}
```

**코드 설명:**
- `import Link from 'next/link'` - Next.js의 Link 컴포넌트를 가져옵니다
- `<Link href="/about">` - href 속성에 이동할 경로를 적습니다
- `{/* ... */}` - JSX에서 주석 쓰는 방법입니다

### 5.2 네비게이션 바 만들기

모든 페이지에서 보이는 네비게이션을 만들어봅시다:

```tsx
// src/components/Navigation.tsx (새 파일 - components 폴더를 먼저 만드세요!)

import Link from 'next/link';

export default function Navigation() {
  return (
    <nav style={{
      padding: '20px',
      backgroundColor: '#333',
      color: 'white'
    }}>
      {/* 링크들을 가로로 배치 */}
      <Link href="/" style={{ marginRight: '20px', color: 'white' }}>
        홈
      </Link>
      <Link href="/about" style={{ marginRight: '20px', color: 'white' }}>
        소개
      </Link>
      <Link href="/contact" style={{ color: 'white' }}>
        연락처
      </Link>
    </nav>
  );
}
```

---

## 6. 레이아웃 이해하기

### 6.1 레이아웃이란?

레이아웃은 **여러 페이지에서 공통으로 사용하는 UI**입니다.

예를 들어:
- 상단 네비게이션 바
- 사이드 메뉴
- 하단 푸터

이런 것들은 모든 페이지에서 보여야 하므로, 각 페이지마다 복사하는 대신 **레이아웃에 한 번만 작성**합니다.

### 6.2 루트 레이아웃 수정하기

```tsx
// src/app/layout.tsx

// 메타데이터 타입 가져오기
import type { Metadata } from 'next';
// 전역 스타일 가져오기
import './globals.css';
// 위에서 만든 네비게이션 가져오기
import Navigation from '@/components/Navigation';

// 웹사이트 정보 (브라우저 탭에 표시됨)
export const metadata: Metadata = {
  title: '나의 첫 Next.js 사이트',
  description: 'Next.js를 배우며 만든 웹사이트입니다',
};

// 레이아웃 컴포넌트
export default function RootLayout({
  children,  // 각 페이지의 내용이 여기로 들어옵니다
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="ko">
      <body>
        {/* 네비게이션은 모든 페이지에서 보입니다 */}
        <Navigation />

        {/* 여기에 각 페이지 내용이 들어갑니다 */}
        <main style={{ padding: '20px' }}>
          {children}
        </main>

        {/* 푸터도 모든 페이지에서 보입니다 */}
        <footer style={{ padding: '20px', backgroundColor: '#eee' }}>
          © 2024 나의 웹사이트
        </footer>
      </body>
    </html>
  );
}
```

**코드 설명:**
- `children` - 특별한 prop입니다. 각 페이지의 내용이 자동으로 여기에 들어갑니다
- `metadata` - 브라우저 탭에 표시되는 제목과 설명입니다
- `@/components/Navigation` - `@`는 `src/` 폴더를 의미합니다 (설정된 별칭)

---

## 7. 서버 컴포넌트 vs 클라이언트 컴포넌트

### 7.1 핵심 개념 이해하기

Next.js 14에서 가장 중요한 개념입니다!

| | 서버 컴포넌트 | 클라이언트 컴포넌트 |
|---|-------------|-------------------|
| 실행 위치 | 서버 (내 컴퓨터가 아닌 호스팅 서버) | 브라우저 (사용자의 컴퓨터) |
| 기본값 | ✅ 기본값 (아무것도 안 쓰면 서버 컴포넌트) | `'use client'` 선언 필요 |
| 데이터 가져오기 | 직접 가능 (async/await) | useEffect 필요 |
| 사용자 상호작용 | ❌ 불가 | ✅ 가능 (클릭, 입력 등) |
| useState, useEffect | ❌ 사용 불가 | ✅ 사용 가능 |

**쉬운 비유:**
- **서버 컴포넌트** = 주방에서 요리사가 음식을 완성해서 내보냄 (빠름, 하지만 손님이 개입 못함)
- **클라이언트 컴포넌트** = 손님 테이블에서 직접 요리 (상호작용 가능, 손님이 직접 조작)

### 7.2 서버 컴포넌트 예시

```tsx
// src/app/posts/page.tsx
// 별도 선언이 없으면 서버 컴포넌트입니다 (기본값)

// 서버에서 직접 데이터를 가져올 수 있습니다!
async function getPosts() {
  // 외부 API에서 데이터 가져오기
  const response = await fetch('https://jsonplaceholder.typicode.com/posts');
  const posts = await response.json();
  return posts.slice(0, 5); // 처음 5개만
}

// async 키워드가 있는 것에 주목하세요!
export default async function PostsPage() {
  // 서버에서 데이터를 가져옵니다
  const posts = await getPosts();

  return (
    <div>
      <h1>게시글 목록</h1>
      <ul>
        {/* 배열을 순회하며 각 게시글을 표시 */}
        {posts.map((post: any) => (
          <li key={post.id}>
            <h2>{post.title}</h2>
            <p>{post.body}</p>
          </li>
        ))}
      </ul>
    </div>
  );
}
```

**장점:**
- 데이터를 서버에서 가져오므로 빠릅니다
- API 키 같은 민감한 정보가 브라우저에 노출되지 않습니다

### 7.3 클라이언트 컴포넌트 예시

```tsx
// src/components/Counter.tsx

'use client';  // ⭐ 이 한 줄이 클라이언트 컴포넌트로 만듭니다! 반드시 파일 맨 위에!

import { useState } from 'react';

export default function Counter() {
  // useState는 클라이언트 컴포넌트에서만 사용 가능합니다
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>클릭 횟수: {count}</p>

      {/* 버튼 클릭 = 사용자 상호작용 = 클라이언트 컴포넌트 필요 */}
      <button onClick={() => setCount(count + 1)}>
        클릭하세요
      </button>
    </div>
  );
}
```

**언제 클라이언트 컴포넌트를 사용하나요?**
- 버튼 클릭, 폼 입력 등 **사용자 상호작용**이 필요할 때
- `useState`, `useEffect` 등 **React 훅**을 사용할 때
- `window`, `document` 등 **브라우저 API**를 사용할 때

### 7.4 함께 사용하기

```tsx
// src/app/page.tsx (서버 컴포넌트)

import Counter from '@/components/Counter';  // 클라이언트 컴포넌트 가져오기

export default function HomePage() {
  return (
    <div>
      <h1>홈페이지</h1>
      <p>이 부분은 서버에서 렌더링됩니다.</p>

      {/* 클라이언트 컴포넌트를 서버 컴포넌트 안에서 사용 가능! */}
      <Counter />
    </div>
  );
}
```

---

## 8. 동적 라우트 (Dynamic Routes)

### 8.1 동적 라우트란?

블로그를 생각해보세요. 게시글이 100개라면 100개의 페이지 파일을 만들어야 할까요?

아닙니다! **동적 라우트**를 사용하면 하나의 파일로 여러 페이지를 처리할 수 있습니다.

```
app/
  blog/
    [slug]/           ← 대괄호 [] 안의 이름이 변수가 됩니다
      page.tsx
```

- `/blog/hello-world` → slug = "hello-world"
- `/blog/my-first-post` → slug = "my-first-post"
- `/blog/nextjs-tutorial` → slug = "nextjs-tutorial"

### 8.2 동적 라우트 만들기

1. `src/app/blog` 폴더를 만듭니다
2. 그 안에 `[slug]` 폴더를 만듭니다 (대괄호 포함!)
3. `[slug]` 폴더 안에 `page.tsx` 파일을 만듭니다

```tsx
// src/app/blog/[slug]/page.tsx

// URL의 [slug] 부분을 받아옵니다
interface PageProps {
  params: {
    slug: string;  // URL에서 가져온 값
  };
}

export default function BlogPostPage({ params }: PageProps) {
  // params.slug에 URL의 값이 들어있습니다
  // 예: /blog/hello-world → params.slug = "hello-world"

  return (
    <div>
      <h1>블로그 게시글</h1>
      <p>현재 보고 있는 글: {params.slug}</p>

      {/* 실제로는 여기서 데이터베이스에서 글을 가져옵니다 */}
    </div>
  );
}
```

### 8.3 실제 데이터와 함께 사용하기

```tsx
// src/app/blog/[slug]/page.tsx

// 가짜 데이터 (실제로는 데이터베이스에서 가져옵니다)
const posts: Record<string, { title: string; content: string; date: string }> = {
  'hello-world': {
    title: '안녕하세요!',
    content: '첫 번째 게시글입니다. Next.js로 블로그를 만들고 있어요.',
    date: '2024-01-01',
  },
  'nextjs-tutorial': {
    title: 'Next.js 배우기',
    content: 'Next.js는 정말 재미있습니다! React를 더 쉽게 사용할 수 있어요.',
    date: '2024-01-02',
  },
};

interface PageProps {
  params: { slug: string };
}

export default function BlogPostPage({ params }: PageProps) {
  // URL의 slug로 게시글 찾기
  const post = posts[params.slug];

  // 게시글이 없으면 에러 메시지 표시
  if (!post) {
    return (
      <div>
        <h1>게시글을 찾을 수 없습니다 😢</h1>
        <p>'{params.slug}' 라는 글은 존재하지 않습니다.</p>
      </div>
    );
  }

  return (
    <article>
      <h1>{post.title}</h1>
      <p style={{ color: 'gray' }}>작성일: {post.date}</p>
      <hr />
      <p>{post.content}</p>
    </article>
  );
}
```

이제 이런 URL들이 모두 작동합니다:
- `http://localhost:3000/blog/hello-world`
- `http://localhost:3000/blog/nextjs-tutorial`

---

## 9. 데이터 가져오기 (Data Fetching)

### 9.1 서버 컴포넌트에서 데이터 가져오기

```tsx
// src/app/users/page.tsx

// 사용자 타입 정의 (TypeScript)
interface User {
  id: number;
  name: string;
  email: string;
}

// 데이터를 가져오는 함수
async function getUsers(): Promise<User[]> {
  // fetch로 API 호출
  const response = await fetch('https://jsonplaceholder.typicode.com/users');

  // 응답이 실패하면 에러 발생
  if (!response.ok) {
    throw new Error('사용자 데이터를 가져오는데 실패했습니다');
  }

  // 응답을 JSON으로 변환
  const users = await response.json();

  return users;
}

// 페이지 컴포넌트 (async 키워드 주목!)
export default async function UsersPage() {
  // 서버에서 데이터 가져오기 (페이지가 로드되기 전에 실행됨)
  const users = await getUsers();

  return (
    <div>
      <h1>사용자 목록 ({users.length}명)</h1>
      <ul>
        {users.map((user) => (
          <li key={user.id} style={{ marginBottom: '10px' }}>
            <strong>{user.name}</strong>
            <br />
            <small>{user.email}</small>
          </li>
        ))}
      </ul>
    </div>
  );
}
```

### 9.2 로딩 상태 표시하기

Next.js에서는 `loading.tsx` 파일을 만들면 **자동으로** 로딩 화면이 표시됩니다!

1. `src/app/users` 폴더에 `loading.tsx` 파일을 만듭니다:

```tsx
// src/app/users/loading.tsx

export default function Loading() {
  return (
    <div style={{ textAlign: 'center', padding: '50px' }}>
      <h2>사용자 목록을 불러오는 중...</h2>
      <p>잠시만 기다려주세요 ⏳</p>
      {/* 실제로는 여기에 스피너 애니메이션을 넣습니다 */}
    </div>
  );
}
```

### 9.3 에러 처리하기

1. `src/app/users` 폴더에 `error.tsx` 파일을 만듭니다:

```tsx
// src/app/users/error.tsx

'use client';  // ⚠️ 에러 컴포넌트는 반드시 클라이언트 컴포넌트!

export default function Error({
  error,
  reset,
}: {
  error: Error;
  reset: () => void;  // 다시 시도하는 함수
}) {
  return (
    <div style={{ textAlign: 'center', padding: '50px' }}>
      <h2>문제가 발생했습니다! 😱</h2>
      <p style={{ color: 'red' }}>에러: {error.message}</p>
      <button
        onClick={reset}
        style={{
          padding: '10px 20px',
          backgroundColor: 'blue',
          color: 'white',
          border: 'none',
          cursor: 'pointer',
        }}
      >
        다시 시도
      </button>
    </div>
  );
}
```

---

## 10. API 라우트 만들기

### 10.1 API 라우트란?

웹사이트에서 데이터를 저장하거나 가져오려면 **서버(백엔드)**가 필요합니다.

Next.js에서는 `route.ts` 파일을 만들어서 **같은 프로젝트 안에서 API 서버**를 만들 수 있습니다!

별도의 Express.js 서버를 만들 필요가 없어요!

```
app/
  api/
    hello/
      route.ts     ← API 엔드포인트: /api/hello
    users/
      route.ts     ← API 엔드포인트: /api/users
```

### 10.2 첫 번째 API 만들기

1. `src/app/api` 폴더를 만듭니다
2. 그 안에 `hello` 폴더를 만듭니다
3. `hello` 폴더 안에 `route.ts` 파일을 만듭니다

```tsx
// src/app/api/hello/route.ts

import { NextResponse } from 'next/server';

// GET 요청을 처리합니다 (데이터 가져오기)
export async function GET() {
  // JSON 응답 반환
  return NextResponse.json({
    message: '안녕하세요! API가 작동합니다!',
    time: new Date().toLocaleString('ko-KR'),
  });
}
```

브라우저에서 `http://localhost:3000/api/hello`를 열어보세요!

```json
{
  "message": "안녕하세요! API가 작동합니다!",
  "time": "2024. 1. 15. 오후 3:30:00"
}
```

### 10.3 데이터를 받는 API 만들기

```tsx
// src/app/api/contact/route.ts

import { NextRequest, NextResponse } from 'next/server';

// POST 요청을 처리합니다 (데이터 보내기)
export async function POST(request: NextRequest) {
  try {
    // 요청에서 JSON 데이터 가져오기
    const body = await request.json();

    // 받은 데이터 확인 (개발 중 디버깅용)
    console.log('받은 데이터:', body);
    // 예: { name: "홍길동", email: "hong@example.com", message: "안녕하세요" }

    // 데이터 검증
    if (!body.name || !body.email || !body.message) {
      return NextResponse.json(
        { success: false, message: '모든 필드를 입력해주세요' },
        { status: 400 }  // 400 = Bad Request
      );
    }

    // 여기서 실제로는:
    // - 데이터베이스에 저장하거나
    // - 이메일을 보내거나
    // - 다른 서비스를 호출합니다

    // 성공 응답 반환
    return NextResponse.json({
      success: true,
      message: '문의가 접수되었습니다! 빠른 시일 내에 답변드리겠습니다.',
    });

  } catch (error) {
    // 에러 발생 시
    return NextResponse.json(
      { success: false, message: '서버 오류가 발생했습니다' },
      { status: 500 }  // 500 = Internal Server Error
    );
  }
}
```

### 10.4 클라이언트에서 API 호출하기

```tsx
// src/components/ContactForm.tsx

'use client';  // 폼은 사용자 상호작용이 필요하므로 클라이언트 컴포넌트

import { useState } from 'react';

export default function ContactForm() {
  // 폼 상태 관리
  const [name, setName] = useState('');
  const [email, setEmail] = useState('');
  const [message, setMessage] = useState('');
  const [status, setStatus] = useState('');
  const [isLoading, setIsLoading] = useState(false);

  // 폼 제출 처리
  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();  // 페이지 새로고침 방지 (중요!)

    setIsLoading(true);
    setStatus('전송 중...');

    try {
      // API 호출
      const response = await fetch('/api/contact', {
        method: 'POST',  // POST 요청
        headers: {
          'Content-Type': 'application/json',  // JSON 형식으로 보냄
        },
        body: JSON.stringify({ name, email, message }),  // 데이터를 JSON 문자열로 변환
      });

      const result = await response.json();

      if (result.success) {
        setStatus('✅ ' + result.message);
        // 폼 초기화
        setName('');
        setEmail('');
        setMessage('');
      } else {
        setStatus('❌ ' + result.message);
      }
    } catch (error) {
      setStatus('❌ 네트워크 오류가 발생했습니다. 다시 시도해주세요.');
    } finally {
      setIsLoading(false);
    }
  };

  return (
    <form onSubmit={handleSubmit} style={{ maxWidth: '400px' }}>
      <h2>문의하기</h2>

      <div style={{ marginBottom: '15px' }}>
        <label>이름:</label>
        <br />
        <input
          type="text"
          value={name}
          onChange={(e) => setName(e.target.value)}
          required
          style={{ width: '100%', padding: '8px' }}
        />
      </div>

      <div style={{ marginBottom: '15px' }}>
        <label>이메일:</label>
        <br />
        <input
          type="email"
          value={email}
          onChange={(e) => setEmail(e.target.value)}
          required
          style={{ width: '100%', padding: '8px' }}
        />
      </div>

      <div style={{ marginBottom: '15px' }}>
        <label>메시지:</label>
        <br />
        <textarea
          value={message}
          onChange={(e) => setMessage(e.target.value)}
          required
          rows={5}
          style={{ width: '100%', padding: '8px' }}
        />
      </div>

      <button
        type="submit"
        disabled={isLoading}
        style={{
          padding: '10px 20px',
          backgroundColor: isLoading ? 'gray' : 'blue',
          color: 'white',
          border: 'none',
          cursor: isLoading ? 'not-allowed' : 'pointer',
        }}
      >
        {isLoading ? '전송 중...' : '보내기'}
      </button>

      {status && (
        <p style={{ marginTop: '15px', fontWeight: 'bold' }}>
          {status}
        </p>
      )}
    </form>
  );
}
```

---

## 11. 자주 하는 실수와 해결 방법

### 실수 1: 클라이언트 컴포넌트에서 'use client' 빼먹기

```tsx
// ❌ 잘못된 코드 - 에러 발생!
import { useState } from 'react';

export default function Counter() {
  const [count, setCount] = useState(0);  // 💥 에러!
  return <button onClick={() => setCount(count + 1)}>클릭</button>;
}

// ✅ 올바른 코드
'use client';  // ⭐ 이 줄 추가! (반드시 파일 맨 첫 줄에!)

import { useState } from 'react';

export default function Counter() {
  const [count, setCount] = useState(0);  // ✅ 정상 작동
  return <button onClick={() => setCount(count + 1)}>클릭</button>;
}
```

### 실수 2: 서버 컴포넌트에서 async 빼먹기

```tsx
// ❌ 잘못된 코드 - 에러 발생!
export default function UsersPage() {
  const users = await getUsers();  // 💥 에러! async 없음
  return <div>{/* ... */}</div>;
}

// ✅ 올바른 코드
export default async function UsersPage() {  // ⭐ async 추가!
  const users = await getUsers();  // ✅ 정상 작동
  return <div>{/* ... */}</div>;
}
```

### 실수 3: page.tsx 대신 다른 이름 사용

```
// ❌ 잘못됨 - 페이지로 인식 안 됨
app/
  about/
    About.tsx      ← 💥 작동 안 함!
    index.tsx      ← 💥 이것도 안 됨!

// ✅ 올바름
app/
  about/
    page.tsx       ← ⭐ 반드시 page.tsx 이어야 함!
```

### 실수 4: Link 컴포넌트 import 빼먹기

```tsx
// ❌ 잘못된 코드 - 에러 발생!
export default function Nav() {
  return <Link href="/about">소개</Link>;  // 💥 Link가 정의되지 않음!
}

// ✅ 올바른 코드
import Link from 'next/link';  // ⭐ import 추가!

export default function Nav() {
  return <Link href="/about">소개</Link>;  // ✅ 정상 작동
}
```

### 실수 5: 서버 컴포넌트에서 onClick 사용

```tsx
// ❌ 잘못된 코드 - 서버 컴포넌트에서 이벤트 핸들러 사용 불가
export default function Page() {
  return (
    <button onClick={() => alert('클릭!')}>  // 💥 에러!
      클릭
    </button>
  );
}

// ✅ 올바른 코드 - 클라이언트 컴포넌트로 분리
// components/MyButton.tsx
'use client';
export default function MyButton() {
  return (
    <button onClick={() => alert('클릭!')}>  // ✅ 정상 작동
      클릭
    </button>
  );
}

// app/page.tsx
import MyButton from '@/components/MyButton';
export default function Page() {
  return <MyButton />;
}
```

---

## 12. 자주 사용하는 명령어 정리

```bash
# 개발 서버 시작 (코드 수정하면 자동 반영)
npm run dev

# 프로덕션용 빌드 (배포 전에 실행)
npm run build

# 빌드된 앱 실행
npm run start

# 코드 검사 (문법 오류 찾기)
npm run lint
```

---

## 13. 다음 단계

이 문서에서 배운 기초를 바탕으로:

1. **Tailwind CSS**로 예쁘게 스타일링하기 → `03_TailwindCSS.md`
2. **Supabase**로 실제 데이터베이스 연결하기 → `05_Supabase.md`
3. **인증** 기능 추가하기 → `06_SupabaseAuth.md`

---

## 참고 자료

- [Next.js 공식 문서 (영문)](https://nextjs.org/docs)
- [Next.js 공식 튜토리얼](https://nextjs.org/learn) - 단계별로 배울 수 있어요!
- [React 공식 문서 (한글)](https://ko.react.dev/)
