# Zustand + React Query 가이드

## 📌 이 문서를 읽기 전에 알아야 할 것

- **React 기초**: useState, useEffect, 커스텀 훅
- **TypeScript 기초**: 인터페이스, 제네릭
- **비동기 처리**: async/await, Promise

---

## 1. 쉬운 비유로 이해하기

### 상태 관리란?

```
웹 애플리케이션 = 집

상태(State) = 집 안의 모든 것
├── 전등이 켜져 있는지/꺼져 있는지
├── 에어컨 온도가 몇 도인지
├── 냉장고에 뭐가 있는지
└── 가족들이 어디 있는지

상태 관리 = 이 모든 것을 추적하고 바꾸는 시스템
```

### 왜 두 개를 함께 쓰나요?

```
Zustand = 집 안의 리모컨들을 관리
├── 전등 리모컨 (UI 상태)
├── 에어컨 리모컨 (설정)
└── TV 리모컨 (선택된 메뉴)
→ 클라이언트 상태: 서버 없이 앱 안에서만 존재

React Query = 배달 음식 주문 시스템
├── 주문하기 (API 호출)
├── 배달 추적 (로딩 상태)
├── 음식 보관 (캐싱)
└── 재주문하기 (재요청)
→ 서버 상태: 서버에서 가져오는 데이터
```

---

## 2. 왜 이 조합을 사용하나요?

| 상태 관리 | 클라이언트 상태 | 서버 상태 | 복잡도 |
|----------|---------------|----------|-------|
| useState만 | ✅ 가능 | ❌ 어려움 | 낮음 |
| Redux | ✅ 복잡 | ❌ 직접 구현 | 높음 |
| Zustand만 | ✅ 쉬움 | ❌ 직접 구현 | 낮음 |
| React Query만 | ❌ 불편 | ✅ 최고 | 중간 |
| **Zustand + React Query** | ✅ 쉬움 | ✅ 최고 | **낮음** |

---

# Part 1: Zustand

## 3. Zustand 시작하기

### 📌 Zustand란?

```
Zustand = 독일어로 "상태"
- 아주 가벼움 (2KB)
- 배우기 쉬움
- 보일러플레이트 거의 없음
- TypeScript 지원 우수
```

### 3.1 설치

```bash
npm install zustand
```

### 3.2 첫 번째 스토어 만들기

```typescript
// store/counterStore.ts
import { create } from 'zustand';

// 📌 1단계: 상태와 액션의 타입 정의
interface CounterState {
  count: number;              // 상태
  increment: () => void;      // 액션 (함수)
  decrement: () => void;
  reset: () => void;
}

// 📌 2단계: 스토어 생성
export const useCounterStore = create<CounterState>((set) => ({
  // 초기 상태
  count: 0,

  // 액션들
  increment: () => set((state) => ({ count: state.count + 1 })),
  decrement: () => set((state) => ({ count: state.count - 1 })),
  reset: () => set({ count: 0 }),
}));
```

### 3.3 컴포넌트에서 사용하기

```tsx
// components/Counter.tsx
'use client';

import { useCounterStore } from '@/store/counterStore';

export function Counter() {
  // 📌 필요한 상태와 액션만 선택해서 가져오기 (성능 최적화)
  const count = useCounterStore((state) => state.count);
  const increment = useCounterStore((state) => state.increment);
  const decrement = useCounterStore((state) => state.decrement);
  const reset = useCounterStore((state) => state.reset);

  return (
    <div className="p-4 border rounded">
      <h2 className="text-xl font-bold mb-4">카운터: {count}</h2>
      <div className="space-x-2">
        <button onClick={decrement} className="px-4 py-2 bg-red-500 text-white rounded">
          -1
        </button>
        <button onClick={increment} className="px-4 py-2 bg-blue-500 text-white rounded">
          +1
        </button>
        <button onClick={reset} className="px-4 py-2 bg-gray-500 text-white rounded">
          리셋
        </button>
      </div>
    </div>
  );
}
```

---

## 4. 실용적인 Zustand 예시

### 4.1 인증 스토어

```typescript
// store/authStore.ts
import { create } from 'zustand';
import { persist } from 'zustand/middleware';  // 새로고침해도 유지!

interface User {
  id: string;
  email: string;
  name: string;
}

interface AuthState {
  user: User | null;
  isLoggedIn: boolean;

  // 액션
  login: (user: User) => void;
  logout: () => void;
  updateUser: (updates: Partial<User>) => void;
}

export const useAuthStore = create<AuthState>()(
  persist(  // 📌 localStorage에 저장
    (set) => ({
      user: null,
      isLoggedIn: false,

      login: (user) => set({ user, isLoggedIn: true }),

      logout: () => set({ user: null, isLoggedIn: false }),

      updateUser: (updates) =>
        set((state) => ({
          user: state.user ? { ...state.user, ...updates } : null,
        })),
    }),
    {
      name: 'auth-storage',  // localStorage 키 이름
    }
  )
);
```

### 4.2 UI 상태 스토어

```typescript
// store/uiStore.ts
import { create } from 'zustand';

interface UIState {
  // 사이드바
  sidebarOpen: boolean;
  toggleSidebar: () => void;

  // 테마
  theme: 'light' | 'dark';
  toggleTheme: () => void;

  // 모달
  isModalOpen: boolean;
  modalContent: string | null;
  openModal: (content: string) => void;
  closeModal: () => void;
}

export const useUIStore = create<UIState>((set) => ({
  // 사이드바
  sidebarOpen: true,
  toggleSidebar: () => set((state) => ({ sidebarOpen: !state.sidebarOpen })),

  // 테마
  theme: 'light',
  toggleTheme: () =>
    set((state) => ({
      theme: state.theme === 'light' ? 'dark' : 'light',
    })),

  // 모달
  isModalOpen: false,
  modalContent: null,
  openModal: (content) => set({ isModalOpen: true, modalContent: content }),
  closeModal: () => set({ isModalOpen: false, modalContent: null }),
}));
```

### 4.3 장바구니 스토어

```typescript
// store/cartStore.ts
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

  // 액션
  addItem: (item: Omit<CartItem, 'quantity'>) => void;
  removeItem: (id: string) => void;
  updateQuantity: (id: string, quantity: number) => void;
  clearCart: () => void;

  // 계산된 값 (getter)
  getTotalItems: () => number;
  getTotalPrice: () => number;
}

export const useCartStore = create<CartState>()(
  persist(
    (set, get) => ({
      items: [],

      addItem: (newItem) =>
        set((state) => {
          const existing = state.items.find((item) => item.id === newItem.id);

          if (existing) {
            // 이미 있으면 수량 증가
            return {
              items: state.items.map((item) =>
                item.id === newItem.id
                  ? { ...item, quantity: item.quantity + 1 }
                  : item
              ),
            };
          }

          // 없으면 새로 추가
          return {
            items: [...state.items, { ...newItem, quantity: 1 }],
          };
        }),

      removeItem: (id) =>
        set((state) => ({
          items: state.items.filter((item) => item.id !== id),
        })),

      updateQuantity: (id, quantity) =>
        set((state) => ({
          items: quantity <= 0
            ? state.items.filter((item) => item.id !== id)
            : state.items.map((item) =>
                item.id === id ? { ...item, quantity } : item
              ),
        })),

      clearCart: () => set({ items: [] }),

      // 📌 get()으로 현재 상태 읽기
      getTotalItems: () => {
        return get().items.reduce((sum, item) => sum + item.quantity, 0);
      },

      getTotalPrice: () => {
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

## 5. Zustand 미들웨어

### 5.1 persist (데이터 유지)

```typescript
import { create } from 'zustand';
import { persist, createJSONStorage } from 'zustand/middleware';

const useStore = create(
  persist(
    (set) => ({
      fish: 0,
      addFish: () => set((state) => ({ fish: state.fish + 1 })),
    }),
    {
      name: 'fish-storage',  // 📌 저장소 키 이름

      // 📌 저장소 변경 (기본: localStorage)
      storage: createJSONStorage(() => sessionStorage),

      // 📌 특정 값만 저장
      partialize: (state) => ({ fish: state.fish }),
    }
  )
);
```

### 5.2 devtools (디버깅)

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
        'increment'  // 📌 액션 이름 (DevTools에 표시)
      ),
    }),
    { name: 'MyStore' }  // 📌 스토어 이름
  )
);

// Chrome에서 Redux DevTools 확장 프로그램 설치하면 확인 가능!
```

---

# Part 2: React Query (TanStack Query)

## 6. React Query 시작하기

### 📌 React Query란?

```
React Query = 서버 상태 관리 라이브러리

자동으로 해주는 것들:
├── 🔄 자동 갱신 (백그라운드)
├── 💾 캐싱 (같은 요청 안 보냄)
├── ⏳ 로딩 상태 관리
├── ❌ 에러 처리
├── 🔁 자동 재시도
└── 📱 포커스 시 갱신
```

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
  // 📌 클라이언트 한 번만 생성
  const [queryClient] = useState(
    () =>
      new QueryClient({
        defaultOptions: {
          queries: {
            staleTime: 60 * 1000,  // 1분간 "신선함" 유지
            gcTime: 5 * 60 * 1000,  // 5분간 캐시 유지
            retry: 1,  // 실패 시 1번 재시도
            refetchOnWindowFocus: false,  // 창 포커스 시 재요청 안 함
          },
        },
      })
  );

  return (
    <QueryClientProvider client={queryClient}>
      {children}
      {/* 📌 개발자 도구 (개발 환경에서만 표시) */}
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

```tsx
// hooks/usePosts.ts
import { useQuery } from '@tanstack/react-query';

// 📌 1단계: 데이터 가져오는 함수
async function fetchPosts() {
  const response = await fetch('/api/posts');
  if (!response.ok) {
    throw new Error('게시글을 불러오는데 실패했습니다');
  }
  return response.json();
}

// 📌 2단계: 커스텀 훅으로 만들기
export function usePosts() {
  return useQuery({
    queryKey: ['posts'],  // 캐시 키 (유니크해야 함)
    queryFn: fetchPosts,  // 데이터 가져오는 함수
  });
}
```

```tsx
// components/PostList.tsx
'use client';

import { usePosts } from '@/hooks/usePosts';

export function PostList() {
  const { data, isLoading, error, refetch } = usePosts();

  if (isLoading) {
    return <div className="animate-pulse">로딩 중...</div>;
  }

  if (error) {
    return (
      <div className="text-red-500">
        에러: {error.message}
        <button onClick={() => refetch()} className="ml-2 underline">
          다시 시도
        </button>
      </div>
    );
  }

  return (
    <ul className="space-y-2">
      {data?.map((post: any) => (
        <li key={post.id} className="p-4 border rounded">
          {post.title}
        </li>
      ))}
    </ul>
  );
}
```

### 7.2 매개변수 있는 쿼리

```tsx
// hooks/usePost.ts
import { useQuery } from '@tanstack/react-query';

// 📌 ID로 특정 게시글 가져오기
export function usePost(postId: string) {
  return useQuery({
    queryKey: ['posts', postId],  // ID가 다르면 다른 캐시
    queryFn: async () => {
      const response = await fetch(`/api/posts/${postId}`);
      if (!response.ok) throw new Error('게시글을 찾을 수 없습니다');
      return response.json();
    },
    enabled: !!postId,  // 📌 postId가 있을 때만 실행
  });
}
```

### 7.3 쿼리 옵션들

```typescript
useQuery({
  queryKey: ['posts'],
  queryFn: fetchPosts,

  // 📌 데이터 신선도
  staleTime: 5 * 60 * 1000,  // 5분간 "신선" (재요청 안 함)
  gcTime: 30 * 60 * 1000,    // 30분 후 캐시 삭제

  // 📌 자동 갱신
  refetchOnMount: true,       // 컴포넌트 마운트 시
  refetchOnWindowFocus: true, // 창 포커스 시
  refetchInterval: 60000,     // 1분마다

  // 📌 조건부 실행
  enabled: isLoggedIn,  // false면 실행 안 함

  // 📌 재시도
  retry: 3,  // 실패 시 3번 재시도
  retryDelay: (attempt) => Math.min(1000 * 2 ** attempt, 30000),

  // 📌 데이터 변환
  select: (data) => data.filter((item) => item.active),
});
```

---

## 8. useMutation - 데이터 변경

### 8.1 기본 사용법

```tsx
// hooks/useCreatePost.ts
import { useMutation, useQueryClient } from '@tanstack/react-query';

export function useCreatePost() {
  const queryClient = useQueryClient();

  return useMutation({
    // 📌 서버에 데이터 전송
    mutationFn: async (newPost: { title: string; content: string }) => {
      const response = await fetch('/api/posts', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(newPost),
      });
      if (!response.ok) throw new Error('게시글 생성 실패');
      return response.json();
    },

    // 📌 성공 시 캐시 갱신
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['posts'] });
    },

    // 📌 에러 시
    onError: (error) => {
      console.error('에러:', error.message);
    },
  });
}
```

```tsx
// components/CreatePostForm.tsx
'use client';

import { useState } from 'react';
import { useCreatePost } from '@/hooks/useCreatePost';

export function CreatePostForm() {
  const [title, setTitle] = useState('');
  const [content, setContent] = useState('');

  const { mutate, isPending, isError, error } = useCreatePost();

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    mutate({ title, content });  // 📌 데이터 전송
  };

  return (
    <form onSubmit={handleSubmit} className="space-y-4">
      <input
        value={title}
        onChange={(e) => setTitle(e.target.value)}
        placeholder="제목"
        className="w-full p-2 border rounded"
        required
      />
      <textarea
        value={content}
        onChange={(e) => setContent(e.target.value)}
        placeholder="내용"
        className="w-full p-2 border rounded"
        required
      />
      <button
        type="submit"
        disabled={isPending}
        className="px-4 py-2 bg-blue-500 text-white rounded disabled:bg-gray-400"
      >
        {isPending ? '저장 중...' : '게시글 작성'}
      </button>
      {isError && <p className="text-red-500">{error.message}</p>}
    </form>
  );
}
```

### 8.2 낙관적 업데이트 (Optimistic Update)

```typescript
// 📌 서버 응답 전에 UI를 먼저 업데이트
export function useToggleLike(postId: string) {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: async () => {
      const response = await fetch(`/api/posts/${postId}/like`, {
        method: 'POST',
      });
      return response.json();
    },

    // 📌 요청 시작 전
    onMutate: async () => {
      // 진행 중인 쿼리 취소
      await queryClient.cancelQueries({ queryKey: ['posts', postId] });

      // 이전 데이터 백업
      const previousPost = queryClient.getQueryData(['posts', postId]);

      // 📌 UI 먼저 업데이트 (낙관적)
      queryClient.setQueryData(['posts', postId], (old: any) => ({
        ...old,
        liked: !old.liked,
        likeCount: old.liked ? old.likeCount - 1 : old.likeCount + 1,
      }));

      // 롤백용 데이터 반환
      return { previousPost };
    },

    // 📌 실패 시 롤백
    onError: (err, variables, context) => {
      if (context?.previousPost) {
        queryClient.setQueryData(['posts', postId], context.previousPost);
      }
    },

    // 📌 성공/실패 후 최신 데이터로 갱신
    onSettled: () => {
      queryClient.invalidateQueries({ queryKey: ['posts', postId] });
    },
  });
}
```

---

## 9. Zustand + React Query 조합

### 9.1 필터와 함께 사용

```typescript
// store/filterStore.ts
import { create } from 'zustand';

interface FilterState {
  category: string;
  sortBy: 'newest' | 'oldest' | 'popular';
  setCategory: (category: string) => void;
  setSortBy: (sortBy: 'newest' | 'oldest' | 'popular') => void;
}

export const useFilterStore = create<FilterState>((set) => ({
  category: 'all',
  sortBy: 'newest',
  setCategory: (category) => set({ category }),
  setSortBy: (sortBy) => set({ sortBy }),
}));
```

```typescript
// hooks/useFilteredPosts.ts
import { useQuery } from '@tanstack/react-query';
import { useFilterStore } from '@/store/filterStore';

export function useFilteredPosts() {
  // 📌 Zustand에서 필터 값 가져오기
  const { category, sortBy } = useFilterStore();

  return useQuery({
    // 📌 필터가 바뀌면 다시 요청
    queryKey: ['posts', { category, sortBy }],
    queryFn: async () => {
      const params = new URLSearchParams({ category, sortBy });
      const response = await fetch(`/api/posts?${params}`);
      return response.json();
    },
  });
}
```

### 9.2 인증 상태와 함께 사용

```typescript
// hooks/useUserProfile.ts
import { useQuery } from '@tanstack/react-query';
import { useAuthStore } from '@/store/authStore';

export function useUserProfile() {
  const { isLoggedIn, user } = useAuthStore();

  return useQuery({
    queryKey: ['profile', user?.id],
    queryFn: async () => {
      const response = await fetch('/api/profile');
      return response.json();
    },
    // 📌 로그인했을 때만 프로필 가져오기
    enabled: isLoggedIn,
  });
}
```

---

## 10. 자주 하는 실수와 해결

### ❌ 실수 1: queryKey 중복

```typescript
// ❌ 잘못된 예: 같은 키로 다른 데이터
useQuery({ queryKey: ['data'], queryFn: fetchPosts });
useQuery({ queryKey: ['data'], queryFn: fetchUsers });  // 충돌!

// ✅ 올바른 예: 고유한 키 사용
useQuery({ queryKey: ['posts'], queryFn: fetchPosts });
useQuery({ queryKey: ['users'], queryFn: fetchUsers });
```

### ❌ 실수 2: 전체 상태 구독

```typescript
// ❌ 잘못된 예: 불필요한 리렌더링
const store = useCounterStore();  // 상태 하나만 바뀌어도 전체 리렌더

// ✅ 올바른 예: 필요한 것만 선택
const count = useCounterStore((state) => state.count);
```

### ❌ 실수 3: mutationFn에서 queryKey 하드코딩

```typescript
// ❌ 잘못된 예
onSuccess: () => {
  queryClient.invalidateQueries({ queryKey: ['posts'] });  // 오타 위험
}

// ✅ 올바른 예: 상수로 관리
const QUERY_KEYS = {
  posts: ['posts'] as const,
  post: (id: string) => ['posts', id] as const,
};

// 사용
onSuccess: () => {
  queryClient.invalidateQueries({ queryKey: QUERY_KEYS.posts });
}
```

### ❌ 실수 4: Provider 누락

```tsx
// ❌ 에러: "No QueryClient set"

// ✅ 해결: layout.tsx에 Provider 추가
export default function RootLayout({ children }) {
  return (
    <html>
      <body>
        <Providers>{children}</Providers>  {/* 이거 추가! */}
      </body>
    </html>
  );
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
