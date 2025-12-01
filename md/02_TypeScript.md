# TypeScript 가이드

## 1. 개요

TypeScript는 JavaScript에 정적 타입을 추가한 프로그래밍 언어입니다. Microsoft에서 개발했으며, JavaScript의 상위 집합(superset)입니다.

### 주요 특징
- **정적 타입 검사**: 컴파일 시점에 오류 발견
- **IDE 지원**: 자동완성, 리팩토링 지원
- **최신 JavaScript 기능**: ES6+ 기능 지원
- **점진적 도입**: JavaScript와 혼용 가능

---

## 2. 설치 및 설정

```bash
# 전역 설치
npm install -g typescript

# 프로젝트에 설치
npm install --save-dev typescript

# 타입 검사 실행
npx tsc --noEmit

# tsconfig.json 생성
npx tsc --init
```

### tsconfig.json 기본 설정

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "ESNext",
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "react-jsx"
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules"]
}
```

---

## 3. 기본 타입

### 3.1 원시 타입

```typescript
// 문자열
let name: string = "홍길동";

// 숫자
let age: number = 25;
let price: number = 99.99;

// 불리언
let isActive: boolean = true;

// null과 undefined
let nothing: null = null;
let notDefined: undefined = undefined;

// any (사용 자제)
let anything: any = "문자열";
anything = 123; // OK

// unknown (any보다 안전)
let unknownValue: unknown = "문자열";
// unknownValue.toUpperCase(); // 에러! 타입 체크 필요
if (typeof unknownValue === "string") {
  unknownValue.toUpperCase(); // OK
}
```

### 3.2 배열과 튜플

```typescript
// 배열
let numbers: number[] = [1, 2, 3];
let strings: Array<string> = ["a", "b", "c"];

// 튜플 (고정 길이, 고정 타입)
let tuple: [string, number] = ["홍길동", 25];
let rgb: [number, number, number] = [255, 128, 0];

// 튜플 접근
const [name, age] = tuple;
```

### 3.3 객체 타입

```typescript
// 객체 타입 정의
let user: { name: string; age: number } = {
  name: "홍길동",
  age: 25,
};

// 선택적 속성 (?)
let config: { host: string; port?: number } = {
  host: "localhost",
  // port는 선택사항
};

// 읽기 전용 (readonly)
let point: { readonly x: number; readonly y: number } = {
  x: 10,
  y: 20,
};
// point.x = 30; // 에러!
```

---

## 4. 인터페이스와 타입 별칭

### 4.1 인터페이스

```typescript
// 기본 인터페이스
interface User {
  id: number;
  name: string;
  email: string;
  age?: number; // 선택적 속성
  readonly createdAt: Date; // 읽기 전용
}

const user: User = {
  id: 1,
  name: "홍길동",
  email: "hong@example.com",
  createdAt: new Date(),
};

// 인터페이스 확장
interface Admin extends User {
  role: "admin" | "superadmin";
  permissions: string[];
}

// 다중 확장
interface SuperAdmin extends User, Admin {
  secretKey: string;
}
```

### 4.2 타입 별칭

```typescript
// 기본 타입 별칭
type ID = string | number;
type Point = { x: number; y: number };

// 유니온 타입
type Status = "pending" | "success" | "error";

// 인터섹션 타입
type AdminUser = User & { role: string };

// 함수 타입
type GreetFunction = (name: string) => string;
```

### 4.3 인터페이스 vs 타입 별칭

```typescript
// 인터페이스: 확장 가능 (선언 병합)
interface Window {
  title: string;
}
interface Window {
  count: number;
}
// Window는 { title: string; count: number }

// 타입 별칭: 확장 불가 (유니온, 튜플에 적합)
type Response = string | number;
type Coordinates = [number, number];
```

---

## 5. 함수

### 5.1 함수 타입 선언

```typescript
// 매개변수와 반환 타입
function add(a: number, b: number): number {
  return a + b;
}

// 화살표 함수
const multiply = (a: number, b: number): number => a * b;

// void 반환 (반환값 없음)
function logMessage(message: string): void {
  console.log(message);
}

// never 반환 (절대 반환하지 않음)
function throwError(message: string): never {
  throw new Error(message);
}
```

### 5.2 선택적 매개변수와 기본값

```typescript
// 선택적 매개변수
function greet(name: string, greeting?: string): string {
  return `${greeting || "Hello"}, ${name}!`;
}

// 기본값
function greetWithDefault(name: string, greeting: string = "Hello"): string {
  return `${greeting}, ${name}!`;
}

// 나머지 매개변수
function sum(...numbers: number[]): number {
  return numbers.reduce((acc, n) => acc + n, 0);
}
```

### 5.3 함수 오버로딩

```typescript
// 오버로드 시그니처
function process(value: string): string;
function process(value: number): number;
function process(value: string | number): string | number {
  if (typeof value === "string") {
    return value.toUpperCase();
  }
  return value * 2;
}

const result1 = process("hello"); // string
const result2 = process(10); // number
```

---

## 6. 제네릭

### 6.1 기본 제네릭

```typescript
// 제네릭 함수
function identity<T>(value: T): T {
  return value;
}

const str = identity<string>("hello"); // string
const num = identity(123); // number (타입 추론)

// 제네릭 배열 함수
function getFirst<T>(arr: T[]): T | undefined {
  return arr[0];
}
```

### 6.2 제네릭 인터페이스

```typescript
interface ApiResponse<T> {
  data: T;
  status: number;
  message: string;
}

interface User {
  id: number;
  name: string;
}

const userResponse: ApiResponse<User> = {
  data: { id: 1, name: "홍길동" },
  status: 200,
  message: "Success",
};

const listResponse: ApiResponse<User[]> = {
  data: [{ id: 1, name: "홍길동" }],
  status: 200,
  message: "Success",
};
```

### 6.3 제네릭 제약 조건

```typescript
// extends로 제약 조건 추가
interface HasLength {
  length: number;
}

function logLength<T extends HasLength>(value: T): void {
  console.log(value.length);
}

logLength("hello"); // OK
logLength([1, 2, 3]); // OK
// logLength(123); // 에러! number에는 length 없음

// keyof 활용
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

const user = { name: "홍길동", age: 25 };
getProperty(user, "name"); // OK
// getProperty(user, "email"); // 에러!
```

---

## 7. 유틸리티 타입

```typescript
interface User {
  id: number;
  name: string;
  email: string;
  age: number;
}

// Partial<T> - 모든 속성을 선택적으로
type PartialUser = Partial<User>;
// { id?: number; name?: string; email?: string; age?: number }

// Required<T> - 모든 속성을 필수로
type RequiredUser = Required<Partial<User>>;

// Pick<T, K> - 특정 속성만 선택
type UserBasic = Pick<User, "id" | "name">;
// { id: number; name: string }

// Omit<T, K> - 특정 속성 제외
type UserWithoutEmail = Omit<User, "email">;
// { id: number; name: string; age: number }

// Record<K, T> - 키-값 타입 정의
type UserRoles = Record<string, "admin" | "user" | "guest">;
// { [key: string]: "admin" | "user" | "guest" }

// Exclude<T, U> - 유니온에서 특정 타입 제외
type Status = "pending" | "success" | "error";
type SuccessOrError = Exclude<Status, "pending">;
// "success" | "error"

// Extract<T, U> - 유니온에서 특정 타입만 추출
type OnlyPending = Extract<Status, "pending">;
// "pending"

// ReturnType<T> - 함수 반환 타입 추출
function getUser() {
  return { id: 1, name: "홍길동" };
}
type UserReturn = ReturnType<typeof getUser>;
// { id: number; name: string }

// Parameters<T> - 함수 매개변수 타입 추출
type GetUserParams = Parameters<typeof getUser>;
// []
```

---

## 8. 타입 가드

```typescript
// typeof 타입 가드
function processValue(value: string | number) {
  if (typeof value === "string") {
    return value.toUpperCase(); // string으로 추론
  }
  return value.toFixed(2); // number로 추론
}

// instanceof 타입 가드
class Dog {
  bark() { console.log("멍멍"); }
}
class Cat {
  meow() { console.log("야옹"); }
}

function makeSound(animal: Dog | Cat) {
  if (animal instanceof Dog) {
    animal.bark();
  } else {
    animal.meow();
  }
}

// in 연산자
interface Fish {
  swim: () => void;
}
interface Bird {
  fly: () => void;
}

function move(animal: Fish | Bird) {
  if ("swim" in animal) {
    animal.swim();
  } else {
    animal.fly();
  }
}

// 사용자 정의 타입 가드
function isString(value: unknown): value is string {
  return typeof value === "string";
}

function process(value: unknown) {
  if (isString(value)) {
    console.log(value.toUpperCase()); // string으로 추론
  }
}
```

---

## 9. 고급 타입

### 9.1 조건부 타입

```typescript
// 기본 조건부 타입
type IsString<T> = T extends string ? true : false;

type A = IsString<string>; // true
type B = IsString<number>; // false

// 실용적인 예
type Flatten<T> = T extends Array<infer U> ? U : T;

type Str = Flatten<string[]>; // string
type Num = Flatten<number>; // number
```

### 9.2 맵드 타입

```typescript
// 기본 맵드 타입
type Readonly<T> = {
  readonly [P in keyof T]: T[P];
};

type Optional<T> = {
  [P in keyof T]?: T[P];
};

// 키 변환
type Getters<T> = {
  [P in keyof T as `get${Capitalize<string & P>}`]: () => T[P];
};

interface User {
  name: string;
  age: number;
}

type UserGetters = Getters<User>;
// { getName: () => string; getAge: () => number }
```

### 9.3 템플릿 리터럴 타입

```typescript
type EventName = "click" | "scroll" | "mousemove";
type EventHandler = `on${Capitalize<EventName>}`;
// "onClick" | "onScroll" | "onMousemove"

type HTTPMethod = "GET" | "POST" | "PUT" | "DELETE";
type Endpoint = "/users" | "/posts";
type APIRoute = `${HTTPMethod} ${Endpoint}`;
// "GET /users" | "GET /posts" | "POST /users" | ...
```

---

## 10. React에서 TypeScript

```typescript
import { useState, useEffect, FC, ReactNode } from "react";

// Props 타입 정의
interface ButtonProps {
  label: string;
  onClick: () => void;
  disabled?: boolean;
  children?: ReactNode;
}

// 함수형 컴포넌트
const Button: FC<ButtonProps> = ({ label, onClick, disabled = false }) => {
  return (
    <button onClick={onClick} disabled={disabled}>
      {label}
    </button>
  );
};

// useState
const [count, setCount] = useState<number>(0);
const [user, setUser] = useState<User | null>(null);

// useEffect
useEffect(() => {
  const fetchUser = async () => {
    const response = await fetch("/api/user");
    const data: User = await response.json();
    setUser(data);
  };
  fetchUser();
}, []);

// 이벤트 핸들러
const handleClick = (e: React.MouseEvent<HTMLButtonElement>) => {
  console.log(e.currentTarget);
};

const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
  console.log(e.target.value);
};

const handleSubmit = (e: React.FormEvent<HTMLFormElement>) => {
  e.preventDefault();
};
```

---

## 11. 타입 선언 파일 (.d.ts)

```typescript
// types/global.d.ts
declare global {
  interface Window {
    myGlobalVar: string;
  }
}

// 모듈 타입 선언
declare module "some-untyped-module" {
  export function doSomething(): void;
  export const version: string;
}

// 환경 변수 타입
declare namespace NodeJS {
  interface ProcessEnv {
    NODE_ENV: "development" | "production" | "test";
    DATABASE_URL: string;
    API_KEY: string;
  }
}

export {};
```

---

## 12. 자주 하는 실수와 해결

```typescript
// 1. 객체 속성 접근
const user = { name: "홍길동", age: 25 };
const key = "name";
// user[key]; // 에러!
user[key as keyof typeof user]; // OK

// 2. 빈 배열 초기화
const items: string[] = []; // 타입 명시
items.push("hello");

// 3. null 체크
function getLength(str: string | null): number {
  // return str.length; // 에러!
  return str?.length ?? 0; // OK
}

// 4. as const로 리터럴 타입 보존
const config = {
  endpoint: "/api",
  method: "GET",
} as const;
// config.method의 타입: "GET" (string이 아님)

// 5. 타입 단언 (주의해서 사용)
const element = document.getElementById("app") as HTMLDivElement;
```

---

## 참고 자료

- [TypeScript 공식 문서](https://www.typescriptlang.org/docs/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/)
- [TypeScript Playground](https://www.typescriptlang.org/play)
- [DefinitelyTyped](https://github.com/DefinitelyTyped/DefinitelyTyped)
