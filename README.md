# 📬 InboxAgent

> An agentic AI that monitors your Gmail inbox, extracts critical deadlines using an LLM, and triggers WhatsApp messages (1 hour before) and phone calls (10 minutes before).

---

## 🗂️ Project Structure

```
AI_Agent/
├── src/
│   ├── config.ts               # Env var loader & validator
│   ├── index.ts                # Application entry point
│   ├── server.ts               # Express server (OAuth, webhook, TwiML)
│   ├── oauth-setup.ts          # One-time OAuth setup script
│   ├── ingestion/
│   │   ├── gmail-client.ts     # Gmail API + OAuth2 wrapper
│   │   ├── email-parser.ts     # HTML stripping + metadata extraction
│   │   └── poller.ts           # Cron job + pipeline orchestrator
│   ├── extraction/             # Phase 2: LLM + deduplication
│   ├── scheduling/             # Phase 3: BullMQ + Redis
│   ├── actions/                # Phase 4: WhatsApp + Voice
│   ├── db/                     # Phase 2: PostgreSQL client + migrations
│   └── utils/
│       └── logger.ts           # Colour-coded console logger
├── .env                        # Your secrets (never commit)
├── .env.example                # Template — commit this
├── .gitignore
├── package.json
└── tsconfig.json
```

---

## 🚀 Quick Start (Phase 1)

### Prerequisites
- Node.js 20+
- A Google Cloud project with **Gmail API enabled**
- OAuth 2.0 credentials (Desktop app type)

### 1. Install dependencies
```bash
npm install
```

### 2. Configure environment
```bash
# Copy the template
copy .env.example .env
```

Open `.env` and fill in:
- `GOOGLE_CLIENT_ID`
- `GOOGLE_CLIENT_SECRET`

### 3. Authorize Gmail (one-time)
```bash
npm run oauth:setup
```

This opens a URL in your browser. Authorize access, paste the code back into the terminal.
Copy the printed `GOOGLE_REFRESH_TOKEN` into your `.env`.

### 4. Run the app
```bash
npm run dev
```

The poller starts immediately and checks for new emails every 5 minutes.
Watch your terminal — each unread email prints its subject, sender, and body preview.

---

## 📋 Available Scripts

| Script | Description |
|---|---|
| `npm run dev` | Start with auto-reload (development) |
| `npm run build` | Compile TypeScript to `dist/` |
| `npm start` | Run compiled production build |
| `npm run oauth:setup` | Interactive Gmail authorization (run once) |
| `npm run type-check` | TypeScript type-check without compiling |
| `npm run smoke` | Offline test suite (no network, DB or Redis) |
| `npm run gmail:dryrun` | Show what the agent *would* schedule — sends and writes nothing |

### Verifying before you trust it

```bash
npm run gmail:dryrun                                  # last 2 days
npm run gmail:dryrun -- --limit 100 --query "newer_than:7d"
npm run gmail:dryrun -- --skip-llm                    # pre-filter only, no Gemini calls
```

The dry run prints every message, whether it was filtered, the extracted deadline in your local
timezone, and the exact reminder times — then exits without sending, scheduling, or touching
`state.json`. Read that table against your real inbox before running the agent for real.

### Ingestion model

The poller does **not** use `is:unread`. Read state belongs to you — opening a mail on your phone must
not hide it from the agent. Instead it queries `GMAIL_SEARCH_QUERY` (default `newer_than:2d`) and skips
anything at or below the `internalDate` watermark stored in `state.json`, which survives restarts with no
external service. Set `ALLOWLIST_SENDERS` to the domains whose mail must never be filtered as
promotional, and `USER_TIMEZONE` so relative dates resolve against your clock rather than the host's.

---

## 🗺️ Build Phases

| Phase | Status | Description |
|---|---|---|
| **1** | ✅ Complete | Gmail ingestion, cron polling, HTML parsing |
| **2** | 🔜 Next | LLM extraction (Gemini), PostgreSQL deduplication |
| **3** | ⬜ Planned | BullMQ + Redis delayed job scheduling |
| **4** | ⬜ Planned | WhatsApp template messages + Twilio voice calls |
| **5** | ⬜ Planned | Pub/Sub webhooks, hardening, interactive voice |

---

## 🔐 Google Cloud Setup Guide

1. Go to [console.cloud.google.com](https://console.cloud.google.com)
2. Create a new project → Enable **Gmail API**
3. Go to **APIs & Services → Credentials → Create Credentials → OAuth client ID**
4. Application type: **Desktop app**
5. Download the JSON → copy `client_id` and `client_secret` into `.env`
6. Add your Gmail address to **Test users** (under OAuth consent screen)
