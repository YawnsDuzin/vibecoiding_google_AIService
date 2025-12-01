# Stripe + 토스페이먼츠 가이드

## 📌 이 문서를 읽기 전에 알아야 할 것

- **Next.js 기초**: API Routes, Server Actions
- **환경 변수**: `.env.local` 사용법
- **비동기 처리**: async/await, try-catch

---

## 1. 쉬운 비유로 이해하기

### 결제 시스템이란?

```
오프라인 가게에서 카드 결제:
1. 손님이 카드 제시 💳
2. 카드 단말기가 카드 정보 읽기
3. 카드사에 승인 요청
4. 승인 완료 → 결제 성공!

온라인에서 결제:
1. 고객이 결제 버튼 클릭 💳
2. 결제창에서 카드 정보 입력 (Stripe/토스가 처리)
3. 결제 서버가 카드사에 승인 요청
4. 승인 완료 → 우리 서버에 알림 (Webhook)
```

### Stripe vs 토스페이먼츠

```
Stripe (스트라이프):
├── 글로벌 서비스 (해외 카드 지원)
├── 달러 결제 기본
├── 개발자 친화적 API
└── 한국 카드 지원 제한적

토스페이먼츠:
├── 한국 서비스
├── 원화 결제 기본
├── 모든 한국 결제 수단 지원
│   ├── 신용/체크 카드
│   ├── 계좌이체
│   ├── 가상계좌
│   ├── 휴대폰 결제
│   └── 간편결제 (카카오페이, 네이버페이, 토스페이 등)
└── 한국 사업자 필수
```

---

## 2. 왜 이 결제 시스템을 사용하나요?

| 비교 항목 | 직접 구현 | Stripe | 토스페이먼츠 |
|----------|---------|--------|------------|
| 보안 인증 | PCI-DSS 직접 취득 | **내장** | **내장** |
| 개발 시간 | 몇 개월 | **며칠** | **며칠** |
| 한국 결제 | 각각 연동 | 제한적 | **모두 지원** |
| 해외 결제 | 각각 연동 | **지원** | 제한적 |
| 수수료 | 협의 필요 | 2.9%+30¢ | 2.5%~3.5% |

---

# Part 1: Stripe

## 3. Stripe 시작하기

### 3.1 계정 생성 및 API 키 확인

```
1. https://stripe.com 접속
2. 계정 생성 (이메일 인증)
3. Dashboard → Developers → API keys
4. 두 가지 키 확인:
   - Publishable key: pk_test_... (프론트엔드용)
   - Secret key: sk_test_... (백엔드용, 절대 노출 금지!)
```

### 3.2 설치 및 환경 변수

```bash
# Stripe 패키지 설치
npm install stripe @stripe/stripe-js
```

```bash
# .env.local
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_...
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
```

### 3.3 Stripe 클라이언트 설정

```typescript
// lib/stripe.ts
import Stripe from 'stripe';

// 📌 서버에서만 사용! (Secret Key)
export const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!, {
  apiVersion: '2023-10-16',  // 최신 API 버전
  typescript: true,
});
```

```typescript
// lib/stripe-client.ts
import { loadStripe } from '@stripe/stripe-js';

// 📌 클라이언트용 (Publishable Key)
export const stripePromise = loadStripe(
  process.env.NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY!
);
```

---

## 4. Stripe Checkout (가장 쉬운 방법)

### 📌 Checkout이란?

```
Stripe Checkout = Stripe가 제공하는 결제 페이지

장점:
- 결제 UI를 직접 만들 필요 없음
- 이미 보안 검증 완료
- 모바일 최적화
- 다양한 결제 수단 자동 지원

단점:
- 커스터마이징 제한
- Stripe 페이지로 이동해야 함
```

### 4.1 결제 세션 생성 API

```typescript
// app/api/checkout/route.ts
import { NextResponse } from 'next/server';
import { stripe } from '@/lib/stripe';

export async function POST(request: Request) {
  try {
    const { priceId, userId } = await request.json();

    // 📌 Checkout 세션 생성
    const session = await stripe.checkout.sessions.create({
      // 결제 수단
      payment_method_types: ['card'],

      // 구매 항목
      line_items: [
        {
          price: priceId,  // Stripe에서 생성한 가격 ID
          quantity: 1,
        },
      ],

      // 모드: payment(일회성), subscription(구독)
      mode: 'payment',

      // 결제 완료 후 이동할 URL
      success_url: `${process.env.NEXT_PUBLIC_BASE_URL}/payment/success?session_id={CHECKOUT_SESSION_ID}`,
      cancel_url: `${process.env.NEXT_PUBLIC_BASE_URL}/payment/cancel`,

      // 메타데이터 (우리가 필요한 정보)
      metadata: {
        userId,
      },
    });

    return NextResponse.json({ url: session.url });
  } catch (error: any) {
    return NextResponse.json(
      { error: error.message },
      { status: 500 }
    );
  }
}
```

### 4.2 결제 버튼 컴포넌트

```tsx
// components/CheckoutButton.tsx
'use client';

import { useState } from 'react';

interface CheckoutButtonProps {
  priceId: string;  // Stripe 가격 ID
  userId: string;
}

export function CheckoutButton({ priceId, userId }: CheckoutButtonProps) {
  const [loading, setLoading] = useState(false);

  const handleCheckout = async () => {
    setLoading(true);

    try {
      // 서버에 결제 세션 생성 요청
      const response = await fetch('/api/checkout', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ priceId, userId }),
      });

      const { url, error } = await response.json();

      if (error) {
        alert('결제 초기화 실패: ' + error);
        return;
      }

      // 📌 Stripe Checkout 페이지로 이동
      window.location.href = url;
    } catch (error) {
      alert('오류가 발생했습니다');
    } finally {
      setLoading(false);
    }
  };

  return (
    <button
      onClick={handleCheckout}
      disabled={loading}
      className="px-6 py-3 bg-blue-500 text-white rounded-lg hover:bg-blue-600 disabled:bg-gray-400"
    >
      {loading ? '처리 중...' : '결제하기'}
    </button>
  );
}
```

### 4.3 결제 완료 페이지

```tsx
// app/payment/success/page.tsx
import { stripe } from '@/lib/stripe';

export default async function PaymentSuccessPage({
  searchParams,
}: {
  searchParams: { session_id: string };
}) {
  // 세션 정보 조회
  const session = await stripe.checkout.sessions.retrieve(
    searchParams.session_id
  );

  return (
    <div className="max-w-md mx-auto mt-20 p-6 text-center">
      <div className="text-6xl mb-4">✅</div>
      <h1 className="text-2xl font-bold mb-4">결제 완료!</h1>
      <p className="text-gray-600 mb-2">
        주문 번호: {session.id}
      </p>
      <p className="text-gray-600 mb-6">
        결제 금액: ${(session.amount_total || 0) / 100}
      </p>
      <a
        href="/dashboard"
        className="inline-block px-6 py-2 bg-blue-500 text-white rounded"
      >
        대시보드로 이동
      </a>
    </div>
  );
}
```

---

## 5. Stripe Webhook (결제 이벤트 처리)

### 📌 Webhook이란?

```
Webhook = Stripe가 우리 서버에 보내는 알림

예시:
1. 고객이 결제 완료
2. Stripe: "결제 완료했어!" → 우리 서버로 POST 요청
3. 우리 서버: "알겠어!" → 주문 처리, DB 업데이트 등
```

### 5.1 Webhook 엔드포인트

```typescript
// app/api/webhook/stripe/route.ts
import { NextResponse } from 'next/server';
import { stripe } from '@/lib/stripe';
import Stripe from 'stripe';

export async function POST(request: Request) {
  const body = await request.text();
  const signature = request.headers.get('stripe-signature')!;

  let event: Stripe.Event;

  try {
    // 📌 서명 검증 (위조 방지)
    event = stripe.webhooks.constructEvent(
      body,
      signature,
      process.env.STRIPE_WEBHOOK_SECRET!
    );
  } catch (err: any) {
    console.error('Webhook 서명 검증 실패:', err.message);
    return NextResponse.json(
      { error: 'Webhook 검증 실패' },
      { status: 400 }
    );
  }

  // 📌 이벤트 타입에 따라 처리
  switch (event.type) {
    case 'checkout.session.completed': {
      const session = event.data.object as Stripe.Checkout.Session;
      console.log('결제 완료:', session.id);

      // DB에 주문 정보 저장
      // await saveOrder(session);
      break;
    }

    case 'payment_intent.succeeded': {
      const paymentIntent = event.data.object as Stripe.PaymentIntent;
      console.log('결제 성공:', paymentIntent.id);
      break;
    }

    case 'payment_intent.payment_failed': {
      const paymentIntent = event.data.object as Stripe.PaymentIntent;
      console.log('결제 실패:', paymentIntent.id);
      // 실패 알림 처리
      break;
    }

    default:
      console.log('처리되지 않은 이벤트:', event.type);
  }

  return NextResponse.json({ received: true });
}
```

### 5.2 로컬 테스트 (Stripe CLI)

```bash
# Stripe CLI 설치 (macOS)
brew install stripe/stripe-cli/stripe

# 로그인
stripe login

# Webhook 포워딩 시작
stripe listen --forward-to localhost:3000/api/webhook/stripe

# 테스트 이벤트 전송
stripe trigger checkout.session.completed
```

---

## 6. Stripe 구독 결제

```typescript
// app/api/subscription/route.ts
import { NextResponse } from 'next/server';
import { stripe } from '@/lib/stripe';

export async function POST(request: Request) {
  const { priceId, userId, email } = await request.json();

  try {
    // 1. 고객 생성 또는 조회
    let customer = await stripe.customers.list({
      email,
      limit: 1,
    });

    let customerId: string;

    if (customer.data.length > 0) {
      customerId = customer.data[0].id;
    } else {
      const newCustomer = await stripe.customers.create({
        email,
        metadata: { userId },
      });
      customerId = newCustomer.id;
    }

    // 2. 구독 결제 세션 생성
    const session = await stripe.checkout.sessions.create({
      customer: customerId,
      payment_method_types: ['card'],
      line_items: [
        {
          price: priceId,  // 구독 가격 ID
          quantity: 1,
        },
      ],
      mode: 'subscription',  // 📌 구독 모드
      success_url: `${process.env.NEXT_PUBLIC_BASE_URL}/subscription/success`,
      cancel_url: `${process.env.NEXT_PUBLIC_BASE_URL}/pricing`,
    });

    return NextResponse.json({ url: session.url });
  } catch (error: any) {
    return NextResponse.json(
      { error: error.message },
      { status: 500 }
    );
  }
}
```

---

# Part 2: 토스페이먼츠

## 7. 토스페이먼츠 시작하기

### 7.1 가입 및 API 키 확인

```
1. https://developers.tosspayments.com 접속
2. 회원가입 및 로그인
3. 개발자센터 → 내 개발정보
4. 테스트 API 키 확인:
   - 클라이언트 키: test_ck_...
   - 시크릿 키: test_sk_...
```

### 7.2 설치 및 환경 변수

```bash
# 토스페이먼츠 SDK 설치
npm install @tosspayments/payment-sdk
```

```bash
# .env.local
NEXT_PUBLIC_TOSS_CLIENT_KEY=test_ck_...
TOSS_SECRET_KEY=test_sk_...
```

---

## 8. 토스페이먼츠 결제 구현

### 8.1 결제 위젯 방식 (권장)

```tsx
// components/TossPaymentWidget.tsx
'use client';

import { useEffect, useRef } from 'react';

interface TossPaymentWidgetProps {
  amount: number;          // 결제 금액
  orderId: string;         // 주문 ID
  orderName: string;       // 주문명
  customerName: string;    // 구매자 이름
  customerEmail?: string;  // 구매자 이메일
}

export function TossPaymentWidget({
  amount,
  orderId,
  orderName,
  customerName,
  customerEmail,
}: TossPaymentWidgetProps) {
  const paymentWidgetRef = useRef<any>(null);
  const paymentMethodsWidgetRef = useRef<any>(null);

  useEffect(() => {
    // 📌 토스페이먼츠 SDK 로드
    const loadToss = async () => {
      const { loadPaymentWidget } = await import('@tosspayments/payment-sdk');

      const paymentWidget = await loadPaymentWidget(
        process.env.NEXT_PUBLIC_TOSS_CLIENT_KEY!,
        orderId  // 고객 키 (비회원은 주문ID 사용)
      );

      paymentWidgetRef.current = paymentWidget;

      // 📌 결제 수단 위젯 렌더링
      const paymentMethodsWidget = paymentWidget.renderPaymentMethods(
        '#payment-methods',
        { value: amount },
        { variantKey: 'DEFAULT' }
      );

      paymentMethodsWidgetRef.current = paymentMethodsWidget;

      // 📌 약관 동의 위젯 렌더링
      paymentWidget.renderAgreement('#agreement', { variantKey: 'AGREEMENT' });
    };

    loadToss();
  }, [amount, orderId]);

  // 📌 결제 요청
  const handlePayment = async () => {
    const paymentWidget = paymentWidgetRef.current;

    try {
      await paymentWidget.requestPayment({
        orderId,
        orderName,
        customerName,
        customerEmail,
        // 결제 성공 시 리다이렉트될 URL
        successUrl: `${window.location.origin}/payment/toss/success`,
        failUrl: `${window.location.origin}/payment/toss/fail`,
      });
    } catch (error: any) {
      // 사용자가 결제창을 닫았을 때
      if (error.code === 'USER_CANCEL') {
        alert('결제가 취소되었습니다');
      } else {
        alert('결제 중 오류가 발생했습니다');
      }
    }
  };

  return (
    <div className="max-w-lg mx-auto p-6">
      {/* 결제 수단 선택 영역 */}
      <div id="payment-methods" className="mb-4" />

      {/* 약관 동의 영역 */}
      <div id="agreement" className="mb-4" />

      {/* 결제 금액 표시 */}
      <div className="p-4 bg-gray-100 rounded mb-4">
        <p className="text-lg font-bold">
          결제 금액: {amount.toLocaleString()}원
        </p>
      </div>

      {/* 결제 버튼 */}
      <button
        onClick={handlePayment}
        className="w-full py-3 bg-blue-500 text-white rounded-lg hover:bg-blue-600"
      >
        {amount.toLocaleString()}원 결제하기
      </button>
    </div>
  );
}
```

### 8.2 결제 페이지

```tsx
// app/payment/toss/page.tsx
import { TossPaymentWidget } from '@/components/TossPaymentWidget';
import { nanoid } from 'nanoid';  // npm install nanoid

export default function TossPaymentPage() {
  // 📌 주문 ID 생성 (고유해야 함)
  const orderId = nanoid();

  return (
    <div className="min-h-screen py-10">
      <h1 className="text-2xl font-bold text-center mb-8">결제하기</h1>

      <TossPaymentWidget
        amount={50000}
        orderId={orderId}
        orderName="프리미엄 플랜 (1개월)"
        customerName="홍길동"
        customerEmail="hong@example.com"
      />
    </div>
  );
}
```

### 8.3 결제 성공 처리

```tsx
// app/payment/toss/success/page.tsx
export default async function TossSuccessPage({
  searchParams,
}: {
  searchParams: {
    paymentKey: string;
    orderId: string;
    amount: string;
  };
}) {
  const { paymentKey, orderId, amount } = searchParams;

  // 📌 결제 승인 요청 (서버에서 처리)
  const response = await fetch(
    `${process.env.NEXT_PUBLIC_BASE_URL}/api/payment/toss/confirm`,
    {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ paymentKey, orderId, amount }),
      cache: 'no-store',
    }
  );

  const result = await response.json();

  if (!response.ok) {
    return (
      <div className="max-w-md mx-auto mt-20 p-6 text-center">
        <div className="text-6xl mb-4">❌</div>
        <h1 className="text-2xl font-bold mb-4">결제 실패</h1>
        <p className="text-red-500">{result.message}</p>
      </div>
    );
  }

  return (
    <div className="max-w-md mx-auto mt-20 p-6 text-center">
      <div className="text-6xl mb-4">✅</div>
      <h1 className="text-2xl font-bold mb-4">결제 완료!</h1>
      <p className="text-gray-600 mb-2">주문 번호: {orderId}</p>
      <p className="text-gray-600 mb-6">
        결제 금액: {Number(amount).toLocaleString()}원
      </p>
      <a
        href="/dashboard"
        className="inline-block px-6 py-2 bg-blue-500 text-white rounded"
      >
        대시보드로 이동
      </a>
    </div>
  );
}
```

### 8.4 결제 승인 API

```typescript
// app/api/payment/toss/confirm/route.ts
import { NextResponse } from 'next/server';

export async function POST(request: Request) {
  const { paymentKey, orderId, amount } = await request.json();

  // 📌 토스페이먼츠 결제 승인 API 호출
  const secretKey = process.env.TOSS_SECRET_KEY!;
  const encryptedSecretKey = Buffer.from(secretKey + ':').toString('base64');

  try {
    const response = await fetch(
      'https://api.tosspayments.com/v1/payments/confirm',
      {
        method: 'POST',
        headers: {
          Authorization: `Basic ${encryptedSecretKey}`,
          'Content-Type': 'application/json',
        },
        body: JSON.stringify({
          paymentKey,
          orderId,
          amount: Number(amount),
        }),
      }
    );

    const data = await response.json();

    if (!response.ok) {
      return NextResponse.json(
        { message: data.message || '결제 승인 실패' },
        { status: 400 }
      );
    }

    // 📌 결제 성공! DB에 저장
    // await savePayment({
    //   orderId: data.orderId,
    //   paymentKey: data.paymentKey,
    //   amount: data.totalAmount,
    //   method: data.method,
    //   status: data.status,
    // });

    return NextResponse.json(data);
  } catch (error) {
    return NextResponse.json(
      { message: '서버 오류' },
      { status: 500 }
    );
  }
}
```

### 8.5 결제 실패 페이지

```tsx
// app/payment/toss/fail/page.tsx
export default function TossFailPage({
  searchParams,
}: {
  searchParams: {
    code: string;
    message: string;
  };
}) {
  return (
    <div className="max-w-md mx-auto mt-20 p-6 text-center">
      <div className="text-6xl mb-4">❌</div>
      <h1 className="text-2xl font-bold mb-4">결제 실패</h1>
      <p className="text-gray-600 mb-2">에러 코드: {searchParams.code}</p>
      <p className="text-red-500 mb-6">{searchParams.message}</p>
      <a
        href="/payment/toss"
        className="inline-block px-6 py-2 bg-blue-500 text-white rounded"
      >
        다시 시도
      </a>
    </div>
  );
}
```

---

## 9. 결제 취소/환불

### 9.1 Stripe 환불

```typescript
// app/api/refund/stripe/route.ts
import { NextResponse } from 'next/server';
import { stripe } from '@/lib/stripe';

export async function POST(request: Request) {
  const { paymentIntentId, amount } = await request.json();

  try {
    const refund = await stripe.refunds.create({
      payment_intent: paymentIntentId,
      amount: amount ? amount * 100 : undefined,  // 부분 환불 (센트 단위)
      // amount 없으면 전액 환불
    });

    return NextResponse.json(refund);
  } catch (error: any) {
    return NextResponse.json(
      { error: error.message },
      { status: 500 }
    );
  }
}
```

### 9.2 토스페이먼츠 환불

```typescript
// app/api/refund/toss/route.ts
import { NextResponse } from 'next/server';

export async function POST(request: Request) {
  const { paymentKey, cancelReason, cancelAmount } = await request.json();

  const secretKey = process.env.TOSS_SECRET_KEY!;
  const encryptedSecretKey = Buffer.from(secretKey + ':').toString('base64');

  try {
    const response = await fetch(
      `https://api.tosspayments.com/v1/payments/${paymentKey}/cancel`,
      {
        method: 'POST',
        headers: {
          Authorization: `Basic ${encryptedSecretKey}`,
          'Content-Type': 'application/json',
        },
        body: JSON.stringify({
          cancelReason,
          cancelAmount,  // 부분 취소 시 금액 지정
        }),
      }
    );

    const data = await response.json();

    if (!response.ok) {
      return NextResponse.json(
        { error: data.message },
        { status: 400 }
      );
    }

    return NextResponse.json(data);
  } catch (error) {
    return NextResponse.json(
      { error: '서버 오류' },
      { status: 500 }
    );
  }
}
```

---

## 10. 자주 하는 실수와 해결

### ❌ 실수 1: Secret Key 노출

```typescript
// ❌ 잘못된 예: 클라이언트에서 Secret Key 사용
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);  // 노출 위험!

// ✅ 올바른 예: 서버에서만 Secret Key 사용
// API Route나 Server Action에서만 사용하세요
```

### ❌ 실수 2: Webhook 검증 생략

```typescript
// ❌ 잘못된 예: 검증 없이 처리
export async function POST(request: Request) {
  const body = await request.json();  // 위조 가능!
  // ...
}

// ✅ 올바른 예: 서명 검증 필수
export async function POST(request: Request) {
  const body = await request.text();
  const signature = request.headers.get('stripe-signature')!;

  const event = stripe.webhooks.constructEvent(
    body,
    signature,
    process.env.STRIPE_WEBHOOK_SECRET!
  );
  // ...
}
```

### ❌ 실수 3: 주문 ID 중복

```typescript
// ❌ 잘못된 예: 고정된 주문 ID
const orderId = 'order-1';  // 중복 오류 발생!

// ✅ 올바른 예: 고유한 주문 ID 생성
import { nanoid } from 'nanoid';
const orderId = nanoid();  // 예: 'V1StGXR8_Z5jdHi6B-myT'
```

### ❌ 실수 4: 금액 단위 혼동

```typescript
// Stripe: 센트 단위 (100 = $1.00)
await stripe.checkout.sessions.create({
  line_items: [{
    price_data: {
      currency: 'usd',
      unit_amount: 1000,  // $10.00
    },
  }],
});

// 토스페이먼츠: 원 단위 (1000 = 1,000원)
paymentWidget.renderPaymentMethods('#payment-methods', {
  value: 10000,  // 10,000원
});
```

### ❌ 실수 5: 결제 완료 처리 누락

```typescript
// ❌ 잘못된 예: success URL에서 바로 완료 처리
// → 사용자가 URL을 조작할 수 있음!

// ✅ 올바른 예: Webhook에서 결제 완료 처리
// Webhook으로 실제 결제 완료 확인 후 DB 업데이트
```

---

## 11. 테스트 카드 정보

### Stripe 테스트 카드

```
성공: 4242 4242 4242 4242
실패: 4000 0000 0000 0002
3D Secure: 4000 0027 6000 3184

만료일: 미래 날짜 아무거나 (예: 12/34)
CVC: 아무 숫자 3자리 (예: 123)
```

### 토스페이먼츠 테스트

```
테스트 환경에서는 실제 결제 없이 승인됨
- 카드: 아무 카드 정보나 입력
- 가상계좌: 자동으로 테스트 계좌 생성
```

---

## 참고 자료

### Stripe
- [Stripe 공식 문서](https://stripe.com/docs)
- [Stripe Next.js 가이드](https://stripe.com/docs/payments/checkout/nextjs)

### 토스페이먼츠
- [토스페이먼츠 개발자센터](https://developers.tosspayments.com/)
- [결제 위젯 가이드](https://docs.tosspayments.com/guides/payment-widget)
