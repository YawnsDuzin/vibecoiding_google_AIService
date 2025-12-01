# Stripe + 토스페이먼츠 결제 가이드

## 1. 개요

### Stripe
Stripe는 글로벌 결제 플랫폼으로, 해외 결제 처리에 적합합니다. 구독(Subscription), 일회성 결제, 인보이스 등 다양한 기능을 제공합니다.

### 토스페이먼츠
토스페이먼츠는 한국 결제 시장에 최적화된 PG사로, 카드 결제, 계좌이체, 간편결제(토스, 카카오페이 등)를 지원합니다.

---

# Part 1: Stripe

## 2. Stripe 설정

### 2.1 설치

```bash
npm install stripe @stripe/stripe-js @stripe/react-stripe-js
```

### 2.2 환경 변수

```bash
# .env.local
STRIPE_SECRET_KEY=sk_test_...
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
```

### 2.3 Stripe 클라이언트 설정

```typescript
// lib/stripe/client.ts (클라이언트)
import { loadStripe } from '@stripe/stripe-js';

export const stripePromise = loadStripe(
  process.env.NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY!
);
```

```typescript
// lib/stripe/server.ts (서버)
import Stripe from 'stripe';

export const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!, {
  apiVersion: '2023-10-16',
  typescript: true,
});
```

---

## 3. Stripe 일회성 결제

### 3.1 Checkout Session 생성 (서버)

```typescript
// app/api/stripe/checkout/route.ts
import { NextResponse } from 'next/server';
import { stripe } from '@/lib/stripe/server';

export async function POST(request: Request) {
  const { priceId, quantity = 1 } = await request.json();

  try {
    const session = await stripe.checkout.sessions.create({
      mode: 'payment',
      payment_method_types: ['card'],
      line_items: [
        {
          price: priceId,  // Stripe 대시보드에서 생성한 Price ID
          quantity,
        },
      ],
      // 또는 직접 가격 지정
      // line_items: [
      //   {
      //     price_data: {
      //       currency: 'krw',
      //       product_data: {
      //         name: '상품명',
      //         description: '상품 설명',
      //       },
      //       unit_amount: 10000, // 원 단위
      //     },
      //     quantity: 1,
      //   },
      // ],
      success_url: `${process.env.NEXT_PUBLIC_APP_URL}/checkout/success?session_id={CHECKOUT_SESSION_ID}`,
      cancel_url: `${process.env.NEXT_PUBLIC_APP_URL}/checkout/cancel`,
      metadata: {
        userId: 'user_123',
        orderId: 'order_456',
      },
    });

    return NextResponse.json({ sessionId: session.id, url: session.url });
  } catch (error) {
    return NextResponse.json({ error: error.message }, { status: 500 });
  }
}
```

### 3.2 결제 버튼 (클라이언트)

```tsx
'use client';

import { stripePromise } from '@/lib/stripe/client';

export default function CheckoutButton({ priceId }: { priceId: string }) {
  const handleCheckout = async () => {
    const response = await fetch('/api/stripe/checkout', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ priceId }),
    });

    const { url } = await response.json();

    // Stripe Checkout 페이지로 리다이렉트
    window.location.href = url;
  };

  return <button onClick={handleCheckout}>결제하기</button>;
}
```

### 3.3 결제 성공 페이지

```tsx
// app/checkout/success/page.tsx
import { stripe } from '@/lib/stripe/server';

export default async function SuccessPage({
  searchParams,
}: {
  searchParams: { session_id: string };
}) {
  const session = await stripe.checkout.sessions.retrieve(
    searchParams.session_id,
    { expand: ['line_items', 'customer'] }
  );

  return (
    <div>
      <h1>결제 완료!</h1>
      <p>주문 ID: {session.metadata?.orderId}</p>
      <p>금액: {session.amount_total?.toLocaleString()}원</p>
    </div>
  );
}
```

---

## 4. Stripe 구독 결제

### 4.1 구독 Checkout 생성

```typescript
// app/api/stripe/subscription/route.ts
import { NextResponse } from 'next/server';
import { stripe } from '@/lib/stripe/server';

export async function POST(request: Request) {
  const { priceId, customerId } = await request.json();

  try {
    // 고객이 없으면 생성
    let customer = customerId;
    if (!customer) {
      const newCustomer = await stripe.customers.create({
        email: 'user@example.com',
        metadata: { userId: 'user_123' },
      });
      customer = newCustomer.id;
    }

    const session = await stripe.checkout.sessions.create({
      mode: 'subscription',
      customer,
      line_items: [
        {
          price: priceId,  // 반복 가격 ID
          quantity: 1,
        },
      ],
      success_url: `${process.env.NEXT_PUBLIC_APP_URL}/subscription/success?session_id={CHECKOUT_SESSION_ID}`,
      cancel_url: `${process.env.NEXT_PUBLIC_APP_URL}/subscription/cancel`,
    });

    return NextResponse.json({ url: session.url });
  } catch (error) {
    return NextResponse.json({ error: error.message }, { status: 500 });
  }
}
```

### 4.2 구독 관리 (Customer Portal)

```typescript
// app/api/stripe/portal/route.ts
import { NextResponse } from 'next/server';
import { stripe } from '@/lib/stripe/server';

export async function POST(request: Request) {
  const { customerId } = await request.json();

  const session = await stripe.billingPortal.sessions.create({
    customer: customerId,
    return_url: `${process.env.NEXT_PUBLIC_APP_URL}/dashboard`,
  });

  return NextResponse.json({ url: session.url });
}
```

---

## 5. Stripe Webhook

### 5.1 Webhook 핸들러

```typescript
// app/api/stripe/webhook/route.ts
import { NextResponse } from 'next/server';
import { headers } from 'next/headers';
import { stripe } from '@/lib/stripe/server';
import Stripe from 'stripe';

export async function POST(request: Request) {
  const body = await request.text();
  const signature = headers().get('stripe-signature')!;

  let event: Stripe.Event;

  try {
    event = stripe.webhooks.constructEvent(
      body,
      signature,
      process.env.STRIPE_WEBHOOK_SECRET!
    );
  } catch (error) {
    return NextResponse.json(
      { error: 'Webhook signature verification failed' },
      { status: 400 }
    );
  }

  // 이벤트 처리
  switch (event.type) {
    case 'checkout.session.completed': {
      const session = event.data.object as Stripe.Checkout.Session;
      // 결제 완료 처리
      await handleCheckoutComplete(session);
      break;
    }
    case 'invoice.paid': {
      const invoice = event.data.object as Stripe.Invoice;
      // 구독 결제 완료
      await handleInvoicePaid(invoice);
      break;
    }
    case 'customer.subscription.updated': {
      const subscription = event.data.object as Stripe.Subscription;
      // 구독 상태 변경
      await handleSubscriptionUpdate(subscription);
      break;
    }
    case 'customer.subscription.deleted': {
      const subscription = event.data.object as Stripe.Subscription;
      // 구독 취소
      await handleSubscriptionCanceled(subscription);
      break;
    }
  }

  return NextResponse.json({ received: true });
}

async function handleCheckoutComplete(session: Stripe.Checkout.Session) {
  const { userId, orderId } = session.metadata || {};
  // 데이터베이스 업데이트
  console.log('결제 완료:', { userId, orderId });
}

async function handleInvoicePaid(invoice: Stripe.Invoice) {
  console.log('인보이스 결제:', invoice.id);
}

async function handleSubscriptionUpdate(subscription: Stripe.Subscription) {
  console.log('구독 업데이트:', subscription.status);
}

async function handleSubscriptionCanceled(subscription: Stripe.Subscription) {
  console.log('구독 취소:', subscription.id);
}
```

---

# Part 2: 토스페이먼츠

## 6. 토스페이먼츠 설정

### 6.1 설치

```bash
npm install @tosspayments/payment-sdk
```

### 6.2 환경 변수

```bash
# .env.local
NEXT_PUBLIC_TOSS_CLIENT_KEY=test_ck_...
TOSS_SECRET_KEY=test_sk_...
```

---

## 7. 토스페이먼츠 일반 결제

### 7.1 결제 요청 (클라이언트)

```tsx
'use client';

import { loadTossPayments } from '@tosspayments/payment-sdk';
import { useEffect, useRef } from 'react';

export default function TossPayment() {
  const paymentWidgetRef = useRef(null);

  useEffect(() => {
    const initPayment = async () => {
      const tossPayments = await loadTossPayments(
        process.env.NEXT_PUBLIC_TOSS_CLIENT_KEY!
      );
      paymentWidgetRef.current = tossPayments;
    };
    initPayment();
  }, []);

  const handlePayment = async () => {
    const tossPayments = paymentWidgetRef.current;
    if (!tossPayments) return;

    try {
      await tossPayments.requestPayment('카드', {
        amount: 10000,
        orderId: `ORDER_${Date.now()}`,
        orderName: '테스트 상품',
        customerName: '홍길동',
        customerEmail: 'customer@example.com',
        successUrl: `${window.location.origin}/payment/success`,
        failUrl: `${window.location.origin}/payment/fail`,
      });
    } catch (error) {
      // 사용자가 결제창을 닫은 경우
      console.error(error);
    }
  };

  return <button onClick={handlePayment}>토스페이먼츠로 결제</button>;
}
```

### 7.2 결제 승인 (서버)

```typescript
// app/api/toss/confirm/route.ts
import { NextResponse } from 'next/server';

export async function POST(request: Request) {
  const { paymentKey, orderId, amount } = await request.json();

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
          amount,
        }),
      }
    );

    const data = await response.json();

    if (!response.ok) {
      return NextResponse.json(
        { error: data.message },
        { status: response.status }
      );
    }

    // 결제 성공 - 데이터베이스 업데이트
    // await updateOrderStatus(orderId, 'paid');

    return NextResponse.json(data);
  } catch (error) {
    return NextResponse.json(
      { error: '결제 승인 실패' },
      { status: 500 }
    );
  }
}
```

### 7.3 결제 성공 페이지

```tsx
// app/payment/success/page.tsx
'use client';

import { useSearchParams, useRouter } from 'next/navigation';
import { useEffect, useState } from 'react';

export default function PaymentSuccessPage() {
  const searchParams = useSearchParams();
  const router = useRouter();
  const [status, setStatus] = useState<'loading' | 'success' | 'error'>('loading');

  useEffect(() => {
    const confirmPayment = async () => {
      const paymentKey = searchParams.get('paymentKey');
      const orderId = searchParams.get('orderId');
      const amount = searchParams.get('amount');

      if (!paymentKey || !orderId || !amount) {
        setStatus('error');
        return;
      }

      try {
        const response = await fetch('/api/toss/confirm', {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({
            paymentKey,
            orderId,
            amount: Number(amount),
          }),
        });

        if (response.ok) {
          setStatus('success');
        } else {
          setStatus('error');
        }
      } catch {
        setStatus('error');
      }
    };

    confirmPayment();
  }, [searchParams]);

  if (status === 'loading') {
    return <div>결제 확인 중...</div>;
  }

  if (status === 'error') {
    return (
      <div>
        <h1>결제 실패</h1>
        <button onClick={() => router.push('/checkout')}>다시 시도</button>
      </div>
    );
  }

  return (
    <div>
      <h1>결제 완료!</h1>
      <p>주문 번호: {searchParams.get('orderId')}</p>
      <button onClick={() => router.push('/orders')}>주문 내역 보기</button>
    </div>
  );
}
```

---

## 8. 토스페이먼츠 결제 위젯

### 8.1 결제 위젯 초기화

```tsx
'use client';

import { loadPaymentWidget, PaymentWidgetInstance } from '@tosspayments/payment-widget-sdk';
import { useEffect, useRef, useState } from 'react';

const clientKey = process.env.NEXT_PUBLIC_TOSS_CLIENT_KEY!;
const customerKey = 'CUSTOMER_' + Math.random().toString(36).slice(2);

export default function PaymentWidget() {
  const paymentWidgetRef = useRef<PaymentWidgetInstance | null>(null);
  const paymentMethodsWidgetRef = useRef<ReturnType<PaymentWidgetInstance['renderPaymentMethods']> | null>(null);
  const [price, setPrice] = useState(50000);

  useEffect(() => {
    const initWidget = async () => {
      const paymentWidget = await loadPaymentWidget(clientKey, customerKey);
      paymentWidgetRef.current = paymentWidget;

      // 결제 방법 위젯 렌더링
      const paymentMethods = paymentWidget.renderPaymentMethods(
        '#payment-methods',
        { value: price },
        { variantKey: 'DEFAULT' }
      );
      paymentMethodsWidgetRef.current = paymentMethods;

      // 약관 위젯 렌더링
      paymentWidget.renderAgreement('#agreement', { variantKey: 'AGREEMENT' });
    };

    initWidget();
  }, []);

  // 금액 변경 시 업데이트
  useEffect(() => {
    paymentMethodsWidgetRef.current?.updateAmount(price);
  }, [price]);

  const handlePayment = async () => {
    const paymentWidget = paymentWidgetRef.current;
    if (!paymentWidget) return;

    try {
      await paymentWidget.requestPayment({
        orderId: `ORDER_${Date.now()}`,
        orderName: '토스 티셔츠 외 2건',
        customerName: '홍길동',
        customerEmail: 'customer@example.com',
        successUrl: `${window.location.origin}/payment/success`,
        failUrl: `${window.location.origin}/payment/fail`,
      });
    } catch (error) {
      console.error(error);
    }
  };

  return (
    <div>
      <div id="payment-methods" />
      <div id="agreement" />
      <button onClick={handlePayment}>결제하기</button>
    </div>
  );
}
```

---

## 9. 결제 취소/환불

### 9.1 Stripe 환불

```typescript
// app/api/stripe/refund/route.ts
import { NextResponse } from 'next/server';
import { stripe } from '@/lib/stripe/server';

export async function POST(request: Request) {
  const { paymentIntentId, amount } = await request.json();

  try {
    const refund = await stripe.refunds.create({
      payment_intent: paymentIntentId,
      amount, // 부분 환불 시 금액 지정 (센트 단위)
    });

    return NextResponse.json(refund);
  } catch (error) {
    return NextResponse.json({ error: error.message }, { status: 500 });
  }
}
```

### 9.2 토스페이먼츠 취소

```typescript
// app/api/toss/cancel/route.ts
import { NextResponse } from 'next/server';

export async function POST(request: Request) {
  const { paymentKey, cancelReason } = await request.json();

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
        body: JSON.stringify({ cancelReason }),
      }
    );

    const data = await response.json();

    if (!response.ok) {
      return NextResponse.json(
        { error: data.message },
        { status: response.status }
      );
    }

    return NextResponse.json(data);
  } catch (error) {
    return NextResponse.json({ error: '취소 실패' }, { status: 500 });
  }
}
```

---

## 10. 가격표 컴포넌트 예시

```tsx
import { Button } from "@/components/ui/button";
import { Card, CardContent, CardDescription, CardFooter, CardHeader, CardTitle } from "@/components/ui/card";

const plans = [
  {
    name: 'Basic',
    price: 9900,
    priceId: 'price_basic',
    features: ['기능 1', '기능 2', '기능 3'],
  },
  {
    name: 'Pro',
    price: 29900,
    priceId: 'price_pro',
    features: ['모든 Basic 기능', '기능 4', '기능 5', '우선 지원'],
    popular: true,
  },
  {
    name: 'Enterprise',
    price: 99900,
    priceId: 'price_enterprise',
    features: ['모든 Pro 기능', '전담 매니저', 'SLA 보장', '맞춤 개발'],
  },
];

export default function PricingSection() {
  const handleSubscribe = async (priceId: string) => {
    const response = await fetch('/api/stripe/subscription', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ priceId }),
    });
    const { url } = await response.json();
    window.location.href = url;
  };

  return (
    <div className="grid md:grid-cols-3 gap-6">
      {plans.map((plan) => (
        <Card key={plan.name} className={plan.popular ? 'border-blue-500 border-2' : ''}>
          <CardHeader>
            {plan.popular && (
              <span className="text-xs bg-blue-500 text-white px-2 py-1 rounded-full w-fit">
                인기
              </span>
            )}
            <CardTitle>{plan.name}</CardTitle>
            <CardDescription>
              <span className="text-3xl font-bold">
                {plan.price.toLocaleString()}원
              </span>
              <span className="text-gray-500">/월</span>
            </CardDescription>
          </CardHeader>
          <CardContent>
            <ul className="space-y-2">
              {plan.features.map((feature) => (
                <li key={feature} className="flex items-center">
                  <span className="mr-2">✓</span>
                  {feature}
                </li>
              ))}
            </ul>
          </CardContent>
          <CardFooter>
            <Button
              className="w-full"
              variant={plan.popular ? 'default' : 'outline'}
              onClick={() => handleSubscribe(plan.priceId)}
            >
              시작하기
            </Button>
          </CardFooter>
        </Card>
      ))}
    </div>
  );
}
```

---

## 참고 자료

### Stripe
- [Stripe 공식 문서](https://stripe.com/docs)
- [Stripe Next.js 가이드](https://stripe.com/docs/payments/accept-a-payment?platform=web&ui=elements)
- [Stripe Webhook 설정](https://stripe.com/docs/webhooks)

### 토스페이먼츠
- [토스페이먼츠 개발자센터](https://docs.tosspayments.com/)
- [결제 위젯 가이드](https://docs.tosspayments.com/guides/payment-widget/integration)
- [API 레퍼런스](https://docs.tosspayments.com/reference)
