# Fiona AI Chat — Real-time AI Avatar

A web app where you talk, face to face, with an AI avatar of me. The avatar's face and voice were created from my own recordings with the [Anam](https://anam.ai) SDK; its answers come from an OpenAI model and are streamed back token by token.

## Features
- **Real-time video** — the avatar is streamed into the page over WebRTC.
- **Voice input** — speak through your microphone; the avatar answers out loud.
- **Streaming replies** — `/chat-stream` sends the LLM output as newline-delimited JSON, so speech starts before the full answer is ready.
- **No keys in the browser** — the Express server swaps the Anam API key for a short-lived session token, and calls OpenAI on the server side.

## Architecture
```
Browser (public/index.html)
 ├─ POST /api/session-token ──► Express ──► Anam API   (short-lived session token)
 ├─ WebRTC video/audio  ◄──────────────────  Anam persona
 └─ POST /chat-stream ────────► Express ──► OpenAI (gpt-4o-mini, streamed)
```

| Endpoint | Purpose |
|---|---|
| `POST /api/session-token` | Exchanges the server-side Anam key for a session token |
| `POST /chat` | One-shot chat completion, returns `{ reply }` |
| `POST /chat-stream` | Streamed chat completion, one JSON object per line |

## Tech stack
Node.js · Express · OpenAI API · Anam JS SDK · WebRTC · HTML/JavaScript

## Run locally
```bash
npm install
cp .env.example .env      # add OPENAI_API_KEY and ANAM_API_KEY
npm start                 # http://localhost:3000
```
Open the page, click **Start Chat**, and allow microphone access.

## Roadmap
- [ ] Ground answers in my own documents in `data/` (résumé, projects, FAQ) with retrieval (RAG)
- [ ] Rate limiting on the token endpoint
