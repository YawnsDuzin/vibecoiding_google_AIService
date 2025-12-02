# OpenAI SDK 가이드

## 📌 이 문서를 읽기 전에 알아야 할 것

### 필수 선행 지식
| 개념 | 설명 | 중요도 |
|------|------|--------|
| Next.js API Route | 서버 API 만드는 방법 | ⭐⭐⭐ |
| async/await | 비동기 처리 기본 | ⭐⭐⭐ |
| TypeScript 기초 | 타입, 인터페이스 개념 | ⭐⭐ |

### 이 문서에서 배우는 것
- ChatGPT 같은 AI 챗봇 만들기
- AI에게 특정 역할 부여하기
- 스트리밍으로 실시간 응답 받기
- 이미지 생성 (DALL-E)
- 음성 인식 및 합성

---

## 1. 개요

### 📌 쉬운 비유로 이해하기

**OpenAI API = 매우 똑똑한 비서에게 전화하기**
```
전화기 📞 (OpenAI SDK)
    ↓
비서에게 질문 "오늘 날씨 어때?"
    ↓
비서가 대답 "오늘 서울은 맑고..."
    ↓
대답을 받아서 화면에 표시

비서의 종류:
- GPT-4o: 가장 똑똑한 비서 (비쌈)
- GPT-4o-mini: 빠르고 저렴한 비서 (대부분의 작업에 적합)
- DALL-E: 그림 그리는 비서
- Whisper: 음성을 텍스트로 바꾸는 비서
- TTS: 텍스트를 음성으로 바꾸는 비서
```

**Chat Completions = 대화 주고받기**
```
📝 대화 기록을 보내면:
[
  { role: "system", content: "너는 친절한 요리사야" },  // 역할 설정
  { role: "user", content: "파스타 만드는 법 알려줘" }   // 사용자 질문
]

🤖 AI가 대답:
{ role: "assistant", content: "파스타 만드는 방법을 알려드릴게요..." }

📌 핵심: 대화 기록 전체를 보내야 문맥을 이해함!
```

### OpenAI SDK란?

```
🤖 OpenAI가 제공하는 AI 모델들:

1. GPT (채팅/텍스트 생성)
   - 질문에 답하기
   - 글 작성하기
   - 코드 작성하기

2. DALL-E (이미지 생성)
   - 설명을 듣고 그림 그리기
   - 예: "눈 덮인 산 그려줘" → 🏔️ 이미지

3. Whisper (음성 → 텍스트)
   - 녹음 파일 → 텍스트 변환
   - 회의록 자동 작성

4. TTS (텍스트 → 음성)
   - 텍스트를 읽어주기
   - 예: "안녕하세요" → 🔊

OpenAI SDK = 이 모델들을 쉽게 사용하는 도구
```

### 왜 OpenAI를 사용하나요?

| 방법 | 장점 | 단점 |
|------|------|------|
| 직접 AI 학습 | 완전한 제어 | 수년간의 연구, 수억 원 비용 |
| 오픈소스 모델 | 무료, 로컬 실행 | 성능 낮음, 서버 필요 |
| **OpenAI API** | **최고 성능, 쉬운 사용** | 비용 발생, API 의존 |

---

## 2. 설치 및 설정

### 2.1 패키지 설치

```bash
npm install openai
```

### 2.2 API 키 발급

```
1. https://platform.openai.com 가입

2. 우측 상단 프로필 → API keys

3. "Create new secret key" 클릭

4. API Key 복사 (sk-xxx... 형태)
   ⚠️ 한 번만 보여주므로 바로 복사!

5. 결제 정보 등록 (필수)
   Settings → Billing → Add payment method
```

### 2.3 환경 변수 설정

```bash
# .env.local
OPENAI_API_KEY=sk-xxxxxxxxxxxxxxxxxxxxxxxx
```

### 2.4 OpenAI 클라이언트 설정

```typescript
// lib/openai.ts
import OpenAI from 'openai';

// 📌 OpenAI 클라이언트 생성
// 환경 변수에서 API 키를 자동으로 읽음
export const openai = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY,
});
```

---

## 3. Chat Completions (AI 대화)

### 📌 모델 선택 가이드

```
어떤 모델을 사용할지 고르는 방법:

gpt-4o-mini (권장!)
├── 빠름 (1-2초)
├── 저렴 (GPT-4의 1/10 가격)
├── 대부분의 작업에 충분
└── 👍 일반적인 챗봇, 고객 지원에 적합

gpt-4o
├── 가장 똑똑함
├── 비쌈
├── 복잡한 추론 가능
└── 👍 복잡한 분석, 전문가 수준 답변에 적합

gpt-4-turbo
├── 긴 텍스트 처리 가능 (128K 토큰)
├── 중간 가격
└── 👍 긴 문서 요약, 분석에 적합
```

### 3.1 기본 사용법 (가장 간단한 예제)

```typescript
// app/api/chat/route.ts
import { NextResponse } from 'next/server';
import { openai } from '@/lib/openai';

export async function POST(request: Request) {
  try {
    // 1. 사용자 메시지 받기
    const { message } = await request.json();

    // 2. 📌 OpenAI에 요청!
    const completion = await openai.chat.completions.create({
      model: 'gpt-4o-mini',  // 모델 선택
      messages: [
        // 📌 시스템 메시지: AI의 역할/성격 설정
        {
          role: 'system',
          content: '당신은 친절한 AI 어시스턴트입니다. 한국어로 답변해주세요.',
        },
        // 📌 사용자 메시지
        {
          role: 'user',
          content: message,
        },
      ],
      max_tokens: 1000,    // 최대 응답 길이
      temperature: 0.7,    // 창의성 (0=정확, 2=창의적)
    });

    // 3. 응답 추출
    const reply = completion.choices[0].message.content;

    return NextResponse.json({ reply });
  } catch (error) {
    console.error('OpenAI 오류:', error);
    return NextResponse.json(
      { error: 'AI 응답 생성 실패' },
      { status: 500 }
    );
  }
}
```

### 3.2 대화 기록 유지 (ChatGPT처럼)

```typescript
// app/api/chat/route.ts
import { NextResponse } from 'next/server';
import { openai } from '@/lib/openai';

// 📌 메시지 타입 정의
interface Message {
  role: 'system' | 'user' | 'assistant';
  content: string;
}

export async function POST(request: Request) {
  // 📌 클라이언트에서 전체 대화 기록을 보내줌
  const { messages } = await request.json();

  const completion = await openai.chat.completions.create({
    model: 'gpt-4o-mini',
    messages: [
      // 📌 시스템 메시지 (역할 설정)
      {
        role: 'system',
        content: '당신은 친절한 AI 어시스턴트입니다.',
      },
      // 📌 이전 대화 기록 전체를 포함!
      // 이렇게 해야 AI가 문맥을 이해함
      ...messages,
    ],
  });

  // 📌 AI의 응답 메시지 반환
  return NextResponse.json({
    message: completion.choices[0].message,
  });
}
```

**클라이언트에서 대화 기록 관리:**

```tsx
// app/chat/page.tsx
'use client';

import { useState } from 'react';

interface Message {
  role: 'user' | 'assistant';
  content: string;
}

export default function ChatPage() {
  // 📌 대화 기록 저장
  const [messages, setMessages] = useState<Message[]>([]);
  const [input, setInput] = useState('');
  const [loading, setLoading] = useState(false);

  const sendMessage = async () => {
    if (!input.trim() || loading) return;

    // 1. 사용자 메시지 추가
    const userMessage: Message = { role: 'user', content: input };
    const newMessages = [...messages, userMessage];
    setMessages(newMessages);
    setInput('');
    setLoading(true);

    try {
      // 2. 📌 전체 대화 기록을 API에 전송
      const response = await fetch('/api/chat', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ messages: newMessages }),
      });

      const data = await response.json();

      // 3. AI 응답 추가
      setMessages([...newMessages, data.message]);
    } catch (error) {
      console.error(error);
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="max-w-2xl mx-auto p-4">
      {/* 대화 표시 */}
      <div className="space-y-4 mb-4">
        {messages.map((msg, i) => (
          <div
            key={i}
            className={`p-3 rounded-lg ${
              msg.role === 'user'
                ? 'bg-blue-100 ml-auto max-w-[80%]'
                : 'bg-gray-100 mr-auto max-w-[80%]'
            }`}
          >
            {msg.content}
          </div>
        ))}
        {loading && (
          <div className="bg-gray-100 p-3 rounded-lg">
            생각 중...
          </div>
        )}
      </div>

      {/* 입력 */}
      <div className="flex gap-2">
        <input
          value={input}
          onChange={(e) => setInput(e.target.value)}
          onKeyPress={(e) => e.key === 'Enter' && sendMessage()}
          className="flex-1 border rounded-lg p-2"
          placeholder="메시지를 입력하세요..."
        />
        <button
          onClick={sendMessage}
          disabled={loading}
          className="bg-blue-500 text-white px-4 py-2 rounded-lg"
        >
          전송
        </button>
      </div>
    </div>
  );
}
```

### 3.3 스트리밍 응답 (ChatGPT처럼 글자가 하나씩 나옴)

```typescript
// app/api/chat/stream/route.ts
import { openai } from '@/lib/openai';

export async function POST(request: Request) {
  const { message } = await request.json();

  // 📌 스트리밍 모드로 요청
  const stream = await openai.chat.completions.create({
    model: 'gpt-4o-mini',
    messages: [
      { role: 'system', content: '친절한 AI 어시스턴트입니다.' },
      { role: 'user', content: message },
    ],
    stream: true,  // 📌 스트리밍 활성화!
  });

  // 📌 ReadableStream 생성 (응답을 조금씩 보내기 위해)
  const encoder = new TextEncoder();
  const readable = new ReadableStream({
    async start(controller) {
      // 📌 응답이 조금씩 올 때마다 처리
      for await (const chunk of stream) {
        const content = chunk.choices[0]?.delta?.content || '';
        controller.enqueue(encoder.encode(content));
      }
      controller.close();
    },
  });

  // 📌 스트리밍 응답 반환
  return new Response(readable, {
    headers: {
      'Content-Type': 'text/event-stream',
      'Cache-Control': 'no-cache',
      'Connection': 'keep-alive',
    },
  });
}
```

**클라이언트에서 스트리밍 받기:**

```tsx
// app/chat/stream/page.tsx
'use client';

import { useState } from 'react';

export default function StreamChat() {
  const [response, setResponse] = useState('');
  const [loading, setLoading] = useState(false);

  const sendMessage = async (message: string) => {
    setLoading(true);
    setResponse('');  // 이전 응답 초기화

    // 1. API 호출
    const res = await fetch('/api/chat/stream', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ message }),
    });

    // 2. 📌 스트림 읽기
    const reader = res.body?.getReader();
    const decoder = new TextDecoder();

    // 3. 📌 응답이 올 때마다 화면 업데이트
    while (reader) {
      const { done, value } = await reader.read();
      if (done) break;

      const text = decoder.decode(value);
      setResponse((prev) => prev + text);  // 글자 하나씩 추가
    }

    setLoading(false);
  };

  return (
    <div className="p-4">
      <button
        onClick={() => sendMessage('재미있는 이야기 해줘')}
        disabled={loading}
        className="bg-blue-500 text-white px-4 py-2 rounded mb-4"
      >
        {loading ? '생성 중...' : '이야기 요청'}
      </button>

      {/* 📌 응답이 실시간으로 표시됨 */}
      <div className="p-4 bg-gray-100 rounded-lg min-h-[200px] whitespace-pre-wrap">
        {response || '응답이 여기에 표시됩니다...'}
      </div>
    </div>
  );
}
```

---

## 4. AI에게 역할 부여하기 (System Prompt)

### 📌 System Prompt란?

```
System Prompt = AI에게 "너는 이런 역할이야"라고 알려주는 것

예시:
1. 고객 지원 챗봇
   "당신은 OO회사의 고객 지원 담당자입니다.
    친절하게 문의에 답변하고, 모르는 건 담당자 연결을 안내하세요."

2. 영어 선생님
   "당신은 영어 선생님입니다. 사용자가 영어 문장을 보내면
    문법을 교정하고 왜 틀렸는지 설명해주세요."

3. 요리사
   "당신은 전문 요리사입니다. 재료를 말하면
    그 재료로 만들 수 있는 요리를 추천해주세요."
```

### 4.1 역할별 System Prompt 예시

```typescript
// lib/prompts.ts

// 📌 고객 지원 챗봇
export const customerSupportPrompt = `당신은 TechStore의 고객 지원 AI입니다.

규칙:
1. 항상 친절하고 정중하게 응대합니다.
2. 제품 문의, 배송 확인, 반품/환불에 대해 안내합니다.
3. 기술적인 문제는 기술 지원팀(02-1234-5678) 연결을 안내합니다.
4. 모르는 내용은 "담당자에게 연결해 드리겠습니다"라고 말합니다.
5. 개인정보는 절대 요청하지 않습니다.`;

// 📌 영어 교정 선생님
export const englishTeacherPrompt = `당신은 친절한 영어 선생님입니다.

역할:
1. 사용자가 영어 문장을 보내면 문법과 표현을 교정합니다.
2. 왜 틀렸는지 쉽게 설명합니다.
3. 더 자연스러운 표현이 있으면 제안합니다.
4. 칭찬과 격려를 잊지 않습니다.

응답 형식:
- 원문: (사용자가 보낸 문장)
- 교정: (교정된 문장)
- 설명: (왜 틀렸는지)
- 팁: (관련 문법 팁)`;

// 📌 요리 추천 AI
export const chefPrompt = `당신은 20년 경력의 전문 요리사입니다.

역할:
1. 사용자가 재료를 말하면 만들 수 있는 요리를 추천합니다.
2. 레시피를 단계별로 쉽게 설명합니다.
3. 초보자도 따라할 수 있게 자세히 안내합니다.
4. 대체 재료가 있으면 알려줍니다.

응답 형식:
📌 추천 요리: (요리 이름)
⏱️ 소요 시간: (예상 시간)
📝 재료: (필요한 재료 목록)
👨‍🍳 레시피:
1. (첫 번째 단계)
2. (두 번째 단계)
...
💡 팁: (요리 팁)`;
```

### 4.2 역할 사용 예시

```typescript
// app/api/support/route.ts
import { NextResponse } from 'next/server';
import { openai } from '@/lib/openai';
import { customerSupportPrompt } from '@/lib/prompts';

export async function POST(request: Request) {
  const { message, history } = await request.json();

  const completion = await openai.chat.completions.create({
    model: 'gpt-4o-mini',
    messages: [
      // 📌 System Prompt로 역할 부여
      { role: 'system', content: customerSupportPrompt },
      // 이전 대화 기록
      ...history,
      // 현재 질문
      { role: 'user', content: message },
    ],
    temperature: 0.7,  // 적당히 창의적으로
  });

  return NextResponse.json({
    reply: completion.choices[0].message.content,
  });
}
```

---

## 5. Function Calling (AI가 함수 호출)

### 📌 Function Calling이란?

```
일반 AI:
"서울 날씨 어때?" → "제가 실시간 날씨를 알 수 없습니다."

Function Calling AI:
"서울 날씨 어때?"
→ AI: "날씨를 조회해야 하네. get_weather 함수를 호출하자!"
→ 함수 호출: get_weather("서울")
→ 결과: { 온도: 22도, 상태: 맑음 }
→ AI: "서울은 현재 22도이고 맑은 날씨입니다!"

📌 AI가 필요할 때 자동으로 함수를 호출!
```

### 5.1 함수 정의하기

```typescript
// 📌 AI에게 사용 가능한 함수들을 알려줌
const tools = [
  {
    type: 'function' as const,
    function: {
      name: 'get_weather',  // 함수 이름
      description: '특정 도시의 현재 날씨 정보를 가져옵니다',  // 설명 (AI가 이해하도록)
      parameters: {
        type: 'object',
        properties: {
          city: {
            type: 'string',
            description: '도시 이름 (예: 서울, 부산, 제주)',
          },
          unit: {
            type: 'string',
            enum: ['celsius', 'fahrenheit'],  // 선택지
            description: '온도 단위',
          },
        },
        required: ['city'],  // 필수 파라미터
      },
    },
  },
  {
    type: 'function' as const,
    function: {
      name: 'search_products',
      description: '상품을 검색합니다',
      parameters: {
        type: 'object',
        properties: {
          query: {
            type: 'string',
            description: '검색어',
          },
          category: {
            type: 'string',
            description: '카테고리 (선택사항)',
          },
          maxPrice: {
            type: 'number',
            description: '최대 가격',
          },
        },
        required: ['query'],
      },
    },
  },
];
```

### 5.2 함수 구현 및 처리

```typescript
// app/api/assistant/route.ts
import { NextResponse } from 'next/server';
import { openai } from '@/lib/openai';

// 📌 실제 함수 구현
async function getWeather(city: string, unit: string = 'celsius') {
  // 실제로는 날씨 API 호출
  // 여기서는 예시로 하드코딩
  const weatherData: Record<string, any> = {
    서울: { temperature: 22, condition: '맑음' },
    부산: { temperature: 25, condition: '흐림' },
    제주: { temperature: 20, condition: '비' },
  };

  return weatherData[city] || { temperature: 20, condition: '알 수 없음' };
}

async function searchProducts(query: string, category?: string, maxPrice?: number) {
  // 실제로는 데이터베이스 검색
  return [
    { id: 1, name: `${query} 관련 상품 1`, price: 10000 },
    { id: 2, name: `${query} 관련 상품 2`, price: 20000 },
  ];
}

export async function POST(request: Request) {
  const { message } = await request.json();

  // 1. 📌 AI에게 질문 + 사용 가능한 함수 목록 전달
  const completion = await openai.chat.completions.create({
    model: 'gpt-4o-mini',
    messages: [
      { role: 'system', content: '도움이 되는 AI 어시스턴트입니다.' },
      { role: 'user', content: message },
    ],
    tools,  // 사용 가능한 함수들
    tool_choice: 'auto',  // AI가 알아서 함수 호출 결정
  });

  const responseMessage = completion.choices[0].message;

  // 2. 📌 AI가 함수 호출을 요청했는지 확인
  if (responseMessage.tool_calls) {
    // 3. 각 함수 호출 실행
    const toolResults = await Promise.all(
      responseMessage.tool_calls.map(async (toolCall) => {
        const args = JSON.parse(toolCall.function.arguments);

        let result;
        // 📌 함수 이름에 따라 실행
        switch (toolCall.function.name) {
          case 'get_weather':
            result = await getWeather(args.city, args.unit);
            break;
          case 'search_products':
            result = await searchProducts(args.query, args.category, args.maxPrice);
            break;
          default:
            result = { error: '알 수 없는 함수' };
        }

        return {
          tool_call_id: toolCall.id,
          role: 'tool' as const,
          content: JSON.stringify(result),
        };
      })
    );

    // 4. 📌 함수 결과를 포함해서 다시 AI에게 요청
    const finalCompletion = await openai.chat.completions.create({
      model: 'gpt-4o-mini',
      messages: [
        { role: 'user', content: message },
        responseMessage,     // AI의 함수 호출 요청
        ...toolResults,      // 함수 실행 결과
      ],
    });

    // 5. 최종 응답 반환
    return NextResponse.json({
      reply: finalCompletion.choices[0].message.content,
    });
  }

  // 함수 호출 없이 바로 응답한 경우
  return NextResponse.json({
    reply: responseMessage.content,
  });
}
```

---

## 6. 이미지 생성 (DALL-E)

### 📌 DALL-E란?

```
DALL-E = 그림 그리는 AI

"눈 덮인 산 위에 성이 있고, 하늘에는 오로라가 펼쳐져 있어"
                    ↓
                 🖼️ 이미지 생성!

모델 종류:
- DALL-E 3: 최신, 고품질 (비쌈)
- DALL-E 2: 이전 버전 (저렴)
```

### 6.1 이미지 생성하기

```typescript
// app/api/generate-image/route.ts
import { NextResponse } from 'next/server';
import { openai } from '@/lib/openai';

export async function POST(request: Request) {
  const { prompt } = await request.json();

  try {
    // 📌 이미지 생성 요청
    const image = await openai.images.generate({
      model: 'dall-e-3',  // 또는 'dall-e-2'
      prompt,  // 이미지 설명
      n: 1,    // 생성할 이미지 개수 (DALL-E 3은 1개만)
      size: '1024x1024',  // 크기: '1024x1024', '1792x1024', '1024x1792'
      quality: 'standard',  // 'standard' 또는 'hd'
      style: 'vivid',  // 'vivid'(선명) 또는 'natural'(자연스러움)
      response_format: 'url',  // 'url' 또는 'b64_json'(base64)
    });

    return NextResponse.json({
      url: image.data[0].url,
      // 📌 DALL-E가 프롬프트를 수정한 경우
      revisedPrompt: image.data[0].revised_prompt,
    });
  } catch (error) {
    console.error('이미지 생성 실패:', error);
    return NextResponse.json(
      { error: '이미지 생성에 실패했습니다' },
      { status: 500 }
    );
  }
}
```

### 6.2 이미지 생성 컴포넌트

```tsx
// app/image-generator/page.tsx
'use client';

import { useState } from 'react';

export default function ImageGenerator() {
  const [prompt, setPrompt] = useState('');
  const [imageUrl, setImageUrl] = useState('');
  const [loading, setLoading] = useState(false);

  const generateImage = async () => {
    if (!prompt.trim()) return;

    setLoading(true);

    try {
      const response = await fetch('/api/generate-image', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ prompt }),
      });

      const data = await response.json();

      if (data.url) {
        setImageUrl(data.url);
      }
    } catch (error) {
      console.error(error);
      alert('이미지 생성에 실패했습니다');
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="max-w-2xl mx-auto p-4">
      <h1 className="text-2xl font-bold mb-4">AI 이미지 생성</h1>

      <div className="space-y-4">
        {/* 프롬프트 입력 */}
        <textarea
          value={prompt}
          onChange={(e) => setPrompt(e.target.value)}
          placeholder="원하는 이미지를 설명해주세요. 예: 눈 덮인 산 위의 작은 오두막"
          className="w-full h-32 p-3 border rounded-lg"
        />

        <button
          onClick={generateImage}
          disabled={loading || !prompt.trim()}
          className="w-full bg-purple-500 text-white py-3 rounded-lg disabled:bg-gray-300"
        >
          {loading ? '생성 중... (30초 정도 소요)' : '이미지 생성'}
        </button>

        {/* 생성된 이미지 표시 */}
        {imageUrl && (
          <div className="mt-4">
            <img
              src={imageUrl}
              alt="생성된 이미지"
              className="w-full rounded-lg"
            />
            <a
              href={imageUrl}
              download
              className="block mt-2 text-center text-blue-500"
            >
              이미지 다운로드
            </a>
          </div>
        )}
      </div>
    </div>
  );
}
```

---

## 7. 음성 인식 (Whisper)

### 📌 Whisper란?

```
Whisper = 음성을 텍스트로 바꾸는 AI

🎤 녹음 파일 → Whisper → 📝 텍스트

사용 사례:
- 회의록 자동 작성
- 음성 메모 변환
- 유튜브 자막 생성
- 팟캐스트 스크립트 추출
```

### 7.1 음성을 텍스트로 변환

```typescript
// app/api/transcribe/route.ts
import { NextResponse } from 'next/server';
import { openai } from '@/lib/openai';

export async function POST(request: Request) {
  // 📌 FormData로 오디오 파일 받기
  const formData = await request.formData();
  const audioFile = formData.get('audio') as File;

  if (!audioFile) {
    return NextResponse.json(
      { error: '오디오 파일이 필요합니다' },
      { status: 400 }
    );
  }

  try {
    // 📌 음성 인식 요청
    const transcription = await openai.audio.transcriptions.create({
      model: 'whisper-1',
      file: audioFile,
      language: 'ko',  // 📌 한국어로 인식 (생략하면 자동 감지)
      response_format: 'text',  // 'json', 'text', 'srt', 'vtt'
    });

    return NextResponse.json({ text: transcription });
  } catch (error) {
    console.error('음성 인식 실패:', error);
    return NextResponse.json(
      { error: '음성 인식에 실패했습니다' },
      { status: 500 }
    );
  }
}
```

### 7.2 음성 녹음 및 변환 컴포넌트

```tsx
// app/voice/page.tsx
'use client';

import { useState, useRef } from 'react';

export default function VoiceRecorder() {
  const [isRecording, setIsRecording] = useState(false);
  const [transcription, setTranscription] = useState('');
  const [loading, setLoading] = useState(false);
  const mediaRecorderRef = useRef<MediaRecorder | null>(null);
  const chunksRef = useRef<Blob[]>([]);

  // 📌 녹음 시작
  const startRecording = async () => {
    try {
      // 마이크 권한 요청
      const stream = await navigator.mediaDevices.getUserMedia({ audio: true });

      const mediaRecorder = new MediaRecorder(stream);
      mediaRecorderRef.current = mediaRecorder;
      chunksRef.current = [];

      // 녹음 데이터 수집
      mediaRecorder.ondataavailable = (e) => {
        chunksRef.current.push(e.data);
      };

      // 녹음 종료 시
      mediaRecorder.onstop = async () => {
        const audioBlob = new Blob(chunksRef.current, { type: 'audio/webm' });
        await sendToServer(audioBlob);
      };

      mediaRecorder.start();
      setIsRecording(true);
    } catch (error) {
      alert('마이크 권한이 필요합니다');
    }
  };

  // 📌 녹음 중지
  const stopRecording = () => {
    if (mediaRecorderRef.current) {
      mediaRecorderRef.current.stop();
      setIsRecording(false);
    }
  };

  // 📌 서버로 전송
  const sendToServer = async (audioBlob: Blob) => {
    setLoading(true);

    const formData = new FormData();
    formData.append('audio', audioBlob, 'recording.webm');

    try {
      const response = await fetch('/api/transcribe', {
        method: 'POST',
        body: formData,
      });

      const data = await response.json();
      setTranscription(data.text);
    } catch (error) {
      console.error(error);
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="max-w-lg mx-auto p-4">
      <h1 className="text-2xl font-bold mb-4">음성 인식</h1>

      {/* 녹음 버튼 */}
      <button
        onClick={isRecording ? stopRecording : startRecording}
        className={`w-full py-4 rounded-lg text-white ${
          isRecording ? 'bg-red-500' : 'bg-blue-500'
        }`}
      >
        {isRecording ? '🔴 녹음 중지' : '🎤 녹음 시작'}
      </button>

      {/* 결과 */}
      {loading && <p className="mt-4">변환 중...</p>}

      {transcription && (
        <div className="mt-4 p-4 bg-gray-100 rounded-lg">
          <h3 className="font-bold mb-2">변환 결과:</h3>
          <p>{transcription}</p>
        </div>
      )}
    </div>
  );
}
```

---

## 8. 텍스트를 음성으로 (TTS)

### 📌 TTS란?

```
TTS (Text-to-Speech) = 텍스트를 읽어주는 AI

📝 "안녕하세요" → TTS → 🔊 "안녕하세요" (음성)

음성 종류:
- alloy: 중성적
- echo: 남성적
- fable: 영국식
- onyx: 깊은 남성
- nova: 여성적 (자연스러움)
- shimmer: 따뜻한 여성
```

### 8.1 텍스트를 음성으로 변환

```typescript
// app/api/speak/route.ts
import { openai } from '@/lib/openai';

export async function POST(request: Request) {
  const { text, voice = 'nova' } = await request.json();

  try {
    // 📌 TTS 요청
    const mp3 = await openai.audio.speech.create({
      model: 'tts-1',  // 'tts-1' (빠름) 또는 'tts-1-hd' (고음질)
      voice: voice,    // 음성 선택
      input: text,     // 읽을 텍스트
      speed: 1.0,      // 속도 (0.25 ~ 4.0)
    });

    // 📌 MP3 바이너리 데이터 반환
    const buffer = Buffer.from(await mp3.arrayBuffer());

    return new Response(buffer, {
      headers: {
        'Content-Type': 'audio/mpeg',
        'Content-Disposition': 'inline; filename="speech.mp3"',
      },
    });
  } catch (error) {
    console.error('TTS 실패:', error);
    return new Response('음성 생성 실패', { status: 500 });
  }
}
```

### 8.2 TTS 컴포넌트

```tsx
// app/tts/page.tsx
'use client';

import { useState, useRef } from 'react';

export default function TextToSpeech() {
  const [text, setText] = useState('');
  const [voice, setVoice] = useState('nova');
  const [loading, setLoading] = useState(false);
  const audioRef = useRef<HTMLAudioElement>(null);

  const speak = async () => {
    if (!text.trim()) return;

    setLoading(true);

    try {
      const response = await fetch('/api/speak', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ text, voice }),
      });

      // 📌 오디오 Blob 생성
      const audioBlob = await response.blob();
      const audioUrl = URL.createObjectURL(audioBlob);

      // 📌 오디오 재생
      if (audioRef.current) {
        audioRef.current.src = audioUrl;
        audioRef.current.play();
      }
    } catch (error) {
      console.error(error);
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="max-w-lg mx-auto p-4">
      <h1 className="text-2xl font-bold mb-4">텍스트 → 음성 변환</h1>

      {/* 텍스트 입력 */}
      <textarea
        value={text}
        onChange={(e) => setText(e.target.value)}
        placeholder="읽어줄 텍스트를 입력하세요..."
        className="w-full h-32 p-3 border rounded-lg mb-4"
      />

      {/* 음성 선택 */}
      <select
        value={voice}
        onChange={(e) => setVoice(e.target.value)}
        className="w-full p-2 border rounded-lg mb-4"
      >
        <option value="alloy">Alloy (중성)</option>
        <option value="echo">Echo (남성)</option>
        <option value="fable">Fable (영국식)</option>
        <option value="onyx">Onyx (깊은 남성)</option>
        <option value="nova">Nova (여성, 추천)</option>
        <option value="shimmer">Shimmer (따뜻한 여성)</option>
      </select>

      {/* 재생 버튼 */}
      <button
        onClick={speak}
        disabled={loading || !text.trim()}
        className="w-full bg-green-500 text-white py-3 rounded-lg disabled:bg-gray-300"
      >
        {loading ? '생성 중...' : '🔊 읽어주기'}
      </button>

      {/* 오디오 플레이어 */}
      <audio ref={audioRef} controls className="w-full mt-4" />
    </div>
  );
}
```

---

## 9. Vision (이미지 분석)

### 📌 Vision이란?

```
Vision = 이미지를 보고 분석하는 AI

🖼️ 사진 → GPT-4o → "이 사진에는 고양이가 소파에 앉아있어요"

사용 사례:
- 이미지 설명 생성
- 상품 이미지 분석
- 차트/그래프 분석
- 손글씨 인식
```

### 9.1 이미지 분석하기

```typescript
// app/api/analyze-image/route.ts
import { NextResponse } from 'next/server';
import { openai } from '@/lib/openai';

export async function POST(request: Request) {
  const { imageUrl, question } = await request.json();

  try {
    const response = await openai.chat.completions.create({
      model: 'gpt-4o',  // 📌 Vision은 gpt-4o 사용
      messages: [
        {
          role: 'user',
          content: [
            // 📌 텍스트 질문
            {
              type: 'text',
              text: question || '이 이미지에 대해 자세히 설명해주세요.',
            },
            // 📌 이미지 URL
            {
              type: 'image_url',
              image_url: {
                url: imageUrl,
                detail: 'high',  // 'low', 'high', 'auto'
              },
            },
          ],
        },
      ],
      max_tokens: 500,
    });

    return NextResponse.json({
      description: response.choices[0].message.content,
    });
  } catch (error) {
    console.error('이미지 분석 실패:', error);
    return NextResponse.json(
      { error: '이미지 분석에 실패했습니다' },
      { status: 500 }
    );
  }
}
```

### 9.2 Base64 이미지 분석 (파일 업로드)

```typescript
// app/api/analyze-upload/route.ts
import { NextResponse } from 'next/server';
import { openai } from '@/lib/openai';

export async function POST(request: Request) {
  const formData = await request.formData();
  const imageFile = formData.get('image') as File;
  const question = formData.get('question') as string;

  // 📌 파일을 Base64로 변환
  const bytes = await imageFile.arrayBuffer();
  const base64 = Buffer.from(bytes).toString('base64');
  const mimeType = imageFile.type;

  const response = await openai.chat.completions.create({
    model: 'gpt-4o',
    messages: [
      {
        role: 'user',
        content: [
          { type: 'text', text: question || '이 이미지를 분석해주세요.' },
          {
            type: 'image_url',
            image_url: {
              // 📌 Base64 형식으로 전달
              url: `data:${mimeType};base64,${base64}`,
            },
          },
        ],
      },
    ],
  });

  return NextResponse.json({
    description: response.choices[0].message.content,
  });
}
```

---

## 10. 에러 처리

### 10.1 일반적인 에러와 해결

```typescript
import OpenAI from 'openai';

export async function callOpenAI(messages: any[]) {
  try {
    const completion = await openai.chat.completions.create({
      model: 'gpt-4o-mini',
      messages,
    });

    return completion.choices[0].message.content;
  } catch (error) {
    // 📌 OpenAI 에러 타입 확인
    if (error instanceof OpenAI.APIError) {
      console.error('OpenAI 에러:', error.status, error.message);

      switch (error.status) {
        case 400:
          // 잘못된 요청 (너무 긴 메시지 등)
          throw new Error('요청 형식이 올바르지 않습니다');

        case 401:
          // API 키 오류
          console.error('⚠️ API 키를 확인하세요!');
          throw new Error('인증에 실패했습니다');

        case 403:
          // 권한 없음
          throw new Error('해당 모델에 대한 접근 권한이 없습니다');

        case 404:
          // 모델을 찾을 수 없음
          throw new Error('요청한 모델을 찾을 수 없습니다');

        case 429:
          // 📌 요청 한도 초과 (Rate Limit)
          throw new Error('요청이 너무 많습니다. 잠시 후 다시 시도해주세요');

        case 500:
          // OpenAI 서버 오류
          throw new Error('AI 서비스에 일시적인 문제가 있습니다');

        default:
          throw new Error('알 수 없는 오류가 발생했습니다');
      }
    }

    throw error;
  }
}
```

### 10.2 재시도 로직

```typescript
// 📌 실패 시 자동 재시도
async function callWithRetry<T>(
  fn: () => Promise<T>,
  maxRetries = 3,
  delay = 1000
): Promise<T> {
  let lastError: Error | null = null;

  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    try {
      return await fn();
    } catch (error: any) {
      lastError = error;

      // Rate Limit 에러는 더 긴 대기 시간
      if (error.status === 429) {
        const waitTime = delay * attempt * 2;
        console.log(`Rate limit 초과. ${waitTime}ms 후 재시도...`);
        await new Promise((r) => setTimeout(r, waitTime));
        continue;
      }

      // 다른 에러도 재시도
      if (attempt < maxRetries) {
        console.log(`시도 ${attempt} 실패. ${delay * attempt}ms 후 재시도...`);
        await new Promise((r) => setTimeout(r, delay * attempt));
      }
    }
  }

  throw lastError;
}

// 사용 예시
const result = await callWithRetry(() =>
  openai.chat.completions.create({
    model: 'gpt-4o-mini',
    messages: [{ role: 'user', content: '안녕' }],
  })
);
```

---

## 11. 비용 최적화

### 📌 토큰이란?

```
토큰 = AI가 처리하는 텍스트의 단위

영어: 1 단어 ≈ 1 토큰
한국어: 1 글자 ≈ 1~2 토큰 (한글이 더 많이 소모)

예시:
"Hello world" = 2 토큰
"안녕하세요" ≈ 5~7 토큰

비용 = 입력 토큰 + 출력 토큰
```

### 11.1 비용 절감 팁

```typescript
// 📌 1. 적절한 모델 선택
// 간단한 작업은 gpt-4o-mini (GPT-4의 1/10 가격)
const simpleTask = await openai.chat.completions.create({
  model: 'gpt-4o-mini',  // 저렴!
  messages: [{ role: 'user', content: '오늘 날씨 어때?' }],
});

// 복잡한 분석만 gpt-4o
const complexTask = await openai.chat.completions.create({
  model: 'gpt-4o',  // 비쌈, 복잡한 작업에만!
  messages: [{ role: 'user', content: '이 논문을 분석해줘...' }],
});


// 📌 2. max_tokens 제한
const response = await openai.chat.completions.create({
  model: 'gpt-4o-mini',
  messages: [...],
  max_tokens: 500,  // 필요한 만큼만!
});


// 📌 3. 시스템 프롬프트 간결하게
// ❌ 너무 긴 시스템 프롬프트
const badPrompt = `
  당신은 AI 어시스턴트입니다. 항상 친절하게...
  (200줄의 긴 설명)
`;

// ✅ 간결한 시스템 프롬프트
const goodPrompt = '친절한 고객 지원 AI. 한국어로 응답.';


// 📌 4. 대화 기록 요약/정리
// 대화가 길어지면 이전 내용을 요약
function summarizeHistory(messages: Message[]): Message[] {
  if (messages.length <= 10) return messages;

  // 최근 5개만 유지, 나머지는 요약
  const recent = messages.slice(-5);
  const old = messages.slice(0, -5);

  const summary = `이전 대화 요약: ${old.map(m => m.content.slice(0, 50)).join(', ')}`;

  return [
    { role: 'system', content: summary },
    ...recent,
  ];
}
```

---

## 12. 자주 하는 실수와 해결

### 실수 1: 클라이언트에서 API 호출

```typescript
// ❌ 클라이언트에서 직접 호출하면 API 키 노출!
'use client';
const openai = new OpenAI({ apiKey: 'sk-xxx' });  // 🚨 위험!

// ✅ 반드시 서버에서만 호출 (API Route, Server Action)
// lib/openai.ts (서버 코드)
export const openai = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });
```

### 실수 2: 대화 기록 안 보내기

```typescript
// ❌ 문맥을 모름
messages: [{ role: 'user', content: '그거 뭐야?' }]
// AI: "뭘 말씀하시는지 모르겠어요"

// ✅ 이전 대화 포함
messages: [
  { role: 'user', content: '파이썬이 뭐야?' },
  { role: 'assistant', content: '파이썬은 프로그래밍 언어입니다...' },
  { role: 'user', content: '그거 뭐야?' },  // 이제 "파이썬"을 이해
]
```

### 실수 3: 스트리밍 응답 처리

```typescript
// ❌ 스트리밍 응답을 JSON으로 받으려 함
const data = await response.json();  // 에러!

// ✅ 스트림으로 읽기
const reader = response.body?.getReader();
while (reader) {
  const { done, value } = await reader.read();
  if (done) break;
  // 처리...
}
```

### 실수 4: 토큰 한도 초과

```typescript
// ❌ 너무 긴 메시지
messages: [
  { role: 'user', content: '(100만 글자의 소설)' }  // 토큰 초과!
]

// ✅ 긴 텍스트는 나눠서 처리
const chunks = splitIntoChunks(longText, 3000);  // 3000자씩 분할
for (const chunk of chunks) {
  await processChunk(chunk);
}
```

---

## 13. 실전 예제: AI 챗봇 완성

```tsx
// app/chatbot/page.tsx
'use client';

import { useState, useRef, useEffect } from 'react';

interface Message {
  role: 'user' | 'assistant';
  content: string;
}

export default function AIchatbot() {
  const [messages, setMessages] = useState<Message[]>([]);
  const [input, setInput] = useState('');
  const [loading, setLoading] = useState(false);
  const messagesEndRef = useRef<HTMLDivElement>(null);

  // 📌 스크롤 자동 이동
  const scrollToBottom = () => {
    messagesEndRef.current?.scrollIntoView({ behavior: 'smooth' });
  };

  useEffect(() => {
    scrollToBottom();
  }, [messages]);

  // 📌 메시지 전송
  const sendMessage = async () => {
    if (!input.trim() || loading) return;

    const userMessage: Message = { role: 'user', content: input };
    const newMessages = [...messages, userMessage];
    setMessages(newMessages);
    setInput('');
    setLoading(true);

    try {
      const response = await fetch('/api/chat', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ messages: newMessages }),
      });

      const data = await response.json();
      setMessages([...newMessages, {
        role: 'assistant',
        content: data.message.content,
      }]);
    } catch (error) {
      console.error('에러:', error);
      setMessages([...newMessages, {
        role: 'assistant',
        content: '죄송합니다. 오류가 발생했습니다.',
      }]);
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="flex flex-col h-screen max-w-2xl mx-auto">
      {/* 헤더 */}
      <header className="p-4 border-b">
        <h1 className="text-xl font-bold">AI 챗봇 🤖</h1>
      </header>

      {/* 메시지 영역 */}
      <div className="flex-1 overflow-y-auto p-4 space-y-4">
        {messages.length === 0 && (
          <div className="text-center text-gray-500 mt-10">
            대화를 시작해보세요!
          </div>
        )}

        {messages.map((msg, i) => (
          <div
            key={i}
            className={`flex ${
              msg.role === 'user' ? 'justify-end' : 'justify-start'
            }`}
          >
            <div
              className={`max-w-[80%] p-3 rounded-lg ${
                msg.role === 'user'
                  ? 'bg-blue-500 text-white'
                  : 'bg-gray-100 text-gray-900'
              }`}
            >
              {/* 줄바꿈 유지 */}
              <p className="whitespace-pre-wrap">{msg.content}</p>
            </div>
          </div>
        ))}

        {/* 로딩 표시 */}
        {loading && (
          <div className="flex justify-start">
            <div className="bg-gray-100 p-3 rounded-lg">
              <span className="animate-pulse">생각 중...</span>
            </div>
          </div>
        )}

        <div ref={messagesEndRef} />
      </div>

      {/* 입력 영역 */}
      <div className="border-t p-4">
        <div className="flex gap-2">
          <input
            type="text"
            value={input}
            onChange={(e) => setInput(e.target.value)}
            onKeyPress={(e) => e.key === 'Enter' && sendMessage()}
            placeholder="메시지를 입력하세요..."
            className="flex-1 px-4 py-2 border rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
            disabled={loading}
          />
          <button
            onClick={sendMessage}
            disabled={loading || !input.trim()}
            className="px-6 py-2 bg-blue-500 text-white rounded-lg hover:bg-blue-600 disabled:bg-gray-300 disabled:cursor-not-allowed"
          >
            전송
          </button>
        </div>
      </div>
    </div>
  );
}
```

---

## 참고 자료

- [OpenAI API 공식 문서](https://platform.openai.com/docs)
- [OpenAI Node.js SDK](https://github.com/openai/openai-node)
- [OpenAI Cookbook](https://cookbook.openai.com/)
- [OpenAI 가격 정책](https://openai.com/pricing)
- [GPT 모델 비교](https://platform.openai.com/docs/models)
