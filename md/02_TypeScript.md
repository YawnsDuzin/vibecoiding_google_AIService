# TypeScript 완벽 가이드

## 1. TypeScript란 무엇인가요?

### 쉬운 비유로 이해하기

**JavaScript**가 자유롭게 글을 쓸 수 있는 **빈 노트**라면,
**TypeScript**는 **양식이 있는 서류**입니다.

JavaScript에서는 이런 실수를 해도 에러가 안 납니다:
```javascript
let age = "스물다섯";  // 나이에 문자열?
age = 25;              // 갑자기 숫자로 바꿈
age.toUpperCase();     // 숫자에 문자열 메서드?? → 실행 시 에러!
```

TypeScript는 이런 실수를 **코드 작성 중에** 잡아줍니다!

### 왜 TypeScript를 사용하나요?

| 상황 | JavaScript | TypeScript |
|------|------------|------------|
| 오타 발견 | 실행해봐야 알 수 있음 | 작성하면서 바로 알려줌 |
| 자동완성 | 제한적 | 완벽한 자동완성 |
| 함수 사용법 | 문서 찾아봐야 함 | 마우스 올리면 바로 표시 |
| 리팩토링 | 위험함 | 안전하게 가능 |
| 팀 협업 | 코드 이해 어려움 | 타입이 문서 역할 |

### 이 문서를 읽기 전에 알아야 할 것

- JavaScript 기초 (변수, 함수, 배열, 객체)
- 화살표 함수 (`() => {}`)
- ES6 문법 (const, let, 템플릿 리터럴 등)

---

## 2. TypeScript 시작하기

### 2.1 Next.js에서는 이미 설정되어 있어요!

Next.js 프로젝트를 만들 때 TypeScript를 선택했다면, 별도 설치 없이 바로 사용할 수 있습니다.

### 2.2 파일 확장자

```
JavaScript → .js, .jsx
TypeScript → .ts, .tsx (.tsx는 React 컴포넌트용)
```

---

## 3. 기본 타입 배우기

### 3.1 타입이란?

타입은 **값의 종류**를 말합니다.

```typescript
// 변수명 뒤에 : 타입 을 붙입니다
let 이름: string = "홍길동";
let 나이: number = 25;
let 결혼여부: boolean = false;
```

### 3.2 기본 타입 종류

```typescript
// 📌 문자열 (string) - 글자, 텍스트
let name: string = "홍길동";
let greeting: string = `안녕하세요, ${name}님!`;  // 템플릿 리터럴도 OK

// 📌 숫자 (number) - 정수, 소수 모두 포함
let age: number = 25;
let price: number = 99.99;
let negative: number = -10;

// 📌 불리언 (boolean) - true 또는 false
let isLoggedIn: boolean = true;
let hasPermission: boolean = false;

// 📌 null과 undefined - "없음"을 나타냄
let nothing: null = null;           // 의도적으로 비어있음
let notYet: undefined = undefined;  // 아직 값이 없음
```

### 3.3 타입 추론 - 생략해도 되는 경우

TypeScript는 똑똑해서, 값을 보고 타입을 **추론**합니다:

```typescript
// 😃 타입을 명시적으로 쓴 경우
let name: string = "홍길동";

// 😃 타입 추론 - 이렇게 해도 됩니다!
let name = "홍길동";  // TypeScript가 string이라고 추론

// 둘 다 정상 작동합니다!
```

**언제 타입을 명시해야 하나요?**
- 변수를 먼저 선언하고 나중에 값을 넣을 때
- 타입이 명확하지 않을 때
- 팀 규칙에 따라

---

## 4. 배열과 객체

### 4.1 배열 (Array)

```typescript
// 📌 방법 1: 타입[] (더 많이 사용)
let fruits: string[] = ["사과", "바나나", "오렌지"];
let numbers: number[] = [1, 2, 3, 4, 5];

// 📌 방법 2: Array<타입>
let colors: Array<string> = ["빨강", "파랑", "초록"];

// ❌ 잘못된 사용 - 타입이 다르면 에러!
let mixed: string[] = ["사과", 123];  // 에러! 123은 숫자

// ✅ 여러 타입을 허용하려면
let mixed: (string | number)[] = ["사과", 123];  // OK!
```

### 4.2 객체 (Object)

```typescript
// 📌 객체 타입 직접 정의
let user: { name: string; age: number } = {
  name: "홍길동",
  age: 25,
};

// 📌 선택적 속성 (있어도 되고 없어도 되는 것)
let user: { name: string; age?: number } = {
  name: "홍길동",
  // age는 없어도 OK (물음표 덕분에)
};

// 📌 읽기 전용 (수정 불가)
let config: { readonly apiKey: string } = {
  apiKey: "secret-key",
};
config.apiKey = "new-key";  // ❌ 에러! 수정 불가
```

---

## 5. interface와 type - 타입에 이름 붙이기

매번 `{ name: string; age: number }` 쓰기 귀찮죠? 이름을 붙여봅시다!

### 5.1 interface (인터페이스)

```typescript
// 📌 인터페이스 정의 - "User 타입은 이렇게 생겼다"
interface User {
  name: string;
  age: number;
  email: string;
}

// 📌 사용하기
let user1: User = {
  name: "홍길동",
  age: 25,
  email: "hong@example.com",
};

let user2: User = {
  name: "김철수",
  age: 30,
  email: "kim@example.com",
};

// ❌ 속성이 부족하면 에러!
let user3: User = {
  name: "이영희",
  // age와 email이 없어서 에러!
};
```

### 5.2 선택적 속성과 읽기 전용

```typescript
interface User {
  id: number;
  name: string;
  email: string;
  phone?: string;         // 📌 선택적 (있어도 되고 없어도 됨)
  readonly createdAt: Date; // 📌 읽기 전용 (수정 불가)
}

// 사용 예시
let user: User = {
  id: 1,
  name: "홍길동",
  email: "hong@example.com",
  // phone은 없어도 OK
  createdAt: new Date(),
};

user.createdAt = new Date();  // ❌ 에러! readonly는 수정 불가
```

### 5.3 type (타입 별칭)

interface와 비슷하지만, 더 다양한 용도로 사용:

```typescript
// 📌 객체 타입 (interface와 동일하게 사용)
type User = {
  name: string;
  age: number;
};

// 📌 유니온 타입 - "이것 또는 저것"
type Status = "pending" | "success" | "error";

let currentStatus: Status = "pending";  // OK
currentStatus = "loading";              // ❌ 에러! 허용된 값이 아님

// 📌 여러 타입 중 하나
type ID = string | number;

let userId: ID = "abc123";  // OK
userId = 123;               // OK
userId = true;              // ❌ 에러! boolean은 안됨
```

### 5.4 interface vs type 언제 뭘 써야 하나요?

```typescript
// ✅ interface 권장 - 객체의 형태를 정의할 때
interface User {
  name: string;
  age: number;
}

// ✅ type 권장 - 유니온, 간단한 별칭이 필요할 때
type Status = "pending" | "success" | "error";
type Point = { x: number; y: number };

// 둘 다 써도 됩니다! 팀 규칙에 따르세요.
```

---

## 6. 함수에 타입 사용하기

### 6.1 매개변수와 반환 타입

```typescript
// 📌 함수 선언문
function add(a: number, b: number): number {
  return a + b;
}

// 📌 화살표 함수
const multiply = (a: number, b: number): number => {
  return a * b;
};

// 📌 반환값이 없을 때 - void
function sayHello(name: string): void {
  console.log(`안녕하세요, ${name}님!`);
  // return이 없음
}

// 📌 사용 예시
add(1, 2);        // OK → 3
add("1", 2);      // ❌ 에러! 문자열은 안됨
```

### 6.2 선택적 매개변수

```typescript
// 📌 물음표(?)로 선택적 매개변수 표시
function greet(name: string, greeting?: string): string {
  if (greeting) {
    return `${greeting}, ${name}!`;
  }
  return `안녕하세요, ${name}!`;
}

greet("홍길동");              // "안녕하세요, 홍길동!"
greet("홍길동", "반갑습니다"); // "반갑습니다, 홍길동!"
```

### 6.3 기본값 매개변수

```typescript
// 📌 기본값이 있으면 타입 추론됨
function greet(name: string, greeting: string = "안녕하세요"): string {
  return `${greeting}, ${name}!`;
}

greet("홍길동");              // "안녕하세요, 홍길동!"
greet("홍길동", "반갑습니다"); // "반갑습니다, 홍길동!"
```

---

## 7. 자주 사용하는 패턴

### 7.1 React 컴포넌트에서 Props 타입

```tsx
// 📌 컴포넌트 Props 타입 정의
interface ButtonProps {
  label: string;
  onClick: () => void;  // 함수 타입
  disabled?: boolean;   // 선택적
  size?: "small" | "medium" | "large";  // 정해진 값만
}

// 📌 컴포넌트에서 사용
function Button({ label, onClick, disabled = false, size = "medium" }: ButtonProps) {
  return (
    <button onClick={onClick} disabled={disabled} className={size}>
      {label}
    </button>
  );
}

// 📌 사용할 때
<Button label="클릭" onClick={() => console.log("클릭!")} />
<Button label="삭제" onClick={handleDelete} disabled size="large" />
```

### 7.2 useState에서 타입 사용

```tsx
import { useState } from 'react';

// 📌 기본 타입은 추론됨
const [count, setCount] = useState(0);  // number로 추론
const [name, setName] = useState("");   // string으로 추론

// 📌 초기값이 null일 수 있을 때
interface User {
  id: number;
  name: string;
}

const [user, setUser] = useState<User | null>(null);

// 📌 빈 배열로 시작할 때
const [items, setItems] = useState<string[]>([]);
```

### 7.3 이벤트 핸들러 타입

```tsx
// 📌 클릭 이벤트
const handleClick = (event: React.MouseEvent<HTMLButtonElement>) => {
  console.log("클릭!", event.currentTarget);
};

// 📌 입력 이벤트
const handleChange = (event: React.ChangeEvent<HTMLInputElement>) => {
  console.log("입력값:", event.target.value);
};

// 📌 폼 제출 이벤트
const handleSubmit = (event: React.FormEvent<HTMLFormElement>) => {
  event.preventDefault();  // 페이지 새로고침 방지
  console.log("폼 제출!");
};

// 📌 사용 예시
<button onClick={handleClick}>클릭</button>
<input onChange={handleChange} />
<form onSubmit={handleSubmit}>...</form>
```

---

## 8. 유용한 유틸리티 타입

TypeScript가 제공하는 편리한 내장 타입들:

### 8.1 Partial - 모든 속성을 선택적으로

```typescript
interface User {
  id: number;
  name: string;
  email: string;
}

// 📌 Partial<User> = 모든 속성이 선택적
type UpdateUser = Partial<User>;
// 결과: { id?: number; name?: string; email?: string; }

// 📌 사용 예시 - 일부만 업데이트할 때
function updateUser(id: number, updates: Partial<User>) {
  // name만 업데이트해도 OK
}

updateUser(1, { name: "새 이름" });
```

### 8.2 Pick - 특정 속성만 선택

```typescript
interface User {
  id: number;
  name: string;
  email: string;
  password: string;
}

// 📌 Pick<User, "id" | "name"> = id와 name만 선택
type PublicUser = Pick<User, "id" | "name">;
// 결과: { id: number; name: string; }

// 📌 비밀번호 없이 공개 정보만 반환할 때
function getPublicProfile(user: User): PublicUser {
  return { id: user.id, name: user.name };
}
```

### 8.3 Omit - 특정 속성 제외

```typescript
interface User {
  id: number;
  name: string;
  email: string;
  password: string;
}

// 📌 Omit<User, "password"> = password 제외
type SafeUser = Omit<User, "password">;
// 결과: { id: number; name: string; email: string; }
```

---

## 9. 자주 하는 실수와 해결

### 실수 1: any 남용하기

```typescript
// ❌ 나쁜 예 - any는 TypeScript의 장점을 포기하는 것
let data: any = fetchData();
data.whatever();  // 에러 체크 안됨

// ✅ 좋은 예 - 정확한 타입 사용
interface ApiResponse {
  id: number;
  name: string;
}
let data: ApiResponse = fetchData();
```

### 실수 2: 타입 단언 남용

```typescript
// ❌ 나쁜 예 - as로 강제 변환
const data = response as User;  // 실제로 User가 아닐 수 있음

// ✅ 좋은 예 - 타입 가드 사용
function isUser(data: unknown): data is User {
  return typeof data === "object" && data !== null && "name" in data;
}

if (isUser(response)) {
  console.log(response.name);  // 안전!
}
```

### 실수 3: null/undefined 체크 안 하기

```typescript
// ❌ 나쁜 예
const user: User | null = getUser();
console.log(user.name);  // 에러! user가 null일 수 있음

// ✅ 좋은 예 - 체크 후 사용
if (user) {
  console.log(user.name);  // 안전!
}

// ✅ 또는 옵셔널 체이닝 사용
console.log(user?.name);  // user가 null이면 undefined 반환
```

### 실수 4: 빈 배열의 타입

```typescript
// ❌ 나쁜 예 - never[]로 추론됨
const items = [];
items.push("hello");  // 에러!

// ✅ 좋은 예 - 타입 명시
const items: string[] = [];
items.push("hello");  // OK!
```

---

## 10. 실전 예제: 간단한 TODO 앱 타입

```tsx
// 📌 타입 정의
interface Todo {
  id: number;
  text: string;
  completed: boolean;
  createdAt: Date;
}

// 📌 새 TODO 만들기 (id와 createdAt은 자동 생성)
type CreateTodoInput = Omit<Todo, "id" | "createdAt">;

// 📌 TODO 업데이트 (일부만 변경 가능)
type UpdateTodoInput = Partial<Pick<Todo, "text" | "completed">>;

// 📌 컴포넌트에서 사용
interface TodoListProps {
  todos: Todo[];
  onToggle: (id: number) => void;
  onDelete: (id: number) => void;
}

function TodoList({ todos, onToggle, onDelete }: TodoListProps) {
  return (
    <ul>
      {todos.map((todo) => (
        <li key={todo.id}>
          <input
            type="checkbox"
            checked={todo.completed}
            onChange={() => onToggle(todo.id)}
          />
          <span style={{ textDecoration: todo.completed ? "line-through" : "none" }}>
            {todo.text}
          </span>
          <button onClick={() => onDelete(todo.id)}>삭제</button>
        </li>
      ))}
    </ul>
  );
}
```

---

## 11. VSCode에서 TypeScript 활용 팁

### 11.1 마우스 올려서 타입 확인

변수나 함수 위에 마우스를 올리면 타입이 표시됩니다.

### 11.2 자동완성 활용

객체의 속성을 입력할 때 `Ctrl + Space`를 누르면 자동완성이 나옵니다.

### 11.3 빠른 수정

에러가 있는 곳에서 `Ctrl + .`을 누르면 자동 수정 옵션이 나옵니다.

### 11.4 타입 정의로 이동

`Ctrl + 클릭` 또는 `F12`로 타입 정의 파일로 이동할 수 있습니다.

---

## 12. 다음 단계

TypeScript 기초를 익혔다면:

1. **Zod**로 런타임 유효성 검사하기 → `09_ReactHookForm_Zod.md`
2. **React Query**와 함께 타입 안전한 API 호출하기 → `08_Zustand_ReactQuery.md`

---

## 참고 자료

- [TypeScript 공식 문서 (영문)](https://www.typescriptlang.org/docs/)
- [TypeScript Playground](https://www.typescriptlang.org/play) - 브라우저에서 바로 실습!
- [React TypeScript Cheatsheet](https://react-typescript-cheatsheet.netlify.app/)
