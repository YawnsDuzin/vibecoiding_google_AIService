# Resend 이메일 가이드

## 📌 이 문서를 읽기 전에 알아야 할 것

### 필수 선행 지식
| 개념 | 설명 | 중요도 |
|------|------|--------|
| Next.js API Route | 서버 API 만드는 방법 | ⭐⭐⭐ |
| React 기초 | 컴포넌트, props 개념 | ⭐⭐ |
| HTML 기초 | 기본 태그 이해 | ⭐⭐ |

### 이 문서에서 배우는 것
- 이메일을 코드로 보내는 방법
- 예쁜 이메일 템플릿 만들기
- 회원가입 인증, 비밀번호 재설정 이메일 구현
- 주문 확인 이메일 등 다양한 템플릿

---

## 1. 개요

### 📌 쉬운 비유로 이해하기

**Resend = 우체국 API**
```
전통적인 이메일 발송:
당신이 직접 우체국 건물을 짓고
우체부를 고용하고
배달 시스템을 구축해야 함
→ 매우 복잡하고 어려움

Resend 사용:
우체국에 "이 편지를 보내줘"라고 요청만 하면 됨
→ API 한 번 호출로 끝!
```

**React Email = 이메일용 레고 블록**
```
전통적인 이메일 작성:
HTML + 복잡한 인라인 CSS를 직접 작성
→ 이메일 클라이언트마다 다르게 보임
→ 테이블 기반 레이아웃 필요 (매우 복잡)

React Email 사용:
React 컴포넌트로 이메일 작성
→ 모든 이메일 클라이언트에서 동일하게 보임
→ 익숙한 React 문법 사용 가능
```

### Resend란?

```
📧 기존 이메일 발송 방법들의 문제:

1. SMTP 서버 직접 구축
   - 복잡한 서버 설정
   - 스팸 필터에 걸릴 위험
   - 유지보수 어려움

2. 기존 이메일 서비스 (SendGrid, Mailgun 등)
   - 복잡한 설정
   - 개발자 친화적이지 않음

3. Resend ✨
   - 간단한 API 한 줄로 이메일 발송
   - React로 이메일 템플릿 작성
   - 무료로 월 100개 이메일 발송
   - 개발자 친화적!
```

### 왜 Resend를 사용하나요?

| 방법 | 장점 | 단점 |
|------|------|------|
| Gmail SMTP | 무료 | 하루 500개 제한, 스팸 위험 |
| SendGrid | 안정적 | 복잡한 설정, 비쌈 |
| AWS SES | 저렴 | 설정 매우 복잡 |
| **Resend** | **쉬움, React Email, 무료 100개/월** | 대량 발송시 유료 |

### 언제 이메일을 보내나요?

```
📧 일반적인 이메일 발송 상황:

1. 회원가입 시
   - 이메일 인증 링크 발송
   - 환영 메시지

2. 비밀번호 관련
   - 비밀번호 재설정 링크
   - 비밀번호 변경 알림

3. 결제/주문
   - 주문 확인 이메일
   - 영수증 발송
   - 배송 알림

4. 마케팅
   - 뉴스레터
   - 프로모션 알림
```

---

## 2. 설치 및 설정

### 2.1 패키지 설치

```bash
# 📌 Resend - 이메일 발송 라이브러리
npm install resend

# 📌 React Email - 이메일 템플릿을 React로 작성 (선택사항이지만 강력 추천!)
npm install @react-email/components
```

### 2.2 Resend 가입 및 API 키 발급

```
1. https://resend.com 에 가입

2. Dashboard → API Keys → Create API Key

3. API Key 복사 (re_xxxx... 형태)
   ⚠️ 한 번만 보여주므로 바로 복사!
```

### 2.3 환경 변수 설정

```bash
# .env.local
RESEND_API_KEY=re_xxxxxxxxxxxxxxxxxxxxx

# 📌 프로덕션에서는 실제 도메인으로 변경
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

### 2.4 Resend 클라이언트 설정

```typescript
// lib/resend.ts
import { Resend } from 'resend';

// 📌 Resend 인스턴스 생성
// 이 인스턴스로 이메일을 발송합니다
export const resend = new Resend(process.env.RESEND_API_KEY);
```

---

## 3. 첫 번째 이메일 보내기

### 3.1 가장 간단한 이메일

```typescript
// app/api/send-email/route.ts
import { NextResponse } from 'next/server';
import { resend } from '@/lib/resend';

export async function POST(request: Request) {
  try {
    // 📌 이메일 발송!
    const { data, error } = await resend.emails.send({
      // 발신자: "표시 이름 <이메일주소>" 형식
      from: 'My App <noreply@myapp.com>',

      // 수신자: 배열로 여러 명에게 보낼 수 있음
      to: ['user@example.com'],

      // 제목
      subject: '안녕하세요! 첫 번째 이메일입니다',

      // 📌 텍스트만 있는 간단한 이메일
      text: '이것은 텍스트로만 이루어진 이메일입니다.',
    });

    // 에러 처리
    if (error) {
      console.error('이메일 발송 실패:', error);
      return NextResponse.json({ error }, { status: 500 });
    }

    // 성공!
    return NextResponse.json({
      message: '이메일 발송 성공!',
      emailId: data?.id
    });
  } catch (error) {
    console.error('서버 에러:', error);
    return NextResponse.json(
      { error: '이메일 발송 중 오류가 발생했습니다' },
      { status: 500 }
    );
  }
}
```

### 3.2 HTML 이메일 보내기

```typescript
// 📌 HTML을 직접 작성할 수도 있습니다
const { data, error } = await resend.emails.send({
  from: 'My App <noreply@myapp.com>',
  to: ['user@example.com'],
  subject: '환영합니다!',

  // 📌 HTML 이메일
  html: `
    <div style="font-family: Arial, sans-serif; max-width: 600px; margin: 0 auto;">
      <h1 style="color: #333;">환영합니다! 🎉</h1>
      <p style="color: #666; line-height: 1.6;">
        저희 서비스에 가입해 주셔서 감사합니다.
      </p>
      <a
        href="https://myapp.com/verify?token=xxx"
        style="
          display: inline-block;
          background-color: #3b82f6;
          color: white;
          padding: 12px 24px;
          text-decoration: none;
          border-radius: 6px;
        "
      >
        이메일 인증하기
      </a>
    </div>
  `,
});
```

### 3.3 테스트용 발송 (도메인 인증 전)

```typescript
// 📌 도메인 인증 전에는 Resend에서 제공하는 테스트 주소를 사용해야 합니다
const { data, error } = await resend.emails.send({
  // ⚠️ 도메인 인증 전에는 이 주소만 사용 가능!
  from: 'My App <onboarding@resend.dev>',

  // 본인 이메일로 테스트
  to: ['your-email@gmail.com'],

  subject: '테스트 이메일',
  text: '이메일이 잘 도착했나요?',
});
```

---

## 4. React Email 템플릿 (권장!)

### 📌 왜 React Email을 사용하나요?

```
HTML로 이메일 작성 시 문제점:
1. 이메일 클라이언트마다 CSS 지원이 다름
2. 인라인 스타일만 사용해야 함
3. 테이블 기반 레이아웃 필요
4. 테스트가 어려움

React Email 장점:
1. 익숙한 React 컴포넌트 문법
2. 자동으로 이메일 호환 HTML 생성
3. 미리보기 기능 제공
4. 재사용 가능한 컴포넌트
```

### 4.1 기본 템플릿 구조

```tsx
// emails/WelcomeEmail.tsx
import {
  Body,         // 📌 이메일 본문
  Button,       // 📌 클릭 가능한 버튼
  Container,    // 📌 중앙 정렬 컨테이너
  Head,         // 📌 메타 정보
  Heading,      // 📌 제목
  Html,         // 📌 최상위 요소
  Img,          // 📌 이미지
  Link,         // 📌 링크
  Preview,      // 📌 받은편지함에서 보이는 미리보기 텍스트
  Section,      // 📌 섹션 구분
  Text,         // 📌 텍스트
} from '@react-email/components';

// 📌 Props 타입 정의
interface WelcomeEmailProps {
  username: string;           // 사용자 이름
  verificationUrl: string;    // 인증 링크
}

// 📌 이메일 템플릿 컴포넌트
export default function WelcomeEmail({
  username,
  verificationUrl,
}: WelcomeEmailProps) {
  return (
    <Html>
      {/* 📌 <head> 영역 */}
      <Head />

      {/* 📌 받은편지함 미리보기에 표시되는 텍스트 */}
      <Preview>환영합니다! 이메일을 인증해주세요.</Preview>

      {/* 📌 본문 */}
      <Body style={main}>
        <Container style={container}>
          {/* 로고 */}
          <Img
            src="https://myapp.com/logo.png"
            width="150"
            height="50"
            alt="My App 로고"
            style={logo}
          />

          {/* 제목 */}
          <Heading style={heading}>
            환영합니다, {username}님! 🎉
          </Heading>

          {/* 설명 텍스트 */}
          <Text style={text}>
            저희 서비스에 가입해 주셔서 감사합니다.
            아래 버튼을 클릭하여 이메일을 인증해주세요.
          </Text>

          {/* 인증 버튼 */}
          <Section style={buttonContainer}>
            <Button style={button} href={verificationUrl}>
              이메일 인증하기
            </Button>
          </Section>

          {/* 대체 링크 (버튼이 작동 안 할 때) */}
          <Text style={footerText}>
            버튼이 작동하지 않으면 아래 링크를 복사하여 브라우저에 붙여넣으세요:
          </Text>
          <Link href={verificationUrl} style={link}>
            {verificationUrl}
          </Link>
        </Container>
      </Body>
    </Html>
  );
}

// ===== 📌 스타일 정의 =====
// 이메일에서는 CSS 객체 형태로 스타일을 정의합니다

const main = {
  backgroundColor: '#f6f9fc',
  fontFamily: '-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif',
  padding: '40px 0',
};

const container = {
  backgroundColor: '#ffffff',
  margin: '0 auto',
  padding: '40px 20px',
  maxWidth: '560px',
  borderRadius: '8px',
};

const logo = {
  margin: '0 auto 20px',
  display: 'block',
};

const heading = {
  color: '#1a1a1a',
  fontSize: '24px',
  fontWeight: '600',
  textAlign: 'center' as const,  // TypeScript 타입 호환
  margin: '30px 0',
};

const text = {
  color: '#4a4a4a',
  fontSize: '16px',
  lineHeight: '24px',
  textAlign: 'center' as const,
};

const buttonContainer = {
  textAlign: 'center' as const,
  margin: '30px 0',
};

const button = {
  backgroundColor: '#3b82f6',
  borderRadius: '6px',
  color: '#fff',
  fontSize: '16px',
  fontWeight: '600',
  textDecoration: 'none',
  textAlign: 'center' as const,
  display: 'inline-block',
  padding: '12px 24px',
};

const footerText = {
  color: '#8898aa',
  fontSize: '12px',
  lineHeight: '16px',
  textAlign: 'center' as const,
  marginTop: '20px',
};

const link = {
  color: '#3b82f6',
  fontSize: '12px',
  textDecoration: 'underline',
  display: 'block',
  textAlign: 'center' as const,
};
```

### 4.2 템플릿으로 이메일 발송

```typescript
// app/api/send-welcome/route.ts
import { NextResponse } from 'next/server';
import { resend } from '@/lib/resend';
import WelcomeEmail from '@/emails/WelcomeEmail';  // 📌 템플릿 import

export async function POST(request: Request) {
  try {
    const { email, username, token } = await request.json();

    // 📌 React 컴포넌트로 이메일 발송!
    const { data, error } = await resend.emails.send({
      from: 'My App <noreply@myapp.com>',
      to: [email],
      subject: `환영합니다, ${username}님!`,

      // 📌 react 속성에 컴포넌트 전달
      react: WelcomeEmail({
        username,
        verificationUrl: `${process.env.NEXT_PUBLIC_APP_URL}/verify?token=${token}`,
      }),
    });

    if (error) {
      return NextResponse.json({ error }, { status: 500 });
    }

    return NextResponse.json({
      message: '환영 이메일이 발송되었습니다!',
      data
    });
  } catch (error) {
    console.error(error);
    return NextResponse.json(
      { error: '이메일 발송 실패' },
      { status: 500 }
    );
  }
}
```

---

## 5. 실전 이메일 템플릿 모음

### 5.1 비밀번호 재설정 이메일

```tsx
// emails/PasswordResetEmail.tsx
import {
  Body,
  Button,
  Container,
  Head,
  Heading,
  Html,
  Preview,
  Section,
  Text,
} from '@react-email/components';

interface PasswordResetEmailProps {
  resetUrl: string;     // 재설정 링크
  expiresIn: string;    // 만료 시간 (예: "1시간")
}

export default function PasswordResetEmail({
  resetUrl,
  expiresIn,
}: PasswordResetEmailProps) {
  return (
    <Html>
      <Head />
      <Preview>비밀번호 재설정 요청</Preview>
      <Body style={main}>
        <Container style={container}>
          {/* 📌 경고 아이콘이나 자물쇠 이모지로 시각적 표시 */}
          <Heading style={heading}>🔐 비밀번호 재설정</Heading>

          <Text style={text}>
            비밀번호 재설정을 요청하셨습니다.
            아래 버튼을 클릭하여 새 비밀번호를 설정해주세요.
          </Text>

          <Section style={buttonContainer}>
            {/* 📌 비밀번호 관련이라 빨간색 버튼으로 주의 환기 */}
            <Button style={dangerButton} href={resetUrl}>
              비밀번호 재설정
            </Button>
          </Section>

          {/* 📌 보안 경고 메시지 */}
          <Text style={warningText}>
            ⚠️ 이 링크는 {expiresIn} 후에 만료됩니다.
          </Text>
          <Text style={warningText}>
            비밀번호 재설정을 요청하지 않으셨다면 이 이메일을 무시하세요.
            계정이 안전합니다.
          </Text>
        </Container>
      </Body>
    </Html>
  );
}

const main = {
  backgroundColor: '#f6f9fc',
  fontFamily: '-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif',
  padding: '40px 0',
};

const container = {
  backgroundColor: '#ffffff',
  margin: '0 auto',
  padding: '40px 20px',
  maxWidth: '560px',
  borderRadius: '8px',
};

const heading = {
  color: '#1a1a1a',
  fontSize: '24px',
  fontWeight: '600',
  textAlign: 'center' as const,
  margin: '30px 0',
};

const text = {
  color: '#4a4a4a',
  fontSize: '16px',
  lineHeight: '24px',
  textAlign: 'center' as const,
};

const buttonContainer = {
  textAlign: 'center' as const,
  margin: '30px 0',
};

// 📌 위험/주의를 나타내는 빨간색 버튼
const dangerButton = {
  backgroundColor: '#ef4444',  // 빨간색
  borderRadius: '6px',
  color: '#fff',
  fontSize: '16px',
  fontWeight: '600',
  textDecoration: 'none',
  textAlign: 'center' as const,
  display: 'inline-block',
  padding: '12px 24px',
};

const warningText = {
  color: '#8898aa',
  fontSize: '12px',
  lineHeight: '18px',
  textAlign: 'center' as const,
  marginTop: '10px',
};
```

### 5.2 주문 확인 이메일

```tsx
// emails/OrderConfirmationEmail.tsx
import {
  Body,
  Container,
  Column,
  Head,
  Heading,
  Hr,
  Html,
  Preview,
  Row,
  Section,
  Text,
} from '@react-email/components';

// 📌 주문 상품 타입
interface OrderItem {
  name: string;       // 상품명
  quantity: number;   // 수량
  price: number;      // 가격
}

interface OrderConfirmationEmailProps {
  orderNumber: string;        // 주문번호
  items: OrderItem[];         // 주문 상품 목록
  total: number;              // 총 금액
  shippingAddress: string;    // 배송지
}

export default function OrderConfirmationEmail({
  orderNumber,
  items,
  total,
  shippingAddress,
}: OrderConfirmationEmailProps) {
  return (
    <Html>
      <Head />
      <Preview>주문이 확인되었습니다 - #{orderNumber}</Preview>
      <Body style={main}>
        <Container style={container}>
          {/* 📌 주문 확인 헤더 */}
          <Heading style={heading}>✅ 주문 확인</Heading>

          <Text style={orderNumberText}>
            주문번호: <strong>{orderNumber}</strong>
          </Text>

          {/* 📌 주문 상품 목록 */}
          <Section style={section}>
            <Text style={sectionTitle}>📦 주문 상품</Text>

            {/* 각 상품 표시 */}
            {items.map((item, index) => (
              <Row key={index} style={itemRow}>
                <Column style={itemName}>{item.name}</Column>
                <Column style={itemQuantity}>x{item.quantity}</Column>
                <Column style={itemPrice}>
                  {item.price.toLocaleString()}원
                </Column>
              </Row>
            ))}

            {/* 구분선 */}
            <Hr style={divider} />

            {/* 📌 총 금액 (눈에 잘 띄게) */}
            <Row style={totalRow}>
              <Column style={totalLabel}>총 결제금액</Column>
              <Column style={totalAmount}>
                {total.toLocaleString()}원
              </Column>
            </Row>
          </Section>

          {/* 📌 배송지 정보 */}
          <Section style={section}>
            <Text style={sectionTitle}>🚚 배송지</Text>
            <Text style={addressText}>{shippingAddress}</Text>
          </Section>

          {/* 📌 안내 문구 */}
          <Text style={footerText}>
            배송이 시작되면 별도로 안내해 드리겠습니다.
            문의사항이 있으시면 고객센터로 연락해 주세요.
          </Text>
        </Container>
      </Body>
    </Html>
  );
}

const main = {
  backgroundColor: '#f6f9fc',
  fontFamily: '-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif',
  padding: '40px 0',
};

const container = {
  backgroundColor: '#ffffff',
  margin: '0 auto',
  padding: '40px 20px',
  maxWidth: '600px',
  borderRadius: '8px',
};

const heading = {
  color: '#1a1a1a',
  fontSize: '24px',
  fontWeight: '600',
  textAlign: 'center' as const,
  marginBottom: '20px',
};

const orderNumberText = {
  color: '#4a4a4a',
  fontSize: '16px',
  textAlign: 'center' as const,
  marginBottom: '30px',
};

const section = {
  margin: '20px 0',
  padding: '20px',
  backgroundColor: '#f9fafb',
  borderRadius: '8px',
};

const sectionTitle = {
  color: '#1a1a1a',
  fontSize: '16px',
  fontWeight: '600',
  marginBottom: '15px',
};

const itemRow = {
  marginBottom: '10px',
};

const itemName = {
  color: '#4a4a4a',
  fontSize: '14px',
  width: '50%',
};

const itemQuantity = {
  color: '#8898aa',
  fontSize: '14px',
  textAlign: 'center' as const,
  width: '20%',
};

const itemPrice = {
  color: '#4a4a4a',
  fontSize: '14px',
  textAlign: 'right' as const,
  width: '30%',
};

const divider = {
  borderColor: '#e5e7eb',
  margin: '15px 0',
};

const totalRow = {
  marginTop: '10px',
};

const totalLabel = {
  color: '#1a1a1a',
  fontSize: '16px',
  fontWeight: '600',
  width: '50%',
};

const totalAmount = {
  color: '#1a1a1a',
  fontSize: '20px',
  fontWeight: '700',
  textAlign: 'right' as const,
  width: '50%',
};

const addressText = {
  color: '#4a4a4a',
  fontSize: '14px',
  lineHeight: '22px',
};

const footerText = {
  color: '#8898aa',
  fontSize: '12px',
  textAlign: 'center' as const,
  marginTop: '30px',
  lineHeight: '18px',
};
```

---

## 6. Server Actions와 통합 (Next.js 14)

### 6.1 이메일 발송 서버 액션 만들기

```typescript
// app/actions/email.ts
'use server';

import { resend } from '@/lib/resend';
import WelcomeEmail from '@/emails/WelcomeEmail';
import PasswordResetEmail from '@/emails/PasswordResetEmail';
import OrderConfirmationEmail from '@/emails/OrderConfirmationEmail';

// ===== 📌 환영 이메일 발송 =====
export async function sendWelcomeEmail(
  email: string,
  username: string,
  token: string
) {
  try {
    const { data, error } = await resend.emails.send({
      from: 'My App <noreply@myapp.com>',
      to: [email],
      subject: `환영합니다, ${username}님!`,
      react: WelcomeEmail({
        username,
        verificationUrl: `${process.env.NEXT_PUBLIC_APP_URL}/verify?token=${token}`,
      }),
    });

    if (error) {
      console.error('환영 이메일 발송 실패:', error);
      throw new Error(error.message);
    }

    return { success: true, emailId: data?.id };
  } catch (error) {
    console.error(error);
    throw error;
  }
}

// ===== 📌 비밀번호 재설정 이메일 발송 =====
export async function sendPasswordResetEmail(
  email: string,
  token: string
) {
  try {
    const { data, error } = await resend.emails.send({
      from: 'My App <noreply@myapp.com>',
      to: [email],
      subject: '비밀번호 재설정',
      react: PasswordResetEmail({
        resetUrl: `${process.env.NEXT_PUBLIC_APP_URL}/reset-password?token=${token}`,
        expiresIn: '1시간',
      }),
    });

    if (error) {
      throw new Error(error.message);
    }

    return { success: true, emailId: data?.id };
  } catch (error) {
    console.error(error);
    throw error;
  }
}

// ===== 📌 주문 확인 이메일 발송 =====
interface OrderData {
  email: string;
  orderNumber: string;
  items: { name: string; quantity: number; price: number }[];
  total: number;
  shippingAddress: string;
}

export async function sendOrderConfirmationEmail(order: OrderData) {
  try {
    const { data, error } = await resend.emails.send({
      from: 'My App <orders@myapp.com>',
      to: [order.email],
      subject: `주문 확인 - #${order.orderNumber}`,
      react: OrderConfirmationEmail({
        orderNumber: order.orderNumber,
        items: order.items,
        total: order.total,
        shippingAddress: order.shippingAddress,
      }),
    });

    if (error) {
      throw new Error(error.message);
    }

    return { success: true, emailId: data?.id };
  } catch (error) {
    console.error(error);
    throw error;
  }
}
```

### 6.2 회원가입 시 이메일 발송

```tsx
// app/signup/page.tsx (또는 signup action)
'use server';

import { createClient } from '@/lib/supabase/server';
import { sendWelcomeEmail } from '@/app/actions/email';
import { randomBytes } from 'crypto';

export async function signUp(formData: FormData) {
  const email = formData.get('email') as string;
  const password = formData.get('password') as string;
  const username = formData.get('username') as string;

  const supabase = await createClient();

  // 1. 회원가입 처리
  const { data: user, error } = await supabase.auth.signUp({
    email,
    password,
  });

  if (error) {
    return { error: error.message };
  }

  // 2. 인증 토큰 생성
  const verificationToken = randomBytes(32).toString('hex');

  // 3. 토큰을 DB에 저장 (나중에 인증 시 확인용)
  await supabase.from('verification_tokens').insert({
    user_id: user.user?.id,
    token: verificationToken,
    expires_at: new Date(Date.now() + 24 * 60 * 60 * 1000), // 24시간 후 만료
  });

  // 4. 📌 환영 이메일 발송!
  try {
    await sendWelcomeEmail(email, username, verificationToken);
  } catch (emailError) {
    console.error('이메일 발송 실패:', emailError);
    // 이메일 실패해도 회원가입은 성공으로 처리
  }

  return { success: true };
}
```

---

## 7. 추가 기능

### 7.1 다중 수신자 및 CC/BCC

```typescript
const { data, error } = await resend.emails.send({
  from: 'My App <noreply@myapp.com>',

  // 📌 여러 명에게 발송
  to: ['user1@example.com', 'user2@example.com'],

  // 📌 참조 (받는 사람 모두에게 보임)
  cc: ['manager@example.com'],

  // 📌 숨은 참조 (다른 수신자에게 안 보임)
  bcc: ['admin@example.com'],

  // 📌 답장 받을 주소 (from과 다를 때)
  reply_to: 'support@myapp.com',

  subject: '공지사항',
  html: '<p>공지 내용입니다.</p>',
});
```

### 7.2 첨부 파일

```typescript
import { readFileSync } from 'fs';
import path from 'path';

const { data, error } = await resend.emails.send({
  from: 'My App <noreply@myapp.com>',
  to: ['user@example.com'],
  subject: '첨부 파일이 있는 이메일',
  html: '<p>첨부 파일을 확인해주세요.</p>',

  // 📌 첨부 파일
  attachments: [
    // 방법 1: 파일 직접 읽기
    {
      filename: 'invoice.pdf',
      content: readFileSync(path.join(process.cwd(), 'files/invoice.pdf')),
    },
    // 방법 2: URL로 첨부 (Resend가 다운로드)
    {
      filename: 'report.pdf',
      path: 'https://example.com/report.pdf',
    },
  ],
});
```

### 7.3 예약 발송

```typescript
const { data, error } = await resend.emails.send({
  from: 'My App <noreply@myapp.com>',
  to: ['user@example.com'],
  subject: '예약된 이메일',
  html: '<p>이 이메일은 예약되어 발송되었습니다.</p>',

  // 📌 특정 시간에 발송 (ISO 8601 형식)
  scheduledAt: '2024-12-25T09:00:00Z',  // 2024년 12월 25일 오전 9시 (UTC)
});

// 📌 한국 시간으로 예약하려면 변환 필요
const koreaTime = new Date('2024-12-25T18:00:00+09:00');  // 한국 시간 오후 6시
const utcTime = koreaTime.toISOString();  // UTC로 변환
```

---

## 8. 이메일 미리보기 (개발 환경)

### 8.1 React Email 개발 서버

```bash
# 📌 이메일 템플릿을 브라우저에서 미리보기!
npx email dev --dir ./emails
```

위 명령어를 실행하면 `http://localhost:3000`에서 이메일 템플릿을 미리볼 수 있습니다.

### 8.2 package.json에 스크립트 추가

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "email": "email dev --dir ./emails"
  }
}
```

```bash
# 이제 이렇게 실행
npm run email
```

---

## 9. 도메인 설정 (프로덕션)

### 📌 왜 도메인 인증이 필요한가요?

```
도메인 인증 전:
- from: 'onboarding@resend.dev' 만 사용 가능
- 스팸으로 분류될 가능성 높음

도메인 인증 후:
- from: 'noreply@myapp.com' 처럼 내 도메인 사용 가능
- 스팸 필터 통과율 높음
- 브랜드 신뢰도 향상
```

### 9.1 도메인 추가 방법

1. Resend 대시보드 → Domains → Add Domain
2. 도메인 입력 (예: myapp.com)
3. DNS 레코드 설정:

```
📌 DNS에 추가해야 할 레코드들:

SPF (스팸 방지):
타입: TXT
호스트: @
값: v=spf1 include:_spf.resend.com ~all

DKIM (이메일 서명):
타입: CNAME
호스트: resend._domainkey
값: (Resend에서 제공하는 값)

DMARC (정책 설정):
타입: TXT
호스트: _dmarc
값: v=DMARC1; p=none;
```

### 9.2 도메인별 발신자 주소 예시

```typescript
// 📌 용도별로 다른 발신자 사용
from: 'My App <hello@myapp.com>';         // 일반 안내
from: 'My App <noreply@myapp.com>';       // 자동 발송 (답장 불필요)
from: 'Support <support@myapp.com>';      // 고객 지원
from: 'Orders <orders@myapp.com>';        // 주문 관련
```

---

## 10. 웹훅 처리 (이메일 추적)

### 📌 웹훅으로 알 수 있는 것들

```
이메일의 상태를 추적할 수 있습니다:

📤 email.sent - 이메일이 발송됨
📬 email.delivered - 수신자에게 도착함
⏳ email.delivery_delayed - 배달 지연됨
📖 email.opened - 수신자가 열어봄
🔗 email.clicked - 링크를 클릭함
🚫 email.bounced - 반송됨 (주소 오류 등)
⚠️ email.complained - 스팸 신고됨
```

### 10.1 웹훅 엔드포인트

```typescript
// app/api/webhooks/resend/route.ts
import { NextResponse } from 'next/server';
import { headers } from 'next/headers';

export async function POST(request: Request) {
  const body = await request.json();

  // 📌 이벤트 타입에 따라 처리
  switch (body.type) {
    case 'email.sent':
      console.log('📤 이메일 발송됨:', body.data.email_id);
      break;

    case 'email.delivered':
      console.log('📬 이메일 전달 완료:', body.data.email_id);
      // 전달 성공 기록
      break;

    case 'email.opened':
      console.log('📖 이메일 열람:', body.data.email_id);
      // 열람 통계 업데이트
      break;

    case 'email.clicked':
      console.log('🔗 링크 클릭:', body.data.email_id);
      // 클릭 통계 업데이트
      break;

    case 'email.bounced':
      console.log('🚫 반송됨:', body.data.email_id);
      // 📌 중요: 해당 이메일 주소를 비활성화 처리!
      // await deactivateEmail(body.data.to);
      break;

    case 'email.complained':
      console.log('⚠️ 스팸 신고:', body.data.email_id);
      // 📌 중요: 해당 사용자에게 더 이상 이메일 안 보내기!
      // await unsubscribeUser(body.data.to);
      break;
  }

  return NextResponse.json({ received: true });
}
```

---

## 11. 에러 처리

### 11.1 일반적인 에러와 해결

```typescript
export async function sendEmail(to: string, subject: string, html: string) {
  try {
    const { data, error } = await resend.emails.send({
      from: 'My App <noreply@myapp.com>',
      to: [to],
      subject,
      html,
    });

    if (error) {
      console.error('Resend 에러:', error);

      // 📌 에러 타입별 처리
      switch (error.name) {
        case 'validation_error':
          // 이메일 형식 오류
          throw new Error('잘못된 이메일 형식입니다');

        case 'rate_limit_exceeded':
          // 요청 한도 초과
          throw new Error('요청 한도를 초과했습니다. 잠시 후 다시 시도해주세요');

        case 'missing_required_field':
          // 필수 필드 누락
          throw new Error('필수 정보가 누락되었습니다');

        case 'invalid_api_key':
          // API 키 오류
          console.error('⚠️ API 키를 확인하세요!');
          throw new Error('서버 설정 오류');

        default:
          throw new Error('이메일 발송에 실패했습니다');
      }
    }

    return data;
  } catch (error) {
    console.error('이메일 발송 중 예외:', error);
    throw error;
  }
}
```

### 11.2 재시도 로직

```typescript
// 📌 실패 시 재시도하는 함수
async function sendEmailWithRetry(
  to: string,
  subject: string,
  html: string,
  maxRetries = 3
) {
  let lastError: Error | null = null;

  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    try {
      const result = await resend.emails.send({
        from: 'My App <noreply@myapp.com>',
        to: [to],
        subject,
        html,
      });

      if (result.error) {
        throw new Error(result.error.message);
      }

      return result.data;
    } catch (error) {
      lastError = error as Error;
      console.log(`시도 ${attempt}/${maxRetries} 실패:`, error);

      // 마지막 시도가 아니면 잠시 대기 후 재시도
      if (attempt < maxRetries) {
        await new Promise(resolve =>
          setTimeout(resolve, 1000 * attempt)  // 1초, 2초, 3초...
        );
      }
    }
  }

  throw lastError;
}
```

---

## 12. 자주 하는 실수와 해결

### 실수 1: 도메인 인증 전에 커스텀 도메인 사용

```typescript
// ❌ 도메인 인증 전에는 에러!
from: 'My App <noreply@myapp.com>'

// ✅ 도메인 인증 전에는 Resend 도메인 사용
from: 'My App <onboarding@resend.dev>'
```

### 실수 2: 환경 변수 누락

```typescript
// ❌ API 키가 없으면 에러!
const resend = new Resend(process.env.RESEND_API_KEY);
// process.env.RESEND_API_KEY가 undefined면 작동 안 함

// ✅ 환경 변수 확인 추가
if (!process.env.RESEND_API_KEY) {
  throw new Error('RESEND_API_KEY 환경 변수가 필요합니다');
}
const resend = new Resend(process.env.RESEND_API_KEY);
```

### 실수 3: 클라이언트에서 직접 호출

```typescript
// ❌ 클라이언트 컴포넌트에서 직접 호출하면 API 키 노출!
'use client';
const resend = new Resend('re_xxxxx');  // 🚨 위험!

// ✅ 반드시 서버에서만 사용
// API Route나 Server Action에서 호출
```

### 실수 4: to 배열 형식 실수

```typescript
// ❌ 문자열로 전달
to: 'user@example.com'  // 에러!

// ✅ 배열로 전달
to: ['user@example.com']
```

---

## 13. 실전 팁

### 팁 1: 이메일 발송 로그 남기기

```typescript
// lib/email-logger.ts
import { supabase } from '@/lib/supabase';

export async function logEmailSent(
  to: string,
  subject: string,
  type: string,
  emailId?: string
) {
  await supabase.from('email_logs').insert({
    to,
    subject,
    type,  // 'welcome', 'password_reset', 'order' 등
    resend_email_id: emailId,
    sent_at: new Date().toISOString(),
  });
}
```

### 팁 2: 스타일 상수 분리

```typescript
// emails/styles.ts
// 📌 여러 템플릿에서 공통으로 사용할 스타일

export const colors = {
  primary: '#3b82f6',
  danger: '#ef4444',
  text: '#4a4a4a',
  muted: '#8898aa',
  background: '#f6f9fc',
  white: '#ffffff',
};

export const baseStyles = {
  main: {
    backgroundColor: colors.background,
    fontFamily: '-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif',
    padding: '40px 0',
  },
  container: {
    backgroundColor: colors.white,
    margin: '0 auto',
    padding: '40px 20px',
    maxWidth: '560px',
    borderRadius: '8px',
  },
  button: {
    backgroundColor: colors.primary,
    borderRadius: '6px',
    color: '#fff',
    fontSize: '16px',
    fontWeight: '600',
    textDecoration: 'none',
    textAlign: 'center' as const,
    display: 'inline-block',
    padding: '12px 24px',
  },
};
```

### 팁 3: 테스트 모드

```typescript
// lib/resend.ts
const isProduction = process.env.NODE_ENV === 'production';

export async function sendEmail(options: {
  to: string[];
  subject: string;
  react: React.ReactElement;
}) {
  // 📌 개발 환경에서는 실제 발송 대신 로그만
  if (!isProduction && !process.env.SEND_EMAILS_IN_DEV) {
    console.log('📧 [DEV] 이메일 발송 시뮬레이션:', {
      to: options.to,
      subject: options.subject,
    });
    return { id: 'dev-email-id' };
  }

  return resend.emails.send({
    from: 'My App <noreply@myapp.com>',
    ...options,
  });
}
```

---

## 참고 자료

- [Resend 공식 문서](https://resend.com/docs)
- [React Email 문서](https://react.email/docs)
- [React Email 컴포넌트](https://react.email/components)
- [Resend 가격 정책](https://resend.com/pricing)
- [Resend GitHub](https://github.com/resend/resend-node)
