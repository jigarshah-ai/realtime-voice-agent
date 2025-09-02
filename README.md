# Realtime Voice Agent (OpenAI Realtime + Agents SDK)

A production-style, voice‑first agent built with Next.js and the OpenAI Realtime API. It showcases multi‑agent orchestration using the OpenAI Agents SDK, low‑latency audio over WebRTC, and practical patterns like supervisor handoffs and domain‑specific tools.

Highlights:
- Realtime voice with WebRTC (mic → ASR → TTS)
- Multi‑agent orchestration (handoffs, supervisor pattern)
- Push‑to‑talk and server VAD toggling
- Structured tool calling via Responses API proxy
- Event log + transcript viewer + audio recording
- Clean UI with Tailwind, React 19

## Demo Scenarios
- **chatSupervisor**: A conversational voice agent delegates complex tasks to a text‑based supervisor for tool calls and higher reasoning.
- **customerServiceRetail**: Specialized agents for authentication, returns, sales, with modeled handoffs and an escalation example.
- **simpleHandoff**: Minimal example to understand agent‑to‑agent transfer.

Use the “Scenario” dropdown in the header to switch.

## Tech Stack
- **Framework**: Next.js 15 (App Router, TypeScript)
- **UI**: React 19, Tailwind CSS
- **OpenAI**: Realtime API + JS SDK (`openai`), OpenAI Agents SDK (`@openai/agents`)
- **Realtime**: WebRTC data/audio channels, ephemeral session tokens
- **State**: Lightweight React state with Context providers

## Architecture Overview
- **Client** (`src/app/App.tsx`):
  - Establishes WebRTC to OpenAI Realtime, streams mic audio, receives TTS/audio.
  - Lets users chat via text or voice; supports push‑to‑talk and server‑side VAD.
  - Displays transcript, events, agent switching, and recording download.
- **Agent Configs** (`src/app/agentConfigs/*`):
  - Define scenarios as arrays of `RealtimeAgent` via the Agents SDK.
  - Include guardrails, tools, and explicit handoff paths between agents.
- **API Endpoints**:
  - `GET /api/session`: Requests an ephemeral Realtime session from OpenAI using your `OPENAI_API_KEY`.
  - `POST /api/responses`: Proxies to OpenAI Responses API (supports both free‑text and structured/json_schema parsing).
- **Scenarios Map**:
  - `src/app/agentConfigs/index.ts` maps `simpleHandoff`, `customerServiceRetail`, `chatSupervisor` to arrays of agents and sets the default scenario.

## Getting Started
Prereqs:
- Node 18.18+ (recommended Node 20+)
- An OpenAI API key with Realtime access

Install:
- `npm install`

Env:
- Copy `.env.sample` → `.env`
- Set `OPENAI_API_KEY=...` (no quotes)

Run (dev):
- `npm run dev`
- Open `http://localhost:3000`
- Allow microphone access in your browser
- Use “Scenario” to switch examples; use “Agent” to switch agent within a scenario

Build & start (prod):
- `npm run build`
- `npm start`

## Environment Variables
- `OPENAI_API_KEY`: Your OpenAI key used by server routes to request ephemeral sessions and proxy Responses API calls.

Optional tweaks:
- **Model version**: Edit `src/app/api/session/route.ts` to change the realtime model (default: `gpt-4o-realtime-preview-2025-06-03`). If your account doesn’t have access to that model, use any available realtime‑capable model you do have.
- **Guardrails**: See `src/app/agentConfigs/guardrails.ts` to customize moderation or safety rules for your brand/company.

## Project Structure
- `src/app/page.tsx`: Page entry; wiring Providers and App
- `src/app/App.tsx`: Main UI + connection logic + controls (PTT, codec selector, agent switching, events)
- `src/app/api/session/route.ts`: Ephemeral session creation for Realtime API
- `src/app/api/responses/route.ts`: Responses API proxy endpoint
- `src/app/agentConfigs/*`: Agents and tools for each scenario
- `src/app/components/*`: Transcript, Event logs, Bottom toolbar
- `public/`: Icons, screenshots

## How It Works
1) The client fetches an ephemeral token from `/api/session`.
2) The client creates a WebRTC connection to the Realtime API using that token.
3) Audio is captured from the mic, streamed to OpenAI; the agent receives ASR text and responds with TTS/audio.
4) For complex tasks, the chat agent can hand off to a supervisor agent via tools and event flows (Agents SDK), or switch to other specialized agents.
5) The transcript and event logs are stored client‑side for debugging and demos.

## Screenshots
- See `/public/` for example screenshots. Add your own:
  - UI Home
  - Chat Supervisor Example
  - Customer Service Handoff
  - Events/Transcript Pane

## Deployment
- Vercel/Node hosting friendly. Ensure `OPENAI_API_KEY` is configured on the server.
- Realtime requires secure contexts (HTTPS) and mic permissions. On Vercel, this works out‑of‑the‑box.
- If deploying behind a custom domain, confirm microphone permissions and that the browser can complete WebRTC ICE negotiation.

## Troubleshooting
- 401/403 from `/api/session`: Check `OPENAI_API_KEY` and model availability for your account.
- “Model not found”: Update model in `src/app/api/session/route.ts`.
- No audio: Ensure mic permissions and test in Chrome/Edge. Try toggling codec to `opus` or `pcmu`.
- Connection flapping: Check console logs in Events panel; network or mic device access can affect stability.
- Tool failures: Inspect `/api/responses` logs and adjust tool inputs/outputs or schemas in the agent configs.

## Roadmap Ideas
- Add vector search/tool integration
- Add RAG knowledge base with citations
- Add auth + per‑user session state
- Add a “call‑summary” export and analytics
- Add Playwright tests for UI flows

## License
MIT – see LICENSE.

## Acknowledgments
- OpenAI Realtime API
- OpenAI Agents SDK

## Contact
- Author: Jigar Shah — https://github.com/jigarshah-ai
