# LandMate — Ghana Lands Commission AI Citizen Guide

An AI-powered web app that helps Ghanaian citizens understand land documents, detect fraud risks, navigate GLC processes, and fill official forms — powered by Claude AI.

---

## Prerequisites

Before running locally, make sure you have the following installed:

- **Node.js** v20 or newer — https://nodejs.org
- **pnpm** v9 or newer — install with `npm install -g pnpm`
- **PostgreSQL** — https://www.postgresql.org/download (or use a free hosted DB like [Neon](https://neon.tech) or [Supabase](https://supabase.com))

---

## 1. Clone the Repository

```bash
git clone <your-repo-url>
cd <repo-folder>
```

---

## 2. Set Up Environment Variables

Create a `.env` file in the root of the project with the following variables:

```env
# PostgreSQL connection string
DATABASE_URL=postgresql://username:password@localhost:5432/landmate

# Anthropic AI — get your API key from https://console.anthropic.com
# Use the real Anthropic API base URL when running locally
AI_INTEGRATIONS_ANTHROPIC_API_KEY=sk-ant-your-key-here
AI_INTEGRATIONS_ANTHROPIC_BASE_URL=https://api.anthropic.com

# Required by the auth system (can be any string when running locally)
REPL_ID=local-dev
```

> **Note:** The `AI_INTEGRATIONS_ANTHROPIC_BASE_URL` points to Replit's managed proxy when running on Replit. Locally, set it to `https://api.anthropic.com` and provide your own Anthropic API key.

---

## 3. Install Dependencies

From the root of the project, run:

```bash
pnpm install
```

---

## 4. Set Up the Database

Push the schema to your PostgreSQL database:

```bash
pnpm --filter @workspace/db run push
```

This creates the required `sessions` and `users` tables.

---

## 5. Run the App

You need to run **two terminals** — one for the backend API and one for the frontend.

**Terminal 1 — Backend API Server (port 8080):**
```bash
pnpm --filter @workspace/api-server run dev
```

**Terminal 2 — Frontend (port 5173 by default):**
```bash
pnpm --filter @workspace/landmate run dev
```

Then open your browser at: **http://localhost:5173**

---

## Features That Work Locally

| Feature | Works Locally? | Notes |
|---|---|---|
| Document upload & text extraction | Yes | |
| AI document analysis (Explain / Red Flags) | Yes | Requires Anthropic API key |
| GLC process guidance | Yes | Requires Anthropic API key |
| Form-filling assistance | Yes | Requires Anthropic API key |
| Multi-turn chat Q&A | Yes | Requires Anthropic API key |
| Voice input (microphone) | Yes | Chrome / Edge only |
| Login / Logout | No | Uses Replit's OAuth provider |

> The app works fully without login. Authentication is optional.

---

## Project Structure

```
├── artifacts/
│   ├── landmate/        # React + Vite frontend
│   └── api-server/      # Express API backend
├── lib/
│   ├── api-spec/        # OpenAPI spec + codegen config
│   ├── api-client-react/# Generated React Query hooks
│   ├── api-zod/         # Generated Zod validators
│   ├── db/              # Drizzle ORM schema + DB connection
│   └── replit-auth-web/ # Browser auth hook
└── pnpm-workspace.yaml
```

---

## Regenerating API Types (Optional)

If you change the OpenAPI spec in `lib/api-spec/openapi.yaml`, regenerate the client types with:

```bash
pnpm --filter @workspace/api-spec run codegen
```
