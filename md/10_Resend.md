# Resend 이메일 가이드

## 1. 개요

Resend는 개발자 친화적인 이메일 API 서비스입니다. React Email과 함께 사용하면 React 컴포넌트로 이메일 템플릿을 만들 수 있습니다.

### 주요 특징
- **간단한 API**: 직관적인 이메일 발송 API
- **React Email**: React 컴포넌트로 이메일 작성
- **웹훅**: 이메일 전송/열람 추적
- **도메인 인증**: 커스텀 도메인 지원
- **무료 플랜**: 월 100개 이메일 무료

---

## 2. 설치 및 설정

### 2.1 설치

```bash
npm install resend
npm install @react-email/components  # React Email (선택사항)
```

### 2.2 환경 변수

```bash
# .env.local
RESEND_API_KEY=re_xxxxxxxxxxxxx
```

### 2.3 Resend 클라이언트 설정

```typescript
// lib/resend.ts
import { Resend } from 'resend';

export const resend = new Resend(process.env.RESEND_API_KEY);
```

---

## 3. 기본 이메일 발송

### 3.1 간단한 텍스트 이메일

```typescript
// app/api/send/route.ts
import { NextResponse } from 'next/server';
import { resend } from '@/lib/resend';

export async function POST(request: Request) {
  try {
    const { data, error } = await resend.emails.send({
      from: 'My App <noreply@myapp.com>',
      to: ['user@example.com'],
      subject: '안녕하세요!',
      text: '이것은 텍스트 이메일입니다.',
    });

    if (error) {
      return NextResponse.json({ error }, { status: 500 });
    }

    return NextResponse.json({ data });
  } catch (error) {
    return NextResponse.json({ error: '이메일 발송 실패' }, { status: 500 });
  }
}
```

### 3.2 HTML 이메일

```typescript
const { data, error } = await resend.emails.send({
  from: 'My App <noreply@myapp.com>',
  to: ['user@example.com'],
  subject: '환영합니다!',
  html: `
    <h1>환영합니다!</h1>
    <p>저희 서비스에 가입해 주셔서 감사합니다.</p>
    <a href="https://myapp.com/verify?token=xxx">이메일 인증하기</a>
  `,
});
```

### 3.3 다중 수신자 및 CC/BCC

```typescript
const { data, error } = await resend.emails.send({
  from: 'My App <noreply@myapp.com>',
  to: ['user1@example.com', 'user2@example.com'],
  cc: ['manager@example.com'],
  bcc: ['admin@example.com'],
  reply_to: 'support@myapp.com',
  subject: '공지사항',
  html: '<p>공지 내용</p>',
});
```

---

## 4. React Email 템플릿

### 4.1 기본 템플릿 구조

```tsx
// emails/WelcomeEmail.tsx
import {
  Body,
  Button,
  Container,
  Head,
  Heading,
  Html,
  Img,
  Link,
  Preview,
  Section,
  Text,
} from '@react-email/components';

interface WelcomeEmailProps {
  username: string;
  verificationUrl: string;
}

export default function WelcomeEmail({
  username,
  verificationUrl,
}: WelcomeEmailProps) {
  return (
    <Html>
      <Head />
      <Preview>환영합니다! 이메일을 인증해주세요.</Preview>
      <Body style={main}>
        <Container style={container}>
          <Img
            src="https://myapp.com/logo.png"
            width="150"
            height="50"
            alt="Logo"
            style={logo}
          />
          <Heading style={heading}>환영합니다, {username}님!</Heading>
          <Text style={text}>
            저희 서비스에 가입해 주셔서 감사합니다.
            아래 버튼을 클릭하여 이메일을 인증해주세요.
          </Text>
          <Section style={buttonContainer}>
            <Button style={button} href={verificationUrl}>
              이메일 인증하기
            </Button>
          </Section>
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

// 스타일
const main = {
  backgroundColor: '#f6f9fc',
  fontFamily: '-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif',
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
};
```

### 4.2 템플릿으로 이메일 발송

```typescript
// app/api/send-welcome/route.ts
import { NextResponse } from 'next/server';
import { resend } from '@/lib/resend';
import WelcomeEmail from '@/emails/WelcomeEmail';

export async function POST(request: Request) {
  const { email, username, token } = await request.json();

  try {
    const { data, error } = await resend.emails.send({
      from: 'My App <noreply@myapp.com>',
      to: [email],
      subject: `환영합니다, ${username}님!`,
      react: WelcomeEmail({
        username,
        verificationUrl: `https://myapp.com/verify?token=${token}`,
      }),
    });

    if (error) {
      return NextResponse.json({ error }, { status: 500 });
    }

    return NextResponse.json({ data });
  } catch (error) {
    return NextResponse.json({ error: '이메일 발송 실패' }, { status: 500 });
  }
}
```

---

## 5. 다양한 이메일 템플릿

### 5.1 비밀번호 재설정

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
  resetUrl: string;
  expiresIn: string;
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
          <Heading style={heading}>비밀번호 재설정</Heading>
          <Text style={text}>
            비밀번호 재설정을 요청하셨습니다.
            아래 버튼을 클릭하여 새 비밀번호를 설정해주세요.
          </Text>
          <Section style={buttonContainer}>
            <Button style={button} href={resetUrl}>
              비밀번호 재설정
            </Button>
          </Section>
          <Text style={warningText}>
            이 링크는 {expiresIn} 후에 만료됩니다.
            비밀번호 재설정을 요청하지 않으셨다면 이 이메일을 무시하세요.
          </Text>
        </Container>
      </Body>
    </Html>
  );
}

const main = { backgroundColor: '#f6f9fc', fontFamily: 'sans-serif' };
const container = { backgroundColor: '#fff', margin: '0 auto', padding: '40px', maxWidth: '560px' };
const heading = { color: '#1a1a1a', fontSize: '24px', textAlign: 'center' as const };
const text = { color: '#4a4a4a', fontSize: '16px', textAlign: 'center' as const };
const buttonContainer = { textAlign: 'center' as const, margin: '30px 0' };
const button = { backgroundColor: '#ef4444', color: '#fff', padding: '12px 24px', borderRadius: '6px', textDecoration: 'none' };
const warningText = { color: '#8898aa', fontSize: '12px', textAlign: 'center' as const };
```

### 5.2 주문 확인

```tsx
// emails/OrderConfirmationEmail.tsx
import {
  Body,
  Container,
  Head,
  Heading,
  Html,
  Preview,
  Section,
  Text,
  Row,
  Column,
  Hr,
} from '@react-email/components';

interface OrderItem {
  name: string;
  quantity: number;
  price: number;
}

interface OrderConfirmationEmailProps {
  orderNumber: string;
  items: OrderItem[];
  total: number;
  shippingAddress: string;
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
          <Heading style={heading}>주문 확인</Heading>
          <Text style={text}>
            주문번호: <strong>{orderNumber}</strong>
          </Text>

          <Section style={section}>
            <Text style={sectionTitle}>주문 상품</Text>
            {items.map((item, index) => (
              <Row key={index} style={itemRow}>
                <Column style={itemName}>{item.name}</Column>
                <Column style={itemQuantity}>x{item.quantity}</Column>
                <Column style={itemPrice}>
                  {item.price.toLocaleString()}원
                </Column>
              </Row>
            ))}
            <Hr style={divider} />
            <Row style={totalRow}>
              <Column style={totalLabel}>총 금액</Column>
              <Column style={totalAmount}>
                {total.toLocaleString()}원
              </Column>
            </Row>
          </Section>

          <Section style={section}>
            <Text style={sectionTitle}>배송지</Text>
            <Text style={text}>{shippingAddress}</Text>
          </Section>
        </Container>
      </Body>
    </Html>
  );
}

const main = { backgroundColor: '#f6f9fc', fontFamily: 'sans-serif' };
const container = { backgroundColor: '#fff', margin: '0 auto', padding: '40px', maxWidth: '600px' };
const heading = { color: '#1a1a1a', fontSize: '24px', marginBottom: '20px' };
const text = { color: '#4a4a4a', fontSize: '14px' };
const section = { margin: '20px 0', padding: '20px', backgroundColor: '#f9fafb', borderRadius: '8px' };
const sectionTitle = { color: '#1a1a1a', fontSize: '16px', fontWeight: '600', marginBottom: '10px' };
const itemRow = { marginBottom: '8px' };
const itemName = { color: '#4a4a4a', fontSize: '14px' };
const itemQuantity = { color: '#8898aa', fontSize: '14px', textAlign: 'center' as const };
const itemPrice = { color: '#4a4a4a', fontSize: '14px', textAlign: 'right' as const };
const divider = { borderColor: '#e5e7eb', margin: '15px 0' };
const totalRow = { marginTop: '10px' };
const totalLabel = { color: '#1a1a1a', fontSize: '16px', fontWeight: '600' };
const totalAmount = { color: '#1a1a1a', fontSize: '18px', fontWeight: '700', textAlign: 'right' as const };
```

---

## 6. Server Actions와 통합

```typescript
// app/actions/email.ts
'use server';

import { resend } from '@/lib/resend';
import WelcomeEmail from '@/emails/WelcomeEmail';
import PasswordResetEmail from '@/emails/PasswordResetEmail';

export async function sendWelcomeEmail(
  email: string,
  username: string,
  token: string
) {
  const { data, error } = await resend.emails.send({
    from: 'My App <noreply@myapp.com>',
    to: [email],
    subject: `환영합니다, ${username}님!`,
    react: WelcomeEmail({
      username,
      verificationUrl: `${process.env.NEXT_PUBLIC_APP_URL}/verify?token=${token}`,
    }),
  });

  if (error) throw new Error(error.message);
  return data;
}

export async function sendPasswordResetEmail(email: string, token: string) {
  const { data, error } = await resend.emails.send({
    from: 'My App <noreply@myapp.com>',
    to: [email],
    subject: '비밀번호 재설정',
    react: PasswordResetEmail({
      resetUrl: `${process.env.NEXT_PUBLIC_APP_URL}/reset-password?token=${token}`,
      expiresIn: '1시간',
    }),
  });

  if (error) throw new Error(error.message);
  return data;
}
```

---

## 7. 첨부 파일

```typescript
import { readFileSync } from 'fs';
import path from 'path';

const { data, error } = await resend.emails.send({
  from: 'My App <noreply@myapp.com>',
  to: ['user@example.com'],
  subject: '첨부 파일이 포함된 이메일',
  html: '<p>첨부 파일을 확인해주세요.</p>',
  attachments: [
    {
      filename: 'invoice.pdf',
      content: readFileSync(path.join(process.cwd(), 'files/invoice.pdf')),
    },
    // URL로 첨부
    {
      filename: 'report.pdf',
      path: 'https://example.com/report.pdf',
    },
  ],
});
```

---

## 8. 이메일 스케줄링

```typescript
// 예약 발송 (특정 시간에 발송)
const { data, error } = await resend.emails.send({
  from: 'My App <noreply@myapp.com>',
  to: ['user@example.com'],
  subject: '예약된 이메일',
  html: '<p>이 이메일은 예약되어 발송되었습니다.</p>',
  scheduledAt: '2024-12-25T09:00:00Z', // ISO 8601 형식
});
```

---

## 9. 웹훅 처리

```typescript
// app/api/webhooks/resend/route.ts
import { NextResponse } from 'next/server';
import { headers } from 'next/headers';

export async function POST(request: Request) {
  const body = await request.json();
  const signature = headers().get('svix-signature');

  // TODO: 서명 검증 (프로덕션에서 필수)

  switch (body.type) {
    case 'email.sent':
      console.log('이메일 발송됨:', body.data.email_id);
      break;
    case 'email.delivered':
      console.log('이메일 전달됨:', body.data.email_id);
      break;
    case 'email.delivery_delayed':
      console.log('이메일 지연됨:', body.data.email_id);
      break;
    case 'email.complained':
      console.log('스팸 신고됨:', body.data.email_id);
      // 해당 이메일 주소 블랙리스트 처리
      break;
    case 'email.bounced':
      console.log('반송됨:', body.data.email_id);
      // 해당 이메일 주소 비활성화
      break;
    case 'email.opened':
      console.log('열람됨:', body.data.email_id);
      break;
    case 'email.clicked':
      console.log('링크 클릭:', body.data.email_id);
      break;
  }

  return NextResponse.json({ received: true });
}
```

---

## 10. 도메인 설정

### 10.1 도메인 추가

1. Resend 대시보드에서 도메인 추가
2. DNS 레코드 설정:
   - **SPF**: `v=spf1 include:_spf.resend.com ~all`
   - **DKIM**: Resend에서 제공하는 레코드
   - **DMARC**: `v=DMARC1; p=none;`

### 10.2 발신자 주소 형식

```typescript
// 도메인 인증 후 사용
from: 'My App <hello@myapp.com>';
from: 'Support Team <support@myapp.com>';
from: 'No Reply <noreply@myapp.com>';

// 도메인 인증 전 (테스트)
from: 'My App <onboarding@resend.dev>';
```

---

## 11. 이메일 미리보기 (개발)

```bash
# React Email 개발 서버 실행
npx email dev
```

```json
// package.json에 스크립트 추가
{
  "scripts": {
    "email": "email dev --dir ./emails"
  }
}
```

---

## 12. 에러 처리

```typescript
import { resend } from '@/lib/resend';

export async function sendEmail(to: string, subject: string, html: string) {
  try {
    const { data, error } = await resend.emails.send({
      from: 'My App <noreply@myapp.com>',
      to: [to],
      subject,
      html,
    });

    if (error) {
      console.error('Resend Error:', error);

      // 에러 타입별 처리
      if (error.name === 'validation_error') {
        throw new Error('잘못된 이메일 형식입니다');
      }
      if (error.name === 'rate_limit_exceeded') {
        throw new Error('요청 한도를 초과했습니다. 잠시 후 다시 시도해주세요');
      }
      if (error.name === 'missing_required_field') {
        throw new Error('필수 필드가 누락되었습니다');
      }

      throw new Error('이메일 발송에 실패했습니다');
    }

    return data;
  } catch (error) {
    console.error('Email sending failed:', error);
    throw error;
  }
}
```

---

## 참고 자료

- [Resend 공식 문서](https://resend.com/docs)
- [React Email 문서](https://react.email/docs)
- [React Email 컴포넌트](https://react.email/components)
- [Resend 가격](https://resend.com/pricing)
