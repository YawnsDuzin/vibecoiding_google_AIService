# Supabase Auth 가이드

## 1. 개요

Supabase Auth는 이메일/비밀번호, 소셜 로그인, Magic Link 등 다양한 인증 방식을 제공하는 인증 시스템입니다.

### 주요 특징
- **다양한 인증 방식**: 이메일, OAuth, Magic Link, Phone
- **JWT 기반**: 안전한 토큰 기반 인증
- **Row Level Security**: 데이터베이스 레벨 권한 관리
- **세션 관리**: 자동 토큰 갱신

---

## 2. Next.js 설정

### 2.1 패키지 설치

```bash
npm install @supabase/supabase-js @supabase/ssr
```

### 2.2 미들웨어 설정

```typescript
// middleware.ts
import { createServerClient } from '@supabase/ssr';
import { NextResponse, type NextRequest } from 'next/server';

export async function middleware(request: NextRequest) {
  let supabaseResponse = NextResponse.next({
    request,
  });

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

  // 세션 갱신
  const { data: { user } } = await supabase.auth.getUser();

  // 보호된 경로 체크
  if (!user && request.nextUrl.pathname.startsWith('/dashboard')) {
    const url = request.nextUrl.clone();
    url.pathname = '/login';
    return NextResponse.redirect(url);
  }

  return supabaseResponse;
}

export const config = {
  matcher: [
    '/((?!_next/static|_next/image|favicon.ico|.*\\.(?:svg|png|jpg|jpeg|gif|webp)$).*)',
  ],
};
```

### 2.3 Auth Callback 설정

```typescript
// app/auth/callback/route.ts
import { createClient } from '@/lib/supabase/server';
import { NextResponse } from 'next/server';

export async function GET(request: Request) {
  const { searchParams, origin } = new URL(request.url);
  const code = searchParams.get('code');
  const next = searchParams.get('next') ?? '/';

  if (code) {
    const supabase = createClient();
    const { error } = await supabase.auth.exchangeCodeForSession(code);
    if (!error) {
      return NextResponse.redirect(`${origin}${next}`);
    }
  }

  return NextResponse.redirect(`${origin}/auth/auth-code-error`);
}
```

---

## 3. 이메일/비밀번호 인증

### 3.1 회원가입

```typescript
'use client';

import { createClient } from '@/lib/supabase/client';
import { useState } from 'react';

export default function SignUpForm() {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [message, setMessage] = useState('');
  const supabase = createClient();

  const handleSignUp = async (e: React.FormEvent) => {
    e.preventDefault();

    const { data, error } = await supabase.auth.signUp({
      email,
      password,
      options: {
        emailRedirectTo: `${location.origin}/auth/callback`,
        data: {
          // 추가 사용자 메타데이터
          full_name: '홍길동',
        },
      },
    });

    if (error) {
      setMessage(error.message);
    } else {
      setMessage('확인 이메일을 확인해주세요!');
    }
  };

  return (
    <form onSubmit={handleSignUp}>
      <input
        type="email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
        placeholder="이메일"
        required
      />
      <input
        type="password"
        value={password}
        onChange={(e) => setPassword(e.target.value)}
        placeholder="비밀번호 (6자 이상)"
        minLength={6}
        required
      />
      <button type="submit">회원가입</button>
      {message && <p>{message}</p>}
    </form>
  );
}
```

### 3.2 로그인

```typescript
'use client';

import { createClient } from '@/lib/supabase/client';
import { useRouter } from 'next/navigation';
import { useState } from 'react';

export default function LoginForm() {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [error, setError] = useState('');
  const router = useRouter();
  const supabase = createClient();

  const handleLogin = async (e: React.FormEvent) => {
    e.preventDefault();

    const { error } = await supabase.auth.signInWithPassword({
      email,
      password,
    });

    if (error) {
      setError(error.message);
    } else {
      router.push('/dashboard');
      router.refresh();
    }
  };

  return (
    <form onSubmit={handleLogin}>
      <input
        type="email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
        placeholder="이메일"
        required
      />
      <input
        type="password"
        value={password}
        onChange={(e) => setPassword(e.target.value)}
        placeholder="비밀번호"
        required
      />
      <button type="submit">로그인</button>
      {error && <p className="text-red-500">{error}</p>}
    </form>
  );
}
```

### 3.3 로그아웃

```typescript
'use client';

import { createClient } from '@/lib/supabase/client';
import { useRouter } from 'next/navigation';

export default function LogoutButton() {
  const router = useRouter();
  const supabase = createClient();

  const handleLogout = async () => {
    await supabase.auth.signOut();
    router.push('/');
    router.refresh();
  };

  return <button onClick={handleLogout}>로그아웃</button>;
}
```

---

## 4. OAuth 소셜 로그인

### 4.1 Supabase 대시보드 설정

1. Authentication > Providers에서 원하는 OAuth 제공자 활성화
2. 각 제공자의 Client ID, Client Secret 입력
3. Callback URL 설정: `https://your-project.supabase.co/auth/v1/callback`

### 4.2 Google 로그인

```typescript
'use client';

import { createClient } from '@/lib/supabase/client';

export default function GoogleLoginButton() {
  const supabase = createClient();

  const handleGoogleLogin = async () => {
    await supabase.auth.signInWithOAuth({
      provider: 'google',
      options: {
        redirectTo: `${location.origin}/auth/callback`,
        queryParams: {
          access_type: 'offline',
          prompt: 'consent',
        },
      },
    });
  };

  return (
    <button onClick={handleGoogleLogin}>
      Google로 로그인
    </button>
  );
}
```

### 4.3 GitHub 로그인

```typescript
const handleGitHubLogin = async () => {
  await supabase.auth.signInWithOAuth({
    provider: 'github',
    options: {
      redirectTo: `${location.origin}/auth/callback`,
    },
  });
};
```

### 4.4 Kakao 로그인

```typescript
const handleKakaoLogin = async () => {
  await supabase.auth.signInWithOAuth({
    provider: 'kakao',
    options: {
      redirectTo: `${location.origin}/auth/callback`,
    },
  });
};
```

---

## 5. Magic Link (비밀번호 없는 로그인)

```typescript
'use client';

import { createClient } from '@/lib/supabase/client';
import { useState } from 'react';

export default function MagicLinkForm() {
  const [email, setEmail] = useState('');
  const [message, setMessage] = useState('');
  const supabase = createClient();

  const handleMagicLink = async (e: React.FormEvent) => {
    e.preventDefault();

    const { error } = await supabase.auth.signInWithOtp({
      email,
      options: {
        emailRedirectTo: `${location.origin}/auth/callback`,
      },
    });

    if (error) {
      setMessage(error.message);
    } else {
      setMessage('이메일에서 로그인 링크를 확인하세요!');
    }
  };

  return (
    <form onSubmit={handleMagicLink}>
      <input
        type="email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
        placeholder="이메일"
        required
      />
      <button type="submit">Magic Link 보내기</button>
      {message && <p>{message}</p>}
    </form>
  );
}
```

---

## 6. 세션 및 사용자 정보

### 6.1 클라이언트에서 사용자 정보 가져오기

```typescript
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

    // 인증 상태 변화 감지
    const { data: { subscription } } = supabase.auth.onAuthStateChange(
      (_event, session) => {
        setUser(session?.user ?? null);
      }
    );

    return () => subscription.unsubscribe();
  }, []);

  return { user, loading };
}
```

### 6.2 서버에서 사용자 정보 가져오기

```typescript
// app/dashboard/page.tsx
import { createClient } from '@/lib/supabase/server';
import { redirect } from 'next/navigation';

export default async function DashboardPage() {
  const supabase = createClient();

  const { data: { user } } = await supabase.auth.getUser();

  if (!user) {
    redirect('/login');
  }

  return (
    <div>
      <h1>대시보드</h1>
      <p>안녕하세요, {user.email}님!</p>
      <p>User ID: {user.id}</p>
    </div>
  );
}
```

### 6.3 인증 상태 변화 이벤트

```typescript
useEffect(() => {
  const { data: { subscription } } = supabase.auth.onAuthStateChange(
    (event, session) => {
      console.log(event, session);

      switch (event) {
        case 'SIGNED_IN':
          console.log('로그인됨');
          break;
        case 'SIGNED_OUT':
          console.log('로그아웃됨');
          break;
        case 'TOKEN_REFRESHED':
          console.log('토큰 갱신됨');
          break;
        case 'USER_UPDATED':
          console.log('사용자 정보 업데이트됨');
          break;
        case 'PASSWORD_RECOVERY':
          console.log('비밀번호 복구');
          break;
      }
    }
  );

  return () => subscription.unsubscribe();
}, []);
```

---

## 7. 비밀번호 관리

### 7.1 비밀번호 재설정 요청

```typescript
const handleResetPassword = async (email: string) => {
  const { error } = await supabase.auth.resetPasswordForEmail(email, {
    redirectTo: `${location.origin}/auth/update-password`,
  });

  if (error) {
    console.error(error.message);
  } else {
    console.log('비밀번호 재설정 이메일이 발송되었습니다.');
  }
};
```

### 7.2 비밀번호 업데이트

```typescript
// app/auth/update-password/page.tsx
'use client';

import { createClient } from '@/lib/supabase/client';
import { useState } from 'react';
import { useRouter } from 'next/navigation';

export default function UpdatePasswordPage() {
  const [password, setPassword] = useState('');
  const [message, setMessage] = useState('');
  const router = useRouter();
  const supabase = createClient();

  const handleUpdatePassword = async (e: React.FormEvent) => {
    e.preventDefault();

    const { error } = await supabase.auth.updateUser({
      password,
    });

    if (error) {
      setMessage(error.message);
    } else {
      setMessage('비밀번호가 변경되었습니다.');
      router.push('/login');
    }
  };

  return (
    <form onSubmit={handleUpdatePassword}>
      <input
        type="password"
        value={password}
        onChange={(e) => setPassword(e.target.value)}
        placeholder="새 비밀번호"
        minLength={6}
        required
      />
      <button type="submit">비밀번호 변경</button>
      {message && <p>{message}</p>}
    </form>
  );
}
```

---

## 8. 사용자 프로필 관리

### 8.1 프로필 테이블 및 트리거

```sql
-- 프로필 테이블
CREATE TABLE public.profiles (
  id UUID REFERENCES auth.users ON DELETE CASCADE PRIMARY KEY,
  email TEXT,
  full_name TEXT,
  avatar_url TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- RLS 활성화
ALTER TABLE public.profiles ENABLE ROW LEVEL SECURITY;

-- 정책
CREATE POLICY "Public profiles are viewable by everyone"
  ON profiles FOR SELECT
  USING (true);

CREATE POLICY "Users can update own profile"
  ON profiles FOR UPDATE
  USING (auth.uid() = id);

-- 신규 사용자 프로필 자동 생성 트리거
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

CREATE TRIGGER on_auth_user_created
  AFTER INSERT ON auth.users
  FOR EACH ROW EXECUTE FUNCTION public.handle_new_user();
```

### 8.2 프로필 업데이트

```typescript
'use client';

import { createClient } from '@/lib/supabase/client';
import { useState } from 'react';

export default function ProfileForm({ profile }) {
  const [fullName, setFullName] = useState(profile?.full_name || '');
  const supabase = createClient();

  const handleUpdateProfile = async (e: React.FormEvent) => {
    e.preventDefault();

    const { data: { user } } = await supabase.auth.getUser();
    if (!user) return;

    // 프로필 테이블 업데이트
    const { error: profileError } = await supabase
      .from('profiles')
      .update({
        full_name: fullName,
        updated_at: new Date().toISOString(),
      })
      .eq('id', user.id);

    // 메타데이터 업데이트
    const { error: userError } = await supabase.auth.updateUser({
      data: { full_name: fullName },
    });

    if (profileError || userError) {
      console.error(profileError || userError);
    } else {
      alert('프로필이 업데이트되었습니다.');
    }
  };

  return (
    <form onSubmit={handleUpdateProfile}>
      <input
        type="text"
        value={fullName}
        onChange={(e) => setFullName(e.target.value)}
        placeholder="이름"
      />
      <button type="submit">저장</button>
    </form>
  );
}
```

---

## 9. 보호된 라우트

### 9.1 서버 컴포넌트에서

```typescript
// app/dashboard/layout.tsx
import { createClient } from '@/lib/supabase/server';
import { redirect } from 'next/navigation';

export default async function DashboardLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  const supabase = createClient();
  const { data: { user } } = await supabase.auth.getUser();

  if (!user) {
    redirect('/login');
  }

  return <>{children}</>;
}
```

### 9.2 클라이언트 컴포넌트에서

```typescript
'use client';

import { useUser } from '@/hooks/useUser';
import { useRouter } from 'next/navigation';
import { useEffect } from 'react';

export function ProtectedRoute({ children }: { children: React.ReactNode }) {
  const { user, loading } = useUser();
  const router = useRouter();

  useEffect(() => {
    if (!loading && !user) {
      router.push('/login');
    }
  }, [user, loading, router]);

  if (loading) {
    return <div>로딩 중...</div>;
  }

  if (!user) {
    return null;
  }

  return <>{children}</>;
}
```

---

## 10. Server Actions와 인증

```typescript
// app/actions/auth.ts
'use server';

import { createClient } from '@/lib/supabase/server';
import { revalidatePath } from 'next/cache';
import { redirect } from 'next/navigation';

export async function signIn(formData: FormData) {
  const supabase = createClient();

  const email = formData.get('email') as string;
  const password = formData.get('password') as string;

  const { error } = await supabase.auth.signInWithPassword({
    email,
    password,
  });

  if (error) {
    return { error: error.message };
  }

  revalidatePath('/', 'layout');
  redirect('/dashboard');
}

export async function signUp(formData: FormData) {
  const supabase = createClient();

  const email = formData.get('email') as string;
  const password = formData.get('password') as string;

  const { error } = await supabase.auth.signUp({
    email,
    password,
  });

  if (error) {
    return { error: error.message };
  }

  revalidatePath('/', 'layout');
  return { message: '확인 이메일을 확인해주세요!' };
}

export async function signOut() {
  const supabase = createClient();
  await supabase.auth.signOut();
  revalidatePath('/', 'layout');
  redirect('/');
}
```

```tsx
// 폼에서 사용
<form action={signIn}>
  <input name="email" type="email" required />
  <input name="password" type="password" required />
  <button type="submit">로그인</button>
</form>
```

---

## 11. 이메일 템플릿 커스터마이징

Supabase 대시보드 > Authentication > Email Templates에서 수정:

- Confirm signup: 회원가입 확인
- Reset password: 비밀번호 재설정
- Magic link: 매직 링크 로그인
- Change email: 이메일 변경

```html
<!-- 예시: Confirm signup -->
<h2>회원가입을 확인해주세요</h2>
<p>아래 버튼을 클릭하여 회원가입을 완료하세요:</p>
<a href="{{ .ConfirmationURL }}">이메일 확인</a>
```

---

## 참고 자료

- [Supabase Auth 문서](https://supabase.com/docs/guides/auth)
- [Supabase Auth Helpers (Next.js)](https://supabase.com/docs/guides/auth/server-side/nextjs)
- [Supabase OAuth 설정](https://supabase.com/docs/guides/auth/social-login)
