# REVIA — Full-Duplex Voice Intelligence System

REVIA is a realtime voice assistant built for interruptible conversations. When a user speaks mid-response or redirects a request while asynchronous work is still running, REVIA invalidates the previous task's fence token so late results cannot alter conversation state or queue stale speech.

![REVIA Landing Page](docs/screenshots/landing.png)

![REVIA Voice Workspace](docs/screenshots/workspace.png)

## Why Task Authority Matters

In a turn-based chat loop, one request finishes before the next begins. In full-duplex voice interaction, a user can interrupt while the assistant is speaking or waiting on background work. Even when an in-flight call cannot be physically cancelled, REVIA treats interruption as an authority transition:

- Every utterance creates a task with a `task_id`, `fence_token`, and lifecycle state (`CREATED` -> `ACTIVE` -> `TOOL_RUNNING` -> `GENERATING` -> `SPEAKING` -> `COMPLETED`, or terminal `CANCELLED` / `OBSOLETE` / `FAILED`).
- New user speech invalidates the previous task and advances a new authoritative task.
- Any delayed tool result or drafted LLM output carrying an obsolete `fence_token` is rejected before it can commit assistant history or queue Rime audio.
- Valid user turns remain in session context in input order, so follow-up refinements keep prior context without letting stale assistant replies leak through.

## Architecture

```text
Browser (React + TypeScript + Three.js + livekit-client)
   │
   ├── GET /token?room=<room>&identity=<user> ──▶ token_server.py (FastAPI :7880)
   │                                                  └─ issues short-lived LiveKit JWT
   │                                                  └─ dispatches revia-stt worker
   ▼
LiveKit WebRTC Room
   │
   ▼
REVIA Agent (backend/voice_io/agent.py)
   ├── Deepgram STT (backend/voice_io/stt_deepgram.py)
   ├── TaskManager + Fencing (backend/state/)
   ├── AgentBrain via AsyncGroq (backend/orchestration/agent_brain.py)
   │      └── optional delayed_demo_work (StubToolClient)
   ├── Fence validation before commit & before Rime queueing
   └── Rime TTS (backend/rime/tts_rime.py, events.py) ──▶ LiveKit audio playback
```

The browser connects to the same LiveKit room as the worker, renders task/speech events published over the LiveKit data channel, and never holds provider secrets.

## Voice Identity & Rime Configuration

`backend/rime/tts_rime.py` configures Rime over WebSocket (`wss://users-ws.rime.ai/ws3`) with PCM output:

| Setting | Default | Concierge Preset |
|---|---|---|
| Model | `coda` | `mistv2` |
| Speaker | `lyra` | `cove` |
| Sample rate | `16000` Hz (studio) / `8000` Hz (telephony) | `16000` Hz / `8000` Hz |
| Languages | `eng`, `spa`, `fra`, `ger`, `hin`, `auto` | `eng`, `spa`, `fra`, `ger`, `hin`, `auto` |

Runtime persona, language, speaking rate (`speed_alpha`), and telephony mode updates are sent from the workspace UI over the LiveKit data channel (`config.update`) and acknowledged via `config.applied`.

## Repository Structure

```text
Revia_/
├── backend/
│   ├── evaluation/
│   │   ├── evidence_generator.py
│   │   ├── metrics.py
│   │   ├── scenarios.py
│   │   ├── test_backend_e2e.py
│   │   └── test_voice_identity.py
│   ├── orchestration/
│   │   ├── agent_brain.py
│   │   ├── stub_task_client.py
│   │   ├── stub_tool_client.py
│   │   ├── stub_voice_client.py
│   │   └── tool_contract.py
│   ├── rime/
│   │   ├── events.py
│   │   └── tts_rime.py
│   ├── state/
│   │   ├── fencing.py
│   │   ├── interruption.py
│   │   ├── task.py
│   │   ├── task_manager.py
│   │   ├── timeline.py
│   │   └── test_*.py
│   ├── tools/
│   │   └── stub_task_client.py
│   └── voice_io/
│       ├── agent.py
│       ├── rime_voice_client.py
│       └── stt_deepgram.py
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── VoiceCore/
│   │   │   ├── AmbientWaveform.tsx
│   │   │   ├── DossierHeader.tsx
│   │   │   ├── LandingPage.tsx
│   │   │   ├── MicInstrument.tsx
│   │   │   ├── RequestAuthority.tsx
│   │   │   ├── RequestLineage.tsx
│   │   │   ├── VoiceIdentityControls.tsx
│   │   │   └── VoiceWorkspace.tsx
│   │   ├── hooks/
│   │   ├── state/
│   │   │   ├── livekitSession.ts
│   │   │   ├── workspaceState.tsx
│   │   │   └── workspaceTypes.ts
│   │   ├── utils/
│   │   │   ├── exportTranscriptPdf.ts
│   │   │   └── theme.ts
│   │   ├── App.tsx
│   │   └── main.tsx
│   ├── index.html
│   ├── package.json
│   └── vite.config.ts
├── docs/screenshots/
├── token_server.py
├── run_real_scenario.py
├── requirements.txt
├── .env.example
├── CONTRACTS.md
├── FLOW_README.md
├── MASTER_README.md
├── PROGRESS.md
└── RIME_EVIDENCE.md
```

## Prerequisites

- Python `3.10+`
- Node.js `18+` and `npm`
- LiveKit project URL, API key, and API secret
- Deepgram API key, Rime API key, and Groq API key

## Environment Configuration

Copy `.env.example` to `.env` in the repository root and fill in server-side credentials:

```env
LIVEKIT_URL=wss://your-livekit-instance
LIVEKIT_API_KEY=your_livekit_api_key_here
LIVEKIT_API_SECRET=your_livekit_api_secret_here
DEEPGRAM_API_KEY=your_deepgram_api_key_here
RIME_API_KEY=your_rime_api_key_here
GROQ_API_KEY=your_groq_api_key_here
GROQ_MODEL=openai/gpt-oss-20b
```

`token_server.py` also reads an optional `LIVEKIT_DEFAULT_ROOM` (defaults to `revia-room`).

For the frontend, only non-secret variables belong in `frontend/.env`:

```env
VITE_TOKEN_SERVER_URL=http://localhost:7880
VITE_LIVEKIT_ROOM=revia-room
```

Keep `LIVEKIT_API_SECRET`, `DEEPGRAM_API_KEY`, `RIME_API_KEY`, and `GROQ_API_KEY` out of `VITE_*` variables and frontend bundles.

## Quick Start

### 1. Clone and install backend dependencies

```bash
git clone https://github.com/moksh-09/Revia_.git
cd Revia_
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt fastapi uvicorn
```

`requirements.txt` covers the agent and evaluation dependencies, while `fastapi` and `uvicorn` are required for `token_server.py`.

### 2. Start the token server

```bash
uvicorn token_server:app --port 7880 --reload
```

Verify health:

```bash
curl http://localhost:7880/health
```

### 3. Start the LiveKit voice agent

In a second terminal (with `.venv` activated and `.env` populated):

```bash
python3 backend/voice_io/agent.py dev
```

For production worker mode, use `python3 backend/voice_io/agent.py start`.

### 4. Start the frontend

In a third terminal:

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`. Landing view sits at `/` and the voice workspace sits at `/workspace`.

## Testing and Build

Run the offline state-machine, task-manager, timeline, and fencing tests (no API keys required):

```bash
python3 -m pytest backend/state -v
```

Run the full test suite (requires `GROQ_API_KEY` and `RIME_API_KEY` in `.env` for `AgentBrain` and Rime tests):

```bash
python3 -m pytest -v
```

Run the headless LLM scenario check (requires `GROQ_API_KEY` in `.env`):

```bash
python3 run_real_scenario.py
```

Build the frontend production bundle:

```bash
cd frontend
npm install
npm run build
```

## Additional Documentation

- `CONTRACTS.md` — Event schemas and module boundaries
- `FLOW_README.md` — Turn, interruption, and fencing walkthrough
- `MASTER_README.md` — Full architecture notes
- `RIME_EVIDENCE.md` — Rime voice verification notes
