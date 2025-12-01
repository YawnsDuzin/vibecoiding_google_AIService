# shadcn/ui + Radix UI 가이드

## 1. 개요

### shadcn/ui
shadcn/ui는 재사용 가능한 컴포넌트 모음으로, 복사해서 프로젝트에 붙여넣는 방식으로 사용합니다. npm 패키지가 아닌 소스 코드를 직접 소유합니다.

### Radix UI
Radix UI는 접근성(a11y)을 갖춘 헤드리스(스타일 없는) UI 컴포넌트 라이브러리입니다. shadcn/ui의 기반이 됩니다.

### 주요 특징
- **완전한 커스터마이징**: 코드를 직접 소유하므로 자유롭게 수정 가능
- **접근성 내장**: Radix UI 기반으로 키보드, 스크린리더 지원
- **Tailwind CSS 통합**: 스타일링에 Tailwind 사용
- **TypeScript 지원**: 완전한 타입 지원

---

## 2. shadcn/ui 설치 및 설정

### 2.1 초기화

```bash
# Next.js 프로젝트에서 초기화
npx shadcn@latest init

# 설정 선택
✔ Which style would you like to use? › Default
✔ Which color would you like to use as base color? › Slate
✔ Would you like to use CSS variables for colors? › Yes
```

### 2.2 생성되는 파일들

```
├── components/
│   └── ui/              # shadcn/ui 컴포넌트
├── lib/
│   └── utils.ts         # cn() 유틸리티 함수
├── components.json      # shadcn/ui 설정
└── tailwind.config.js   # Tailwind 설정 (업데이트됨)
```

### 2.3 components.json

```json
{
  "$schema": "https://ui.shadcn.com/schema.json",
  "style": "default",
  "rsc": true,
  "tsx": true,
  "tailwind": {
    "config": "tailwind.config.js",
    "css": "src/app/globals.css",
    "baseColor": "slate",
    "cssVariables": true
  },
  "aliases": {
    "components": "@/components",
    "utils": "@/lib/utils"
  }
}
```

### 2.4 cn() 유틸리티

```typescript
// lib/utils.ts
import { type ClassValue, clsx } from "clsx";
import { twMerge } from "tailwind-merge";

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}

// 사용 예시
import { cn } from "@/lib/utils";

<div className={cn(
  "p-4 rounded-lg",
  isActive && "bg-blue-500",
  className
)}>
```

---

## 3. 컴포넌트 추가 및 사용

### 3.1 컴포넌트 설치

```bash
# 개별 컴포넌트 추가
npx shadcn@latest add button
npx shadcn@latest add card
npx shadcn@latest add input
npx shadcn@latest add dialog

# 여러 컴포넌트 한번에 추가
npx shadcn@latest add button card input dialog

# 모든 컴포넌트 추가
npx shadcn@latest add --all
```

### 3.2 Button 컴포넌트

```tsx
import { Button } from "@/components/ui/button";

export default function ButtonDemo() {
  return (
    <div className="space-x-4">
      {/* 기본 변형 */}
      <Button>Default</Button>
      <Button variant="secondary">Secondary</Button>
      <Button variant="destructive">Destructive</Button>
      <Button variant="outline">Outline</Button>
      <Button variant="ghost">Ghost</Button>
      <Button variant="link">Link</Button>

      {/* 크기 */}
      <Button size="sm">Small</Button>
      <Button size="default">Default</Button>
      <Button size="lg">Large</Button>
      <Button size="icon">🔍</Button>

      {/* 비활성화 */}
      <Button disabled>Disabled</Button>

      {/* 로딩 상태 */}
      <Button disabled>
        <span className="animate-spin mr-2">⏳</span>
        로딩 중...
      </Button>

      {/* asChild로 다른 요소로 렌더링 */}
      <Button asChild>
        <a href="/about">링크 버튼</a>
      </Button>
    </div>
  );
}
```

### 3.3 Input 컴포넌트

```tsx
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";

export default function InputDemo() {
  return (
    <div className="space-y-4">
      {/* 기본 입력 */}
      <Input placeholder="이메일을 입력하세요" />

      {/* 타입 지정 */}
      <Input type="password" placeholder="비밀번호" />
      <Input type="email" placeholder="이메일" />
      <Input type="number" placeholder="숫자" />

      {/* 라벨과 함께 */}
      <div className="space-y-2">
        <Label htmlFor="email">이메일</Label>
        <Input id="email" type="email" placeholder="name@example.com" />
      </div>

      {/* 비활성화 */}
      <Input disabled placeholder="비활성화됨" />

      {/* 파일 입력 */}
      <Input type="file" />
    </div>
  );
}
```

### 3.4 Card 컴포넌트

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

export default function CardDemo() {
  return (
    <Card className="w-[350px]">
      <CardHeader>
        <CardTitle>카드 제목</CardTitle>
        <CardDescription>카드 설명 텍스트입니다.</CardDescription>
      </CardHeader>
      <CardContent>
        <p>카드 본문 내용이 들어갑니다.</p>
      </CardContent>
      <CardFooter className="flex justify-between">
        <Button variant="outline">취소</Button>
        <Button>확인</Button>
      </CardFooter>
    </Card>
  );
}
```

---

## 4. Dialog (모달)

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

export default function DialogDemo() {
  return (
    <Dialog>
      <DialogTrigger asChild>
        <Button>모달 열기</Button>
      </DialogTrigger>
      <DialogContent className="sm:max-w-[425px]">
        <DialogHeader>
          <DialogTitle>프로필 수정</DialogTitle>
          <DialogDescription>
            프로필 정보를 수정하세요. 완료되면 저장 버튼을 클릭하세요.
          </DialogDescription>
        </DialogHeader>
        <div className="grid gap-4 py-4">
          <div className="grid grid-cols-4 items-center gap-4">
            <Label htmlFor="name" className="text-right">
              이름
            </Label>
            <Input id="name" className="col-span-3" />
          </div>
          <div className="grid grid-cols-4 items-center gap-4">
            <Label htmlFor="email" className="text-right">
              이메일
            </Label>
            <Input id="email" type="email" className="col-span-3" />
          </div>
        </div>
        <DialogFooter>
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

### 제어된 Dialog

```tsx
"use client";

import { useState } from "react";
import {
  Dialog,
  DialogContent,
  DialogHeader,
  DialogTitle,
} from "@/components/ui/dialog";

export default function ControlledDialog() {
  const [open, setOpen] = useState(false);

  return (
    <>
      <Button onClick={() => setOpen(true)}>모달 열기</Button>
      <Dialog open={open} onOpenChange={setOpen}>
        <DialogContent>
          <DialogHeader>
            <DialogTitle>제어된 모달</DialogTitle>
          </DialogHeader>
          <p>상태로 제어되는 모달입니다.</p>
          <Button onClick={() => setOpen(false)}>닫기</Button>
        </DialogContent>
      </Dialog>
    </>
  );
}
```

---

## 5. Form 컴포넌트들

### 5.1 Select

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

export default function SelectDemo() {
  return (
    <Select>
      <SelectTrigger className="w-[180px]">
        <SelectValue placeholder="과일 선택" />
      </SelectTrigger>
      <SelectContent>
        <SelectGroup>
          <SelectLabel>과일</SelectLabel>
          <SelectItem value="apple">사과</SelectItem>
          <SelectItem value="banana">바나나</SelectItem>
          <SelectItem value="orange">오렌지</SelectItem>
        </SelectGroup>
      </SelectContent>
    </Select>
  );
}
```

### 5.2 Checkbox

```tsx
import { Checkbox } from "@/components/ui/checkbox";
import { Label } from "@/components/ui/label";

export default function CheckboxDemo() {
  return (
    <div className="space-y-4">
      {/* 기본 */}
      <div className="flex items-center space-x-2">
        <Checkbox id="terms" />
        <Label htmlFor="terms">이용약관에 동의합니다</Label>
      </div>

      {/* 비활성화 */}
      <div className="flex items-center space-x-2">
        <Checkbox id="disabled" disabled />
        <Label htmlFor="disabled">비활성화됨</Label>
      </div>
    </div>
  );
}
```

### 5.3 Switch

```tsx
import { Switch } from "@/components/ui/switch";
import { Label } from "@/components/ui/label";

export default function SwitchDemo() {
  return (
    <div className="flex items-center space-x-2">
      <Switch id="airplane-mode" />
      <Label htmlFor="airplane-mode">비행기 모드</Label>
    </div>
  );
}
```

### 5.4 Textarea

```tsx
import { Textarea } from "@/components/ui/textarea";

export default function TextareaDemo() {
  return (
    <Textarea
      placeholder="메시지를 입력하세요"
      className="min-h-[100px]"
    />
  );
}
```

---

## 6. 네비게이션 컴포넌트

### 6.1 Tabs

```tsx
import {
  Tabs,
  TabsContent,
  TabsList,
  TabsTrigger,
} from "@/components/ui/tabs";

export default function TabsDemo() {
  return (
    <Tabs defaultValue="account" className="w-[400px]">
      <TabsList className="grid w-full grid-cols-2">
        <TabsTrigger value="account">계정</TabsTrigger>
        <TabsTrigger value="password">비밀번호</TabsTrigger>
      </TabsList>
      <TabsContent value="account">
        <Card>
          <CardHeader>
            <CardTitle>계정</CardTitle>
            <CardDescription>계정 정보를 수정하세요.</CardDescription>
          </CardHeader>
          <CardContent>
            {/* 계정 관련 내용 */}
          </CardContent>
        </Card>
      </TabsContent>
      <TabsContent value="password">
        <Card>
          <CardHeader>
            <CardTitle>비밀번호</CardTitle>
            <CardDescription>비밀번호를 변경하세요.</CardDescription>
          </CardHeader>
          <CardContent>
            {/* 비밀번호 관련 내용 */}
          </CardContent>
        </Card>
      </TabsContent>
    </Tabs>
  );
}
```

### 6.2 Dropdown Menu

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

export default function DropdownMenuDemo() {
  return (
    <DropdownMenu>
      <DropdownMenuTrigger asChild>
        <Button variant="outline">메뉴 열기</Button>
      </DropdownMenuTrigger>
      <DropdownMenuContent className="w-56">
        <DropdownMenuLabel>내 계정</DropdownMenuLabel>
        <DropdownMenuSeparator />
        <DropdownMenuItem>
          프로필
          <DropdownMenuShortcut>⇧⌘P</DropdownMenuShortcut>
        </DropdownMenuItem>
        <DropdownMenuItem>
          설정
          <DropdownMenuShortcut>⌘S</DropdownMenuShortcut>
        </DropdownMenuItem>
        <DropdownMenuSeparator />
        <DropdownMenuItem className="text-red-600">
          로그아웃
        </DropdownMenuItem>
      </DropdownMenuContent>
    </DropdownMenu>
  );
}
```

### 6.3 Navigation Menu

```tsx
import {
  NavigationMenu,
  NavigationMenuContent,
  NavigationMenuItem,
  NavigationMenuLink,
  NavigationMenuList,
  NavigationMenuTrigger,
} from "@/components/ui/navigation-menu";

export default function NavigationMenuDemo() {
  return (
    <NavigationMenu>
      <NavigationMenuList>
        <NavigationMenuItem>
          <NavigationMenuTrigger>시작하기</NavigationMenuTrigger>
          <NavigationMenuContent>
            <ul className="grid gap-3 p-6 w-[400px]">
              <li>
                <NavigationMenuLink href="/docs">
                  <div className="font-medium">소개</div>
                  <p className="text-sm text-muted-foreground">
                    프로젝트 소개 및 설치 방법
                  </p>
                </NavigationMenuLink>
              </li>
              <li>
                <NavigationMenuLink href="/docs/installation">
                  <div className="font-medium">설치</div>
                  <p className="text-sm text-muted-foreground">
                    의존성 설치 및 프로젝트 구조 설정
                  </p>
                </NavigationMenuLink>
              </li>
            </ul>
          </NavigationMenuContent>
        </NavigationMenuItem>
      </NavigationMenuList>
    </NavigationMenu>
  );
}
```

---

## 7. 피드백 컴포넌트

### 7.1 Alert

```tsx
import { Alert, AlertDescription, AlertTitle } from "@/components/ui/alert";

export default function AlertDemo() {
  return (
    <div className="space-y-4">
      {/* 기본 */}
      <Alert>
        <AlertTitle>알림</AlertTitle>
        <AlertDescription>기본 알림 메시지입니다.</AlertDescription>
      </Alert>

      {/* 파괴적/경고 */}
      <Alert variant="destructive">
        <AlertTitle>오류</AlertTitle>
        <AlertDescription>문제가 발생했습니다.</AlertDescription>
      </Alert>
    </div>
  );
}
```

### 7.2 Toast (Sonner 사용)

```bash
npx shadcn@latest add sonner
```

```tsx
// app/layout.tsx
import { Toaster } from "@/components/ui/sonner";

export default function RootLayout({ children }) {
  return (
    <html lang="ko">
      <body>
        {children}
        <Toaster />
      </body>
    </html>
  );
}
```

```tsx
// 사용하는 컴포넌트
"use client";

import { toast } from "sonner";
import { Button } from "@/components/ui/button";

export default function ToastDemo() {
  return (
    <div className="space-x-2">
      <Button onClick={() => toast("기본 토스트")}>
        기본
      </Button>
      <Button onClick={() => toast.success("성공했습니다!")}>
        성공
      </Button>
      <Button onClick={() => toast.error("오류가 발생했습니다")}>
        오류
      </Button>
      <Button onClick={() => toast.promise(
        new Promise((resolve) => setTimeout(resolve, 2000)),
        {
          loading: "로딩 중...",
          success: "완료!",
          error: "실패!",
        }
      )}>
        Promise
      </Button>
    </div>
  );
}
```

### 7.3 Skeleton (로딩 상태)

```tsx
import { Skeleton } from "@/components/ui/skeleton";

export default function SkeletonDemo() {
  return (
    <div className="flex items-center space-x-4">
      <Skeleton className="h-12 w-12 rounded-full" />
      <div className="space-y-2">
        <Skeleton className="h-4 w-[250px]" />
        <Skeleton className="h-4 w-[200px]" />
      </div>
    </div>
  );
}

// 카드 스켈레톤 예시
export function CardSkeleton() {
  return (
    <Card>
      <CardHeader>
        <Skeleton className="h-6 w-1/2" />
        <Skeleton className="h-4 w-3/4" />
      </CardHeader>
      <CardContent>
        <Skeleton className="h-32 w-full" />
      </CardContent>
    </Card>
  );
}
```

---

## 8. 데이터 표시

### 8.1 Table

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

const invoices = [
  { invoice: "INV001", status: "Paid", method: "Credit Card", amount: "$250.00" },
  { invoice: "INV002", status: "Pending", method: "PayPal", amount: "$150.00" },
];

export default function TableDemo() {
  return (
    <Table>
      <TableCaption>최근 청구서 목록</TableCaption>
      <TableHeader>
        <TableRow>
          <TableHead className="w-[100px]">청구서</TableHead>
          <TableHead>상태</TableHead>
          <TableHead>결제 방법</TableHead>
          <TableHead className="text-right">금액</TableHead>
        </TableRow>
      </TableHeader>
      <TableBody>
        {invoices.map((invoice) => (
          <TableRow key={invoice.invoice}>
            <TableCell className="font-medium">{invoice.invoice}</TableCell>
            <TableCell>{invoice.status}</TableCell>
            <TableCell>{invoice.method}</TableCell>
            <TableCell className="text-right">{invoice.amount}</TableCell>
          </TableRow>
        ))}
      </TableBody>
    </Table>
  );
}
```

### 8.2 Badge

```tsx
import { Badge } from "@/components/ui/badge";

export default function BadgeDemo() {
  return (
    <div className="space-x-2">
      <Badge>Default</Badge>
      <Badge variant="secondary">Secondary</Badge>
      <Badge variant="outline">Outline</Badge>
      <Badge variant="destructive">Destructive</Badge>
    </div>
  );
}
```

### 8.3 Avatar

```tsx
import { Avatar, AvatarFallback, AvatarImage } from "@/components/ui/avatar";

export default function AvatarDemo() {
  return (
    <Avatar>
      <AvatarImage src="https://github.com/shadcn.png" alt="@shadcn" />
      <AvatarFallback>CN</AvatarFallback>
    </Avatar>
  );
}
```

---

## 9. 컴포넌트 커스터마이징

### 9.1 변형 추가하기

```tsx
// components/ui/button.tsx 수정
const buttonVariants = cva(
  "...",
  {
    variants: {
      variant: {
        default: "...",
        // 새 변형 추가
        success: "bg-green-500 text-white hover:bg-green-600",
        warning: "bg-yellow-500 text-white hover:bg-yellow-600",
      },
      size: {
        default: "...",
        // 새 크기 추가
        xl: "h-14 px-8 text-lg",
      },
    },
  }
);

// 사용
<Button variant="success" size="xl">성공</Button>
```

### 9.2 스타일 오버라이드

```tsx
// className으로 오버라이드
<Button className="bg-purple-500 hover:bg-purple-600">
  커스텀 버튼
</Button>

// cn() 활용
<Button className={cn(
  "rounded-full",
  isSpecial && "animate-pulse"
)}>
  동적 스타일
</Button>
```

---

## 10. 자주 사용하는 조합

### 10.1 검색 입력

```tsx
import { Input } from "@/components/ui/input";
import { Button } from "@/components/ui/button";
import { Search } from "lucide-react";

export function SearchInput() {
  return (
    <div className="flex w-full max-w-sm items-center space-x-2">
      <Input type="search" placeholder="검색어를 입력하세요" />
      <Button type="submit" size="icon">
        <Search className="h-4 w-4" />
      </Button>
    </div>
  );
}
```

### 10.2 확인 다이얼로그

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

export function ConfirmDialog() {
  return (
    <AlertDialog>
      <AlertDialogTrigger asChild>
        <Button variant="destructive">삭제</Button>
      </AlertDialogTrigger>
      <AlertDialogContent>
        <AlertDialogHeader>
          <AlertDialogTitle>정말 삭제하시겠습니까?</AlertDialogTitle>
          <AlertDialogDescription>
            이 작업은 되돌릴 수 없습니다. 데이터가 영구적으로 삭제됩니다.
          </AlertDialogDescription>
        </AlertDialogHeader>
        <AlertDialogFooter>
          <AlertDialogCancel>취소</AlertDialogCancel>
          <AlertDialogAction className="bg-red-500 hover:bg-red-600">
            삭제
          </AlertDialogAction>
        </AlertDialogFooter>
      </AlertDialogContent>
    </AlertDialog>
  );
}
```

---

## 참고 자료

- [shadcn/ui 공식 문서](https://ui.shadcn.com/)
- [Radix UI 공식 문서](https://www.radix-ui.com/)
- [shadcn/ui GitHub](https://github.com/shadcn-ui/ui)
- [Tailwind CSS](https://tailwindcss.com/)
