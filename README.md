# 🛡 OLX Guard

**Spot online scams on OLX, Facebook Marketplace and PakWheels.**

Paste a listing or a seller's message and get a **SAFE / RISKY / SCAM** verdict, a risk score, the red flags found, and questions to ask the seller before paying. Built around scams that are common in Pakistan.

**Live:** https://old-guard-sooty.vercel.app

## Features

- Email and password accounts
- Tool-using AI agent that gathers evidence before giving a verdict
- Keyword-based fallback when no AI key is set or the AI call fails
- Your 10 most recent checks on the dashboard
- A one-click example listing

## How it works

```
Listing text
   ↓
/api/analyze            requires login, 15 to 5000 characters
   ↓
Agent loop              up to 8 steps, chooses which tools to call
   • scanScamKeywords      known scam phrases and a keyword score
   • estimateMarketPrice   asking price against typical used prices (PKR)
   • checkReportedSeller   phone number against reported numbers
   ↓
Structured verdict      verdict, riskScore, summary, redFlags, questions
   ↓
Saved to the database and shown in history
```

The verdict is produced in a second model call, because Groq does not combine tool calling with structured output in one request.

**Without AI:** the keyword score decides the verdict. 55 or more is SCAM, 25 or more is RISKY, otherwise SAFE.

## Tech stack

Next.js 16 (App Router) · React 19 · TypeScript · Tailwind CSS 4 · Vercel AI SDK with Groq (or Google Gemini) · Auth.js v5 · Prisma · PostgreSQL · Zod

## Run locally

```bash
npm install
```

Create a `.env` file:

| Variable | Required | Purpose |
| --- | --- | --- |
| `DATABASE_URL` | Yes | PostgreSQL connection string, for example from [Neon](https://neon.tech) |
| `AUTH_SECRET` | Yes | Session signing secret (`openssl rand -base64 32`) |
| `GROQ_API_KEY` | No | Enables the agent through [Groq](https://console.groq.com) |
| `GROQ_MODEL` | No | Defaults to `openai/gpt-oss-20b` |
| `GOOGLE_GENERATIVE_AI_API_KEY` | No | Used if no Groq key is set |
| `GEMINI_MODEL` | No | Defaults to `gemini-2.0-flash` |

```bash
npm run db:push        # create the tables
node scripts/seed.mjs  # optional: sample reported numbers
npm run dev            # http://localhost:3000
```

If `seed.mjs` cannot find `DATABASE_URL`, run it as `node --env-file=.env scripts/seed.mjs`.

## Deploy

Import the repository into [Vercel](https://vercel.com), add the variables above, and deploy.

## Project structure

| Path | Contents |
| --- | --- |
| `app/` | Landing, login, signup and dashboard pages |
| `app/api/` | `analyze`, `signup` and Auth.js routes |
| `components/` | `Analyzer`, `Navbar`, `SignOutButton` |
| `lib/agent.ts` | The agent and its three tools |
| `lib/analyze.ts` | Model selection, keyword rules, fallback |
| `prisma/schema.prisma` | `User`, `Analysis`, `ReportedNumber` |
| `scripts/seed.mjs` | Sample reported numbers |
| `auth.ts` | Auth.js configuration |

## Limitations

- Market prices come from a small hand-written table, not live data.
- The reported-numbers list holds sample data; there is no way to report a number from the app.
- Keyword rules are mostly English and Roman Urdu.

OLX Guard gives guidance, not a guarantee. Meet in person, inspect the item, and pay only after you receive it.
