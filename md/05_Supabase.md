# Supabase (PostgreSQL) 가이드

## 1. 개요

Supabase는 오픈소스 Firebase 대안으로, PostgreSQL 데이터베이스를 기반으로 합니다. 인증, 실시간 구독, 스토리지, Edge Functions 등을 제공합니다.

### 주요 특징
- **PostgreSQL**: 강력한 관계형 데이터베이스
- **실시간 구독**: 데이터 변경 실시간 감지
- **Row Level Security (RLS)**: 행 단위 보안 정책
- **자동 생성 API**: REST 및 GraphQL API 자동 생성
- **Edge Functions**: 서버리스 함수
- **Storage**: 파일 저장소

---

## 2. 프로젝트 설정

### 2.1 Supabase 프로젝트 생성

1. [supabase.com](https://supabase.com) 에서 계정 생성
2. "New Project" 클릭
3. 프로젝트 이름, 데이터베이스 비밀번호, 리전 설정
4. 프로젝트 생성 완료 후 API 키 확인

### 2.2 Next.js에 설치

```bash
npm install @supabase/supabase-js
```

### 2.3 환경 변수 설정

```bash
# .env.local
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key  # 서버에서만 사용
```

### 2.4 Supabase 클라이언트 생성

```typescript
// lib/supabase/client.ts (클라이언트 사이드)
import { createBrowserClient } from '@supabase/ssr';

export function createClient() {
  return createBrowserClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
  );
}
```

```typescript
// lib/supabase/server.ts (서버 사이드)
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

---

## 3. 데이터베이스 스키마

### 3.1 테이블 생성 (SQL)

```sql
-- Supabase SQL Editor에서 실행

-- 사용자 프로필 테이블
CREATE TABLE profiles (
  id UUID REFERENCES auth.users ON DELETE CASCADE PRIMARY KEY,
  username TEXT UNIQUE NOT NULL,
  full_name TEXT,
  avatar_url TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- 게시글 테이블
CREATE TABLE posts (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES auth.users ON DELETE CASCADE NOT NULL,
  title TEXT NOT NULL,
  content TEXT,
  published BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- 댓글 테이블
CREATE TABLE comments (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  post_id UUID REFERENCES posts ON DELETE CASCADE NOT NULL,
  user_id UUID REFERENCES auth.users ON DELETE CASCADE NOT NULL,
  content TEXT NOT NULL,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- 인덱스 생성
CREATE INDEX posts_user_id_idx ON posts(user_id);
CREATE INDEX comments_post_id_idx ON comments(post_id);
```

### 3.2 Row Level Security (RLS)

```sql
-- RLS 활성화
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE posts ENABLE ROW LEVEL SECURITY;
ALTER TABLE comments ENABLE ROW LEVEL SECURITY;

-- profiles 정책
-- 모든 사용자가 프로필 조회 가능
CREATE POLICY "Profiles are viewable by everyone"
  ON profiles FOR SELECT
  USING (true);

-- 본인 프로필만 수정 가능
CREATE POLICY "Users can update own profile"
  ON profiles FOR UPDATE
  USING (auth.uid() = id);

-- posts 정책
-- 공개된 게시글은 모두 조회 가능
CREATE POLICY "Published posts are viewable by everyone"
  ON posts FOR SELECT
  USING (published = true);

-- 본인 게시글 전체 접근
CREATE POLICY "Users can manage own posts"
  ON posts FOR ALL
  USING (auth.uid() = user_id);

-- 인증된 사용자만 게시글 생성
CREATE POLICY "Authenticated users can create posts"
  ON posts FOR INSERT
  WITH CHECK (auth.uid() = user_id);
```

---

## 4. 데이터 CRUD 작업

### 4.1 데이터 조회 (SELECT)

```typescript
import { createClient } from '@/lib/supabase/client';

const supabase = createClient();

// 기본 조회
const { data, error } = await supabase
  .from('posts')
  .select('*');

// 특정 컬럼만 조회
const { data } = await supabase
  .from('posts')
  .select('id, title, created_at');

// 조건 조회
const { data } = await supabase
  .from('posts')
  .select('*')
  .eq('published', true)  // WHERE published = true
  .order('created_at', { ascending: false })
  .limit(10);

// 관계 데이터 조회 (JOIN)
const { data } = await supabase
  .from('posts')
  .select(`
    *,
    profiles:user_id (username, avatar_url),
    comments (id, content, user_id)
  `);

// 단일 행 조회
const { data } = await supabase
  .from('posts')
  .select('*')
  .eq('id', postId)
  .single();

// 필터 연산자들
const { data } = await supabase
  .from('posts')
  .select('*')
  .neq('status', 'draft')           // !=
  .gt('views', 100)                  // >
  .gte('views', 100)                 // >=
  .lt('views', 1000)                 // <
  .lte('views', 1000)                // <=
  .like('title', '%Next.js%')        // LIKE
  .ilike('title', '%next.js%')       // ILIKE (대소문자 무시)
  .in('category', ['tech', 'news'])  // IN
  .is('deleted_at', null)            // IS NULL
  .contains('tags', ['react'])       // 배열 포함
  .range('price', 10, 100);          // BETWEEN
```

### 4.2 데이터 생성 (INSERT)

```typescript
// 단일 행 생성
const { data, error } = await supabase
  .from('posts')
  .insert({
    user_id: userId,
    title: '새 게시글',
    content: '내용입니다.',
    published: false,
  })
  .select()  // 생성된 데이터 반환
  .single();

// 여러 행 생성
const { data, error } = await supabase
  .from('posts')
  .insert([
    { user_id: userId, title: '게시글 1', content: '내용 1' },
    { user_id: userId, title: '게시글 2', content: '내용 2' },
  ])
  .select();
```

### 4.3 데이터 수정 (UPDATE)

```typescript
// 조건에 맞는 행 수정
const { data, error } = await supabase
  .from('posts')
  .update({
    title: '수정된 제목',
    updated_at: new Date().toISOString(),
  })
  .eq('id', postId)
  .select()
  .single();

// 여러 행 수정
const { data, error } = await supabase
  .from('posts')
  .update({ published: true })
  .eq('user_id', userId)
  .eq('published', false);
```

### 4.4 데이터 삭제 (DELETE)

```typescript
// 조건에 맞는 행 삭제
const { error } = await supabase
  .from('posts')
  .delete()
  .eq('id', postId);

// Soft delete (권장)
const { error } = await supabase
  .from('posts')
  .update({ deleted_at: new Date().toISOString() })
  .eq('id', postId);
```

### 4.5 Upsert (있으면 수정, 없으면 생성)

```typescript
const { data, error } = await supabase
  .from('profiles')
  .upsert({
    id: userId,
    username: 'newusername',
    full_name: '홍길동',
  })
  .select()
  .single();
```

---

## 5. 실시간 구독

```typescript
'use client';

import { useEffect, useState } from 'react';
import { createClient } from '@/lib/supabase/client';

export function RealtimePosts() {
  const [posts, setPosts] = useState([]);
  const supabase = createClient();

  useEffect(() => {
    // 초기 데이터 로드
    const fetchPosts = async () => {
      const { data } = await supabase
        .from('posts')
        .select('*')
        .order('created_at', { ascending: false });
      setPosts(data || []);
    };
    fetchPosts();

    // 실시간 구독
    const channel = supabase
      .channel('posts-channel')
      .on(
        'postgres_changes',
        {
          event: '*',  // INSERT, UPDATE, DELETE
          schema: 'public',
          table: 'posts',
        },
        (payload) => {
          console.log('Change received:', payload);

          if (payload.eventType === 'INSERT') {
            setPosts((prev) => [payload.new, ...prev]);
          }
          if (payload.eventType === 'UPDATE') {
            setPosts((prev) =>
              prev.map((post) =>
                post.id === payload.new.id ? payload.new : post
              )
            );
          }
          if (payload.eventType === 'DELETE') {
            setPosts((prev) =>
              prev.filter((post) => post.id !== payload.old.id)
            );
          }
        }
      )
      .subscribe();

    // 정리
    return () => {
      supabase.removeChannel(channel);
    };
  }, []);

  return (
    <ul>
      {posts.map((post) => (
        <li key={post.id}>{post.title}</li>
      ))}
    </ul>
  );
}
```

---

## 6. 서버 컴포넌트에서 사용

```typescript
// app/posts/page.tsx
import { createClient } from '@/lib/supabase/server';

export default async function PostsPage() {
  const supabase = createClient();

  const { data: posts, error } = await supabase
    .from('posts')
    .select(`
      *,
      profiles:user_id (username)
    `)
    .eq('published', true)
    .order('created_at', { ascending: false });

  if (error) {
    return <div>Error: {error.message}</div>;
  }

  return (
    <div>
      {posts?.map((post) => (
        <article key={post.id}>
          <h2>{post.title}</h2>
          <p>작성자: {post.profiles?.username}</p>
        </article>
      ))}
    </div>
  );
}
```

---

## 7. Server Actions와 함께 사용

```typescript
// app/actions/posts.ts
'use server';

import { createClient } from '@/lib/supabase/server';
import { revalidatePath } from 'next/cache';

export async function createPost(formData: FormData) {
  const supabase = createClient();

  const { data: { user } } = await supabase.auth.getUser();
  if (!user) throw new Error('Unauthorized');

  const title = formData.get('title') as string;
  const content = formData.get('content') as string;

  const { data, error } = await supabase
    .from('posts')
    .insert({
      user_id: user.id,
      title,
      content,
    })
    .select()
    .single();

  if (error) throw error;

  revalidatePath('/posts');
  return data;
}

export async function deletePost(postId: string) {
  const supabase = createClient();

  const { error } = await supabase
    .from('posts')
    .delete()
    .eq('id', postId);

  if (error) throw error;

  revalidatePath('/posts');
}
```

---

## 8. TypeScript 타입 생성

```bash
# Supabase CLI 설치
npm install supabase --save-dev

# 로그인
npx supabase login

# 타입 생성
npx supabase gen types typescript --project-id your-project-id > src/types/database.ts
```

```typescript
// types/database.ts (자동 생성됨)
export type Database = {
  public: {
    Tables: {
      posts: {
        Row: {
          id: string;
          user_id: string;
          title: string;
          content: string | null;
          published: boolean;
          created_at: string;
          updated_at: string;
        };
        Insert: {
          id?: string;
          user_id: string;
          title: string;
          content?: string | null;
          published?: boolean;
          created_at?: string;
          updated_at?: string;
        };
        Update: {
          id?: string;
          user_id?: string;
          title?: string;
          content?: string | null;
          published?: boolean;
          created_at?: string;
          updated_at?: string;
        };
      };
      // ... 다른 테이블들
    };
  };
};
```

```typescript
// 타입 적용
import { createClient } from '@supabase/supabase-js';
import { Database } from '@/types/database';

const supabase = createClient<Database>(url, key);

// 이제 자동완성과 타입 검사가 동작함
const { data } = await supabase
  .from('posts')  // 테이블 이름 자동완성
  .select('*');   // data는 Post[] 타입
```

---

## 9. Storage (파일 업로드)

### 9.1 버킷 생성

```sql
-- SQL Editor에서 스토리지 버킷 생성
INSERT INTO storage.buckets (id, name, public)
VALUES ('avatars', 'avatars', true);

-- 스토리지 정책
CREATE POLICY "Avatar images are publicly accessible"
  ON storage.objects FOR SELECT
  USING (bucket_id = 'avatars');

CREATE POLICY "Users can upload their own avatar"
  ON storage.objects FOR INSERT
  WITH CHECK (
    bucket_id = 'avatars' AND
    auth.uid()::text = (storage.foldername(name))[1]
  );
```

### 9.2 파일 업로드

```typescript
const supabase = createClient();

// 파일 업로드
async function uploadAvatar(file: File, userId: string) {
  const fileExt = file.name.split('.').pop();
  const fileName = `${userId}/avatar.${fileExt}`;

  const { data, error } = await supabase.storage
    .from('avatars')
    .upload(fileName, file, {
      upsert: true,  // 덮어쓰기
    });

  if (error) throw error;

  // 공개 URL 가져오기
  const { data: { publicUrl } } = supabase.storage
    .from('avatars')
    .getPublicUrl(fileName);

  return publicUrl;
}

// 파일 삭제
async function deleteAvatar(userId: string) {
  const { error } = await supabase.storage
    .from('avatars')
    .remove([`${userId}/avatar.png`]);

  if (error) throw error;
}

// 파일 목록 조회
async function listFiles(folder: string) {
  const { data, error } = await supabase.storage
    .from('avatars')
    .list(folder);

  return data;
}
```

---

## 10. Edge Functions

```typescript
// supabase/functions/hello/index.ts
import { serve } from 'https://deno.land/std@0.168.0/http/server.ts';

serve(async (req) => {
  const { name } = await req.json();

  return new Response(
    JSON.stringify({ message: `Hello ${name}!` }),
    { headers: { 'Content-Type': 'application/json' } }
  );
});
```

```bash
# 함수 배포
npx supabase functions deploy hello

# 함수 호출
const { data, error } = await supabase.functions.invoke('hello', {
  body: { name: 'World' },
});
```

---

## 11. 자주 사용하는 패턴

### 11.1 페이지네이션

```typescript
async function getPaginatedPosts(page: number, pageSize: number = 10) {
  const from = (page - 1) * pageSize;
  const to = from + pageSize - 1;

  const { data, error, count } = await supabase
    .from('posts')
    .select('*', { count: 'exact' })
    .range(from, to)
    .order('created_at', { ascending: false });

  return {
    posts: data,
    totalCount: count,
    totalPages: Math.ceil((count || 0) / pageSize),
  };
}
```

### 11.2 전문 검색

```typescript
// 전문 검색 컬럼 추가 (SQL)
ALTER TABLE posts ADD COLUMN fts tsvector
  GENERATED ALWAYS AS (to_tsvector('korean', coalesce(title, '') || ' ' || coalesce(content, ''))) STORED;

CREATE INDEX posts_fts ON posts USING GIN (fts);

// 검색
const { data } = await supabase
  .from('posts')
  .select('*')
  .textSearch('fts', 'Next.js React');
```

---

## 참고 자료

- [Supabase 공식 문서](https://supabase.com/docs)
- [Supabase JavaScript 클라이언트](https://supabase.com/docs/reference/javascript/introduction)
- [Supabase Next.js 가이드](https://supabase.com/docs/guides/getting-started/quickstarts/nextjs)
- [PostgreSQL 문서](https://www.postgresql.org/docs/)
