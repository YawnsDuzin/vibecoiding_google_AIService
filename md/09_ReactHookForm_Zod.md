# React Hook Form + Zod 가이드

## 1. 개요

### React Hook Form
React Hook Form은 성능 최적화된 폼 라이브러리입니다. 불필요한 리렌더링을 최소화하고, 간단한 API를 제공합니다.

### Zod
Zod는 TypeScript 우선 스키마 검증 라이브러리입니다. 런타임 유효성 검사와 타입 추론을 동시에 제공합니다.

### 주요 특징
- **성능 최적화**: 비제어 컴포넌트 기반으로 리렌더링 최소화
- **타입 안전성**: Zod와 결합하여 폼 데이터 타입 자동 추론
- **유연한 검증**: 동기/비동기 검증 지원
- **shadcn/ui 통합**: Form 컴포넌트 제공

---

## 2. 설치

```bash
npm install react-hook-form zod @hookform/resolvers
```

---

## 3. Zod 기본 사용법

### 3.1 기본 스키마

```typescript
import { z } from 'zod';

// 기본 타입
const stringSchema = z.string();
const numberSchema = z.number();
const booleanSchema = z.boolean();
const dateSchema = z.date();

// 검증
stringSchema.parse("hello"); // "hello"
stringSchema.parse(123); // ZodError 발생

// 안전한 검증 (에러 대신 결과 객체 반환)
const result = stringSchema.safeParse("hello");
if (result.success) {
  console.log(result.data); // "hello"
} else {
  console.log(result.error);
}
```

### 3.2 문자열 검증

```typescript
const emailSchema = z.string()
  .min(1, "이메일을 입력해주세요")
  .email("올바른 이메일 형식이 아닙니다");

const passwordSchema = z.string()
  .min(8, "비밀번호는 8자 이상이어야 합니다")
  .max(100, "비밀번호는 100자 이하여야 합니다")
  .regex(/[A-Z]/, "대문자를 포함해야 합니다")
  .regex(/[a-z]/, "소문자를 포함해야 합니다")
  .regex(/[0-9]/, "숫자를 포함해야 합니다");

const usernameSchema = z.string()
  .min(3, "3자 이상 입력해주세요")
  .max(20, "20자 이하로 입력해주세요")
  .regex(/^[a-zA-Z0-9_]+$/, "영문, 숫자, 밑줄만 사용 가능합니다");

const urlSchema = z.string().url("올바른 URL을 입력해주세요");

const phoneSchema = z.string()
  .regex(/^01[0-9]-[0-9]{4}-[0-9]{4}$/, "올바른 전화번호 형식이 아닙니다");
```

### 3.3 숫자 검증

```typescript
const ageSchema = z.number()
  .min(0, "나이는 0 이상이어야 합니다")
  .max(150, "올바른 나이를 입력해주세요")
  .int("정수만 입력 가능합니다");

const priceSchema = z.number()
  .positive("가격은 양수여야 합니다")
  .multipleOf(100, "100원 단위로 입력해주세요");

// 문자열을 숫자로 변환
const stringToNumber = z.string()
  .transform((val) => parseInt(val, 10))
  .pipe(z.number().min(0));
```

### 3.4 객체 스키마

```typescript
const userSchema = z.object({
  name: z.string().min(1, "이름을 입력해주세요"),
  email: z.string().email("올바른 이메일을 입력해주세요"),
  age: z.number().optional(), // 선택적 필드
  role: z.enum(["admin", "user", "guest"]),
  metadata: z.record(z.string()), // { [key: string]: string }
});

// 타입 추론
type User = z.infer<typeof userSchema>;
// {
//   name: string;
//   email: string;
//   age?: number;
//   role: "admin" | "user" | "guest";
//   metadata: Record<string, string>;
// }
```

### 3.5 배열 스키마

```typescript
const tagsSchema = z.array(z.string())
  .min(1, "태그를 하나 이상 선택해주세요")
  .max(5, "태그는 5개까지 선택 가능합니다");

const itemsSchema = z.array(
  z.object({
    id: z.string(),
    quantity: z.number().min(1),
  })
).nonempty("최소 1개 이상의 아이템이 필요합니다");
```

### 3.6 조건부 검증

```typescript
// discriminated union
const notificationSchema = z.discriminatedUnion("type", [
  z.object({
    type: z.literal("email"),
    email: z.string().email(),
  }),
  z.object({
    type: z.literal("sms"),
    phone: z.string(),
  }),
]);

// refine으로 커스텀 검증
const passwordConfirmSchema = z.object({
  password: z.string().min(8),
  confirmPassword: z.string(),
}).refine((data) => data.password === data.confirmPassword, {
  message: "비밀번호가 일치하지 않습니다",
  path: ["confirmPassword"], // 에러 위치 지정
});

// superRefine으로 더 복잡한 검증
const formSchema = z.object({
  startDate: z.date(),
  endDate: z.date(),
}).superRefine((data, ctx) => {
  if (data.endDate < data.startDate) {
    ctx.addIssue({
      code: z.ZodIssueCode.custom,
      message: "종료일은 시작일 이후여야 합니다",
      path: ["endDate"],
    });
  }
});
```

---

## 4. React Hook Form 기본 사용법

### 4.1 기본 폼

```tsx
'use client';

import { useForm } from 'react-hook-form';

interface FormData {
  name: string;
  email: string;
}

export default function BasicForm() {
  const {
    register,
    handleSubmit,
    formState: { errors, isSubmitting },
  } = useForm<FormData>();

  const onSubmit = async (data: FormData) => {
    console.log(data);
    await new Promise((resolve) => setTimeout(resolve, 1000));
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <div>
        <label>이름</label>
        <input
          {...register('name', {
            required: '이름을 입력해주세요',
            minLength: { value: 2, message: '2자 이상 입력해주세요' },
          })}
        />
        {errors.name && <span>{errors.name.message}</span>}
      </div>

      <div>
        <label>이메일</label>
        <input
          type="email"
          {...register('email', {
            required: '이메일을 입력해주세요',
            pattern: {
              value: /^[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,}$/i,
              message: '올바른 이메일을 입력해주세요',
            },
          })}
        />
        {errors.email && <span>{errors.email.message}</span>}
      </div>

      <button type="submit" disabled={isSubmitting}>
        {isSubmitting ? '제출 중...' : '제출'}
      </button>
    </form>
  );
}
```

---

## 5. React Hook Form + Zod 통합

### 5.1 기본 통합

```tsx
'use client';

import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';

// Zod 스키마 정의
const loginSchema = z.object({
  email: z.string()
    .min(1, "이메일을 입력해주세요")
    .email("올바른 이메일 형식이 아닙니다"),
  password: z.string()
    .min(8, "비밀번호는 8자 이상이어야 합니다"),
  rememberMe: z.boolean().optional(),
});

// 타입 추론
type LoginFormData = z.infer<typeof loginSchema>;

export default function LoginForm() {
  const {
    register,
    handleSubmit,
    formState: { errors, isSubmitting },
  } = useForm<LoginFormData>({
    resolver: zodResolver(loginSchema),
    defaultValues: {
      email: '',
      password: '',
      rememberMe: false,
    },
  });

  const onSubmit = async (data: LoginFormData) => {
    console.log('로그인 데이터:', data);
    // API 호출
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)} className="space-y-4">
      <div>
        <label htmlFor="email">이메일</label>
        <input
          id="email"
          type="email"
          {...register('email')}
          className={errors.email ? 'border-red-500' : ''}
        />
        {errors.email && (
          <p className="text-red-500 text-sm">{errors.email.message}</p>
        )}
      </div>

      <div>
        <label htmlFor="password">비밀번호</label>
        <input
          id="password"
          type="password"
          {...register('password')}
          className={errors.password ? 'border-red-500' : ''}
        />
        {errors.password && (
          <p className="text-red-500 text-sm">{errors.password.message}</p>
        )}
      </div>

      <div>
        <label>
          <input type="checkbox" {...register('rememberMe')} />
          로그인 상태 유지
        </label>
      </div>

      <button type="submit" disabled={isSubmitting}>
        {isSubmitting ? '로그인 중...' : '로그인'}
      </button>
    </form>
  );
}
```

### 5.2 회원가입 폼 예시

```tsx
'use client';

import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';

const signUpSchema = z.object({
  username: z.string()
    .min(3, "3자 이상 입력해주세요")
    .max(20, "20자 이하로 입력해주세요")
    .regex(/^[a-zA-Z0-9_]+$/, "영문, 숫자, 밑줄만 사용 가능합니다"),
  email: z.string()
    .min(1, "이메일을 입력해주세요")
    .email("올바른 이메일 형식이 아닙니다"),
  password: z.string()
    .min(8, "8자 이상 입력해주세요")
    .regex(/[A-Z]/, "대문자를 포함해야 합니다")
    .regex(/[a-z]/, "소문자를 포함해야 합니다")
    .regex(/[0-9]/, "숫자를 포함해야 합니다"),
  confirmPassword: z.string(),
  agreeToTerms: z.boolean().refine((val) => val === true, {
    message: "약관에 동의해주세요",
  }),
}).refine((data) => data.password === data.confirmPassword, {
  message: "비밀번호가 일치하지 않습니다",
  path: ["confirmPassword"],
});

type SignUpFormData = z.infer<typeof signUpSchema>;

export default function SignUpForm() {
  const {
    register,
    handleSubmit,
    formState: { errors, isSubmitting },
    watch,
    setError,
  } = useForm<SignUpFormData>({
    resolver: zodResolver(signUpSchema),
    mode: 'onBlur', // 포커스 아웃 시 검증
  });

  // 실시간 비밀번호 강도 체크
  const password = watch('password', '');
  const getPasswordStrength = (pwd: string) => {
    let strength = 0;
    if (pwd.length >= 8) strength++;
    if (/[A-Z]/.test(pwd)) strength++;
    if (/[a-z]/.test(pwd)) strength++;
    if (/[0-9]/.test(pwd)) strength++;
    if (/[^A-Za-z0-9]/.test(pwd)) strength++;
    return strength;
  };

  const onSubmit = async (data: SignUpFormData) => {
    try {
      const response = await fetch('/api/signup', {
        method: 'POST',
        body: JSON.stringify(data),
      });

      if (!response.ok) {
        const error = await response.json();
        // 서버 에러를 폼에 표시
        if (error.field === 'email') {
          setError('email', { message: error.message });
        }
        return;
      }

      // 성공 처리
    } catch (error) {
      console.error(error);
    }
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)} className="space-y-4">
      <div>
        <label>사용자명</label>
        <input {...register('username')} />
        {errors.username && <p className="text-red-500">{errors.username.message}</p>}
      </div>

      <div>
        <label>이메일</label>
        <input type="email" {...register('email')} />
        {errors.email && <p className="text-red-500">{errors.email.message}</p>}
      </div>

      <div>
        <label>비밀번호</label>
        <input type="password" {...register('password')} />
        {errors.password && <p className="text-red-500">{errors.password.message}</p>}
        {/* 비밀번호 강도 표시 */}
        <div className="flex gap-1 mt-1">
          {[1, 2, 3, 4, 5].map((level) => (
            <div
              key={level}
              className={`h-1 flex-1 rounded ${
                getPasswordStrength(password) >= level
                  ? 'bg-green-500'
                  : 'bg-gray-200'
              }`}
            />
          ))}
        </div>
      </div>

      <div>
        <label>비밀번호 확인</label>
        <input type="password" {...register('confirmPassword')} />
        {errors.confirmPassword && (
          <p className="text-red-500">{errors.confirmPassword.message}</p>
        )}
      </div>

      <div>
        <label className="flex items-center gap-2">
          <input type="checkbox" {...register('agreeToTerms')} />
          약관에 동의합니다
        </label>
        {errors.agreeToTerms && (
          <p className="text-red-500">{errors.agreeToTerms.message}</p>
        )}
      </div>

      <button type="submit" disabled={isSubmitting}>
        {isSubmitting ? '가입 중...' : '회원가입'}
      </button>
    </form>
  );
}
```

---

## 6. shadcn/ui Form 컴포넌트

### 6.1 설치

```bash
npx shadcn@latest add form
```

### 6.2 사용법

```tsx
'use client';

import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';
import {
  Form,
  FormControl,
  FormDescription,
  FormField,
  FormItem,
  FormLabel,
  FormMessage,
} from '@/components/ui/form';
import { Input } from '@/components/ui/input';
import { Button } from '@/components/ui/button';
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from '@/components/ui/select';
import { Checkbox } from '@/components/ui/checkbox';

const formSchema = z.object({
  username: z.string().min(2, "2자 이상 입력해주세요"),
  email: z.string().email("올바른 이메일을 입력해주세요"),
  role: z.enum(["admin", "user", "guest"]),
  notifications: z.boolean().default(false),
});

type FormValues = z.infer<typeof formSchema>;

export default function ShadcnForm() {
  const form = useForm<FormValues>({
    resolver: zodResolver(formSchema),
    defaultValues: {
      username: '',
      email: '',
      role: 'user',
      notifications: false,
    },
  });

  const onSubmit = (data: FormValues) => {
    console.log(data);
  };

  return (
    <Form {...form}>
      <form onSubmit={form.handleSubmit(onSubmit)} className="space-y-6">
        {/* 텍스트 입력 */}
        <FormField
          control={form.control}
          name="username"
          render={({ field }) => (
            <FormItem>
              <FormLabel>사용자명</FormLabel>
              <FormControl>
                <Input placeholder="username" {...field} />
              </FormControl>
              <FormDescription>공개적으로 표시되는 이름입니다.</FormDescription>
              <FormMessage />
            </FormItem>
          )}
        />

        {/* 이메일 입력 */}
        <FormField
          control={form.control}
          name="email"
          render={({ field }) => (
            <FormItem>
              <FormLabel>이메일</FormLabel>
              <FormControl>
                <Input type="email" placeholder="email@example.com" {...field} />
              </FormControl>
              <FormMessage />
            </FormItem>
          )}
        />

        {/* 셀렉트 */}
        <FormField
          control={form.control}
          name="role"
          render={({ field }) => (
            <FormItem>
              <FormLabel>역할</FormLabel>
              <Select onValueChange={field.onChange} defaultValue={field.value}>
                <FormControl>
                  <SelectTrigger>
                    <SelectValue placeholder="역할 선택" />
                  </SelectTrigger>
                </FormControl>
                <SelectContent>
                  <SelectItem value="admin">관리자</SelectItem>
                  <SelectItem value="user">사용자</SelectItem>
                  <SelectItem value="guest">게스트</SelectItem>
                </SelectContent>
              </Select>
              <FormMessage />
            </FormItem>
          )}
        />

        {/* 체크박스 */}
        <FormField
          control={form.control}
          name="notifications"
          render={({ field }) => (
            <FormItem className="flex items-center space-x-2">
              <FormControl>
                <Checkbox
                  checked={field.value}
                  onCheckedChange={field.onChange}
                />
              </FormControl>
              <FormLabel className="!mt-0">알림 받기</FormLabel>
            </FormItem>
          )}
        />

        <Button type="submit" disabled={form.formState.isSubmitting}>
          {form.formState.isSubmitting ? '제출 중...' : '제출'}
        </Button>
      </form>
    </Form>
  );
}
```

---

## 7. 고급 패턴

### 7.1 동적 필드 (Field Array)

```tsx
'use client';

import { useForm, useFieldArray } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';

const formSchema = z.object({
  name: z.string().min(1),
  items: z.array(
    z.object({
      product: z.string().min(1, "상품명을 입력해주세요"),
      quantity: z.number().min(1, "수량은 1 이상이어야 합니다"),
    })
  ).min(1, "최소 1개의 상품이 필요합니다"),
});

type FormValues = z.infer<typeof formSchema>;

export default function DynamicForm() {
  const form = useForm<FormValues>({
    resolver: zodResolver(formSchema),
    defaultValues: {
      name: '',
      items: [{ product: '', quantity: 1 }],
    },
  });

  const { fields, append, remove } = useFieldArray({
    control: form.control,
    name: 'items',
  });

  return (
    <form onSubmit={form.handleSubmit((data) => console.log(data))}>
      <input {...form.register('name')} placeholder="주문자명" />

      {fields.map((field, index) => (
        <div key={field.id} className="flex gap-2">
          <input
            {...form.register(`items.${index}.product`)}
            placeholder="상품명"
          />
          <input
            type="number"
            {...form.register(`items.${index}.quantity`, { valueAsNumber: true })}
            placeholder="수량"
          />
          <button type="button" onClick={() => remove(index)}>
            삭제
          </button>
        </div>
      ))}

      <button type="button" onClick={() => append({ product: '', quantity: 1 })}>
        상품 추가
      </button>

      <button type="submit">주문</button>
    </form>
  );
}
```

### 7.2 비동기 검증

```tsx
const usernameSchema = z.string().min(3).refine(
  async (username) => {
    // API 호출로 중복 체크
    const response = await fetch(`/api/check-username?username=${username}`);
    const { available } = await response.json();
    return available;
  },
  { message: "이미 사용 중인 사용자명입니다" }
);

// useForm에서 비동기 검증 모드 설정
const form = useForm({
  resolver: zodResolver(schema),
  mode: 'onBlur',
  reValidateMode: 'onBlur',
});
```

### 7.3 조건부 필드

```tsx
const formSchema = z.discriminatedUnion("contactMethod", [
  z.object({
    contactMethod: z.literal("email"),
    email: z.string().email(),
  }),
  z.object({
    contactMethod: z.literal("phone"),
    phone: z.string().regex(/^01[0-9]-[0-9]{4}-[0-9]{4}$/),
  }),
]);

export default function ConditionalForm() {
  const form = useForm({
    resolver: zodResolver(formSchema),
    defaultValues: { contactMethod: "email", email: "", phone: "" },
  });

  const contactMethod = form.watch("contactMethod");

  return (
    <form onSubmit={form.handleSubmit((data) => console.log(data))}>
      <select {...form.register("contactMethod")}>
        <option value="email">이메일</option>
        <option value="phone">전화</option>
      </select>

      {contactMethod === "email" && (
        <input type="email" {...form.register("email")} />
      )}

      {contactMethod === "phone" && (
        <input type="tel" {...form.register("phone")} />
      )}

      <button type="submit">제출</button>
    </form>
  );
}
```

### 7.4 폼 상태 관리

```tsx
const {
  register,
  handleSubmit,
  formState: {
    errors,           // 필드별 에러
    isSubmitting,     // 제출 중
    isSubmitSuccessful, // 제출 성공
    isDirty,          // 수정됨
    isValid,          // 유효함
    dirtyFields,      // 수정된 필드들
    touchedFields,    // 터치된 필드들
  },
  watch,              // 필드 값 감시
  setValue,           // 프로그래매틱 값 설정
  getValues,          // 현재 값 가져오기
  reset,              // 폼 초기화
  setError,           // 에러 수동 설정
  clearErrors,        // 에러 제거
  trigger,            // 수동 검증 트리거
} = useForm();
```

---

## 8. Server Actions와 통합

```tsx
// app/actions.ts
'use server';

import { z } from 'zod';

const contactSchema = z.object({
  name: z.string().min(1),
  email: z.string().email(),
  message: z.string().min(10),
});

export async function submitContact(formData: FormData) {
  const result = contactSchema.safeParse({
    name: formData.get('name'),
    email: formData.get('email'),
    message: formData.get('message'),
  });

  if (!result.success) {
    return { error: result.error.flatten() };
  }

  // 데이터 처리
  await sendEmail(result.data);

  return { success: true };
}
```

```tsx
// 클라이언트 컴포넌트
'use client';

import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { submitContact } from '@/app/actions';
import { useTransition } from 'react';

export default function ContactForm() {
  const [isPending, startTransition] = useTransition();
  const form = useForm({
    resolver: zodResolver(contactSchema),
  });

  const onSubmit = (data) => {
    startTransition(async () => {
      const formData = new FormData();
      Object.entries(data).forEach(([key, value]) => {
        formData.append(key, value);
      });

      const result = await submitContact(formData);

      if (result.error) {
        // 서버 에러 처리
        Object.entries(result.error.fieldErrors).forEach(([field, errors]) => {
          form.setError(field, { message: errors[0] });
        });
      }
    });
  };

  return (
    <form onSubmit={form.handleSubmit(onSubmit)}>
      {/* 폼 필드들 */}
      <button type="submit" disabled={isPending}>
        {isPending ? '전송 중...' : '전송'}
      </button>
    </form>
  );
}
```

---

## 참고 자료

- [React Hook Form 공식 문서](https://react-hook-form.com/)
- [Zod 공식 문서](https://zod.dev/)
- [shadcn/ui Form](https://ui.shadcn.com/docs/components/form)
