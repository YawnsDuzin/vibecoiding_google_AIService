# Supabase (PostgreSQL) 가이드

## 📌 이 문서를 읽기 전에 알아야 할 것

- **JavaScript/TypeScript 기초**: 비동기 처리 (async/await)
- **Next.js 기초**: App Router, 서버/클라이언트 컴포넌트 개념
- **데이터베이스 기초 용어**: 테이블, 행(row), 컬럼(column)

---

## 1. 쉬운 비유로 이해하기

### Supabase는 "백엔드 자판기"

```
전통적인 백엔드 개발:
1. 서버 컴퓨터 준비 💻
2. 데이터베이스 설치 📦
3. API 코드 작성 ⌨️
4. 보안 설정 🔒
5. 배포 및 관리 🚀
→ 몇 주가 걸릴 수 있음!

Supabase 사용:
1. 회원가입 ✓
2. 프로젝트 생성 ✓
3. 바로 사용 🎉
→ 5분이면 충분!
```

### 엑셀처럼 이해하기

```
엑셀 시트               =  Supabase 테이블
├── 시트 이름           =  테이블 이름 (users, posts 등)
├── 열 (A, B, C...)    =  컬럼 (id, name, email...)
├── 행 (1, 2, 3...)    =  각 데이터 (레코드)
└── 셀 내용            =  실제 값

엑셀에서 데이터 찾기:
"B열에서 '홍길동' 찾기" → VLOOKUP

Supabase에서:
"name 컬럼에서 '홍길동' 찾기" → .eq('name', '홍길동')
```

---

## 2. 왜 Supabase를 사용하나요?

| 비교 항목 | 직접 구축 | Firebase | Supabase |
|----------|---------|----------|----------|
| 데이터베이스 | MySQL/PostgreSQL | NoSQL (문서형) | **PostgreSQL (관계형)** |
| 학습 난이도 | 높음 | 중간 | **낮음** |
| 데이터 관계 | 직접 설계 | 복잡함 | **SQL로 쉽게** |
| 무료 사용량 | 서버 비용 | 제한적 | **넉넉함** |
| 실시간 기능 | 직접 구현 | 있음 | **있음** |
| 오픈소스 | - | ❌ | **✅** |

### 📌 핵심 기능

```
Supabase가 제공하는 것들:
├── 📊 Database: PostgreSQL 데이터베이스
├── 🔐 Auth: 로그인/회원가입 (별도 문서)
├── 📁 Storage: 파일 저장소 (이미지, 동영상 등)
├── ⚡ Realtime: 실시간 데이터 동기화
├── 🔧 Edge Functions: 서버리스 함수
└── 🎯 자동 API: REST API 자동 생성!
```

---

## 3. 프로젝트 시작하기 (단계별)

### 3.1 Supabase 가입 및 프로젝트 생성

```
1. https://supabase.com 접속
2. "Start your project" 클릭
3. GitHub 계정으로 로그인
4. "New Project" 클릭
5. 설정 입력:
   - Name: my-project (프로젝트 이름)
   - Database Password: 강력한 비밀번호 (📌 메모해두세요!)
   - Region: Northeast Asia (Seoul) 선택
6. "Create new project" 클릭
7. 약 2분 대기...
```

### 3.2 API 키 확인하기

```
프로젝트 생성 후:
1. Settings (톱니바퀴) 클릭
2. API 클릭
3. 두 가지 키를 확인:
   - Project URL: https://xxxxx.supabase.co
   - anon public: eyJhbGciOiJIUzI1NiIs... (공개 키)
```

### 3.3 Next.js에 설치

```bash
# Supabase 클라이언트 설치
npm install @supabase/supabase-js @supabase/ssr
```

### 3.4 환경 변수 설정

```bash
# .env.local 파일 생성 (프로젝트 루트에)
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIs...
```

⚠️ **주의**: `.env.local`은 Git에 올리면 안 됩니다! (`.gitignore`에 포함되어 있음)

### 3.5 Supabase 클라이언트 설정

```typescript
// lib/supabase/client.ts (클라이언트 컴포넌트용)
import { createBrowserClient } from '@supabase/ssr';

export function createClient() {
  return createBrowserClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,  // ! = "값이 있다고 확신해"
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
  );
}
```

```typescript
// lib/supabase/server.ts (서버 컴포넌트용)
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

## 4. 테이블 만들기

### 4.1 Supabase 대시보드에서 만들기 (가장 쉬움)

```
1. Supabase 대시보드 → Table Editor
2. "New Table" 클릭
3. 테이블 정보 입력:
   - Name: posts
   - Enable Row Level Security (RLS): ✓ 체크
4. 컬럼 추가:
   - id (자동 생성됨)
   - title (text)
   - content (text)
   - created_at (자동 생성됨)
5. "Save" 클릭
```

### 4.2 SQL로 만들기 (권장)

Supabase 대시보드 → SQL Editor → New Query:

```sql
-- 📌 게시글 테이블 만들기
CREATE TABLE posts (
  -- id: 각 게시글의 고유 번호 (자동으로 생성됨)
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,

  -- user_id: 작성자 (나중에 로그인 기능 연결)
  user_id UUID REFERENCES auth.users ON DELETE CASCADE,

  -- title: 게시글 제목
  title TEXT NOT NULL,  -- NOT NULL = 필수 입력

  -- content: 게시글 내용
  content TEXT,  -- NULL 허용 (선택 입력)

  -- published: 공개 여부
  published BOOLEAN DEFAULT FALSE,  -- 기본값 = 비공개

  -- created_at: 생성 시간 (자동 기록)
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),

  -- updated_at: 수정 시간 (자동 기록)
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- 📌 댓글 테이블 만들기
CREATE TABLE comments (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  post_id UUID REFERENCES posts ON DELETE CASCADE NOT NULL,
  user_id UUID REFERENCES auth.users ON DELETE CASCADE NOT NULL,
  content TEXT NOT NULL,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- 📌 검색 속도를 위한 인덱스 추가
CREATE INDEX posts_user_id_idx ON posts(user_id);
CREATE INDEX comments_post_id_idx ON comments(post_id);
```

### 4.3 자주 쓰는 SQL 데이터 타입

```sql
-- 📌 자주 사용하는 데이터 타입
id UUID                    -- 고유 식별자 (abcd-1234-efgh 형태)
name TEXT                  -- 문자열 (길이 제한 없음)
name VARCHAR(100)          -- 문자열 (최대 100자)
age INTEGER                -- 정수
price NUMERIC(10, 2)       -- 소수점 숫자 (최대 10자리, 소수점 2자리)
is_active BOOLEAN          -- 참/거짓
created_at TIMESTAMPTZ     -- 날짜+시간 (시간대 포함)
tags TEXT[]                -- 문자열 배열 ['tag1', 'tag2']
metadata JSONB             -- JSON 데이터
```

---

## 5. CRUD 기본 사용법

### 📌 CRUD란?

```
C = Create (생성) → INSERT
R = Read   (조회) → SELECT
U = Update (수정) → UPDATE
D = Delete (삭제) → DELETE
```

### 5.1 Create - 데이터 생성하기

```typescript
// 📌 단일 게시글 생성
const { data, error } = await supabase
  .from('posts')           // 'posts' 테이블에서
  .insert({                // 새 데이터 추가
    title: '첫 번째 게시글',
    content: '안녕하세요!',
    published: true,
  })
  .select()                // 생성된 데이터 반환
  .single();               // 단일 객체로 반환 (배열 X)

// 결과 확인
if (error) {
  console.error('에러:', error.message);
} else {
  console.log('생성됨:', data);
}
```

```typescript
// 📌 여러 게시글 한번에 생성
const { data, error } = await supabase
  .from('posts')
  .insert([
    { title: '게시글 1', content: '내용 1' },
    { title: '게시글 2', content: '내용 2' },
    { title: '게시글 3', content: '내용 3' },
  ])
  .select();

console.log('생성된 개수:', data?.length);
```

### 5.2 Read - 데이터 조회하기

```typescript
// 📌 모든 게시글 가져오기
const { data: posts, error } = await supabase
  .from('posts')
  .select('*');  // * = 모든 컬럼

// 📌 특정 컬럼만 가져오기
const { data } = await supabase
  .from('posts')
  .select('id, title, created_at');  // 필요한 컬럼만

// 📌 조건 검색 - 공개된 게시글만
const { data } = await supabase
  .from('posts')
  .select('*')
  .eq('published', true);  // eq = equals (같은 것)

// 📌 조건 검색 - 여러 조건
const { data } = await supabase
  .from('posts')
  .select('*')
  .eq('published', true)             // 공개된 것만
  .order('created_at', { ascending: false })  // 최신순 정렬
  .limit(10);                        // 최대 10개만

// 📌 단일 게시글 가져오기 (ID로)
const { data: post, error } = await supabase
  .from('posts')
  .select('*')
  .eq('id', '게시글-UUID-여기에')
  .single();  // 결과가 1개일 때 사용
```

### 5.3 필터 연산자 모음

```typescript
// 📌 자주 쓰는 필터 연산자들
const { data } = await supabase
  .from('posts')
  .select('*')

  // 비교 연산자
  .eq('status', 'published')     // status = 'published' (같음)
  .neq('status', 'draft')        // status != 'draft' (다름)
  .gt('views', 100)              // views > 100 (초과)
  .gte('views', 100)             // views >= 100 (이상)
  .lt('views', 1000)             // views < 1000 (미만)
  .lte('views', 1000)            // views <= 1000 (이하)

  // 문자열 검색
  .like('title', '%Next.js%')    // title에 'Next.js' 포함 (대소문자 구분)
  .ilike('title', '%next%')      // title에 'next' 포함 (대소문자 무시)

  // 범위 검색
  .in('category', ['tech', 'news'])  // category가 'tech' 또는 'news'
  .is('deleted_at', null)            // deleted_at이 NULL

  // 배열 검색
  .contains('tags', ['react'])       // tags 배열에 'react' 포함
```

### 5.4 Update - 데이터 수정하기

```typescript
// 📌 게시글 수정
const { data, error } = await supabase
  .from('posts')
  .update({                         // 수정할 내용
    title: '수정된 제목',
    content: '수정된 내용',
    updated_at: new Date().toISOString(),  // 수정 시간 업데이트
  })
  .eq('id', '게시글-UUID')          // 어떤 게시글을? (조건)
  .select()                         // 수정된 결과 반환
  .single();
```

### 5.5 Delete - 데이터 삭제하기

```typescript
// 📌 게시글 삭제
const { error } = await supabase
  .from('posts')
  .delete()
  .eq('id', '게시글-UUID');

// 📌 Soft Delete (권장) - 실제로 삭제하지 않고 표시만
const { error } = await supabase
  .from('posts')
  .update({ deleted_at: new Date().toISOString() })
  .eq('id', '게시글-UUID');
```

### 5.6 Upsert - 있으면 수정, 없으면 생성

```typescript
// 📌 upsert = update + insert
const { data, error } = await supabase
  .from('profiles')
  .upsert({
    id: userId,                // 이 ID가 있으면 수정, 없으면 생성
    username: 'newname',
    updated_at: new Date().toISOString(),
  })
  .select()
  .single();
```

---

## 6. 관계 데이터 조회 (JOIN)

### 📌 관계란?

```
posts 테이블           comments 테이블
┌────────────┐        ┌────────────┐
│ id         │◄───────│ post_id    │  ← 외래 키 (연결고리)
│ title      │        │ content    │
│ user_id    │        │ user_id    │
└────────────┘        └────────────┘

"게시글과 그 게시글의 댓글들을 함께 가져오고 싶다"
→ 관계 데이터 조회
```

```typescript
// 📌 게시글 + 작성자 정보 + 댓글들 한번에 가져오기
const { data } = await supabase
  .from('posts')
  .select(`
    *,
    profiles:user_id (
      username,
      avatar_url
    ),
    comments (
      id,
      content,
      created_at
    )
  `)
  .eq('published', true);

// 결과 예시:
// {
//   id: "...",
//   title: "게시글 제목",
//   profiles: { username: "홍길동", avatar_url: "..." },
//   comments: [
//     { id: "...", content: "댓글 1" },
//     { id: "...", content: "댓글 2" }
//   ]
// }
```

---

## 7. Row Level Security (RLS)

### 📌 RLS란?

```
RLS = Row Level Security = 행 단위 보안

예시:
- 홍길동: 자기 게시글만 수정/삭제 가능
- 이영희: 자기 게시글만 수정/삭제 가능
- 관리자: 모든 게시글 수정/삭제 가능

→ "누가 어떤 데이터에 접근할 수 있는지" 규칙을 정하는 것
```

### 7.1 RLS 활성화

```sql
-- 📌 테이블에 RLS 활성화 (필수!)
ALTER TABLE posts ENABLE ROW LEVEL SECURITY;
ALTER TABLE comments ENABLE ROW LEVEL SECURITY;
```

### 7.2 정책(Policy) 만들기

```sql
-- 📌 정책 1: 모든 사람이 공개 게시글 읽기 가능
CREATE POLICY "공개 게시글 누구나 읽기"
  ON posts                    -- posts 테이블에
  FOR SELECT                  -- 조회(SELECT) 작업에 대해
  USING (published = true);   -- published가 true인 것만 허용

-- 📌 정책 2: 본인 게시글만 수정 가능
CREATE POLICY "본인 게시글 수정"
  ON posts
  FOR UPDATE
  USING (auth.uid() = user_id);  -- 현재 로그인 사용자 = 작성자

-- 📌 정책 3: 본인 게시글만 삭제 가능
CREATE POLICY "본인 게시글 삭제"
  ON posts
  FOR DELETE
  USING (auth.uid() = user_id);

-- 📌 정책 4: 로그인한 사용자만 게시글 생성
CREATE POLICY "로그인 사용자 게시글 생성"
  ON posts
  FOR INSERT
  WITH CHECK (auth.uid() = user_id);
```

### 7.3 정책 확인 쿼리

```sql
-- 현재 정책 목록 확인
SELECT * FROM pg_policies WHERE tablename = 'posts';
```

---

## 8. 실시간 데이터 (Realtime)

### 📌 실시간이란?

```
일반 데이터 조회:
1. 페이지 로드 → 데이터 가져오기
2. 다른 사람이 댓글 추가
3. 새로고침 해야 보임 😢

실시간:
1. 페이지 로드 → 데이터 가져오기 + 구독 시작
2. 다른 사람이 댓글 추가
3. 자동으로 화면에 나타남! 🎉
```

```tsx
'use client';

import { useEffect, useState } from 'react';
import { createClient } from '@/lib/supabase/client';

export function RealtimeMessages() {
  const [messages, setMessages] = useState([]);
  const supabase = createClient();

  useEffect(() => {
    // 1. 초기 데이터 로드
    const loadMessages = async () => {
      const { data } = await supabase
        .from('messages')
        .select('*')
        .order('created_at', { ascending: true });
      setMessages(data || []);
    };
    loadMessages();

    // 2. 실시간 구독 시작
    const channel = supabase
      .channel('messages-channel')  // 채널 이름 (아무거나)
      .on(
        'postgres_changes',         // PostgreSQL 변경 감지
        {
          event: '*',               // 모든 이벤트 (INSERT, UPDATE, DELETE)
          schema: 'public',
          table: 'messages',
        },
        (payload) => {
          // 📌 변경 발생 시 실행되는 콜백
          console.log('변경 감지:', payload);

          if (payload.eventType === 'INSERT') {
            // 새 메시지 추가
            setMessages((prev) => [...prev, payload.new]);
          }
          if (payload.eventType === 'UPDATE') {
            // 메시지 수정
            setMessages((prev) =>
              prev.map((msg) =>
                msg.id === payload.new.id ? payload.new : msg
              )
            );
          }
          if (payload.eventType === 'DELETE') {
            // 메시지 삭제
            setMessages((prev) =>
              prev.filter((msg) => msg.id !== payload.old.id)
            );
          }
        }
      )
      .subscribe();  // 구독 시작!

    // 3. 컴포넌트 언마운트 시 구독 해제
    return () => {
      supabase.removeChannel(channel);
    };
  }, []);

  return (
    <ul>
      {messages.map((msg) => (
        <li key={msg.id}>{msg.content}</li>
      ))}
    </ul>
  );
}
```

---

## 9. 서버 컴포넌트에서 사용하기

```typescript
// app/posts/page.tsx
import { createClient } from '@/lib/supabase/server';

// 📌 async 함수 = 서버 컴포넌트
export default async function PostsPage() {
  const supabase = createClient();

  // 서버에서 데이터 가져오기
  const { data: posts, error } = await supabase
    .from('posts')
    .select(`
      *,
      profiles:user_id (username)
    `)
    .eq('published', true)
    .order('created_at', { ascending: false });

  if (error) {
    return <div>에러: {error.message}</div>;
  }

  return (
    <div className="space-y-4">
      <h1 className="text-2xl font-bold">게시글 목록</h1>
      {posts?.map((post) => (
        <article key={post.id} className="p-4 border rounded">
          <h2 className="text-xl">{post.title}</h2>
          <p className="text-gray-500">
            작성자: {post.profiles?.username}
          </p>
          <p>{post.content}</p>
        </article>
      ))}
    </div>
  );
}
```

---

## 10. Server Actions와 함께 사용하기

```typescript
// app/actions/posts.ts
'use server';

import { createClient } from '@/lib/supabase/server';
import { revalidatePath } from 'next/cache';

// 📌 게시글 생성 액션
export async function createPost(formData: FormData) {
  const supabase = createClient();

  // 현재 로그인 사용자 확인
  const { data: { user } } = await supabase.auth.getUser();
  if (!user) {
    throw new Error('로그인이 필요합니다');
  }

  // 폼 데이터 추출
  const title = formData.get('title') as string;
  const content = formData.get('content') as string;

  // 데이터베이스에 저장
  const { data, error } = await supabase
    .from('posts')
    .insert({
      user_id: user.id,
      title,
      content,
    })
    .select()
    .single();

  if (error) {
    throw new Error(error.message);
  }

  // 📌 캐시 무효화 (페이지 새로고침 효과)
  revalidatePath('/posts');

  return data;
}

// 📌 게시글 삭제 액션
export async function deletePost(postId: string) {
  const supabase = createClient();

  const { error } = await supabase
    .from('posts')
    .delete()
    .eq('id', postId);

  if (error) {
    throw new Error(error.message);
  }

  revalidatePath('/posts');
}
```

```tsx
// app/posts/new/page.tsx
import { createPost } from '@/app/actions/posts';

export default function NewPostPage() {
  return (
    <form action={createPost}>
      <input name="title" placeholder="제목" required />
      <textarea name="content" placeholder="내용" required />
      <button type="submit">게시글 작성</button>
    </form>
  );
}
```

---

## 11. 파일 업로드 (Storage)

### 11.1 버킷 만들기

```
Supabase 대시보드 → Storage → New Bucket
- Name: avatars (또는 images)
- Public bucket: ✓ (공개 접근 허용)
```

### 11.2 파일 업로드 코드

```typescript
'use client';

import { createClient } from '@/lib/supabase/client';

export function AvatarUpload({ userId }: { userId: string }) {
  const supabase = createClient();

  const handleUpload = async (e: React.ChangeEvent<HTMLInputElement>) => {
    const file = e.target.files?.[0];
    if (!file) return;

    // 📌 파일 경로 생성 (userId/avatar.png)
    const fileExt = file.name.split('.').pop();
    const filePath = `${userId}/avatar.${fileExt}`;

    // 📌 Supabase Storage에 업로드
    const { data, error } = await supabase.storage
      .from('avatars')        // 버킷 이름
      .upload(filePath, file, {
        upsert: true,         // 같은 이름이면 덮어쓰기
      });

    if (error) {
      console.error('업로드 실패:', error.message);
      return;
    }

    // 📌 공개 URL 가져오기
    const { data: { publicUrl } } = supabase.storage
      .from('avatars')
      .getPublicUrl(filePath);

    console.log('업로드 완료:', publicUrl);

    // 프로필 테이블에 URL 저장
    await supabase
      .from('profiles')
      .update({ avatar_url: publicUrl })
      .eq('id', userId);
  };

  return (
    <input
      type="file"
      accept="image/*"
      onChange={handleUpload}
    />
  );
}
```

---

## 12. TypeScript 타입 자동 생성

### 12.1 Supabase CLI 설치

```bash
npm install supabase --save-dev
```

### 12.2 타입 생성

```bash
# Supabase 로그인
npx supabase login

# 타입 생성 (대시보드의 Project ID 필요)
npx supabase gen types typescript --project-id YOUR_PROJECT_ID > src/types/database.ts
```

### 12.3 타입 적용

```typescript
// types/database.ts (자동 생성됨)
export type Database = {
  public: {
    Tables: {
      posts: {
        Row: {
          id: string;
          title: string;
          content: string | null;
          // ...
        };
        Insert: { /* ... */ };
        Update: { /* ... */ };
      };
    };
  };
};

// 사용하기
import { Database } from '@/types/database';
import { createClient } from '@supabase/supabase-js';

// 타입 적용된 클라이언트
const supabase = createClient<Database>(url, key);

// 이제 자동완성이 됨!
const { data } = await supabase
  .from('posts')    // ← 테이블 이름 자동완성
  .select('title'); // ← 컬럼 이름 자동완성
```

---

## 13. 자주 하는 실수와 해결

### ❌ 실수 1: RLS가 활성화되어 데이터가 안 보임

```typescript
// 데이터를 넣었는데 조회가 안 됨!
const { data } = await supabase.from('posts').select('*');
console.log(data);  // [] 빈 배열??

// 📌 원인: RLS는 활성화했지만 정책을 안 만듦
// 📌 해결: 정책 추가
CREATE POLICY "모두 읽기 허용" ON posts FOR SELECT USING (true);
```

### ❌ 실수 2: 환경 변수가 undefined

```typescript
// 에러: TypeError: Cannot read property 'from' of undefined

// 📌 원인: 환경 변수가 제대로 안 불러와짐
// 📌 확인:
console.log(process.env.NEXT_PUBLIC_SUPABASE_URL);

// 📌 해결:
// 1. .env.local 파일이 프로젝트 루트에 있는지 확인
// 2. 변수명 앞에 NEXT_PUBLIC_ 붙었는지 확인
// 3. 서버 재시작 (npm run dev 다시)
```

### ❌ 실수 3: single() 사용 시 에러

```typescript
// 에러: "JSON object requested, multiple (or no) rows returned"

// 📌 원인: .single()은 결과가 정확히 1개일 때만 사용
const { data } = await supabase
  .from('posts')
  .select('*')
  .eq('title', '없는 제목')  // 결과가 0개!
  .single();  // 에러!

// 📌 해결: single() 대신 maybeSingle() 사용
const { data } = await supabase
  .from('posts')
  .select('*')
  .eq('title', '없는 제목')
  .maybeSingle();  // 0개여도 OK, null 반환
```

### ❌ 실수 4: 서버/클라이언트 클라이언트 혼용

```typescript
// 📌 서버 컴포넌트에서는 server 클라이언트
import { createClient } from '@/lib/supabase/server';  // ✅

// 📌 클라이언트 컴포넌트에서는 client 클라이언트
import { createClient } from '@/lib/supabase/client';  // ✅
```

---

## 14. 페이지네이션 구현

```typescript
// 📌 페이지네이션 함수
async function getPaginatedPosts(page: number, pageSize: number = 10) {
  const supabase = createClient();

  // 시작 위치 계산
  const from = (page - 1) * pageSize;
  const to = from + pageSize - 1;

  const { data, error, count } = await supabase
    .from('posts')
    .select('*', { count: 'exact' })  // 전체 개수도 가져오기
    .range(from, to)                  // 범위 지정
    .order('created_at', { ascending: false });

  return {
    posts: data,
    totalCount: count,
    totalPages: Math.ceil((count || 0) / pageSize),
    currentPage: page,
  };
}

// 사용 예시
const { posts, totalPages, currentPage } = await getPaginatedPosts(1, 10);
// 1페이지, 한 페이지당 10개
```

---

## 참고 자료

- [Supabase 공식 문서](https://supabase.com/docs)
- [Supabase JavaScript 가이드](https://supabase.com/docs/reference/javascript/introduction)
- [Supabase + Next.js 튜토리얼](https://supabase.com/docs/guides/getting-started/quickstarts/nextjs)
- [PostgreSQL 기초](https://www.postgresql.org/docs/)
