# Nova Chat

A modern chatbot website built with Next.js, TypeScript, Tailwind CSS, and the Groq API. It includes a polished landing section, a responsive chat experience, prompt starters, and local browser conversation history.

## Setup

1. Install dependencies

```bash
npm install
```

2. Create your local environment file

```bash
copy .env.example .env.local
```

3. Add your Groq API settings to `.env.local`

```env
GROQ_API_KEY=your_groq_api_key_here
GROQ_MODEL=llama-3.1-8b-instant
```

4. Start the development server

```bash
npm run dev
```

Then open [http://localhost:3000](http://localhost:3000).

## Notes

- The backend uses Groq's OpenAI-compatible Chat Completions API.
- For easier migration, the server also accepts `GEMINI_API_KEY` and `OPENAI_API_KEY` as fallbacks, but `GROQ_API_KEY` and `GROQ_MODEL` are the intended names now.

## Features

- Marketing-style hero layout paired with a real chat interface
- General-purpose AI assistant experience
- Prompt suggestion chips for quick onboarding
- Local conversation persistence with a "New chat" reset action
- Configurable Groq model through `GROQ_MODEL`

## Tech Stack

- Next.js 14 with the App Router
- React and TypeScript
- Tailwind CSS
- Groq API
- Browser localStorage for chat persistence
