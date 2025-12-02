# React Hook Form + Zod 가이드

## 📌 이 문서를 읽기 전에 알아야 할 것

### 필수 선행 지식
| 개념 | 설명 | 중요도 |
|------|------|--------|
| React 기초 | useState, useEffect, 컴포넌트 개념 | ⭐⭐⭐ |
| TypeScript 기초 | 타입, 인터페이스 개념 | ⭐⭐⭐ |
| HTML Form | input, form, submit 이벤트 | ⭐⭐⭐ |

### 이 문서에서 배우는 것
- 폼(Form) 데이터를 쉽게 관리하는 방법
- 사용자 입력을 검증하는 방법
- 에러 메시지를 표시하는 방법
- 회원가입, 로그인 폼 만들기

---

## 1. 개요

### 📌 쉬운 비유로 이해하기

**React Hook Form = 똑똑한 비서**
```
일반 폼 관리:
당신이 직접 모든 입력값을 useState로 관리
→ 입력할 때마다 화면 전체가 다시 그려짐 (느림)
→ 코드가 복잡해짐

React Hook Form:
똑똑한 비서가 입력값을 대신 관리
→ 필요한 부분만 업데이트 (빠름)
→ 코드가 간단해짐
```

**Zod = 엄격한 검문소**
```
사용자가 입력한 데이터 → Zod 검문소 → 통과 or 거부

예시:
이메일: "abc" → ❌ "올바른 이메일 형식이 아닙니다"
이메일: "abc@email.com" → ✅ 통과!
비밀번호: "123" → ❌ "8자 이상이어야 합니다"
비밀번호: "Password123" → ✅ 통과!
```

### React Hook Form이란?
React Hook Form은 **폼 상태 관리를 쉽게** 해주는 라이브러리입니다.

```
😰 React Hook Form 없이:
- 모든 input마다 useState 필요
- 모든 변경마다 화면 리렌더링
- 에러 처리 로직 직접 작성
- 코드가 100줄 넘어감

😊 React Hook Form 사용:
- register 함수 하나로 모든 input 연결
- 변경 시 리렌더링 최소화
- 에러 처리 자동화
- 코드가 30줄로 줄어듦
```

### Zod란?
Zod는 **데이터 검증(validation)** 라이브러리입니다.

```
📝 폼 데이터가 들어옴:
{
  email: "test@example.com",
  password: "12345678",
  age: 25
}

🔍 Zod가 검사:
- email: 문자열인가? ✅ 이메일 형식인가? ✅
- password: 문자열인가? ✅ 8자 이상인가? ✅
- age: 숫자인가? ✅ 0보다 큰가? ✅

✅ 모든 검사 통과 → 데이터 사용 가능!
❌ 하나라도 실패 → 에러 메시지 표시
```

### 왜 React Hook Form + Zod를 같이 사용하나요?

| 방법 | 장점 | 단점 |
|------|------|------|
| 순수 HTML 검증 | 간단함 | 커스텀 검증 어려움 |
| useState로 직접 구현 | 자유도 높음 | 코드 복잡, 성능 문제 |
| React Hook Form만 | 성능 좋음 | 타입 추론 부족 |
| **React Hook Form + Zod** | **성능 + 타입 안전성 + 쉬운 검증** | 학습 필요 |

---

## 2. 설치

```bash
# 세 개의 패키지를 설치합니다
npm install react-hook-form zod @hookform/resolvers
```

**각 패키지 역할:**
- `react-hook-form`: 폼 상태 관리
- `zod`: 데이터 검증 규칙 정의
- `@hookform/resolvers`: React Hook Form과 Zod를 연결

---

## 3. Zod 기본 사용법

### 📌 Zod 핵심 개념: 스키마(Schema)

**스키마 = 데이터의 설계도**

```typescript
// 📌 "이 데이터는 이런 형태여야 해!" 라고 정의하는 것
import { z } from 'zod';

// 간단한 예시: 문자열 스키마
const nameSchema = z.string();

nameSchema.parse("홍길동");  // ✅ 성공 → "홍길동" 반환
nameSchema.parse(123);       // ❌ 에러 발생! (문자열이 아님)
```

### 3.1 기본 타입 스키마

```typescript
import { z } from 'zod';

// ===== 📌 기본 타입들 =====

// 문자열
const stringSchema = z.string();
stringSchema.parse("안녕");  // ✅ "안녕"

// 숫자
const numberSchema = z.number();
numberSchema.parse(42);  // ✅ 42

// 불린 (true/false)
const booleanSchema = z.boolean();
booleanSchema.parse(true);  // ✅ true

// 날짜
const dateSchema = z.date();
dateSchema.parse(new Date());  // ✅ Date 객체


// ===== 📌 안전한 검증 (safeParse) =====
// parse()는 실패하면 에러를 던짐
// safeParse()는 에러 대신 결과 객체를 반환 (더 안전!)

const result = stringSchema.safeParse("안녕");

if (result.success) {
  // 📌 성공한 경우
  console.log("검증 통과:", result.data);  // "안녕"
} else {
  // 📌 실패한 경우
  console.log("검증 실패:", result.error);
}
```

### 3.2 문자열 검증 (가장 많이 사용)

```typescript
// ===== 📌 이메일 검증 =====
const emailSchema = z.string()
  .min(1, "이메일을 입력해주세요")       // 최소 1글자 (빈 값 방지)
  .email("올바른 이메일 형식이 아닙니다"); // 이메일 형식 체크

// 테스트:
emailSchema.parse("");                    // ❌ "이메일을 입력해주세요"
emailSchema.parse("abc");                 // ❌ "올바른 이메일 형식이 아닙니다"
emailSchema.parse("user@example.com");    // ✅ 통과!


// ===== 📌 비밀번호 검증 (여러 조건) =====
const passwordSchema = z.string()
  .min(8, "비밀번호는 8자 이상이어야 합니다")
  .max(100, "비밀번호는 100자 이하여야 합니다")
  .regex(/[A-Z]/, "대문자를 포함해야 합니다")   // 정규표현식으로 패턴 검사
  .regex(/[a-z]/, "소문자를 포함해야 합니다")
  .regex(/[0-9]/, "숫자를 포함해야 합니다");

// 테스트:
passwordSchema.parse("abc");              // ❌ "8자 이상이어야 합니다"
passwordSchema.parse("abcdefgh");         // ❌ "대문자를 포함해야 합니다"
passwordSchema.parse("Abcdefgh");         // ❌ "숫자를 포함해야 합니다"
passwordSchema.parse("Abcdefg1");         // ✅ 통과!


// ===== 📌 사용자명 검증 =====
const usernameSchema = z.string()
  .min(3, "3자 이상 입력해주세요")
  .max(20, "20자 이하로 입력해주세요")
  .regex(/^[a-zA-Z0-9_]+$/, "영문, 숫자, 밑줄만 사용 가능합니다");


// ===== 📌 URL 검증 =====
const urlSchema = z.string().url("올바른 URL을 입력해주세요");
urlSchema.parse("https://google.com");    // ✅ 통과!
urlSchema.parse("not-a-url");             // ❌ 에러


// ===== 📌 전화번호 검증 (한국 형식) =====
const phoneSchema = z.string()
  .regex(/^01[0-9]-[0-9]{4}-[0-9]{4}$/, "올바른 전화번호 형식이 아닙니다");

phoneSchema.parse("010-1234-5678");       // ✅ 통과!
phoneSchema.parse("02-123-4567");         // ❌ 에러 (휴대폰 아님)
```

### 3.3 숫자 검증

```typescript
// ===== 📌 나이 검증 =====
const ageSchema = z.number()
  .min(0, "나이는 0 이상이어야 합니다")
  .max(150, "올바른 나이를 입력해주세요")
  .int("정수만 입력 가능합니다");  // 소수점 불가

ageSchema.parse(25);      // ✅ 통과
ageSchema.parse(-5);      // ❌ "0 이상이어야 합니다"
ageSchema.parse(25.5);    // ❌ "정수만 입력 가능합니다"


// ===== 📌 가격 검증 =====
const priceSchema = z.number()
  .positive("가격은 양수여야 합니다")
  .multipleOf(100, "100원 단위로 입력해주세요");

priceSchema.parse(1000);   // ✅ 통과
priceSchema.parse(-500);   // ❌ "양수여야 합니다"
priceSchema.parse(1234);   // ❌ "100원 단위로"


// ===== 📌 HTML input은 문자열! → 숫자로 변환 =====
// <input type="number"> 도 실제로는 문자열 "123"을 반환함
const stringToNumber = z.string()
  .transform((val) => parseInt(val, 10))  // 문자열 → 숫자 변환
  .pipe(z.number().min(0));               // 변환된 숫자 검증

stringToNumber.parse("42");  // ✅ 42 (숫자)
stringToNumber.parse("-5");  // ❌ "0 이상이어야 합니다"
```

### 3.4 객체 스키마 (가장 중요!)

```typescript
// 📌 실제 폼 데이터는 대부분 객체 형태입니다
// 회원가입 폼 예시:
// {
//   name: "홍길동",
//   email: "hong@example.com",
//   age: 25,
//   role: "user"
// }

const userSchema = z.object({
  // 📌 필수 필드
  name: z.string().min(1, "이름을 입력해주세요"),
  email: z.string().email("올바른 이메일을 입력해주세요"),

  // 📌 선택적 필드 (.optional())
  age: z.number().optional(),  // 입력 안 해도 됨

  // 📌 특정 값만 허용 (.enum())
  role: z.enum(["admin", "user", "guest"]),  // 이 세 가지 중 하나만

  // 📌 키-값 형태
  metadata: z.record(z.string()),  // { [key: string]: string }
});

// ===== 📌 타입 자동 추론 (아주 강력한 기능!) =====
// 스키마에서 타입을 자동으로 만들어냄
type User = z.infer<typeof userSchema>;

// 위 타입은 자동으로 이렇게 됨:
// {
//   name: string;
//   email: string;
//   age?: number;  // optional이라 ?가 붙음
//   role: "admin" | "user" | "guest";
//   metadata: Record<string, string>;
// }
```

### 3.5 배열 스키마

```typescript
// ===== 📌 태그 선택 (1개 이상 5개 이하) =====
const tagsSchema = z.array(z.string())  // 문자열 배열
  .min(1, "태그를 하나 이상 선택해주세요")
  .max(5, "태그는 5개까지 선택 가능합니다");

tagsSchema.parse([]);                         // ❌ "하나 이상 선택"
tagsSchema.parse(["React"]);                  // ✅ 통과
tagsSchema.parse(["1", "2", "3", "4", "5", "6"]);  // ❌ "5개까지"


// ===== 📌 장바구니 아이템 (객체 배열) =====
const cartSchema = z.array(
  z.object({
    id: z.string(),
    quantity: z.number().min(1, "수량은 1 이상이어야 합니다"),
  })
).nonempty("최소 1개 이상의 상품이 필요합니다");

cartSchema.parse([]);  // ❌ "1개 이상 필요"
cartSchema.parse([{ id: "prod-1", quantity: 2 }]);  // ✅ 통과
```

### 3.6 조건부 검증 (고급)

```typescript
// ===== 📌 비밀번호 확인 검증 =====
// 비밀번호와 비밀번호 확인이 일치하는지 체크

const passwordConfirmSchema = z.object({
  password: z.string().min(8),
  confirmPassword: z.string(),
}).refine(
  // 📌 커스텀 검증 함수
  (data) => data.password === data.confirmPassword,
  {
    message: "비밀번호가 일치하지 않습니다",
    path: ["confirmPassword"],  // 에러를 어디에 표시할지
  }
);

// 테스트:
passwordConfirmSchema.parse({
  password: "12345678",
  confirmPassword: "12345678"
});  // ✅ 통과

passwordConfirmSchema.parse({
  password: "12345678",
  confirmPassword: "87654321"
});  // ❌ "비밀번호가 일치하지 않습니다" (confirmPassword에 표시)


// ===== 📌 연락 방법에 따른 조건부 필드 =====
// 이메일 선택 → 이메일 필수
// 전화 선택 → 전화번호 필수

const contactSchema = z.discriminatedUnion("contactMethod", [
  z.object({
    contactMethod: z.literal("email"),
    email: z.string().email(),
  }),
  z.object({
    contactMethod: z.literal("phone"),
    phone: z.string(),
  }),
]);


// ===== 📌 날짜 범위 검증 =====
// 종료일이 시작일보다 뒤인지 체크

const dateRangeSchema = z.object({
  startDate: z.date(),
  endDate: z.date(),
}).superRefine((data, ctx) => {
  // superRefine은 더 복잡한 검증 로직에 사용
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

### 4.1 가장 기본적인 폼

```tsx
'use client';  // 📌 Next.js에서 클라이언트 컴포넌트 선언

import { useForm } from 'react-hook-form';

// 📌 폼 데이터 타입 정의
interface FormData {
  name: string;
  email: string;
}

export default function BasicForm() {
  // 📌 useForm 훅으로 폼 관리
  const {
    register,      // input을 폼에 연결하는 함수
    handleSubmit,  // 폼 제출 처리 함수
    formState: {
      errors,        // 에러 정보
      isSubmitting   // 제출 중인지 여부
    },
  } = useForm<FormData>();

  // 📌 폼 제출 시 실행되는 함수
  const onSubmit = async (data: FormData) => {
    console.log("폼 데이터:", data);
    // 실제로는 여기서 API 호출
    await new Promise((resolve) => setTimeout(resolve, 1000));
    alert("제출 완료!");
  };

  return (
    // 📌 handleSubmit으로 감싸서 폼 제출 처리
    <form onSubmit={handleSubmit(onSubmit)}>

      {/* 📌 이름 입력 */}
      <div>
        <label>이름</label>
        <input
          // 📌 register로 input을 폼에 연결 + 검증 규칙 추가
          {...register('name', {
            required: '이름을 입력해주세요',  // 필수
            minLength: {
              value: 2,
              message: '2자 이상 입력해주세요'
            },
          })}
        />
        {/* 📌 에러 메시지 표시 */}
        {errors.name && (
          <span style={{ color: 'red' }}>{errors.name.message}</span>
        )}
      </div>

      {/* 📌 이메일 입력 */}
      <div>
        <label>이메일</label>
        <input
          type="email"
          {...register('email', {
            required: '이메일을 입력해주세요',
            pattern: {
              // 📌 정규표현식으로 이메일 형식 검증
              value: /^[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,}$/i,
              message: '올바른 이메일을 입력해주세요',
            },
          })}
        />
        {errors.email && (
          <span style={{ color: 'red' }}>{errors.email.message}</span>
        )}
      </div>

      {/* 📌 제출 버튼 */}
      <button type="submit" disabled={isSubmitting}>
        {isSubmitting ? '제출 중...' : '제출'}
      </button>
    </form>
  );
}
```

---

## 5. React Hook Form + Zod 통합 (권장 방식)

### 📌 왜 Zod와 함께 사용하나요?

```
React Hook Form만 사용:
- 각 input에 검증 규칙을 하나하나 작성
- 타입을 따로 정의해야 함
- 복잡한 검증 로직 작성이 어려움

React Hook Form + Zod:
- Zod 스키마 하나로 모든 검증 규칙 정의
- 타입이 자동으로 추론됨 (z.infer)
- 복잡한 검증도 쉽게 작성
```

### 5.1 로그인 폼 예시

```tsx
'use client';

import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';  // 📌 Zod 연결 도구
import { z } from 'zod';

// ===== 📌 1단계: Zod 스키마 정의 =====
const loginSchema = z.object({
  email: z.string()
    .min(1, "이메일을 입력해주세요")
    .email("올바른 이메일 형식이 아닙니다"),
  password: z.string()
    .min(8, "비밀번호는 8자 이상이어야 합니다"),
  rememberMe: z.boolean().optional(),
});

// ===== 📌 2단계: 스키마에서 타입 추론 =====
type LoginFormData = z.infer<typeof loginSchema>;
// 자동으로 이렇게 됨:
// {
//   email: string;
//   password: string;
//   rememberMe?: boolean;
// }

export default function LoginForm() {
  // ===== 📌 3단계: useForm에 Zod 스키마 연결 =====
  const {
    register,
    handleSubmit,
    formState: { errors, isSubmitting },
  } = useForm<LoginFormData>({
    resolver: zodResolver(loginSchema),  // 📌 여기서 Zod 연결!
    defaultValues: {
      email: '',
      password: '',
      rememberMe: false,
    },
  });

  // ===== 📌 4단계: 폼 제출 처리 =====
  const onSubmit = async (data: LoginFormData) => {
    console.log('로그인 데이터:', data);
    // 여기서 API 호출
    // await signIn(data.email, data.password);
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)} className="space-y-4">

      {/* 이메일 */}
      <div>
        <label htmlFor="email">이메일</label>
        <input
          id="email"
          type="email"
          {...register('email')}  // 📌 검증 규칙은 Zod 스키마에!
          className={errors.email ? 'border-red-500' : ''}
        />
        {errors.email && (
          <p className="text-red-500 text-sm">{errors.email.message}</p>
        )}
      </div>

      {/* 비밀번호 */}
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

      {/* 로그인 유지 체크박스 */}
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

### 5.2 회원가입 폼 예시 (실전)

```tsx
'use client';

import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';

// ===== 📌 회원가입 스키마 (복잡한 검증 예시) =====
const signUpSchema = z.object({
  // 사용자명: 영문, 숫자, 밑줄만
  username: z.string()
    .min(3, "3자 이상 입력해주세요")
    .max(20, "20자 이하로 입력해주세요")
    .regex(/^[a-zA-Z0-9_]+$/, "영문, 숫자, 밑줄만 사용 가능합니다"),

  // 이메일
  email: z.string()
    .min(1, "이메일을 입력해주세요")
    .email("올바른 이메일 형식이 아닙니다"),

  // 비밀번호: 대문자, 소문자, 숫자 포함
  password: z.string()
    .min(8, "8자 이상 입력해주세요")
    .regex(/[A-Z]/, "대문자를 포함해야 합니다")
    .regex(/[a-z]/, "소문자를 포함해야 합니다")
    .regex(/[0-9]/, "숫자를 포함해야 합니다"),

  // 비밀번호 확인
  confirmPassword: z.string(),

  // 약관 동의: 체크 필수
  agreeToTerms: z.boolean().refine((val) => val === true, {
    message: "약관에 동의해주세요",
  }),
})
// 📌 비밀번호 일치 검증 (객체 레벨에서 검증)
.refine((data) => data.password === data.confirmPassword, {
  message: "비밀번호가 일치하지 않습니다",
  path: ["confirmPassword"],  // 에러 표시 위치
});

type SignUpFormData = z.infer<typeof signUpSchema>;

export default function SignUpForm() {
  const {
    register,
    handleSubmit,
    formState: { errors, isSubmitting },
    watch,     // 📌 값 실시간 감시
    setError,  // 📌 수동으로 에러 설정
  } = useForm<SignUpFormData>({
    resolver: zodResolver(signUpSchema),
    mode: 'onBlur',  // 📌 input에서 포커스가 빠질 때 검증
  });

  // ===== 📌 비밀번호 강도 표시 =====
  const password = watch('password', '');  // 비밀번호 실시간 감시

  const getPasswordStrength = (pwd: string) => {
    let strength = 0;
    if (pwd.length >= 8) strength++;
    if (/[A-Z]/.test(pwd)) strength++;
    if (/[a-z]/.test(pwd)) strength++;
    if (/[0-9]/.test(pwd)) strength++;
    if (/[^A-Za-z0-9]/.test(pwd)) strength++;  // 특수문자
    return strength;
  };

  const onSubmit = async (data: SignUpFormData) => {
    try {
      const response = await fetch('/api/signup', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(data),
      });

      if (!response.ok) {
        const error = await response.json();

        // 📌 서버에서 온 에러를 폼에 표시
        if (error.field === 'email') {
          setError('email', { message: error.message });
        }
        if (error.field === 'username') {
          setError('username', { message: error.message });
        }
        return;
      }

      alert('회원가입 성공!');
    } catch (error) {
      console.error(error);
    }
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)} className="space-y-4 max-w-md mx-auto">

      {/* 사용자명 */}
      <div>
        <label>사용자명</label>
        <input
          {...register('username')}
          className="w-full p-2 border rounded"
          placeholder="영문, 숫자, 밑줄만"
        />
        {errors.username && (
          <p className="text-red-500 text-sm">{errors.username.message}</p>
        )}
      </div>

      {/* 이메일 */}
      <div>
        <label>이메일</label>
        <input
          type="email"
          {...register('email')}
          className="w-full p-2 border rounded"
          placeholder="example@email.com"
        />
        {errors.email && (
          <p className="text-red-500 text-sm">{errors.email.message}</p>
        )}
      </div>

      {/* 비밀번호 */}
      <div>
        <label>비밀번호</label>
        <input
          type="password"
          {...register('password')}
          className="w-full p-2 border rounded"
          placeholder="대문자, 소문자, 숫자 포함 8자 이상"
        />
        {errors.password && (
          <p className="text-red-500 text-sm">{errors.password.message}</p>
        )}

        {/* 📌 비밀번호 강도 표시 바 */}
        <div className="flex gap-1 mt-2">
          {[1, 2, 3, 4, 5].map((level) => (
            <div
              key={level}
              className={`h-1 flex-1 rounded ${
                getPasswordStrength(password) >= level
                  ? 'bg-green-500'  // 충족
                  : 'bg-gray-200'   // 미충족
              }`}
            />
          ))}
        </div>
        <p className="text-xs text-gray-500 mt-1">
          비밀번호 강도: {getPasswordStrength(password)}/5
        </p>
      </div>

      {/* 비밀번호 확인 */}
      <div>
        <label>비밀번호 확인</label>
        <input
          type="password"
          {...register('confirmPassword')}
          className="w-full p-2 border rounded"
          placeholder="비밀번호를 다시 입력"
        />
        {errors.confirmPassword && (
          <p className="text-red-500 text-sm">{errors.confirmPassword.message}</p>
        )}
      </div>

      {/* 약관 동의 */}
      <div>
        <label className="flex items-center gap-2">
          <input type="checkbox" {...register('agreeToTerms')} />
          <span>이용약관에 동의합니다</span>
        </label>
        {errors.agreeToTerms && (
          <p className="text-red-500 text-sm">{errors.agreeToTerms.message}</p>
        )}
      </div>

      <button
        type="submit"
        disabled={isSubmitting}
        className="w-full py-2 bg-blue-500 text-white rounded hover:bg-blue-600 disabled:bg-gray-300"
      >
        {isSubmitting ? '가입 중...' : '회원가입'}
      </button>
    </form>
  );
}
```

---

## 6. shadcn/ui Form 컴포넌트 (더 예쁜 UI)

### 6.1 설치

```bash
# shadcn/ui의 Form 컴포넌트 설치
npx shadcn@latest add form input button select checkbox
```

### 6.2 shadcn/ui Form 사용법

```tsx
'use client';

import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';

// 📌 shadcn/ui 컴포넌트 import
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

export default function ShadcnFormExample() {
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
    console.log("제출 데이터:", data);
  };

  return (
    // 📌 Form 컴포넌트로 감싸기
    <Form {...form}>
      <form onSubmit={form.handleSubmit(onSubmit)} className="space-y-6">

        {/* 📌 텍스트 입력 (FormField 사용) */}
        <FormField
          control={form.control}
          name="username"
          render={({ field }) => (
            <FormItem>
              <FormLabel>사용자명</FormLabel>
              <FormControl>
                <Input placeholder="username" {...field} />
              </FormControl>
              <FormDescription>
                공개적으로 표시되는 이름입니다.
              </FormDescription>
              <FormMessage />  {/* 📌 에러 메시지 자동 표시 */}
            </FormItem>
          )}
        />

        {/* 📌 이메일 입력 */}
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

        {/* 📌 Select (드롭다운) */}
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

        {/* 📌 체크박스 */}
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
              <FormLabel className="!mt-0">이메일 알림 받기</FormLabel>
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

### 7.1 동적 필드 (Field Array) - 상품 여러 개 추가

```tsx
'use client';

import { useForm, useFieldArray } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';

// 📌 상품 목록이 있는 주문 폼
const orderSchema = z.object({
  customerName: z.string().min(1, "이름을 입력해주세요"),
  items: z.array(
    z.object({
      product: z.string().min(1, "상품명을 입력해주세요"),
      quantity: z.number().min(1, "수량은 1 이상이어야 합니다"),
    })
  ).min(1, "최소 1개의 상품이 필요합니다"),
});

type OrderFormData = z.infer<typeof orderSchema>;

export default function DynamicOrderForm() {
  const form = useForm<OrderFormData>({
    resolver: zodResolver(orderSchema),
    defaultValues: {
      customerName: '',
      items: [{ product: '', quantity: 1 }],  // 초기 1개
    },
  });

  // 📌 useFieldArray로 배열 필드 관리
  const { fields, append, remove } = useFieldArray({
    control: form.control,
    name: 'items',  // 배열 필드 이름
  });

  const onSubmit = (data: OrderFormData) => {
    console.log("주문 데이터:", data);
  };

  return (
    <form onSubmit={form.handleSubmit(onSubmit)} className="space-y-4">

      {/* 주문자명 */}
      <div>
        <label>주문자명</label>
        <input {...form.register('customerName')} className="border p-2" />
        {form.formState.errors.customerName && (
          <p className="text-red-500">{form.formState.errors.customerName.message}</p>
        )}
      </div>

      {/* 📌 동적 상품 목록 */}
      <div className="space-y-2">
        <label>상품 목록</label>

        {fields.map((field, index) => (
          <div key={field.id} className="flex gap-2 items-center">
            {/* 상품명 */}
            <input
              {...form.register(`items.${index}.product`)}
              placeholder="상품명"
              className="border p-2 flex-1"
            />

            {/* 수량 */}
            <input
              type="number"
              {...form.register(`items.${index}.quantity`, {
                valueAsNumber: true  // 📌 문자열을 숫자로 변환
              })}
              placeholder="수량"
              className="border p-2 w-20"
            />

            {/* 삭제 버튼 */}
            <button
              type="button"
              onClick={() => remove(index)}
              className="px-3 py-2 bg-red-500 text-white rounded"
            >
              삭제
            </button>
          </div>
        ))}

        {/* 📌 상품 추가 버튼 */}
        <button
          type="button"
          onClick={() => append({ product: '', quantity: 1 })}
          className="px-4 py-2 bg-green-500 text-white rounded"
        >
          + 상품 추가
        </button>
      </div>

      <button type="submit" className="px-6 py-2 bg-blue-500 text-white rounded">
        주문하기
      </button>
    </form>
  );
}
```

### 7.2 비동기 검증 (사용자명 중복 체크)

```typescript
// 📌 서버에서 사용자명 중복 체크
const usernameSchema = z.string()
  .min(3, "3자 이상 입력해주세요")
  .refine(
    async (username) => {
      // API 호출로 중복 체크
      const response = await fetch(`/api/check-username?username=${username}`);
      const { available } = await response.json();
      return available;  // true면 사용 가능
    },
    { message: "이미 사용 중인 사용자명입니다" }
  );

// useForm에서 비동기 검증 모드 설정
const form = useForm({
  resolver: zodResolver(schema),
  mode: 'onBlur',          // 포커스 빠질 때 검증
  reValidateMode: 'onBlur', // 재검증도 포커스 빠질 때
});
```

### 7.3 조건부 필드 표시

```tsx
'use client';

import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';

// 📌 연락 방법에 따라 다른 필드 필요
const contactSchema = z.discriminatedUnion("contactMethod", [
  z.object({
    contactMethod: z.literal("email"),
    email: z.string().email("올바른 이메일을 입력해주세요"),
  }),
  z.object({
    contactMethod: z.literal("phone"),
    phone: z.string().regex(/^01[0-9]-[0-9]{4}-[0-9]{4}$/, "올바른 전화번호를 입력해주세요"),
  }),
]);

type ContactFormData = z.infer<typeof contactSchema>;

export default function ConditionalForm() {
  const form = useForm<ContactFormData>({
    resolver: zodResolver(contactSchema),
    defaultValues: { contactMethod: "email", email: "" },
  });

  // 📌 contactMethod 값 실시간 감시
  const contactMethod = form.watch("contactMethod");

  return (
    <form onSubmit={form.handleSubmit((data) => console.log(data))}>

      {/* 연락 방법 선택 */}
      <select {...form.register("contactMethod")}>
        <option value="email">이메일</option>
        <option value="phone">전화</option>
      </select>

      {/* 📌 이메일 선택 시에만 표시 */}
      {contactMethod === "email" && (
        <div>
          <input
            type="email"
            {...form.register("email")}
            placeholder="이메일 주소"
          />
        </div>
      )}

      {/* 📌 전화 선택 시에만 표시 */}
      {contactMethod === "phone" && (
        <div>
          <input
            type="tel"
            {...form.register("phone")}
            placeholder="010-1234-5678"
          />
        </div>
      )}

      <button type="submit">제출</button>
    </form>
  );
}
```

### 7.4 폼 상태 관리 (유용한 값들)

```tsx
const {
  register,
  handleSubmit,
  formState: {
    errors,              // 📌 필드별 에러 객체
    isSubmitting,        // 📌 제출 중인가?
    isSubmitSuccessful,  // 📌 제출 성공했나?
    isDirty,             // 📌 폼이 수정됐나?
    isValid,             // 📌 모든 검증 통과?
    dirtyFields,         // 📌 수정된 필드들
    touchedFields,       // 📌 터치(포커스)된 필드들
  },
  watch,        // 📌 값 실시간 감시
  setValue,     // 📌 프로그래밍으로 값 설정
  getValues,    // 📌 현재 값 가져오기
  reset,        // 📌 폼 초기화
  setError,     // 📌 수동으로 에러 설정
  clearErrors,  // 📌 에러 제거
  trigger,      // 📌 수동으로 검증 실행
} = useForm();

// 사용 예시:
// 폼 초기화
reset();

// 특정 필드 값 설정
setValue('email', 'new@email.com');

// 현재 모든 값 가져오기
const values = getValues();

// 수동으로 에러 설정 (서버 에러 표시 등)
setError('email', { message: '이미 사용 중인 이메일입니다' });

// 특정 필드만 검증 실행
await trigger('email');
```

---

## 8. Server Actions와 통합 (Next.js 14)

### 8.1 서버 액션 정의

```typescript
// app/actions/contact.ts
'use server';

import { z } from 'zod';

// 📌 서버에서도 같은 스키마로 검증!
const contactSchema = z.object({
  name: z.string().min(1, "이름을 입력해주세요"),
  email: z.string().email("올바른 이메일을 입력해주세요"),
  message: z.string().min(10, "10자 이상 입력해주세요"),
});

export async function submitContact(formData: FormData) {
  // 📌 FormData를 객체로 변환 후 검증
  const result = contactSchema.safeParse({
    name: formData.get('name'),
    email: formData.get('email'),
    message: formData.get('message'),
  });

  // 검증 실패 시
  if (!result.success) {
    return {
      success: false,
      error: result.error.flatten()  // 에러를 클라이언트가 쓰기 쉬운 형태로
    };
  }

  // 검증 성공 - 데이터 처리
  // await sendEmail(result.data);
  // await saveToDatabase(result.data);

  return { success: true };
}
```

### 8.2 클라이언트에서 사용

```tsx
'use client';

import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';
import { submitContact } from '@/app/actions/contact';
import { useTransition } from 'react';

// 클라이언트에서도 같은 스키마 사용
const contactSchema = z.object({
  name: z.string().min(1, "이름을 입력해주세요"),
  email: z.string().email("올바른 이메일을 입력해주세요"),
  message: z.string().min(10, "10자 이상 입력해주세요"),
});

type ContactFormData = z.infer<typeof contactSchema>;

export default function ContactForm() {
  const [isPending, startTransition] = useTransition();

  const form = useForm<ContactFormData>({
    resolver: zodResolver(contactSchema),
  });

  const onSubmit = (data: ContactFormData) => {
    startTransition(async () => {
      // 📌 FormData 생성
      const formData = new FormData();
      Object.entries(data).forEach(([key, value]) => {
        formData.append(key, value);
      });

      // 📌 서버 액션 호출
      const result = await submitContact(formData);

      if (!result.success && result.error) {
        // 📌 서버 에러를 폼에 표시
        const errors = result.error.fieldErrors;
        Object.entries(errors).forEach(([field, messages]) => {
          if (messages && messages[0]) {
            form.setError(field as keyof ContactFormData, {
              message: messages[0]
            });
          }
        });
        return;
      }

      alert('문의가 접수되었습니다!');
      form.reset();
    });
  };

  return (
    <form onSubmit={form.handleSubmit(onSubmit)} className="space-y-4">
      <div>
        <input {...form.register('name')} placeholder="이름" />
        {form.formState.errors.name && (
          <p className="text-red-500">{form.formState.errors.name.message}</p>
        )}
      </div>

      <div>
        <input {...form.register('email')} placeholder="이메일" />
        {form.formState.errors.email && (
          <p className="text-red-500">{form.formState.errors.email.message}</p>
        )}
      </div>

      <div>
        <textarea {...form.register('message')} placeholder="문의 내용" />
        {form.formState.errors.message && (
          <p className="text-red-500">{form.formState.errors.message.message}</p>
        )}
      </div>

      <button type="submit" disabled={isPending}>
        {isPending ? '전송 중...' : '문의하기'}
      </button>
    </form>
  );
}
```

---

## 9. 자주 하는 실수와 해결

### 실수 1: 'use client' 빠뜨림

```tsx
// ❌ 에러: useForm은 클라이언트 컴포넌트에서만 사용 가능
import { useForm } from 'react-hook-form';

export default function Form() {
  const form = useForm();  // 에러 발생!
}

// ✅ 해결: 'use client' 추가
'use client';

import { useForm } from 'react-hook-form';

export default function Form() {
  const form = useForm();  // 정상 작동
}
```

### 실수 2: number 타입 input 처리

```tsx
// ❌ 문제: HTML input은 항상 문자열 반환
<input type="number" {...register('age')} />
// age 값: "25" (문자열) - Zod number 검증 실패!

// ✅ 해결 1: valueAsNumber 옵션
<input
  type="number"
  {...register('age', { valueAsNumber: true })}
/>
// age 값: 25 (숫자)

// ✅ 해결 2: Zod에서 변환
const schema = z.object({
  age: z.string().transform((val) => parseInt(val, 10)),
});
```

### 실수 3: 체크박스 값 처리

```tsx
// ❌ 문제: 체크박스 기본값 설정 안 됨
const schema = z.object({
  agree: z.boolean(),  // 체크 안 하면 undefined
});

// ✅ 해결: default 값 설정
const schema = z.object({
  agree: z.boolean().default(false),
});

// 또는 반드시 true여야 하는 경우
const schema = z.object({
  agree: z.literal(true, {
    errorMap: () => ({ message: "동의가 필요합니다" }),
  }),
});
```

### 실수 4: 에러 메시지가 안 보임

```tsx
// ❌ 문제: errors 체크를 잘못함
{errors.email.message}  // email이 없으면 에러!

// ✅ 해결: optional chaining 또는 조건부 렌더링
{errors.email?.message}
// 또는
{errors.email && <p>{errors.email.message}</p>}
```

### 실수 5: Select/Checkbox가 register로 안 됨

```tsx
// ❌ shadcn/ui Select는 register로 직접 연결 불가

// ✅ 해결: Controller 또는 FormField 사용
<FormField
  control={form.control}
  name="role"
  render={({ field }) => (
    <Select onValueChange={field.onChange} value={field.value}>
      {/* ... */}
    </Select>
  )}
/>
```

---

## 10. 실전 패턴 모음

### 패턴 1: 스키마 재사용

```typescript
// lib/schemas/user.ts
import { z } from 'zod';

// 📌 기본 스키마들을 따로 정의
export const emailSchema = z.string()
  .min(1, "이메일을 입력해주세요")
  .email("올바른 이메일 형식이 아닙니다");

export const passwordSchema = z.string()
  .min(8, "8자 이상 입력해주세요")
  .regex(/[A-Z]/, "대문자를 포함해야 합니다")
  .regex(/[a-z]/, "소문자를 포함해야 합니다")
  .regex(/[0-9]/, "숫자를 포함해야 합니다");

// 📌 조합해서 사용
export const loginSchema = z.object({
  email: emailSchema,
  password: z.string().min(1, "비밀번호를 입력해주세요"),
});

export const signUpSchema = z.object({
  email: emailSchema,
  password: passwordSchema,
  confirmPassword: z.string(),
}).refine((data) => data.password === data.confirmPassword, {
  message: "비밀번호가 일치하지 않습니다",
  path: ["confirmPassword"],
});
```

### 패턴 2: 에러 핸들링 유틸

```typescript
// lib/utils/form-errors.ts
import { FieldErrors } from 'react-hook-form';

// 📌 첫 번째 에러 메시지 가져오기
export function getFirstError(errors: FieldErrors): string | null {
  const firstKey = Object.keys(errors)[0];
  if (!firstKey) return null;

  const error = errors[firstKey];
  if (error && 'message' in error) {
    return error.message as string;
  }
  return null;
}

// 📌 서버 에러를 폼에 적용
export function applyServerErrors(
  setError: (name: string, error: { message: string }) => void,
  errors: Record<string, string[]>
) {
  Object.entries(errors).forEach(([field, messages]) => {
    if (messages[0]) {
      setError(field, { message: messages[0] });
    }
  });
}
```

### 패턴 3: 로딩 상태 표시

```tsx
function SubmitButton({ isSubmitting }: { isSubmitting: boolean }) {
  return (
    <button
      type="submit"
      disabled={isSubmitting}
      className="relative"
    >
      {isSubmitting && (
        <span className="absolute inset-0 flex items-center justify-center">
          <svg className="animate-spin h-5 w-5" viewBox="0 0 24 24">
            <circle
              className="opacity-25"
              cx="12" cy="12" r="10"
              stroke="currentColor"
              strokeWidth="4"
            />
            <path
              className="opacity-75"
              fill="currentColor"
              d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4z"
            />
          </svg>
        </span>
      )}
      <span className={isSubmitting ? 'invisible' : ''}>
        제출
      </span>
    </button>
  );
}
```

---

## 참고 자료

- [React Hook Form 공식 문서](https://react-hook-form.com/)
- [Zod 공식 문서](https://zod.dev/)
- [shadcn/ui Form 컴포넌트](https://ui.shadcn.com/docs/components/form)
- [React Hook Form + Zod 예제](https://react-hook-form.com/get-started#SchemaValidation)
