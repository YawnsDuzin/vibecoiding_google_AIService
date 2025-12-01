# Next.js 14 (App Router) 가이드

## 1. 개요

Next.js는 React 기반의 풀스택 웹 프레임워크입니다. 서버 사이드 렌더링(SSR), 정적 사이트 생성(SSG), API 라우트 등을 제공합니다.

### 주요 특징
- **App Router**: 파일 시스템 기반 라우팅 (Next.js 13+)
- **서버 컴포넌트**: 기본적으로 모든 컴포넌트가 서버 컴포넌트
- **스트리밍**: 점진적 UI 렌더링
- **서버 액션**: 서버에서 직접 데이터 변경

---

## 2. 설치 및 프로젝트 생성

```bash
# 새 프로젝트 생성
npx create-next-app@latest my-app

# 옵션 선택 시 권장 설정
✔ Would you like to use TypeScript? Yes
✔ Would you like to use ESLint? Yes
✔ Would you like to use Tailwind CSS? Yes
✔ Would you like to use `src/` directory? Yes
✔ Would you like to use App Router? Yes
✔ Would you like to customize the default import alias? No
```

---

## 3. 프로젝트 구조

```
my-app/
├── src/
│   ├── app/                    # App Router 디렉토리
│   │   ├── layout.tsx          # 루트 레이아웃
│   │   ├── page.tsx            # 홈페이지 (/)
│   │   ├── globals.css         # 전역 스타일
│   │   ├── about/
│   │   │   └── page.tsx        # /about 페이지
│   │   ├── blog/
│   │   │   ├── page.tsx        # /blog 페이지
│   │   │   └── [slug]/
│   │   │       └── page.tsx    # /blog/:slug 동적 라우트
│   │   └── api/
│   │       └── hello/
│   │           └── route.ts    # API 라우트
│   ├── components/             # 재사용 컴포넌트
│   └── lib/                    # 유틸리티 함수
├── public/                     # 정적 파일
├── next.config.js              # Next.js 설정
└── package.json
```

---

## 4. 기본 문법

### 4.1 페이지 컴포넌트

```tsx
// src/app/page.tsx - 홈페이지
export default function HomePage() {
  return (
    <main>
      <h1>Welcome to Next.js</h1>
    </main>
  );
}
```

### 4.2 레이아웃

```tsx
// src/app/layout.tsx - 루트 레이아웃
import type { Metadata } from 'next';

export const metadata: Metadata = {
  title: 'My App',
  description: 'My awesome app',
};

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="ko">
      <body>{children}</body>
    </html>
  );
}
```

### 4.3 동적 라우트

```tsx
// src/app/blog/[slug]/page.tsx
interface PageProps {
  params: { slug: string };
}

export default function BlogPost({ params }: PageProps) {
  return <h1>Blog Post: {params.slug}</h1>;
}

// 정적 생성을 위한 경로 생성
export async function generateStaticParams() {
  return [
    { slug: 'post-1' },
    { slug: 'post-2' },
  ];
}
```

---

## 5. 서버 vs 클라이언트 컴포넌트

### 5.1 서버 컴포넌트 (기본값)

```tsx
// 서버 컴포넌트 - 데이터 페칭 가능
async function ServerComponent() {
  const data = await fetch('https://api.example.com/data');
  const posts = await data.json();

  return (
    <ul>
      {posts.map((post) => (
        <li key={post.id}>{post.title}</li>
      ))}
    </ul>
  );
}
```

### 5.2 클라이언트 컴포넌트

```tsx
'use client'; // 파일 최상단에 선언

import { useState } from 'react';

export default function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount(count + 1)}>
      클릭: {count}
    </button>
  );
}
```

### 5.3 사용 구분

| 기능 | 서버 컴포넌트 | 클라이언트 컴포넌트 |
|------|--------------|-------------------|
| 데이터 페칭 | ✅ | ❌ (useEffect 필요) |
| 백엔드 리소스 접근 | ✅ | ❌ |
| useState/useEffect | ❌ | ✅ |
| 이벤트 핸들러 | ❌ | ✅ |
| 브라우저 API | ❌ | ✅ |

---

## 6. 데이터 페칭

### 6.1 서버 컴포넌트에서 데이터 페칭

```tsx
// 캐싱 옵션
async function getData() {
  // 기본: 캐싱됨
  const res = await fetch('https://api.example.com/data');

  // 캐싱 안 함 (항상 최신 데이터)
  const res2 = await fetch('https://api.example.com/data', {
    cache: 'no-store',
  });

  // 일정 시간마다 재검증
  const res3 = await fetch('https://api.example.com/data', {
    next: { revalidate: 3600 }, // 1시간마다
  });

  return res.json();
}

export default async function Page() {
  const data = await getData();
  return <div>{data.title}</div>;
}
```

### 6.2 로딩 상태

```tsx
// src/app/blog/loading.tsx
export default function Loading() {
  return <div>로딩 중...</div>;
}
```

### 6.3 에러 처리

```tsx
'use client';
// src/app/blog/error.tsx

export default function Error({
  error,
  reset,
}: {
  error: Error;
  reset: () => void;
}) {
  return (
    <div>
      <h2>문제가 발생했습니다!</h2>
      <button onClick={() => reset()}>다시 시도</button>
    </div>
  );
}
```

---

## 7. 서버 액션 (Server Actions)

```tsx
// src/app/actions.ts
'use server';

import { revalidatePath } from 'next/cache';

export async function createPost(formData: FormData) {
  const title = formData.get('title');

  // 데이터베이스에 저장
  await db.post.create({ data: { title } });

  // 캐시 무효화
  revalidatePath('/posts');
}
```

```tsx
// 폼에서 서버 액션 사용
import { createPost } from './actions';

export default function CreatePostForm() {
  return (
    <form action={createPost}>
      <input name="title" type="text" />
      <button type="submit">작성</button>
    </form>
  );
}
```

---

## 8. API 라우트

```tsx
// src/app/api/users/route.ts
import { NextRequest, NextResponse } from 'next/server';

// GET 요청
export async function GET(request: NextRequest) {
  const users = await db.user.findMany();
  return NextResponse.json(users);
}

// POST 요청
export async function POST(request: NextRequest) {
  const body = await request.json();
  const user = await db.user.create({ data: body });
  return NextResponse.json(user, { status: 201 });
}
```

```tsx
// src/app/api/users/[id]/route.ts
// 동적 API 라우트
export async function GET(
  request: NextRequest,
  { params }: { params: { id: string } }
) {
  const user = await db.user.findUnique({
    where: { id: params.id },
  });
  return NextResponse.json(user);
}
```

---

## 9. 미들웨어

```tsx
// src/middleware.ts
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';

export function middleware(request: NextRequest) {
  // 인증 체크
  const token = request.cookies.get('token');

  if (!token && request.nextUrl.pathname.startsWith('/dashboard')) {
    return NextResponse.redirect(new URL('/login', request.url));
  }

  return NextResponse.next();
}

export const config = {
  matcher: ['/dashboard/:path*'],
};
```

---

## 10. 이미지 최적화

```tsx
import Image from 'next/image';

export default function Profile() {
  return (
    <Image
      src="/profile.jpg"
      alt="프로필 이미지"
      width={500}
      height={300}
      priority // LCP 이미지인 경우
    />
  );
}
```

---

## 11. 환경 변수

```bash
# .env.local
DATABASE_URL=postgresql://...
NEXT_PUBLIC_API_URL=https://api.example.com

# NEXT_PUBLIC_ 접두사: 클라이언트에서 접근 가능
# 접두사 없음: 서버에서만 접근 가능
```

```tsx
// 서버에서 사용
const dbUrl = process.env.DATABASE_URL;

// 클라이언트에서 사용
const apiUrl = process.env.NEXT_PUBLIC_API_URL;
```

---

## 12. 자주 사용하는 명령어

```bash
# 개발 서버 실행
npm run dev

# 프로덕션 빌드
npm run build

# 프로덕션 서버 실행
npm run start

# 린트 검사
npm run lint
```

---

## 13. 유용한 팁

### 13.1 Link 컴포넌트로 페이지 이동

```tsx
import Link from 'next/link';

export default function Navigation() {
  return (
    <nav>
      <Link href="/">홈</Link>
      <Link href="/about">소개</Link>
      <Link href="/blog/hello-world">블로그 글</Link>
    </nav>
  );
}
```

### 13.2 프로그래매틱 네비게이션

```tsx
'use client';

import { useRouter } from 'next/navigation';

export default function LoginButton() {
  const router = useRouter();

  const handleLogin = async () => {
    await login();
    router.push('/dashboard');
    // router.replace('/dashboard'); // 히스토리 대체
    // router.back(); // 뒤로가기
  };

  return <button onClick={handleLogin}>로그인</button>;
}
```

---

## 참고 자료

- [Next.js 공식 문서](https://nextjs.org/docs)
- [Next.js GitHub](https://github.com/vercel/next.js)
- [Next.js 예제](https://github.com/vercel/next.js/tree/canary/examples)
