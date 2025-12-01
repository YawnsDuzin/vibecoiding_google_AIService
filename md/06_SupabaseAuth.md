# Supabase Auth 가이드

## 📌 이 문서를 읽기 전에 알아야 할 것

- **Supabase 기초**: 프로젝트 생성, 클라이언트 설정
- **Next.js 기초**: App Router, 서버/클라이언트 컴포넌트
- **React 기초**: useState, useEffect, 폼 처리

---

## 1. 쉬운 비유로 이해하기

### 인증(Auth)이란?

```
건물 출입 시스템으로 비유:

인증(Authentication):
"당신이 누구인지 확인하는 것"
→ 신분증 검사 = 로그인

인가(Authorization):
"들어갈 수 있는 곳을 결정하는 것"
→ 직원 카드 = 사용자의 권한

Supabase Auth가 해주는 일:
├── 신분증 발급 (회원가입)
├── 신분증 검사 (로그인)
├── 출입증 발급 (JWT 토큰)
├── 출입 기록 관리 (세션)
└── 자동 출입증 갱신 (토큰 리프레시)
```

### 세션과 토큰

```
세션(Session) = 출입 기록
"홍길동님이 10시에 들어와서 아직 건물 안에 있음"

JWT 토큰 = 디지털 출입증
"이 사람은 확인된 직원입니다" 라고 적힌 카드
- 위조 방지 (암호화 서명)
- 유효기간 있음 (만료 시간)

Access Token: 짧은 유효기간 (1시간)
Refresh Token: 긴 유효기간 (며칠~몇 주)
→ Access Token 만료되면 Refresh Token으로 새로 발급
```

---

## 2. 왜 Supabase Auth를 사용하나요?

| 비교 항목 | 직접 구현 | NextAuth | Supabase Auth |
|----------|---------|----------|---------------|
| 구현 난이도 | 매우 높음 | 중간 | **쉬움** |
| 소셜 로그인 | 각각 설정 | 쉬움 | **쉬움** |
| 이메일 발송 | 직접 구현 | 별도 | **내장** |
| DB 연동 | 직접 구현 | 별도 | **자동** |
| RLS 연동 | 불가 | 별도 | **자동** |
| 비용 | 서버 비용 | 무료 | **무료** |

### 📌 지원하는 로그인 방식

```
Supabase Auth 지원 목록:
├── 📧 이메일/비밀번호
├── 🔗 Magic Link (비밀번호 없이 이메일 링크)
├── 📱 전화번호 (SMS)
└── 🌐 소셜 로그인
    ├── Google
    ├── GitHub
    ├── Apple
    ├── Facebook
    ├── Twitter
    ├── Discord
    ├── Kakao (카카오)
    ├── Naver (아직 공식 미지원, 커스텀 가능)
    └── ... 기타 다수
```

---

## 3. 기본 설정

### 3.1 필요한 패키지 설치

```bash
npm install @supabase/supabase-js @supabase/ssr
```

### 3.2 클라이언트 설정 (이전 Supabase 문서 참고)

```typescript
// lib/supabase/client.ts
import { createBrowserClient } from '@supabase/ssr';

export function createClient() {
  return createBrowserClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
  );
}
```

```typescript
// lib/supabase/server.ts
import { createServerClient } from '@supabase/ssr';
import { cookies } from 'next/headers';

export function createClient() {
  const cookieStore = cookies();

  return createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        get(name: string) {
          return cookieStore.get(name)?.value;
        },
        set(name: string, value: string, options) {
          cookieStore.set({ name, value, ...options });
        },
        remove(name: string, options) {
          cookieStore.set({ name, value: '', ...options });
        },
      },
    }
  );
}
```

### 3.3 미들웨어 설정 (중요!)

```typescript
// middleware.ts (프로젝트 루트에 생성)
import { createServerClient } from '@supabase/ssr';
import { NextResponse, type NextRequest } from 'next/server';

export async function middleware(request: NextRequest) {
  // 응답 객체 생성
  let supabaseResponse = NextResponse.next({
    request,
  });

  // Supabase 클라이언트 생성
  const supabase = createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        getAll() {
          return request.cookies.getAll();
        },
        setAll(cookiesToSet) {
          cookiesToSet.forEach(({ name, value, options }) =>
            request.cookies.set(name, value)
          );
          supabaseResponse = NextResponse.next({
            request,
          });
          cookiesToSet.forEach(({ name, value, options }) =>
            supabaseResponse.cookies.set(name, value, options)
          );
        },
      },
    }
  );

  // 📌 세션 갱신 (매우 중요!)
  // 이 줄이 없으면 세션이 만료됨
  const { data: { user } } = await supabase.auth.getUser();

  // 📌 보호된 경로 체크
  // /dashboard로 시작하는 경로는 로그인 필수
  if (!user && request.nextUrl.pathname.startsWith('/dashboard')) {
    const url = request.nextUrl.clone();
    url.pathname = '/login';
    return NextResponse.redirect(url);
  }

  // 📌 이미 로그인한 사용자가 로그인 페이지 접근 시
  if (user && request.nextUrl.pathname === '/login') {
    const url = request.nextUrl.clone();
    url.pathname = '/dashboard';
    return NextResponse.redirect(url);
  }

  return supabaseResponse;
}

// 📌 미들웨어가 실행될 경로 설정
export const config = {
  matcher: [
    // 정적 파일 제외하고 모든 경로에서 실행
    '/((?!_next/static|_next/image|favicon.ico|.*\\.(?:svg|png|jpg|jpeg|gif|webp)$).*)',
  ],
};
```

### 3.4 Auth Callback 라우트

```typescript
// app/auth/callback/route.ts
import { createClient } from '@/lib/supabase/server';
import { NextResponse } from 'next/server';

// 📌 이 라우트는 소셜 로그인, Magic Link 후에 호출됨
export async function GET(request: Request) {
  const { searchParams, origin } = new URL(request.url);

  // code = Supabase가 보내주는 인증 코드
  const code = searchParams.get('code');
  // next = 로그인 후 이동할 경로 (선택)
  const next = searchParams.get('next') ?? '/dashboard';

  if (code) {
    const supabase = createClient();

    // 코드를 세션으로 교환
    const { error } = await supabase.auth.exchangeCodeForSession(code);

    if (!error) {
      // 성공! 원래 가려던 페이지로 이동
      return NextResponse.redirect(`${origin}${next}`);
    }
  }

  // 실패 시 에러 페이지로
  return NextResponse.redirect(`${origin}/auth/auth-code-error`);
}
```

---

## 4. 이메일/비밀번호 로그인

### 4.1 회원가입 폼

```tsx
// app/(auth)/signup/page.tsx
'use client';

import { createClient } from '@/lib/supabase/client';
import { useState } from 'react';
import { useRouter } from 'next/navigation';

export default function SignUpPage() {
  // 폼 상태
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [confirmPassword, setConfirmPassword] = useState('');

  // UI 상태
  const [error, setError] = useState('');
  const [message, setMessage] = useState('');
  const [loading, setLoading] = useState(false);

  const router = useRouter();
  const supabase = createClient();

  const handleSignUp = async (e: React.FormEvent) => {
    e.preventDefault();  // 폼 기본 동작 방지
    setError('');
    setMessage('');

    // 📌 비밀번호 확인
    if (password !== confirmPassword) {
      setError('비밀번호가 일치하지 않습니다');
      return;
    }

    // 📌 비밀번호 길이 체크
    if (password.length < 6) {
      setError('비밀번호는 6자 이상이어야 합니다');
      return;
    }

    setLoading(true);

    // 📌 Supabase 회원가입 호출
    const { data, error } = await supabase.auth.signUp({
      email,
      password,
      options: {
        // 이메일 확인 후 이동할 URL
        emailRedirectTo: `${window.location.origin}/auth/callback`,
        // 추가 사용자 정보 (선택)
        data: {
          // 이 정보는 user.user_metadata에 저장됨
          full_name: '',
        },
      },
    });

    setLoading(false);

    if (error) {
      // 에러 메시지 한글화
      if (error.message.includes('already registered')) {
        setError('이미 가입된 이메일입니다');
      } else {
        setError(error.message);
      }
      return;
    }

    // 📌 성공! 이메일 확인 안내
    setMessage('확인 이메일을 발송했습니다. 이메일을 확인해주세요!');
  };

  return (
    <div className="max-w-md mx-auto mt-20 p-6">
      <h1 className="text-2xl font-bold mb-6">회원가입</h1>

      <form onSubmit={handleSignUp} className="space-y-4">
        <div>
          <label className="block text-sm font-medium mb-1">이메일</label>
          <input
            type="email"
            value={email}
            onChange={(e) => setEmail(e.target.value)}
            className="w-full p-2 border rounded"
            placeholder="name@example.com"
            required
          />
        </div>

        <div>
          <label className="block text-sm font-medium mb-1">비밀번호</label>
          <input
            type="password"
            value={password}
            onChange={(e) => setPassword(e.target.value)}
            className="w-full p-2 border rounded"
            placeholder="6자 이상"
            minLength={6}
            required
          />
        </div>

        <div>
          <label className="block text-sm font-medium mb-1">비밀번호 확인</label>
          <input
            type="password"
            value={confirmPassword}
            onChange={(e) => setConfirmPassword(e.target.value)}
            className="w-full p-2 border rounded"
            placeholder="비밀번호를 다시 입력"
            required
          />
        </div>

        {error && (
          <p className="text-red-500 text-sm">{error}</p>
        )}

        {message && (
          <p className="text-green-500 text-sm">{message}</p>
        )}

        <button
          type="submit"
          disabled={loading}
          className="w-full py-2 bg-blue-500 text-white rounded hover:bg-blue-600 disabled:bg-gray-400"
        >
          {loading ? '처리 중...' : '회원가입'}
        </button>
      </form>

      <p className="mt-4 text-center text-sm text-gray-600">
        이미 계정이 있으신가요?{' '}
        <a href="/login" className="text-blue-500 hover:underline">
          로그인
        </a>
      </p>
    </div>
  );
}
```

### 4.2 로그인 폼

```tsx
// app/(auth)/login/page.tsx
'use client';

import { createClient } from '@/lib/supabase/client';
import { useState } from 'react';
import { useRouter } from 'next/navigation';

export default function LoginPage() {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [error, setError] = useState('');
  const [loading, setLoading] = useState(false);

  const router = useRouter();
  const supabase = createClient();

  const handleLogin = async (e: React.FormEvent) => {
    e.preventDefault();
    setError('');
    setLoading(true);

    // 📌 이메일/비밀번호로 로그인
    const { error } = await supabase.auth.signInWithPassword({
      email,
      password,
    });

    setLoading(false);

    if (error) {
      // 에러 메시지 한글화
      if (error.message.includes('Invalid login credentials')) {
        setError('이메일 또는 비밀번호가 올바르지 않습니다');
      } else if (error.message.includes('Email not confirmed')) {
        setError('이메일 인증이 필요합니다. 이메일을 확인해주세요');
      } else {
        setError(error.message);
      }
      return;
    }

    // 📌 로그인 성공!
    router.push('/dashboard');
    router.refresh();  // 서버 컴포넌트 새로고침
  };

  return (
    <div className="max-w-md mx-auto mt-20 p-6">
      <h1 className="text-2xl font-bold mb-6">로그인</h1>

      <form onSubmit={handleLogin} className="space-y-4">
        <div>
          <label className="block text-sm font-medium mb-1">이메일</label>
          <input
            type="email"
            value={email}
            onChange={(e) => setEmail(e.target.value)}
            className="w-full p-2 border rounded"
            placeholder="name@example.com"
            required
          />
        </div>

        <div>
          <label className="block text-sm font-medium mb-1">비밀번호</label>
          <input
            type="password"
            value={password}
            onChange={(e) => setPassword(e.target.value)}
            className="w-full p-2 border rounded"
            placeholder="비밀번호"
            required
          />
        </div>

        {error && (
          <p className="text-red-500 text-sm">{error}</p>
        )}

        <button
          type="submit"
          disabled={loading}
          className="w-full py-2 bg-blue-500 text-white rounded hover:bg-blue-600 disabled:bg-gray-400"
        >
          {loading ? '로그인 중...' : '로그인'}
        </button>
      </form>

      <div className="mt-4 text-center text-sm">
        <a href="/forgot-password" className="text-blue-500 hover:underline">
          비밀번호를 잊으셨나요?
        </a>
      </div>

      <p className="mt-4 text-center text-sm text-gray-600">
        계정이 없으신가요?{' '}
        <a href="/signup" className="text-blue-500 hover:underline">
          회원가입
        </a>
      </p>
    </div>
  );
}
```

### 4.3 로그아웃

```tsx
'use client';

import { createClient } from '@/lib/supabase/client';
import { useRouter } from 'next/navigation';

export function LogoutButton() {
  const router = useRouter();
  const supabase = createClient();

  const handleLogout = async () => {
    await supabase.auth.signOut();
    router.push('/');
    router.refresh();
  };

  return (
    <button
      onClick={handleLogout}
      className="px-4 py-2 text-red-500 hover:bg-red-50 rounded"
    >
      로그아웃
    </button>
  );
}
```

---

## 5. 소셜 로그인

### 5.1 Supabase 대시보드 설정

```
1. Supabase 대시보드 → Authentication → Providers
2. 원하는 제공자 클릭 (예: Google)
3. Enable 토글 켜기
4. Client ID와 Client Secret 입력
   - Google: console.cloud.google.com에서 생성
   - GitHub: github.com/settings/developers에서 생성
   - Kakao: developers.kakao.com에서 생성
5. Callback URL 복사해서 각 서비스에 등록:
   https://your-project.supabase.co/auth/v1/callback
```

### 5.2 Google 로그인 버튼

```tsx
'use client';

import { createClient } from '@/lib/supabase/client';

export function GoogleLoginButton() {
  const supabase = createClient();

  const handleGoogleLogin = async () => {
    const { error } = await supabase.auth.signInWithOAuth({
      provider: 'google',
      options: {
        // 📌 로그인 후 돌아올 URL
        redirectTo: `${window.location.origin}/auth/callback`,
        // 📌 추가 권한 요청 (선택)
        queryParams: {
          access_type: 'offline',  // refresh token 받기
          prompt: 'consent',       // 항상 동의 화면 표시
        },
      },
    });

    if (error) {
      console.error('Google 로그인 실패:', error.message);
    }
    // 성공하면 Google 페이지로 리다이렉트됨
  };

  return (
    <button
      onClick={handleGoogleLogin}
      className="w-full py-2 px-4 border rounded flex items-center justify-center gap-2 hover:bg-gray-50"
    >
      <svg className="w-5 h-5" viewBox="0 0 24 24">
        {/* Google 로고 SVG */}
        <path fill="#4285F4" d="M22.56 12.25c0-.78-.07-1.53-.2-2.25H12v4.26h5.92c-.26 1.37-1.04 2.53-2.21 3.31v2.77h3.57c2.08-1.92 3.28-4.74 3.28-8.09z"/>
        <path fill="#34A853" d="M12 23c2.97 0 5.46-.98 7.28-2.66l-3.57-2.77c-.98.66-2.23 1.06-3.71 1.06-2.86 0-5.29-1.93-6.16-4.53H2.18v2.84C3.99 20.53 7.7 23 12 23z"/>
        <path fill="#FBBC05" d="M5.84 14.09c-.22-.66-.35-1.36-.35-2.09s.13-1.43.35-2.09V7.07H2.18C1.43 8.55 1 10.22 1 12s.43 3.45 1.18 4.93l2.85-2.22.81-.62z"/>
        <path fill="#EA4335" d="M12 5.38c1.62 0 3.06.56 4.21 1.64l3.15-3.15C17.45 2.09 14.97 1 12 1 7.7 1 3.99 3.47 2.18 7.07l3.66 2.84c.87-2.6 3.3-4.53 6.16-4.53z"/>
      </svg>
      Google로 계속하기
    </button>
  );
}
```

### 5.3 GitHub 로그인 버튼

```tsx
'use client';

import { createClient } from '@/lib/supabase/client';

export function GitHubLoginButton() {
  const supabase = createClient();

  const handleGitHubLogin = async () => {
    await supabase.auth.signInWithOAuth({
      provider: 'github',
      options: {
        redirectTo: `${window.location.origin}/auth/callback`,
      },
    });
  };

  return (
    <button
      onClick={handleGitHubLogin}
      className="w-full py-2 px-4 bg-gray-900 text-white rounded flex items-center justify-center gap-2 hover:bg-gray-800"
    >
      <svg className="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
        <path d="M12 0C5.37 0 0 5.37 0 12c0 5.31 3.435 9.795 8.205 11.385.6.105.825-.255.825-.57 0-.285-.015-1.23-.015-2.235-3.015.555-3.795-.735-4.035-1.41-.135-.345-.72-1.41-1.23-1.695-.42-.225-1.02-.78-.015-.795.945-.015 1.62.87 1.845 1.23 1.08 1.815 2.805 1.305 3.495.99.105-.78.42-1.305.765-1.605-2.67-.3-5.46-1.335-5.46-5.925 0-1.305.465-2.385 1.23-3.225-.12-.3-.54-1.53.12-3.18 0 0 1.005-.315 3.3 1.23.96-.27 1.98-.405 3-.405s2.04.135 3 .405c2.295-1.56 3.3-1.23 3.3-1.23.66 1.65.24 2.88.12 3.18.765.84 1.23 1.905 1.23 3.225 0 4.605-2.805 5.625-5.475 5.925.435.375.81 1.095.81 2.22 0 1.605-.015 2.895-.015 3.3 0 .315.225.69.825.57A12.02 12.02 0 0024 12c0-6.63-5.37-12-12-12z"/>
      </svg>
      GitHub으로 계속하기
    </button>
  );
}
```

### 5.4 Kakao 로그인 버튼

```tsx
'use client';

import { createClient } from '@/lib/supabase/client';

export function KakaoLoginButton() {
  const supabase = createClient();

  const handleKakaoLogin = async () => {
    await supabase.auth.signInWithOAuth({
      provider: 'kakao',
      options: {
        redirectTo: `${window.location.origin}/auth/callback`,
      },
    });
  };

  return (
    <button
      onClick={handleKakaoLogin}
      className="w-full py-2 px-4 bg-yellow-400 text-black rounded flex items-center justify-center gap-2 hover:bg-yellow-500"
    >
      {/* Kakao 로고 */}
      <svg className="w-5 h-5" viewBox="0 0 24 24">
        <path fill="currentColor" d="M12 3C6.48 3 2 6.58 2 11c0 2.8 1.8 5.27 4.5 6.71-.15.56-.97 3.52-1 3.68 0 .07.03.14.09.18.04.03.08.04.12.04.07 0 .14-.03.21-.08 1.66-1.11 3.88-2.6 4.12-2.76.64.09 1.3.14 1.96.14 5.52 0 10-3.58 10-8S17.52 3 12 3z"/>
      </svg>
      카카오로 계속하기
    </button>
  );
}
```

### 5.5 로그인 페이지에 소셜 버튼 추가

```tsx
// app/(auth)/login/page.tsx
export default function LoginPage() {
  // ... 기존 이메일 로그인 코드

  return (
    <div className="max-w-md mx-auto mt-20 p-6">
      <h1 className="text-2xl font-bold mb-6">로그인</h1>

      {/* 소셜 로그인 버튼 */}
      <div className="space-y-3 mb-6">
        <GoogleLoginButton />
        <GitHubLoginButton />
        <KakaoLoginButton />
      </div>

      {/* 구분선 */}
      <div className="flex items-center gap-4 my-6">
        <div className="flex-1 h-px bg-gray-300" />
        <span className="text-sm text-gray-500">또는</span>
        <div className="flex-1 h-px bg-gray-300" />
      </div>

      {/* 이메일 로그인 폼 */}
      <form onSubmit={handleLogin}>
        {/* ... 기존 폼 코드 */}
      </form>
    </div>
  );
}
```

---

## 6. Magic Link (비밀번호 없는 로그인)

```tsx
'use client';

import { createClient } from '@/lib/supabase/client';
import { useState } from 'react';

export default function MagicLinkPage() {
  const [email, setEmail] = useState('');
  const [message, setMessage] = useState('');
  const [loading, setLoading] = useState(false);

  const supabase = createClient();

  const handleMagicLink = async (e: React.FormEvent) => {
    e.preventDefault();
    setLoading(true);
    setMessage('');

    // 📌 Magic Link 요청
    const { error } = await supabase.auth.signInWithOtp({
      email,
      options: {
        // 이메일 링크 클릭 후 이동할 URL
        emailRedirectTo: `${window.location.origin}/auth/callback`,
      },
    });

    setLoading(false);

    if (error) {
      setMessage(`에러: ${error.message}`);
      return;
    }

    setMessage('이메일을 확인해주세요! 로그인 링크를 보냈습니다.');
  };

  return (
    <div className="max-w-md mx-auto mt-20 p-6">
      <h1 className="text-2xl font-bold mb-2">Magic Link 로그인</h1>
      <p className="text-gray-600 mb-6">
        비밀번호 없이 이메일 링크로 로그인하세요
      </p>

      <form onSubmit={handleMagicLink} className="space-y-4">
        <div>
          <label className="block text-sm font-medium mb-1">이메일</label>
          <input
            type="email"
            value={email}
            onChange={(e) => setEmail(e.target.value)}
            className="w-full p-2 border rounded"
            placeholder="name@example.com"
            required
          />
        </div>

        {message && (
          <p className={`text-sm ${
            message.includes('에러') ? 'text-red-500' : 'text-green-500'
          }`}>
            {message}
          </p>
        )}

        <button
          type="submit"
          disabled={loading}
          className="w-full py-2 bg-blue-500 text-white rounded hover:bg-blue-600 disabled:bg-gray-400"
        >
          {loading ? '보내는 중...' : '로그인 링크 보내기'}
        </button>
      </form>
    </div>
  );
}
```

---

## 7. 현재 사용자 정보 가져오기

### 7.1 서버 컴포넌트에서

```tsx
// app/dashboard/page.tsx
import { createClient } from '@/lib/supabase/server';
import { redirect } from 'next/navigation';

export default async function DashboardPage() {
  const supabase = createClient();

  // 📌 현재 로그인 사용자 가져오기
  const { data: { user } } = await supabase.auth.getUser();

  // 로그인 안 되어 있으면 로그인 페이지로
  if (!user) {
    redirect('/login');
  }

  return (
    <div className="p-6">
      <h1 className="text-2xl font-bold mb-4">대시보드</h1>

      <div className="bg-gray-100 p-4 rounded">
        <p><strong>이메일:</strong> {user.email}</p>
        <p><strong>ID:</strong> {user.id}</p>
        <p><strong>가입일:</strong> {new Date(user.created_at).toLocaleDateString('ko-KR')}</p>
        <p><strong>마지막 로그인:</strong> {new Date(user.last_sign_in_at || '').toLocaleDateString('ko-KR')}</p>
      </div>
    </div>
  );
}
```

### 7.2 클라이언트 컴포넌트에서 (훅 사용)

```tsx
// hooks/useUser.ts
'use client';

import { createClient } from '@/lib/supabase/client';
import { useEffect, useState } from 'react';
import type { User } from '@supabase/supabase-js';

export function useUser() {
  const [user, setUser] = useState<User | null>(null);
  const [loading, setLoading] = useState(true);
  const supabase = createClient();

  useEffect(() => {
    // 현재 사용자 가져오기
    const getUser = async () => {
      const { data: { user } } = await supabase.auth.getUser();
      setUser(user);
      setLoading(false);
    };
    getUser();

    // 📌 인증 상태 변화 감지
    const { data: { subscription } } = supabase.auth.onAuthStateChange(
      (_event, session) => {
        setUser(session?.user ?? null);
      }
    );

    // 컴포넌트 언마운트 시 구독 해제
    return () => subscription.unsubscribe();
  }, []);

  return { user, loading };
}
```

```tsx
// 사용 예시
'use client';

import { useUser } from '@/hooks/useUser';

export function UserInfo() {
  const { user, loading } = useUser();

  if (loading) {
    return <div>로딩 중...</div>;
  }

  if (!user) {
    return <div>로그인이 필요합니다</div>;
  }

  return (
    <div>
      <p>안녕하세요, {user.email}님!</p>
    </div>
  );
}
```

---

## 8. 비밀번호 재설정

### 8.1 재설정 이메일 요청

```tsx
// app/(auth)/forgot-password/page.tsx
'use client';

import { createClient } from '@/lib/supabase/client';
import { useState } from 'react';

export default function ForgotPasswordPage() {
  const [email, setEmail] = useState('');
  const [message, setMessage] = useState('');
  const [loading, setLoading] = useState(false);

  const supabase = createClient();

  const handleResetPassword = async (e: React.FormEvent) => {
    e.preventDefault();
    setLoading(true);

    const { error } = await supabase.auth.resetPasswordForEmail(email, {
      // 비밀번호 재설정 페이지 URL
      redirectTo: `${window.location.origin}/auth/callback?next=/reset-password`,
    });

    setLoading(false);

    if (error) {
      setMessage(`에러: ${error.message}`);
      return;
    }

    setMessage('비밀번호 재설정 이메일을 보냈습니다. 이메일을 확인해주세요!');
  };

  return (
    <div className="max-w-md mx-auto mt-20 p-6">
      <h1 className="text-2xl font-bold mb-6">비밀번호 찾기</h1>

      <form onSubmit={handleResetPassword} className="space-y-4">
        <div>
          <label className="block text-sm font-medium mb-1">이메일</label>
          <input
            type="email"
            value={email}
            onChange={(e) => setEmail(e.target.value)}
            className="w-full p-2 border rounded"
            placeholder="가입하신 이메일"
            required
          />
        </div>

        {message && (
          <p className={`text-sm ${
            message.includes('에러') ? 'text-red-500' : 'text-green-500'
          }`}>
            {message}
          </p>
        )}

        <button
          type="submit"
          disabled={loading}
          className="w-full py-2 bg-blue-500 text-white rounded"
        >
          {loading ? '보내는 중...' : '재설정 이메일 보내기'}
        </button>
      </form>
    </div>
  );
}
```

### 8.2 새 비밀번호 설정

```tsx
// app/(auth)/reset-password/page.tsx
'use client';

import { createClient } from '@/lib/supabase/client';
import { useState } from 'react';
import { useRouter } from 'next/navigation';

export default function ResetPasswordPage() {
  const [password, setPassword] = useState('');
  const [confirmPassword, setConfirmPassword] = useState('');
  const [message, setMessage] = useState('');
  const [loading, setLoading] = useState(false);

  const router = useRouter();
  const supabase = createClient();

  const handleUpdatePassword = async (e: React.FormEvent) => {
    e.preventDefault();

    if (password !== confirmPassword) {
      setMessage('비밀번호가 일치하지 않습니다');
      return;
    }

    setLoading(true);

    // 📌 비밀번호 업데이트
    const { error } = await supabase.auth.updateUser({
      password,
    });

    setLoading(false);

    if (error) {
      setMessage(`에러: ${error.message}`);
      return;
    }

    setMessage('비밀번호가 변경되었습니다!');

    // 2초 후 로그인 페이지로 이동
    setTimeout(() => {
      router.push('/login');
    }, 2000);
  };

  return (
    <div className="max-w-md mx-auto mt-20 p-6">
      <h1 className="text-2xl font-bold mb-6">새 비밀번호 설정</h1>

      <form onSubmit={handleUpdatePassword} className="space-y-4">
        <div>
          <label className="block text-sm font-medium mb-1">새 비밀번호</label>
          <input
            type="password"
            value={password}
            onChange={(e) => setPassword(e.target.value)}
            className="w-full p-2 border rounded"
            placeholder="6자 이상"
            minLength={6}
            required
          />
        </div>

        <div>
          <label className="block text-sm font-medium mb-1">비밀번호 확인</label>
          <input
            type="password"
            value={confirmPassword}
            onChange={(e) => setConfirmPassword(e.target.value)}
            className="w-full p-2 border rounded"
            placeholder="비밀번호를 다시 입력"
            required
          />
        </div>

        {message && (
          <p className={`text-sm ${
            message.includes('에러') ? 'text-red-500' : 'text-green-500'
          }`}>
            {message}
          </p>
        )}

        <button
          type="submit"
          disabled={loading}
          className="w-full py-2 bg-blue-500 text-white rounded"
        >
          {loading ? '변경 중...' : '비밀번호 변경'}
        </button>
      </form>
    </div>
  );
}
```

---

## 9. 사용자 프로필 관리

### 9.1 프로필 테이블 만들기

```sql
-- Supabase SQL Editor에서 실행

-- 프로필 테이블 생성
CREATE TABLE profiles (
  id UUID REFERENCES auth.users ON DELETE CASCADE PRIMARY KEY,
  email TEXT,
  full_name TEXT,
  avatar_url TEXT,
  bio TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- RLS 활성화
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;

-- 정책: 모든 사람이 프로필 읽기 가능
CREATE POLICY "Profiles are viewable by everyone"
  ON profiles FOR SELECT
  USING (true);

-- 정책: 본인 프로필만 수정 가능
CREATE POLICY "Users can update own profile"
  ON profiles FOR UPDATE
  USING (auth.uid() = id);

-- 📌 신규 사용자 가입 시 자동으로 프로필 생성하는 트리거
CREATE OR REPLACE FUNCTION public.handle_new_user()
RETURNS TRIGGER AS $$
BEGIN
  INSERT INTO public.profiles (id, email, full_name, avatar_url)
  VALUES (
    NEW.id,
    NEW.email,
    NEW.raw_user_meta_data->>'full_name',
    NEW.raw_user_meta_data->>'avatar_url'
  );
  RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

-- 트리거 연결
CREATE TRIGGER on_auth_user_created
  AFTER INSERT ON auth.users
  FOR EACH ROW EXECUTE FUNCTION public.handle_new_user();
```

### 9.2 프로필 수정 페이지

```tsx
// app/profile/page.tsx
'use client';

import { createClient } from '@/lib/supabase/client';
import { useEffect, useState } from 'react';
import { useUser } from '@/hooks/useUser';

export default function ProfilePage() {
  const { user, loading: userLoading } = useUser();
  const [fullName, setFullName] = useState('');
  const [bio, setBio] = useState('');
  const [loading, setLoading] = useState(false);
  const [message, setMessage] = useState('');

  const supabase = createClient();

  // 프로필 정보 로드
  useEffect(() => {
    if (user) {
      const loadProfile = async () => {
        const { data } = await supabase
          .from('profiles')
          .select('*')
          .eq('id', user.id)
          .single();

        if (data) {
          setFullName(data.full_name || '');
          setBio(data.bio || '');
        }
      };
      loadProfile();
    }
  }, [user]);

  const handleUpdateProfile = async (e: React.FormEvent) => {
    e.preventDefault();
    if (!user) return;

    setLoading(true);

    const { error } = await supabase
      .from('profiles')
      .update({
        full_name: fullName,
        bio,
        updated_at: new Date().toISOString(),
      })
      .eq('id', user.id);

    setLoading(false);

    if (error) {
      setMessage(`에러: ${error.message}`);
      return;
    }

    setMessage('프로필이 업데이트되었습니다!');
  };

  if (userLoading) {
    return <div className="p-6">로딩 중...</div>;
  }

  if (!user) {
    return <div className="p-6">로그인이 필요합니다</div>;
  }

  return (
    <div className="max-w-md mx-auto mt-20 p-6">
      <h1 className="text-2xl font-bold mb-6">프로필 수정</h1>

      <form onSubmit={handleUpdateProfile} className="space-y-4">
        <div>
          <label className="block text-sm font-medium mb-1">이메일</label>
          <input
            type="email"
            value={user.email || ''}
            className="w-full p-2 border rounded bg-gray-100"
            disabled
          />
          <p className="text-xs text-gray-500 mt-1">이메일은 변경할 수 없습니다</p>
        </div>

        <div>
          <label className="block text-sm font-medium mb-1">이름</label>
          <input
            type="text"
            value={fullName}
            onChange={(e) => setFullName(e.target.value)}
            className="w-full p-2 border rounded"
            placeholder="홍길동"
          />
        </div>

        <div>
          <label className="block text-sm font-medium mb-1">자기소개</label>
          <textarea
            value={bio}
            onChange={(e) => setBio(e.target.value)}
            className="w-full p-2 border rounded"
            rows={3}
            placeholder="간단한 자기소개를 적어주세요"
          />
        </div>

        {message && (
          <p className={`text-sm ${
            message.includes('에러') ? 'text-red-500' : 'text-green-500'
          }`}>
            {message}
          </p>
        )}

        <button
          type="submit"
          disabled={loading}
          className="w-full py-2 bg-blue-500 text-white rounded"
        >
          {loading ? '저장 중...' : '저장'}
        </button>
      </form>
    </div>
  );
}
```

---

## 10. 자주 하는 실수와 해결

### ❌ 실수 1: 미들웨어에서 getSession() 사용

```typescript
// ❌ 잘못된 예
const { data: { session } } = await supabase.auth.getSession();

// ✅ 올바른 예 (미들웨어에서는 getUser 사용)
const { data: { user } } = await supabase.auth.getUser();

// 이유: getSession은 쿠키만 확인, getUser는 실제로 토큰 검증
```

### ❌ 실수 2: Auth Callback 라우트 누락

```
// 소셜 로그인 후 에러 발생!
"Error: Auth callback not configured"

// 📌 해결: app/auth/callback/route.ts 파일 생성
```

### ❌ 실수 3: 리다이렉트 URL 불일치

```
// 에러: "Redirect URL is not allowed"

// 📌 원인: Supabase 대시보드에 URL 미등록
// 📌 해결:
// 1. Supabase 대시보드 → Authentication → URL Configuration
// 2. Site URL: http://localhost:3000
// 3. Redirect URLs에 추가:
//    - http://localhost:3000/**
//    - https://your-domain.com/**
```

### ❌ 실수 4: 환경 변수 이름 오타

```typescript
// ❌ 잘못된 예
SUPABASE_URL=...  // NEXT_PUBLIC_ 없음

// ✅ 올바른 예
NEXT_PUBLIC_SUPABASE_URL=...

// 클라이언트에서 사용하려면 NEXT_PUBLIC_ 필수!
```

### ❌ 실수 5: router.refresh() 누락

```tsx
// ❌ 문제: 로그인 후에도 헤더가 안 바뀜
const handleLogin = async () => {
  await supabase.auth.signInWithPassword({ email, password });
  router.push('/dashboard');  // 이것만 하면 서버 컴포넌트가 갱신 안 됨
};

// ✅ 해결: refresh() 추가
const handleLogin = async () => {
  await supabase.auth.signInWithPassword({ email, password });
  router.push('/dashboard');
  router.refresh();  // 서버 컴포넌트 새로고침!
};
```

---

## 참고 자료

- [Supabase Auth 공식 문서](https://supabase.com/docs/guides/auth)
- [Supabase + Next.js Auth 가이드](https://supabase.com/docs/guides/auth/server-side/nextjs)
- [Supabase OAuth 설정](https://supabase.com/docs/guides/auth/social-login)
- [카카오 로그인 설정](https://supabase.com/docs/guides/auth/social-login/auth-kakao)
