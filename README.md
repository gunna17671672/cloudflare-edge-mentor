# Cloudflare Edge Mentor

Cloudflare Edge Mentor is a chat-based AI agent built on the Cloudflare platform for my Cloudflare Software Engineer Internship (Summer 2026) application.

It runs fully on Cloudflare:

- **Agents SDK + Durable Objects** for a stateful chat agent (`Chat` DO)
- **Workers AI** (Meta Llama 3 8B Instruct) as the LLM
- **Workers** as the runtime
- **React + Vite** front end with streaming chat

The agent acts as a “Cloudflare Edge Mentor” that explains concepts like Workers, Durable Objects, Workers AI, security, performance at the edge, and how to design systems on Cloudflare’s network.

## Features

- Real-time chat UI built with React
- Stateful agent using the Cloudflare Agents SDK and a `Chat` Durable Object
- LLM calls through **Workers AI** (`@cf/meta/llama-3-8b-instruct`)
- Basic workflow/coordination via the built-in `schedule` tool
- Dark/light themes and persistent history
- Runs locally with `npm start`, deployable with Wrangler

## Tech Stack

- Cloudflare Workers
- Cloudflare Agents SDK
- Durable Objects
- Workers AI
- TypeScript
- React + Vite
- Wrangler

## Run locally

```bash
npm install
npm start
```
