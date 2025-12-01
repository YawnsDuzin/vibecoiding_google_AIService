# Zustand + React Query 가이드

## 1. 개요

### Zustand
Zustand는 가벼운 상태 관리 라이브러리입니다. Redux보다 간단하고 보일러플레이트가 적습니다.

### React Query (TanStack Query)
React Query는 서버 상태 관리 라이브러리입니다. 데이터 페칭, 캐싱, 동기화를 효율적으로 처리합니다.

### 역할 분담
- **Zustand**: 클라이언트 상태 (UI 상태, 사용자 설정 등)
- **React Query**: 서버 상태 (API 데이터, 캐싱 등)

---

# Part 1: Zustand

## 2. Zustand 설치 및 기본 사용

### 2.1 설치

```bash
npm install zustand
```

### 2.2 기본 스토어 생성

```typescript
// store/useCounterStore.ts
import { create } from 'zustand';

interface CounterState {
  count: number;
  increment: () => void;
  decrement: () => void;
  reset: () => void;
  incrementBy: (value: number) => void;
}

export const useCounterStore = create<CounterState>((set) => ({
  count: 0,
  increment: () => set((state) => ({ count: state.count + 1 })),
  decrement: () => set((state) => ({ count: state.count - 1 })),
  reset: () => set({ count: 0 }),
  incrementBy: (value) => set((state) => ({ count: state.count + value })),
}));
```

### 2.3 컴포넌트에서 사용

```tsx
'use client';

import { useCounterStore } from '@/store/useCounterStore';

export default function Counter() {
  // 전체 상태 가져오기
  const { count, increment, decrement, reset } = useCounterStore();

  // 또는 선택적으로 가져오기 (성능 최적화)
  // const count = useCounterStore((state) => state.count);
  // const increment = useCounterStore((state) => state.increment);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={increment}>+</button>
      <button onClick={decrement}>-</button>
      <button onClick={reset}>Reset</button>
    </div>
  );
}
```

---

## 3. 실용적인 스토어 예시

### 3.1 인증 스토어

```typescript
// store/useAuthStore.ts
import { create } from 'zustand';
import { persist } from 'zustand/middleware';

interface User {
  id: string;
  email: string;
  name: string;
}

interface AuthState {
  user: User | null;
  isAuthenticated: boolean;
  setUser: (user: User | null) => void;
  logout: () => void;
}

export const useAuthStore = create<AuthState>()(
  persist(
    (set) => ({
      user: null,
      isAuthenticated: false,
      setUser: (user) => set({
        user,
        isAuthenticated: !!user
      }),
      logout: () => set({
        user: null,
        isAuthenticated: false
      }),
    }),
    {
      name: 'auth-storage', // localStorage 키 이름
    }
  )
);
```

### 3.2 UI 상태 스토어

```typescript
// store/useUIStore.ts
import { create } from 'zustand';

interface UIState {
  // 사이드바
  sidebarOpen: boolean;
  toggleSidebar: () => void;
  setSidebarOpen: (open: boolean) => void;

  // 모달
  modalOpen: boolean;
  modalContent: React.ReactNode | null;
  openModal: (content: React.ReactNode) => void;
  closeModal: () => void;

  // 테마
  theme: 'light' | 'dark';
  toggleTheme: () => void;
}

export const useUIStore = create<UIState>((set) => ({
  // 사이드바
  sidebarOpen: true,
  toggleSidebar: () => set((state) => ({ sidebarOpen: !state.sidebarOpen })),
  setSidebarOpen: (open) => set({ sidebarOpen: open }),

  // 모달
  modalOpen: false,
  modalContent: null,
  openModal: (content) => set({ modalOpen: true, modalContent: content }),
  closeModal: () => set({ modalOpen: false, modalContent: null }),

  // 테마
  theme: 'light',
  toggleTheme: () => set((state) => ({
    theme: state.theme === 'light' ? 'dark' : 'light'
  })),
}));
```

### 3.3 장바구니 스토어

```typescript
// store/useCartStore.ts
import { create } from 'zustand';
import { persist } from 'zustand/middleware';

interface CartItem {
  id: string;
  name: string;
  price: number;
  quantity: number;
}

interface CartState {
  items: CartItem[];
  addItem: (item: Omit<CartItem, 'quantity'>) => void;
  removeItem: (id: string) => void;
  updateQuantity: (id: string, quantity: number) => void;
  clearCart: () => void;
  totalItems: () => number;
  totalPrice: () => number;
}

export const useCartStore = create<CartState>()(
  persist(
    (set, get) => ({
      items: [],

      addItem: (item) => set((state) => {
        const existingItem = state.items.find((i) => i.id === item.id);

        if (existingItem) {
          return {
            items: state.items.map((i) =>
              i.id === item.id
                ? { ...i, quantity: i.quantity + 1 }
                : i
            ),
          };
        }

        return {
          items: [...state.items, { ...item, quantity: 1 }],
        };
      }),

      removeItem: (id) => set((state) => ({
        items: state.items.filter((item) => item.id !== id),
      })),

      updateQuantity: (id, quantity) => set((state) => ({
        items: quantity <= 0
          ? state.items.filter((item) => item.id !== id)
          : state.items.map((item) =>
              item.id === id ? { ...item, quantity } : item
            ),
      })),

      clearCart: () => set({ items: [] }),

      totalItems: () => {
        return get().items.reduce((sum, item) => sum + item.quantity, 0);
      },

      totalPrice: () => {
        return get().items.reduce(
          (sum, item) => sum + item.price * item.quantity,
          0
        );
      },
    }),
    {
      name: 'cart-storage',
    }
  )
);
```

---

## 4. Zustand 미들웨어

### 4.1 persist (영속성)

```typescript
import { create } from 'zustand';
import { persist, createJSONStorage } from 'zustand/middleware';

const useStore = create(
  persist(
    (set) => ({
      bears: 0,
      addBear: () => set((state) => ({ bears: state.bears + 1 })),
    }),
    {
      name: 'bear-storage',
      storage: createJSONStorage(() => sessionStorage), // 기본값: localStorage
      partialize: (state) => ({ bears: state.bears }), // 일부만 저장
    }
  )
);
```

### 4.2 devtools (디버깅)

```typescript
import { create } from 'zustand';
import { devtools } from 'zustand/middleware';

const useStore = create(
  devtools(
    (set) => ({
      count: 0,
      increment: () => set(
        (state) => ({ count: state.count + 1 }),
        false,
        'increment' // 액션 이름 (Redux DevTools에서 표시)
      ),
    }),
    { name: 'CounterStore' }
  )
);
```

### 4.3 immer (불변성 헬퍼)

```bash
npm install immer
```

```typescript
import { create } from 'zustand';
import { immer } from 'zustand/middleware/immer';

interface State {
  users: { id: string; name: string; age: number }[];
  updateUser: (id: string, name: string) => void;
}

const useStore = create<State>()(
  immer((set) => ({
    users: [],
    updateUser: (id, name) =>
      set((state) => {
        const user = state.users.find((u) => u.id === id);
        if (user) {
          user.name = name; // 직접 수정 가능 (immer가 불변성 처리)
        }
      }),
  }))
);
```

---

## 5. 고급 패턴

### 5.1 스토어 슬라이스

```typescript
// store/slices/userSlice.ts
import { StateCreator } from 'zustand';

export interface UserSlice {
  user: { name: string } | null;
  setUser: (user: { name: string } | null) => void;
}

export const createUserSlice: StateCreator<UserSlice> = (set) => ({
  user: null,
  setUser: (user) => set({ user }),
});
```

```typescript
// store/slices/cartSlice.ts
import { StateCreator } from 'zustand';

export interface CartSlice {
  items: string[];
  addItem: (item: string) => void;
}

export const createCartSlice: StateCreator<CartSlice> = (set) => ({
  items: [],
  addItem: (item) => set((state) => ({ items: [...state.items, item] })),
});
```

```typescript
// store/useBoundStore.ts
import { create } from 'zustand';
import { UserSlice, createUserSlice } from './slices/userSlice';
import { CartSlice, createCartSlice } from './slices/cartSlice';

type BoundStore = UserSlice & CartSlice;

export const useBoundStore = create<BoundStore>()((...args) => ({
  ...createUserSlice(...args),
  ...createCartSlice(...args),
}));
```

### 5.2 비동기 액션

```typescript
import { create } from 'zustand';

interface PostsState {
  posts: Post[];
  loading: boolean;
  error: string | null;
  fetchPosts: () => Promise<void>;
}

export const usePostsStore = create<PostsState>((set) => ({
  posts: [],
  loading: false,
  error: null,

  fetchPosts: async () => {
    set({ loading: true, error: null });

    try {
      const response = await fetch('/api/posts');
      const posts = await response.json();
      set({ posts, loading: false });
    } catch (error) {
      set({ error: '데이터를 불러오는데 실패했습니다.', loading: false });
    }
  },
}));
```

---

# Part 2: React Query

## 6. React Query 설치 및 설정

### 6.1 설치

```bash
npm install @tanstack/react-query @tanstack/react-query-devtools
```

### 6.2 Provider 설정

```tsx
// app/providers.tsx
'use client';

import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { ReactQueryDevtools } from '@tanstack/react-query-devtools';
import { useState } from 'react';

export function Providers({ children }: { children: React.ReactNode }) {
  const [queryClient] = useState(
    () =>
      new QueryClient({
        defaultOptions: {
          queries: {
            staleTime: 60 * 1000, // 1분
            gcTime: 5 * 60 * 1000, // 5분 (이전의 cacheTime)
            retry: 1,
            refetchOnWindowFocus: false,
          },
        },
      })
  );

  return (
    <QueryClientProvider client={queryClient}>
      {children}
      <ReactQueryDevtools initialIsOpen={false} />
    </QueryClientProvider>
  );
}
```

```tsx
// app/layout.tsx
import { Providers } from './providers';

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="ko">
      <body>
        <Providers>{children}</Providers>
      </body>
    </html>
  );
}
```

---

## 7. useQuery - 데이터 조회

### 7.1 기본 사용법

```typescript
// hooks/usePosts.ts
import { useQuery } from '@tanstack/react-query';

interface Post {
  id: number;
  title: string;
  body: string;
}

async function fetchPosts(): Promise<Post[]> {
  const response = await fetch('/api/posts');
  if (!response.ok) throw new Error('Failed to fetch posts');
  return response.json();
}

export function usePosts() {
  return useQuery({
    queryKey: ['posts'],
    queryFn: fetchPosts,
  });
}
```

```tsx
// 컴포넌트에서 사용
'use client';

import { usePosts } from '@/hooks/usePosts';

export default function PostList() {
  const { data: posts, isLoading, error, refetch } = usePosts();

  if (isLoading) return <div>로딩 중...</div>;
  if (error) return <div>에러: {error.message}</div>;

  return (
    <div>
      <button onClick={() => refetch()}>새로고침</button>
      <ul>
        {posts?.map((post) => (
          <li key={post.id}>{post.title}</li>
        ))}
      </ul>
    </div>
  );
}
```

### 7.2 매개변수가 있는 쿼리

```typescript
// hooks/usePost.ts
import { useQuery } from '@tanstack/react-query';

async function fetchPost(id: string): Promise<Post> {
  const response = await fetch(`/api/posts/${id}`);
  if (!response.ok) throw new Error('Failed to fetch post');
  return response.json();
}

export function usePost(id: string) {
  return useQuery({
    queryKey: ['posts', id],
    queryFn: () => fetchPost(id),
    enabled: !!id, // id가 있을 때만 실행
  });
}
```

### 7.3 쿼리 옵션

```typescript
useQuery({
  queryKey: ['posts'],
  queryFn: fetchPosts,

  // 데이터 신선도
  staleTime: 5 * 60 * 1000, // 5분간 fresh 상태 유지
  gcTime: 30 * 60 * 1000, // 30분간 캐시 유지

  // 자동 갱신
  refetchOnMount: true, // 컴포넌트 마운트 시 갱신
  refetchOnWindowFocus: true, // 창 포커스 시 갱신
  refetchInterval: 60 * 1000, // 1분마다 자동 갱신

  // 재시도
  retry: 3,
  retryDelay: (attemptIndex) => Math.min(1000 * 2 ** attemptIndex, 30000),

  // 조건부 실행
  enabled: true,

  // 데이터 변환
  select: (data) => data.filter((post) => post.published),

  // 초기 데이터
  initialData: [],
  placeholderData: [],
});
```

---

## 8. useMutation - 데이터 변경

### 8.1 기본 사용법

```typescript
// hooks/useCreatePost.ts
import { useMutation, useQueryClient } from '@tanstack/react-query';

interface CreatePostData {
  title: string;
  body: string;
}

async function createPost(data: CreatePostData): Promise<Post> {
  const response = await fetch('/api/posts', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(data),
  });
  if (!response.ok) throw new Error('Failed to create post');
  return response.json();
}

export function useCreatePost() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: createPost,
    onSuccess: (newPost) => {
      // 캐시 무효화 (다시 fetch)
      queryClient.invalidateQueries({ queryKey: ['posts'] });

      // 또는 캐시 직접 업데이트
      // queryClient.setQueryData(['posts'], (old: Post[]) => [...old, newPost]);
    },
    onError: (error) => {
      console.error('Error:', error.message);
    },
  });
}
```

```tsx
// 컴포넌트에서 사용
'use client';

import { useCreatePost } from '@/hooks/useCreatePost';

export default function CreatePostForm() {
  const { mutate, isPending, isError, error } = useCreatePost();

  const handleSubmit = (e: React.FormEvent<HTMLFormElement>) => {
    e.preventDefault();
    const formData = new FormData(e.currentTarget);

    mutate({
      title: formData.get('title') as string,
      body: formData.get('body') as string,
    });
  };

  return (
    <form onSubmit={handleSubmit}>
      <input name="title" placeholder="제목" required />
      <textarea name="body" placeholder="내용" required />
      <button type="submit" disabled={isPending}>
        {isPending ? '저장 중...' : '저장'}
      </button>
      {isError && <p className="text-red-500">{error.message}</p>}
    </form>
  );
}
```

### 8.2 낙관적 업데이트 (Optimistic Update)

```typescript
export function useUpdatePost() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: async ({ id, data }: { id: string; data: Partial<Post> }) => {
      const response = await fetch(`/api/posts/${id}`, {
        method: 'PATCH',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(data),
      });
      return response.json();
    },

    // 뮤테이션 시작 전
    onMutate: async ({ id, data }) => {
      // 진행 중인 쿼리 취소
      await queryClient.cancelQueries({ queryKey: ['posts', id] });

      // 이전 데이터 스냅샷
      const previousPost = queryClient.getQueryData(['posts', id]);

      // 낙관적으로 캐시 업데이트
      queryClient.setQueryData(['posts', id], (old: Post) => ({
        ...old,
        ...data,
      }));

      // 롤백을 위해 이전 데이터 반환
      return { previousPost };
    },

    // 에러 시 롤백
    onError: (err, variables, context) => {
      queryClient.setQueryData(
        ['posts', variables.id],
        context?.previousPost
      );
    },

    // 성공/실패 상관없이 실행
    onSettled: (data, error, variables) => {
      queryClient.invalidateQueries({ queryKey: ['posts', variables.id] });
    },
  });
}
```

---

## 9. 고급 패턴

### 9.1 무한 스크롤

```typescript
import { useInfiniteQuery } from '@tanstack/react-query';

interface PostsResponse {
  posts: Post[];
  nextCursor: number | null;
}

async function fetchPosts({ pageParam = 0 }): Promise<PostsResponse> {
  const response = await fetch(`/api/posts?cursor=${pageParam}&limit=10`);
  return response.json();
}

export function useInfinitePosts() {
  return useInfiniteQuery({
    queryKey: ['posts', 'infinite'],
    queryFn: fetchPosts,
    initialPageParam: 0,
    getNextPageParam: (lastPage) => lastPage.nextCursor,
    getPreviousPageParam: (firstPage) => firstPage.prevCursor,
  });
}
```

```tsx
// 컴포넌트에서 사용
'use client';

import { useInfinitePosts } from '@/hooks/useInfinitePosts';
import { useInView } from 'react-intersection-observer';
import { useEffect } from 'react';

export default function InfinitePostList() {
  const { ref, inView } = useInView();
  const {
    data,
    fetchNextPage,
    hasNextPage,
    isFetchingNextPage,
    isLoading,
  } = useInfinitePosts();

  useEffect(() => {
    if (inView && hasNextPage) {
      fetchNextPage();
    }
  }, [inView, hasNextPage, fetchNextPage]);

  if (isLoading) return <div>로딩 중...</div>;

  return (
    <div>
      {data?.pages.map((page, i) => (
        <div key={i}>
          {page.posts.map((post) => (
            <div key={post.id}>{post.title}</div>
          ))}
        </div>
      ))}
      <div ref={ref}>
        {isFetchingNextPage ? '더 불러오는 중...' : ''}
      </div>
    </div>
  );
}
```

### 9.2 Prefetching

```typescript
// 서버 컴포넌트에서 프리페칭
// app/posts/page.tsx
import { dehydrate, HydrationBoundary, QueryClient } from '@tanstack/react-query';
import { fetchPosts } from '@/lib/api';
import PostList from './PostList';

export default async function PostsPage() {
  const queryClient = new QueryClient();

  await queryClient.prefetchQuery({
    queryKey: ['posts'],
    queryFn: fetchPosts,
  });

  return (
    <HydrationBoundary state={dehydrate(queryClient)}>
      <PostList />
    </HydrationBoundary>
  );
}
```

```typescript
// 클라이언트에서 프리페칭 (호버 시)
const queryClient = useQueryClient();

const handleMouseEnter = (postId: string) => {
  queryClient.prefetchQuery({
    queryKey: ['posts', postId],
    queryFn: () => fetchPost(postId),
    staleTime: 5 * 60 * 1000,
  });
};
```

---

## 10. Zustand + React Query 조합

```typescript
// hooks/useCurrentUser.ts
import { useQuery } from '@tanstack/react-query';
import { useAuthStore } from '@/store/useAuthStore';

export function useCurrentUser() {
  const setUser = useAuthStore((state) => state.setUser);

  return useQuery({
    queryKey: ['currentUser'],
    queryFn: async () => {
      const response = await fetch('/api/me');
      if (!response.ok) throw new Error('Not authenticated');
      return response.json();
    },
    onSuccess: (user) => {
      setUser(user); // Zustand 스토어에도 저장
    },
    onError: () => {
      setUser(null);
    },
  });
}
```

```typescript
// 조합 예시: 필터링된 데이터
// store/useFilterStore.ts
export const useFilterStore = create((set) => ({
  category: 'all',
  sortBy: 'newest',
  setCategory: (category) => set({ category }),
  setSortBy: (sortBy) => set({ sortBy }),
}));

// hooks/useFilteredPosts.ts
import { useQuery } from '@tanstack/react-query';
import { useFilterStore } from '@/store/useFilterStore';

export function useFilteredPosts() {
  const { category, sortBy } = useFilterStore();

  return useQuery({
    queryKey: ['posts', { category, sortBy }],
    queryFn: () => fetchPosts({ category, sortBy }),
  });
}
```

---

## 참고 자료

### Zustand
- [Zustand 공식 문서](https://zustand-demo.pmnd.rs/)
- [Zustand GitHub](https://github.com/pmndrs/zustand)

### React Query
- [TanStack Query 공식 문서](https://tanstack.com/query/latest)
- [TanStack Query GitHub](https://github.com/TanStack/query)
