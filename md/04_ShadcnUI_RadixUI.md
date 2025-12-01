# shadcn/ui + Radix UI 가이드

## 📌 이 문서를 읽기 전에 알아야 할 것

- **React 기본 문법**: 컴포넌트, props, 상태 관리
- **Tailwind CSS**: 유틸리티 클래스 사용법
- **Next.js**: App Router 기본 구조

---

## 1. 쉬운 비유로 이해하기

### shadcn/ui는 "고급 레고 블록 세트"

```
일반 HTML/CSS:
- 모든 것을 직접 만듦 (나무를 깎아서 장난감 만들기)

Bootstrap/MUI:
- 이미 완성된 장난감 세트 (수정하기 어려움)
- "이 빨간색 자동차는 파란색으로 바꿀 수 없어요"

shadcn/ui:
- 고품질 레고 블록 세트 (조립도 쉽고, 원하는 대로 수정 가능!)
- "이 블록 마음에 안 들면 다른 색으로 바꾸세요"
- 코드를 복사해서 내 것으로 만드는 방식
```

### Radix UI는 "레고 블록의 연결 부분"

```
Radix UI = 눈에 안 보이는 "기능" 담당
├── 버튼 클릭하면 모달 열기 ✓
├── 키보드로 메뉴 탐색하기 ✓
├── 스크린리더 지원하기 ✓
└── 바깥 클릭하면 닫기 ✓

shadcn/ui = 눈에 보이는 "예쁜 디자인" 담당
└── Radix UI 기능 + Tailwind 스타일
```

---

## 2. 왜 shadcn/ui를 사용하나요?

| 비교 항목 | 직접 만들기 | Bootstrap | MUI | shadcn/ui |
|----------|-----------|-----------|-----|-----------|
| 개발 속도 | 느림 | 빠름 | 빠름 | 빠름 |
| 커스터마이징 | 자유로움 | 제한적 | 제한적 | **자유로움** |
| 번들 크기 | 최소 | 큼 | 큼 | **필요한 것만** |
| 접근성 | 직접 구현 | 부분적 | 좋음 | **매우 좋음** |
| 코드 소유 | 내 것 | 라이브러리 | 라이브러리 | **내 것** |

### 📌 핵심 포인트

```
shadcn/ui의 가장 큰 특징:
"npm install이 아니라 코드를 복사해서 사용"

일반 라이브러리:        shadcn/ui:
node_modules/         components/ui/
├── button.js        ├── button.tsx   ← 내 프로젝트에 복사됨!
└── (수정 불가)       └── (마음대로 수정 가능)
```

---

## 3. 설치 및 초기 설정 (단계별)

### 3.1 Next.js 프로젝트 준비

```bash
# 이미 Next.js 프로젝트가 있다면 이 단계 건너뛰기
npx create-next-app@latest my-app --typescript --tailwind
cd my-app
```

### 3.2 shadcn/ui 초기화

```bash
# 프로젝트 루트에서 실행
npx shadcn@latest init
```

터미널에서 질문이 나옵니다:

```bash
# 스타일 선택 (Default 추천)
✔ Which style would you like to use? › Default

# 기본 색상 선택 (Slate 추천 - 무난한 회색 계열)
✔ Which color would you like to use as base color? › Slate

# CSS 변수 사용 여부 (Yes 추천 - 다크모드 쉽게 구현)
✔ Would you like to use CSS variables for colors? › Yes
```

### 3.3 자동으로 생성되는 파일들

```
내 프로젝트/
├── components/
│   └── ui/               ← 📌 shadcn/ui 컴포넌트가 여기에 생성됨
├── lib/
│   └── utils.ts          ← 📌 cn() 함수 (클래스 합치는 유틸리티)
├── components.json       ← 📌 shadcn/ui 설정 파일
└── tailwind.config.js    ← 업데이트됨
```

### 3.4 utils.ts 이해하기

```typescript
// lib/utils.ts
import { type ClassValue, clsx } from "clsx";
import { twMerge } from "tailwind-merge";

// cn = "classNames"의 줄임말
export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}
```

**cn() 함수가 하는 일:**

```tsx
// ❌ 문제: Tailwind 클래스가 충돌함
<div className="p-4 p-8">  // p-4? p-8? 뭐가 적용될지 모름

// ✅ 해결: cn()이 알아서 처리
<div className={cn("p-4", "p-8")}>  // p-8만 적용됨 (나중 것이 우선)

// 실제 사용 예시
<Button className={cn(
  "bg-blue-500",           // 기본 색상
  isActive && "bg-green-500",  // 조건부 색상
  className                 // 외부에서 전달받은 클래스
)}>
```

---

## 4. 컴포넌트 추가하기

### 4.1 개별 컴포넌트 추가

```bash
# 버튼 추가
npx shadcn@latest add button

# 추가 후 확인해보면:
# components/ui/button.tsx 파일이 생성됨!
```

### 4.2 자주 쓰는 컴포넌트 한번에 추가

```bash
# 여러 개 한번에 추가 (띄어쓰기로 구분)
npx shadcn@latest add button card input dialog select

# 또는 모든 컴포넌트 추가 (비추천 - 필요한 것만 추가하세요)
npx shadcn@latest add --all
```

### 4.3 추천 컴포넌트 세트

```bash
# 📌 기본 세트 (거의 모든 프로젝트에서 사용)
npx shadcn@latest add button input label card

# 📌 폼 세트 (로그인, 회원가입 등)
npx shadcn@latest add form input label select checkbox textarea

# 📌 대시보드 세트
npx shadcn@latest add table tabs card badge avatar dropdown-menu

# 📌 모달/알림 세트
npx shadcn@latest add dialog alert-dialog sonner
```

---

## 5. 컴포넌트 사용하기

### 5.1 Button (버튼)

```tsx
// 📌 파일 상단에 import 추가
import { Button } from "@/components/ui/button";

export default function MyPage() {
  return (
    <div className="p-8 space-y-4">
      {/* 기본 버튼 */}
      <Button>기본 버튼</Button>

      {/*
        variant = 버튼 스타일 종류
        - default: 메인 색상 배경
        - secondary: 회색 배경
        - destructive: 빨간색 (삭제, 위험한 작업)
        - outline: 테두리만
        - ghost: 배경 없음, 호버 시 배경
        - link: 링크처럼 보임
      */}
      <Button variant="default">기본</Button>
      <Button variant="secondary">보조</Button>
      <Button variant="destructive">삭제</Button>
      <Button variant="outline">아웃라인</Button>
      <Button variant="ghost">고스트</Button>
      <Button variant="link">링크</Button>

      {/*
        size = 버튼 크기
        - default: 기본 크기
        - sm: 작은 크기
        - lg: 큰 크기
        - icon: 아이콘용 정사각형
      */}
      <Button size="sm">작은 버튼</Button>
      <Button size="default">기본 버튼</Button>
      <Button size="lg">큰 버튼</Button>
      <Button size="icon">🔍</Button>

      {/* 비활성화 */}
      <Button disabled>클릭 불가</Button>

      {/* 로딩 상태 */}
      <Button disabled>
        <span className="animate-spin mr-2">⏳</span>
        처리 중...
      </Button>

      {/* 클릭 이벤트 */}
      <Button onClick={() => alert('클릭!')}>
        클릭해보세요
      </Button>
    </div>
  );
}
```

### 5.2 Input + Label (입력창 + 라벨)

```tsx
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";

export default function LoginForm() {
  return (
    <div className="max-w-md mx-auto p-6 space-y-4">
      {/* 📌 라벨과 입력창 세트 */}
      <div className="space-y-2">
        {/* htmlFor와 id를 같은 값으로 연결 */}
        <Label htmlFor="email">이메일</Label>
        <Input
          id="email"
          type="email"
          placeholder="name@example.com"
        />
      </div>

      {/* 비밀번호 입력 */}
      <div className="space-y-2">
        <Label htmlFor="password">비밀번호</Label>
        <Input
          id="password"
          type="password"  // 입력 내용이 ***로 표시됨
          placeholder="6자 이상 입력"
        />
      </div>

      {/* 비활성화된 입력 */}
      <div className="space-y-2">
        <Label htmlFor="readonly">수정 불가</Label>
        <Input
          id="readonly"
          disabled
          value="변경할 수 없는 값"
        />
      </div>

      {/* 파일 업로드 */}
      <div className="space-y-2">
        <Label htmlFor="file">프로필 사진</Label>
        <Input id="file" type="file" accept="image/*" />
      </div>
    </div>
  );
}
```

### 5.3 Card (카드)

```tsx
import {
  Card,
  CardContent,
  CardDescription,
  CardFooter,
  CardHeader,
  CardTitle,
} from "@/components/ui/card";
import { Button } from "@/components/ui/button";

export default function ProductCard() {
  return (
    // 📌 Card 구조: Header → Content → Footer
    <Card className="w-[350px]">
      {/* 헤더: 제목과 설명 */}
      <CardHeader>
        <CardTitle>프리미엄 플랜</CardTitle>
        <CardDescription>
          월 29,000원으로 모든 기능을 이용하세요
        </CardDescription>
      </CardHeader>

      {/* 본문: 주요 내용 */}
      <CardContent>
        <ul className="space-y-2 text-sm">
          <li>✓ 무제한 프로젝트</li>
          <li>✓ 팀 협업 기능</li>
          <li>✓ 우선 지원</li>
          <li>✓ API 접근</li>
        </ul>
      </CardContent>

      {/* 푸터: 버튼이나 링크 */}
      <CardFooter className="flex justify-between">
        <Button variant="outline">자세히</Button>
        <Button>구독하기</Button>
      </CardFooter>
    </Card>
  );
}
```

---

## 6. Dialog (모달/팝업)

### 6.1 기본 Dialog

```tsx
import {
  Dialog,
  DialogContent,
  DialogDescription,
  DialogFooter,
  DialogHeader,
  DialogTitle,
  DialogTrigger,
  DialogClose,
} from "@/components/ui/dialog";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";

export default function EditProfileDialog() {
  return (
    // 📌 Dialog = 전체 모달 컨테이너
    <Dialog>
      {/* Trigger = 모달 열기 버튼 */}
      <DialogTrigger asChild>
        <Button>프로필 수정</Button>
      </DialogTrigger>

      {/* Content = 모달 내용 (열리면 화면 중앙에 표시) */}
      <DialogContent className="sm:max-w-[425px]">
        {/* Header = 모달 상단 (제목, 설명) */}
        <DialogHeader>
          <DialogTitle>프로필 수정</DialogTitle>
          <DialogDescription>
            프로필 정보를 수정하고 저장 버튼을 클릭하세요.
          </DialogDescription>
        </DialogHeader>

        {/* 모달 본문 */}
        <div className="grid gap-4 py-4">
          <div className="grid grid-cols-4 items-center gap-4">
            <Label htmlFor="name" className="text-right">
              이름
            </Label>
            <Input id="name" defaultValue="홍길동" className="col-span-3" />
          </div>
          <div className="grid grid-cols-4 items-center gap-4">
            <Label htmlFor="email" className="text-right">
              이메일
            </Label>
            <Input id="email" defaultValue="hong@example.com" className="col-span-3" />
          </div>
        </div>

        {/* Footer = 모달 하단 (버튼들) */}
        <DialogFooter>
          {/* DialogClose = 클릭하면 모달 닫힘 */}
          <DialogClose asChild>
            <Button variant="outline">취소</Button>
          </DialogClose>
          <Button type="submit">저장</Button>
        </DialogFooter>
      </DialogContent>
    </Dialog>
  );
}
```

### 6.2 상태로 제어하는 Dialog

```tsx
"use client";

import { useState } from "react";
import {
  Dialog,
  DialogContent,
  DialogHeader,
  DialogTitle,
} from "@/components/ui/dialog";
import { Button } from "@/components/ui/button";

export default function ControlledDialog() {
  // 📌 모달 열림/닫힘 상태를 직접 관리
  const [isOpen, setIsOpen] = useState(false);

  // 어떤 작업 후 모달 열기
  const handleComplete = () => {
    // ... 작업 수행
    setIsOpen(true);  // 작업 완료 후 모달 열기
  };

  return (
    <>
      <Button onClick={handleComplete}>작업 시작</Button>

      {/*
        open = 현재 열림 상태
        onOpenChange = 상태 변경 함수 (X 버튼, 배경 클릭 시 호출됨)
      */}
      <Dialog open={isOpen} onOpenChange={setIsOpen}>
        <DialogContent>
          <DialogHeader>
            <DialogTitle>작업 완료!</DialogTitle>
          </DialogHeader>
          <p>작업이 성공적으로 완료되었습니다.</p>
          <Button onClick={() => setIsOpen(false)}>확인</Button>
        </DialogContent>
      </Dialog>
    </>
  );
}
```

---

## 7. Select (선택 드롭다운)

```tsx
import {
  Select,
  SelectContent,
  SelectGroup,
  SelectItem,
  SelectLabel,
  SelectTrigger,
  SelectValue,
} from "@/components/ui/select";
import { Label } from "@/components/ui/label";

export default function CategorySelect() {
  return (
    <div className="space-y-2 w-[200px]">
      <Label>카테고리 선택</Label>

      {/* 📌 Select 구조 */}
      <Select>
        {/* Trigger = 클릭하는 버튼 부분 */}
        <SelectTrigger>
          {/* Value = 선택된 값 표시 (없으면 placeholder) */}
          <SelectValue placeholder="선택하세요" />
        </SelectTrigger>

        {/* Content = 드롭다운 내용 */}
        <SelectContent>
          {/* Group = 옵션 그룹 (선택사항) */}
          <SelectGroup>
            <SelectLabel>과일</SelectLabel>
            {/* Item = 개별 선택 항목 */}
            <SelectItem value="apple">🍎 사과</SelectItem>
            <SelectItem value="banana">🍌 바나나</SelectItem>
            <SelectItem value="orange">🍊 오렌지</SelectItem>
          </SelectGroup>

          <SelectGroup>
            <SelectLabel>채소</SelectLabel>
            <SelectItem value="carrot">🥕 당근</SelectItem>
            <SelectItem value="broccoli">🥦 브로콜리</SelectItem>
          </SelectGroup>
        </SelectContent>
      </Select>
    </div>
  );
}
```

### 상태와 함께 사용하기

```tsx
"use client";

import { useState } from "react";
import {
  Select,
  SelectContent,
  SelectItem,
  SelectTrigger,
  SelectValue,
} from "@/components/ui/select";

export default function ControlledSelect() {
  const [selected, setSelected] = useState("");

  return (
    <div>
      <Select value={selected} onValueChange={setSelected}>
        <SelectTrigger className="w-[180px]">
          <SelectValue placeholder="정렬 기준" />
        </SelectTrigger>
        <SelectContent>
          <SelectItem value="newest">최신순</SelectItem>
          <SelectItem value="oldest">오래된순</SelectItem>
          <SelectItem value="popular">인기순</SelectItem>
        </SelectContent>
      </Select>

      <p className="mt-2">선택된 값: {selected || "없음"}</p>
    </div>
  );
}
```

---

## 8. Tabs (탭)

```tsx
import {
  Tabs,
  TabsContent,
  TabsList,
  TabsTrigger,
} from "@/components/ui/tabs";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";

export default function SettingsTabs() {
  return (
    // 📌 defaultValue = 기본으로 선택된 탭
    <Tabs defaultValue="account" className="w-[400px]">
      {/* TabsList = 탭 버튼들을 감싸는 컨테이너 */}
      <TabsList className="grid w-full grid-cols-3">
        {/* TabsTrigger = 각 탭 버튼 (value로 구분) */}
        <TabsTrigger value="account">계정</TabsTrigger>
        <TabsTrigger value="password">비밀번호</TabsTrigger>
        <TabsTrigger value="settings">설정</TabsTrigger>
      </TabsList>

      {/* TabsContent = 각 탭의 내용 (value로 매칭) */}
      <TabsContent value="account">
        <Card>
          <CardHeader>
            <CardTitle>계정 정보</CardTitle>
          </CardHeader>
          <CardContent>
            <p>여기에 계정 관련 내용이 들어갑니다.</p>
          </CardContent>
        </Card>
      </TabsContent>

      <TabsContent value="password">
        <Card>
          <CardHeader>
            <CardTitle>비밀번호 변경</CardTitle>
          </CardHeader>
          <CardContent>
            <p>여기에 비밀번호 변경 폼이 들어갑니다.</p>
          </CardContent>
        </Card>
      </TabsContent>

      <TabsContent value="settings">
        <Card>
          <CardHeader>
            <CardTitle>환경 설정</CardTitle>
          </CardHeader>
          <CardContent>
            <p>여기에 설정 옵션들이 들어갑니다.</p>
          </CardContent>
        </Card>
      </TabsContent>
    </Tabs>
  );
}
```

---

## 9. Toast 알림 (Sonner)

### 9.1 설치 및 설정

```bash
# sonner 컴포넌트 추가
npx shadcn@latest add sonner
```

### 9.2 레이아웃에 Toaster 추가

```tsx
// app/layout.tsx
import { Toaster } from "@/components/ui/sonner";

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="ko">
      <body>
        {children}
        {/* 📌 이 Toaster가 있어야 toast가 화면에 표시됨 */}
        <Toaster />
      </body>
    </html>
  );
}
```

### 9.3 Toast 사용하기

```tsx
"use client";

import { toast } from "sonner";
import { Button } from "@/components/ui/button";

export default function ToastDemo() {
  return (
    <div className="space-x-2">
      {/* 기본 토스트 */}
      <Button onClick={() => toast("기본 메시지입니다")}>
        기본
      </Button>

      {/* 성공 토스트 */}
      <Button onClick={() => toast.success("저장되었습니다!")}>
        성공
      </Button>

      {/* 에러 토스트 */}
      <Button onClick={() => toast.error("문제가 발생했습니다")}>
        에러
      </Button>

      {/* 정보 토스트 */}
      <Button onClick={() => toast.info("참고 정보입니다")}>
        정보
      </Button>

      {/* 경고 토스트 */}
      <Button onClick={() => toast.warning("주의가 필요합니다")}>
        경고
      </Button>

      {/* Promise 토스트 (로딩 → 성공/실패 자동 전환) */}
      <Button onClick={() => {
        toast.promise(
          // 실제로는 API 호출 등의 Promise
          new Promise((resolve) => setTimeout(resolve, 2000)),
          {
            loading: "저장 중...",
            success: "저장 완료!",
            error: "저장 실패",
          }
        );
      }}>
        Promise
      </Button>

      {/* 액션 버튼이 있는 토스트 */}
      <Button onClick={() => {
        toast("삭제하시겠습니까?", {
          action: {
            label: "삭제",
            onClick: () => console.log("삭제됨"),
          },
        });
      }}>
        액션 포함
      </Button>
    </div>
  );
}
```

---

## 10. Alert Dialog (확인 다이얼로그)

```tsx
import {
  AlertDialog,
  AlertDialogAction,
  AlertDialogCancel,
  AlertDialogContent,
  AlertDialogDescription,
  AlertDialogFooter,
  AlertDialogHeader,
  AlertDialogTitle,
  AlertDialogTrigger,
} from "@/components/ui/alert-dialog";
import { Button } from "@/components/ui/button";

export default function DeleteConfirm() {
  const handleDelete = () => {
    // 실제 삭제 로직
    console.log("삭제됨!");
  };

  return (
    <AlertDialog>
      <AlertDialogTrigger asChild>
        <Button variant="destructive">삭제</Button>
      </AlertDialogTrigger>

      <AlertDialogContent>
        <AlertDialogHeader>
          <AlertDialogTitle>정말 삭제하시겠습니까?</AlertDialogTitle>
          <AlertDialogDescription>
            이 작업은 되돌릴 수 없습니다.
            삭제된 데이터는 영구적으로 제거됩니다.
          </AlertDialogDescription>
        </AlertDialogHeader>

        <AlertDialogFooter>
          {/* Cancel = 취소 버튼 (모달 닫힘) */}
          <AlertDialogCancel>취소</AlertDialogCancel>
          {/* Action = 확인 버튼 (클릭 시 동작 수행) */}
          <AlertDialogAction
            onClick={handleDelete}
            className="bg-red-500 hover:bg-red-600"
          >
            삭제
          </AlertDialogAction>
        </AlertDialogFooter>
      </AlertDialogContent>
    </AlertDialog>
  );
}
```

---

## 11. Dropdown Menu (드롭다운 메뉴)

```tsx
import {
  DropdownMenu,
  DropdownMenuContent,
  DropdownMenuItem,
  DropdownMenuLabel,
  DropdownMenuSeparator,
  DropdownMenuTrigger,
  DropdownMenuShortcut,
} from "@/components/ui/dropdown-menu";
import { Button } from "@/components/ui/button";

export default function UserMenu() {
  return (
    <DropdownMenu>
      {/* Trigger = 클릭해서 메뉴 열기 */}
      <DropdownMenuTrigger asChild>
        <Button variant="outline">내 계정 ▼</Button>
      </DropdownMenuTrigger>

      {/* Content = 드롭다운 내용 */}
      <DropdownMenuContent className="w-56">
        {/* Label = 메뉴 그룹 제목 (클릭 안 됨) */}
        <DropdownMenuLabel>내 계정</DropdownMenuLabel>

        {/* Separator = 구분선 */}
        <DropdownMenuSeparator />

        {/* Item = 개별 메뉴 항목 */}
        <DropdownMenuItem onClick={() => console.log('프로필')}>
          프로필
          {/* Shortcut = 단축키 표시 (기능은 직접 구현해야 함) */}
          <DropdownMenuShortcut>⇧⌘P</DropdownMenuShortcut>
        </DropdownMenuItem>

        <DropdownMenuItem onClick={() => console.log('설정')}>
          설정
          <DropdownMenuShortcut>⌘S</DropdownMenuShortcut>
        </DropdownMenuItem>

        <DropdownMenuItem onClick={() => console.log('팀 관리')}>
          팀 관리
        </DropdownMenuItem>

        <DropdownMenuSeparator />

        {/* 위험한 작업은 빨간색으로 */}
        <DropdownMenuItem
          onClick={() => console.log('로그아웃')}
          className="text-red-600"
        >
          로그아웃
          <DropdownMenuShortcut>⇧⌘Q</DropdownMenuShortcut>
        </DropdownMenuItem>
      </DropdownMenuContent>
    </DropdownMenu>
  );
}
```

---

## 12. Table (테이블)

```tsx
import {
  Table,
  TableBody,
  TableCaption,
  TableCell,
  TableHead,
  TableHeader,
  TableRow,
} from "@/components/ui/table";
import { Badge } from "@/components/ui/badge";

// 예시 데이터
const orders = [
  { id: "ORD001", customer: "김철수", status: "완료", amount: "₩125,000" },
  { id: "ORD002", customer: "이영희", status: "배송중", amount: "₩89,000" },
  { id: "ORD003", customer: "박지민", status: "대기", amount: "₩230,000" },
];

export default function OrderTable() {
  return (
    <Table>
      {/* Caption = 테이블 설명 (테이블 하단에 표시) */}
      <TableCaption>최근 주문 목록</TableCaption>

      {/* Header = 테이블 헤더 */}
      <TableHeader>
        <TableRow>
          <TableHead className="w-[100px]">주문번호</TableHead>
          <TableHead>고객명</TableHead>
          <TableHead>상태</TableHead>
          <TableHead className="text-right">금액</TableHead>
        </TableRow>
      </TableHeader>

      {/* Body = 테이블 본문 */}
      <TableBody>
        {orders.map((order) => (
          <TableRow key={order.id}>
            <TableCell className="font-medium">{order.id}</TableCell>
            <TableCell>{order.customer}</TableCell>
            <TableCell>
              {/* 상태에 따라 다른 색상의 Badge */}
              <Badge variant={
                order.status === "완료" ? "default" :
                order.status === "배송중" ? "secondary" : "outline"
              }>
                {order.status}
              </Badge>
            </TableCell>
            <TableCell className="text-right">{order.amount}</TableCell>
          </TableRow>
        ))}
      </TableBody>
    </Table>
  );
}
```

---

## 13. 컴포넌트 커스터마이징

### 13.1 새로운 버튼 변형 추가하기

```tsx
// components/ui/button.tsx 파일을 직접 수정

const buttonVariants = cva(
  "...", // 기본 클래스
  {
    variants: {
      variant: {
        // 기존 변형들...
        default: "...",
        secondary: "...",

        // 📌 새로운 변형 추가!
        success: "bg-green-500 text-white hover:bg-green-600",
        warning: "bg-yellow-500 text-white hover:bg-yellow-600",
        gradient: "bg-gradient-to-r from-purple-500 to-pink-500 text-white hover:from-purple-600 hover:to-pink-600",
      },
      size: {
        default: "...",
        sm: "...",
        lg: "...",
        icon: "...",

        // 📌 새로운 크기 추가!
        xl: "h-14 px-10 text-lg",
      },
    },
  }
);

// 사용
<Button variant="success">성공</Button>
<Button variant="gradient" size="xl">그라데이션 버튼</Button>
```

### 13.2 클래스로 스타일 덮어쓰기

```tsx
// className으로 간단히 커스텀
<Button className="bg-purple-500 hover:bg-purple-600 rounded-full">
  둥근 보라색 버튼
</Button>

// cn()으로 조건부 스타일
<Button className={cn(
  "transition-all duration-300",
  isActive && "scale-105 shadow-lg",
  isLoading && "opacity-50 cursor-not-allowed"
)}>
  동적 스타일 버튼
</Button>
```

---

## 14. 자주 하는 실수와 해결

### ❌ 실수 1: asChild를 빼먹음

```tsx
// ❌ 잘못된 예: DialogTrigger가 div를 렌더링
<DialogTrigger>
  <Button>열기</Button>
</DialogTrigger>
// 결과: <div><button>열기</button></div> (button이 div 안에!)

// ✅ 올바른 예: asChild로 Button만 렌더링
<DialogTrigger asChild>
  <Button>열기</Button>
</DialogTrigger>
// 결과: <button>열기</button>
```

### ❌ 실수 2: 클라이언트 컴포넌트 선언 누락

```tsx
// ❌ 잘못된 예: "use client" 없이 상태 사용
import { useState } from "react";  // 에러 발생!

export default function MyComponent() {
  const [open, setOpen] = useState(false);
  // ...
}

// ✅ 올바른 예: 파일 최상단에 "use client" 추가
"use client";

import { useState } from "react";

export default function MyComponent() {
  const [open, setOpen] = useState(false);
  // ...
}
```

### ❌ 실수 3: import 경로 오류

```tsx
// ❌ 잘못된 예: 경로가 다름
import { Button } from "@/component/ui/button";  // components가 아닌 component

// ✅ 올바른 예: 정확한 경로
import { Button } from "@/components/ui/button";
```

### ❌ 실수 4: Select에서 value 타입 오류

```tsx
// ❌ 잘못된 예: value에 숫자 사용
<SelectItem value={1}>옵션 1</SelectItem>  // 에러!

// ✅ 올바른 예: value는 항상 문자열
<SelectItem value="1">옵션 1</SelectItem>
```

### ❌ 실수 5: Toast가 안 보임

```tsx
// ❌ 잘못된 예: Toaster 컴포넌트를 추가 안 함
// toast()를 호출해도 화면에 아무것도 안 나옴

// ✅ 올바른 예: layout.tsx에 Toaster 추가
// app/layout.tsx
import { Toaster } from "@/components/ui/sonner";

export default function RootLayout({ children }) {
  return (
    <html>
      <body>
        {children}
        <Toaster />  {/* 이거 꼭 추가! */}
      </body>
    </html>
  );
}
```

---

## 15. 실전 예제: 로그인 폼

```tsx
"use client";

import { useState } from "react";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import {
  Card,
  CardContent,
  CardDescription,
  CardFooter,
  CardHeader,
  CardTitle,
} from "@/components/ui/card";
import { toast } from "sonner";

export default function LoginPage() {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [isLoading, setIsLoading] = useState(false);

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    setIsLoading(true);

    try {
      // 실제로는 여기서 API 호출
      await new Promise((resolve) => setTimeout(resolve, 1500));

      toast.success("로그인 성공!");
      // router.push('/dashboard');
    } catch (error) {
      toast.error("이메일 또는 비밀번호가 올바르지 않습니다.");
    } finally {
      setIsLoading(false);
    }
  };

  return (
    <div className="min-h-screen flex items-center justify-center bg-gray-100">
      <Card className="w-[400px]">
        <CardHeader>
          <CardTitle>로그인</CardTitle>
          <CardDescription>
            계정에 로그인하여 서비스를 이용하세요.
          </CardDescription>
        </CardHeader>

        <form onSubmit={handleSubmit}>
          <CardContent className="space-y-4">
            <div className="space-y-2">
              <Label htmlFor="email">이메일</Label>
              <Input
                id="email"
                type="email"
                placeholder="name@example.com"
                value={email}
                onChange={(e) => setEmail(e.target.value)}
                required
              />
            </div>

            <div className="space-y-2">
              <Label htmlFor="password">비밀번호</Label>
              <Input
                id="password"
                type="password"
                placeholder="비밀번호를 입력하세요"
                value={password}
                onChange={(e) => setPassword(e.target.value)}
                required
              />
            </div>
          </CardContent>

          <CardFooter className="flex flex-col gap-4">
            <Button
              type="submit"
              className="w-full"
              disabled={isLoading}
            >
              {isLoading ? "로그인 중..." : "로그인"}
            </Button>

            <p className="text-sm text-gray-500 text-center">
              계정이 없으신가요?{" "}
              <a href="/signup" className="text-blue-500 hover:underline">
                회원가입
              </a>
            </p>
          </CardFooter>
        </form>
      </Card>
    </div>
  );
}
```

---

## 참고 자료

- [shadcn/ui 공식 문서](https://ui.shadcn.com/) - 컴포넌트 목록과 사용법
- [Radix UI 공식 문서](https://www.radix-ui.com/) - 접근성과 동작 방식
- [shadcn/ui GitHub](https://github.com/shadcn-ui/ui) - 소스 코드
- [Tailwind CSS](https://tailwindcss.com/) - 스타일링 참고
