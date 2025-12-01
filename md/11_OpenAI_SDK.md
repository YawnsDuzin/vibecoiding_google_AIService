# OpenAI SDK 가이드

## 1. 개요

OpenAI SDK는 GPT-4, GPT-3.5, DALL-E, Whisper 등 OpenAI의 AI 모델을 쉽게 사용할 수 있게 해주는 공식 라이브러리입니다.

### 주요 기능
- **Chat Completions**: GPT 모델과 대화
- **Text Embeddings**: 텍스트를 벡터로 변환
- **Image Generation**: DALL-E로 이미지 생성
- **Speech to Text**: Whisper로 음성 인식
- **Text to Speech**: 텍스트를 음성으로 변환
- **Function Calling**: AI가 함수 호출 결정

---

## 2. 설치 및 설정

### 2.1 설치

```bash
npm install openai
```

### 2.2 환경 변수

```bash
# .env.local
OPENAI_API_KEY=sk-xxxxxxxxxxxxx
```

### 2.3 클라이언트 설정

```typescript
// lib/openai.ts
import OpenAI from 'openai';

export const openai = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY,
});
```

---

## 3. Chat Completions (대화)

### 3.1 기본 사용법

```typescript
// app/api/chat/route.ts
import { NextResponse } from 'next/server';
import { openai } from '@/lib/openai';

export async function POST(request: Request) {
  const { message } = await request.json();

  try {
    const completion = await openai.chat.completions.create({
      model: 'gpt-4o-mini',  // 또는 'gpt-4o', 'gpt-4-turbo'
      messages: [
        {
          role: 'system',
          content: '당신은 친절한 AI 어시스턴트입니다. 한국어로 답변해주세요.',
        },
        {
          role: 'user',
          content: message,
        },
      ],
      max_tokens: 1000,
      temperature: 0.7,  // 0~2, 높을수록 창의적
    });

    const reply = completion.choices[0].message.content;
    return NextResponse.json({ reply });
  } catch (error) {
    return NextResponse.json({ error: '응답 생성 실패' }, { status: 500 });
  }
}
```

### 3.2 대화 기록 유지

```typescript
interface Message {
  role: 'system' | 'user' | 'assistant';
  content: string;
}

export async function POST(request: Request) {
  const { messages } = await request.json();

  const completion = await openai.chat.completions.create({
    model: 'gpt-4o-mini',
    messages: [
      {
        role: 'system',
        content: '당신은 친절한 AI 어시스턴트입니다.',
      },
      ...messages, // 이전 대화 포함
    ],
  });

  return NextResponse.json({
    message: completion.choices[0].message,
  });
}
```

### 3.3 스트리밍 응답

```typescript
// app/api/chat/stream/route.ts
import { openai } from '@/lib/openai';

export async function POST(request: Request) {
  const { message } = await request.json();

  const stream = await openai.chat.completions.create({
    model: 'gpt-4o-mini',
    messages: [{ role: 'user', content: message }],
    stream: true,  // 스트리밍 활성화
  });

  // ReadableStream 생성
  const encoder = new TextEncoder();
  const readable = new ReadableStream({
    async start(controller) {
      for await (const chunk of stream) {
        const content = chunk.choices[0]?.delta?.content || '';
        controller.enqueue(encoder.encode(content));
      }
      controller.close();
    },
  });

  return new Response(readable, {
    headers: {
      'Content-Type': 'text/event-stream',
      'Cache-Control': 'no-cache',
      'Connection': 'keep-alive',
    },
  });
}
```

```tsx
// 클라이언트에서 스트리밍 소비
'use client';

import { useState } from 'react';

export default function ChatStream() {
  const [response, setResponse] = useState('');
  const [loading, setLoading] = useState(false);

  const handleSubmit = async (message: string) => {
    setLoading(true);
    setResponse('');

    const res = await fetch('/api/chat/stream', {
      method: 'POST',
      body: JSON.stringify({ message }),
    });

    const reader = res.body?.getReader();
    const decoder = new TextDecoder();

    while (reader) {
      const { done, value } = await reader.read();
      if (done) break;
      const text = decoder.decode(value);
      setResponse((prev) => prev + text);
    }

    setLoading(false);
  };

  return (
    <div>
      <button onClick={() => handleSubmit('안녕하세요')}>
        {loading ? '생성 중...' : '전송'}
      </button>
      <div>{response}</div>
    </div>
  );
}
```

---

## 4. Function Calling

### 4.1 함수 정의

```typescript
const tools = [
  {
    type: 'function' as const,
    function: {
      name: 'get_weather',
      description: '특정 도시의 현재 날씨 정보를 가져옵니다',
      parameters: {
        type: 'object',
        properties: {
          city: {
            type: 'string',
            description: '도시 이름 (예: 서울, 부산)',
          },
          unit: {
            type: 'string',
            enum: ['celsius', 'fahrenheit'],
            description: '온도 단위',
          },
        },
        required: ['city'],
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
            description: '카테고리',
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

### 4.2 함수 호출 처리

```typescript
// 실제 함수 구현
async function getWeather(city: string, unit: string = 'celsius') {
  // 실제로는 날씨 API 호출
  return {
    city,
    temperature: 22,
    unit,
    condition: '맑음',
  };
}

async function searchProducts(query: string, category?: string, maxPrice?: number) {
  // 실제로는 데이터베이스 검색
  return [
    { id: 1, name: '상품 A', price: 10000 },
    { id: 2, name: '상품 B', price: 20000 },
  ];
}

// API 라우트
export async function POST(request: Request) {
  const { message } = await request.json();

  const completion = await openai.chat.completions.create({
    model: 'gpt-4o-mini',
    messages: [{ role: 'user', content: message }],
    tools,
    tool_choice: 'auto',  // 또는 'none', 특정 함수 지정
  });

  const responseMessage = completion.choices[0].message;

  // 함수 호출이 필요한 경우
  if (responseMessage.tool_calls) {
    const toolResults = await Promise.all(
      responseMessage.tool_calls.map(async (toolCall) => {
        const args = JSON.parse(toolCall.function.arguments);

        let result;
        switch (toolCall.function.name) {
          case 'get_weather':
            result = await getWeather(args.city, args.unit);
            break;
          case 'search_products':
            result = await searchProducts(args.query, args.category, args.maxPrice);
            break;
        }

        return {
          tool_call_id: toolCall.id,
          role: 'tool' as const,
          content: JSON.stringify(result),
        };
      })
    );

    // 함수 결과를 포함하여 다시 호출
    const finalCompletion = await openai.chat.completions.create({
      model: 'gpt-4o-mini',
      messages: [
        { role: 'user', content: message },
        responseMessage,
        ...toolResults,
      ],
    });

    return NextResponse.json({
      reply: finalCompletion.choices[0].message.content,
    });
  }

  return NextResponse.json({
    reply: responseMessage.content,
  });
}
```

---

## 5. Text Embeddings

### 5.1 텍스트 임베딩 생성

```typescript
// app/api/embed/route.ts
import { openai } from '@/lib/openai';

export async function POST(request: Request) {
  const { text } = await request.json();

  const embedding = await openai.embeddings.create({
    model: 'text-embedding-3-small',  // 또는 'text-embedding-3-large'
    input: text,
    encoding_format: 'float',
  });

  return NextResponse.json({
    embedding: embedding.data[0].embedding,
    dimensions: embedding.data[0].embedding.length,
  });
}
```

### 5.2 유사도 검색 (Supabase와 함께)

```sql
-- Supabase에서 벡터 확장 활성화 및 테이블 생성
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE documents (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  content TEXT NOT NULL,
  embedding VECTOR(1536),  -- text-embedding-3-small 차원
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- 검색 함수
CREATE OR REPLACE FUNCTION match_documents(
  query_embedding VECTOR(1536),
  match_threshold FLOAT,
  match_count INT
)
RETURNS TABLE (
  id UUID,
  content TEXT,
  similarity FLOAT
)
LANGUAGE plpgsql
AS $$
BEGIN
  RETURN QUERY
  SELECT
    documents.id,
    documents.content,
    1 - (documents.embedding <=> query_embedding) AS similarity
  FROM documents
  WHERE 1 - (documents.embedding <=> query_embedding) > match_threshold
  ORDER BY documents.embedding <=> query_embedding
  LIMIT match_count;
END;
$$;
```

```typescript
// 문서 저장
async function saveDocument(content: string) {
  const embedding = await openai.embeddings.create({
    model: 'text-embedding-3-small',
    input: content,
  });

  await supabase.from('documents').insert({
    content,
    embedding: embedding.data[0].embedding,
  });
}

// 유사 문서 검색
async function searchSimilarDocuments(query: string) {
  const embedding = await openai.embeddings.create({
    model: 'text-embedding-3-small',
    input: query,
  });

  const { data } = await supabase.rpc('match_documents', {
    query_embedding: embedding.data[0].embedding,
    match_threshold: 0.7,
    match_count: 5,
  });

  return data;
}
```

---

## 6. Image Generation (DALL-E)

### 6.1 이미지 생성

```typescript
// app/api/generate-image/route.ts
import { openai } from '@/lib/openai';

export async function POST(request: Request) {
  const { prompt } = await request.json();

  try {
    const image = await openai.images.generate({
      model: 'dall-e-3',
      prompt,
      n: 1,
      size: '1024x1024',  // '1024x1024', '1792x1024', '1024x1792'
      quality: 'standard',  // 'standard', 'hd'
      style: 'vivid',  // 'vivid', 'natural'
      response_format: 'url',  // 'url', 'b64_json'
    });

    return NextResponse.json({
      url: image.data[0].url,
      revisedPrompt: image.data[0].revised_prompt,
    });
  } catch (error) {
    return NextResponse.json({ error: '이미지 생성 실패' }, { status: 500 });
  }
}
```

### 6.2 이미지 편집

```typescript
import fs from 'fs';

const image = await openai.images.edit({
  model: 'dall-e-2',
  image: fs.createReadStream('original.png'),
  mask: fs.createReadStream('mask.png'),  // 수정할 영역 (투명)
  prompt: '파란색 모자를 씌워주세요',
  n: 1,
  size: '1024x1024',
});
```

---

## 7. Speech to Text (Whisper)

```typescript
// app/api/transcribe/route.ts
import { openai } from '@/lib/openai';

export async function POST(request: Request) {
  const formData = await request.formData();
  const audioFile = formData.get('audio') as File;

  try {
    const transcription = await openai.audio.transcriptions.create({
      model: 'whisper-1',
      file: audioFile,
      language: 'ko',  // 선택적 (자동 감지)
      response_format: 'text',  // 'json', 'text', 'srt', 'verbose_json', 'vtt'
    });

    return NextResponse.json({ text: transcription });
  } catch (error) {
    return NextResponse.json({ error: '음성 인식 실패' }, { status: 500 });
  }
}
```

---

## 8. Text to Speech

```typescript
// app/api/speak/route.ts
import { openai } from '@/lib/openai';

export async function POST(request: Request) {
  const { text } = await request.json();

  try {
    const mp3 = await openai.audio.speech.create({
      model: 'tts-1',  // 'tts-1', 'tts-1-hd'
      voice: 'nova',   // 'alloy', 'echo', 'fable', 'onyx', 'nova', 'shimmer'
      input: text,
      speed: 1.0,      // 0.25 ~ 4.0
    });

    const buffer = Buffer.from(await mp3.arrayBuffer());

    return new Response(buffer, {
      headers: {
        'Content-Type': 'audio/mpeg',
        'Content-Disposition': 'attachment; filename="speech.mp3"',
      },
    });
  } catch (error) {
    return NextResponse.json({ error: '음성 생성 실패' }, { status: 500 });
  }
}
```

---

## 9. Vision (이미지 분석)

```typescript
// app/api/analyze-image/route.ts
import { openai } from '@/lib/openai';

export async function POST(request: Request) {
  const { imageUrl, question } = await request.json();

  const response = await openai.chat.completions.create({
    model: 'gpt-4o',
    messages: [
      {
        role: 'user',
        content: [
          {
            type: 'text',
            text: question || '이 이미지에 대해 설명해주세요.',
          },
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
}

// Base64 이미지 분석
const response = await openai.chat.completions.create({
  model: 'gpt-4o',
  messages: [
    {
      role: 'user',
      content: [
        { type: 'text', text: '이 이미지를 분석해주세요.' },
        {
          type: 'image_url',
          image_url: {
            url: `data:image/jpeg;base64,${base64Image}`,
          },
        },
      ],
    },
  ],
});
```

---

## 10. 채팅 UI 컴포넌트 예시

```tsx
'use client';

import { useState, useRef, useEffect } from 'react';

interface Message {
  role: 'user' | 'assistant';
  content: string;
}

export default function ChatUI() {
  const [messages, setMessages] = useState<Message[]>([]);
  const [input, setInput] = useState('');
  const [loading, setLoading] = useState(false);
  const messagesEndRef = useRef<HTMLDivElement>(null);

  const scrollToBottom = () => {
    messagesEndRef.current?.scrollIntoView({ behavior: 'smooth' });
  };

  useEffect(() => {
    scrollToBottom();
  }, [messages]);

  const sendMessage = async () => {
    if (!input.trim() || loading) return;

    const userMessage: Message = { role: 'user', content: input };
    setMessages((prev) => [...prev, userMessage]);
    setInput('');
    setLoading(true);

    try {
      const response = await fetch('/api/chat', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          messages: [...messages, userMessage],
        }),
      });

      const data = await response.json();
      setMessages((prev) => [
        ...prev,
        { role: 'assistant', content: data.message.content },
      ]);
    } catch (error) {
      console.error(error);
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="flex flex-col h-[600px] max-w-2xl mx-auto border rounded-lg">
      {/* 메시지 영역 */}
      <div className="flex-1 overflow-y-auto p-4 space-y-4">
        {messages.map((msg, i) => (
          <div
            key={i}
            className={`flex ${
              msg.role === 'user' ? 'justify-end' : 'justify-start'
            }`}
          >
            <div
              className={`max-w-[80%] px-4 py-2 rounded-lg ${
                msg.role === 'user'
                  ? 'bg-blue-500 text-white'
                  : 'bg-gray-100 text-gray-900'
              }`}
            >
              {msg.content}
            </div>
          </div>
        ))}
        {loading && (
          <div className="flex justify-start">
            <div className="bg-gray-100 px-4 py-2 rounded-lg">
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
            className="px-6 py-2 bg-blue-500 text-white rounded-lg hover:bg-blue-600 disabled:bg-gray-300"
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

## 11. 에러 처리

```typescript
import OpenAI from 'openai';

try {
  const completion = await openai.chat.completions.create({
    model: 'gpt-4o-mini',
    messages: [{ role: 'user', content: 'Hello' }],
  });
} catch (error) {
  if (error instanceof OpenAI.APIError) {
    console.error('Status:', error.status);
    console.error('Message:', error.message);

    switch (error.status) {
      case 400:
        throw new Error('잘못된 요청입니다');
      case 401:
        throw new Error('API 키가 유효하지 않습니다');
      case 403:
        throw new Error('접근 권한이 없습니다');
      case 404:
        throw new Error('모델을 찾을 수 없습니다');
      case 429:
        throw new Error('요청 한도를 초과했습니다');
      case 500:
        throw new Error('OpenAI 서버 오류입니다');
      default:
        throw new Error('알 수 없는 오류가 발생했습니다');
    }
  }
  throw error;
}
```

---

## 12. 비용 최적화 팁

```typescript
// 1. 적절한 모델 선택
// - gpt-4o-mini: 빠르고 저렴, 대부분의 작업에 적합
// - gpt-4o: 복잡한 추론 필요 시
// - gpt-4-turbo: 긴 컨텍스트 필요 시

// 2. max_tokens 제한
const completion = await openai.chat.completions.create({
  model: 'gpt-4o-mini',
  messages: [...],
  max_tokens: 500,  // 필요한 만큼만
});

// 3. 시스템 프롬프트 최적화 (짧게)
// 4. 대화 기록 요약/정리
// 5. 캐싱 활용
```

---

## 참고 자료

- [OpenAI API 문서](https://platform.openai.com/docs)
- [OpenAI Node.js SDK](https://github.com/openai/openai-node)
- [OpenAI Cookbook](https://cookbook.openai.com/)
- [가격 정책](https://openai.com/pricing)
