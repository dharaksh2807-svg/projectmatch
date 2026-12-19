<div align="center">

# ProjectMatch

**Multi-factor teammate matchmaking, dual-stream hackathon discovery, and collaborative team formation for student builders.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-projectmatch--phi.vercel.app-6366F1?style=for-the-badge&logo=vercel&logoColor=white)](https://projectmatch-phi.vercel.app/)
[![Next.js](https://img.shields.io/badge/Next.js_16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Prisma](https://img.shields.io/badge/Prisma_7-2D3748?style=for-the-badge&logo=prisma&logoColor=white)](https://www.prisma.io/)

[Live Demo](https://projectmatch-phi.vercel.app/) · [Matching Engine](src/lib/matching.ts) · [Hackathon Engine](src/lib/hackathons/engine.ts) · [Author Portfolio](https://dharaksh-kataria-site.vercel.app/)

</div>

---

## What ProjectMatch Does

Hackathon and student project teams usually form around friend circles instead of complementary skills — leading to duplicated roles, mismatched schedules, and abandoned builds. **ProjectMatch** fixes that with one workspace:

- **Explainable Teammate Matchmaking** — Scores every candidate–role pair on a normalized `0–1` scale using a weighted formula across skills, availability, interests, experience, and peer reputation, paired with a team **skill-gap analyzer**.
- **Dual-Stream Hackathon Discovery** — Unifies automated national feeds (Hack Club, Kaggle, SIH) with campus/community-submitted hackathons (university clubs, local colleges), with deduplication, ranking, and automatic deadline cleanup.
- **Proof-of-Work Profiles** — Connects developer profiles (GitHub, LeetCode, Codeforces, Kaggle, Stack Overflow, Dev.to), previous projects, Drive links (PDF/PPT), and resume links alongside peer reviews and reputation.
- **End-to-End Team Workflow** — Shareable team invitation links with transactional acceptance, mutual availability/schedule overlap, direct in-app chat, saved searches/filter presets, and email notifications via Resend.
- **BYOK Multi-Model AI Studio & PromptBattle** — Bring-Your-Own-Key support for Google Gemini, Anthropic Claude, and OpenAI with `sessionStorage` state, graceful `401`/`429`/CORS handling, and a head-to-head PromptBattle voting arena.

---

## Matching a Teammate — How It Works

```mermaid
flowchart LR
    A["Candidate Profile<br/>Skills · Hours · Interests · Proofs"] --> C["Compatibility Engine<br/>src/lib/matching.ts"]
    B["Open Project Role<br/>Required Skills · Commitment · Level"] --> C
    C --> D["Weighted Score (0–100%)<br/>40% Skill · 20% Availability<br/>15% Interest · 15% Experience<br/>10% Reputation"]
    D --> E["Ranked Matches + Skill-Gap View"]
    E --> F["Invite Link or Direct Chat"]
```

### Scoring Formula

Every candidate–role match is computed deterministically in [`src/lib/matching.ts`](src/lib/matching.ts):

```text
Score = 0.40 × SkillOverlap
      + 0.20 × AvailabilityFit
      + 0.15 × InterestAlignment
      + 0.15 × ExperienceFit
      + 0.10 × ReputationScore
```

| Signal | Weight | What it measures |
| :--- | :---: | :--- |
| **Skill Overlap** | `40%` | Required-skill coverage plus a capped bonus (`≤ 0.1`) for extra relevant skills |
| **Availability Fit** | `20%` | Alignment between weekly hours (`2–5` to `Full-time`) and project duration |
| **Interest Alignment** | `15%` | Domain and problem-space overlap |
| **Experience Fit** | `15%` | Experience rank proximity (supports `Any` for open roles) |
| **Reputation Score** | `10%` | Peer-evaluated collaboration feedback and endorsements |

> **Try it live:** Open [projectmatch-phi.vercel.app](https://projectmatch-phi.vercel.app/), sign in, set your skills and weekly availability, and browse ranked roles on `/discover`. *(Tip: capture a short GIF or screenshot of a match card on `/discover` and embed it here as `docs/match-demo.gif`.)*

---

## What I Personally Built

I designed, architected, and shipped ProjectMatch solo as a full-stack B.Tech CSE project at SRM Institute of Science and Technology (80+ commits on `main`):

- **Compatibility Scoring & Skill-Gap Analyzer** — Weighted matching engine ([`src/lib/matching.ts`](src/lib/matching.ts)), NaN/edge-case hardening, role-spot clamping, and team skill-gap analysis ([`src/lib/gap-analyzer.ts`](src/lib/gap-analyzer.ts)).
- **Dual-Stream Hackathon Ingestion & Ranking** — Multi-source adapter engine ([`src/lib/hackathons/engine.ts`](src/lib/hackathons/engine.ts)), compound deduplication, campus vs. national streams, ranking scores, and scheduled deadline lifecycle cleanup.
- **Discovery & Filtering UX** — Database-driven dynamic tech stack filters, ANY/ALL matching, URL-persisted queries, saved searches, and filter presets.
- **Collaboration & Trust Layer** — Transactional shareable team invite links ([`src/lib/invitations.ts`](src/lib/invitations.ts)), mutual timezone/schedule overlap ([`src/lib/scheduling/`](src/lib/scheduling)), peer reputation & review system ([`src/lib/reputation/`](src/lib/reputation)), and direct messaging.
- **BYOK AI Workspace** — Multi-provider AI integration for Gemini, Claude, and OpenAI ([`src/lib/ai/`](src/lib/ai)) with zero-leakage key handling and PromptBattle benchmarking.
- **Full-Stack Platform & UI System** — Next.js 16 App Router, React 19, Prisma 7 + PostgreSQL, NextAuth, Tiptap rich-text editor, Tailwind CSS v4 with light/dark mode, and responsive mobile overhaul.
- **Verification** — Unit test suites with Vitest and end-to-end flows with Playwright.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | Next.js 16 (App Router), React 19, TypeScript 5, Tailwind CSS v4, Zustand, React Hook Form, Zod, Tiptap |
| **Backend & Data** | Next.js API Routes, Prisma ORM 7, PostgreSQL (`pg`), Upstash Redis & Ratelimit |
| **Auth & Comms** | NextAuth.js, Resend + React Email |
| **AI Integrations** | Google Gemini (`@google/generative-ai`), Anthropic Claude (`@anthropic-ai/sdk`), OpenAI (`openai`) |
| **Testing & Hosting** | Vitest, Playwright, Vercel (with daily cron sync) |

---

## Project Structure

```text
src/
├── app/                 # Next.js App Router pages & REST API routes
│   ├── (auth)/          # Sign-in flow
│   ├── (dashboard)/     # Discover, Hackathons, Projects, Messages, PromptBattles, Profile
│   ├── invite/[token]/  # Shareable team invitation acceptance
│   └── api/             # Matches, projects, hackathons, chat, invitations, reviews, AI
├── components/          # UI primitives, cards, modals, navigation
├── hooks/               # React hooks for matches, hackathons, applicants, chat
├── lib/
│   ├── matching.ts      # Weighted teammate compatibility engine
│   ├── gap-analyzer.ts  # Team skill-gap analysis
│   ├── hackathons/      # Multi-source adapters, ranking, lifecycle cleanup
│   ├── integrations/    # GitHub, LeetCode, Codeforces, Kaggle, SO, Dev.to
│   ├── scheduling/      # Timezone & mutual availability overlap
│   ├── reputation/      # Contributor reputation & peer reviews
│   ├── invitations.ts   # Shareable team invite tokens
│   └── ai/              # Gemini, Claude, OpenAI providers
prisma/                  # Schema, migrations, and dual-stream seed scripts
e2e/                     # Playwright end-to-end tests
```

---

## Local Setup

```bash
git clone https://github.com/dharaksh2807-svg/projectmatch.git
cd projectmatch
npm install
```

Configure your environment variables (PostgreSQL `DATABASE_URL`, `NEXTAUTH_SECRET`, `NEXTAUTH_URL`, and optional OAuth/Redis/Resend keys), then:

```bash
npx prisma migrate dev
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Scripts

```bash
npm run dev        # Start local dev server
npm run build      # Generate Prisma client & build Next.js app
npm run lint       # Run ESLint
npm test           # Run Vitest unit tests
npm run test:e2e   # Run Playwright end-to-end tests
```

---

## Author

**Dharaksh Kataria** — B.Tech CSE, SRM Institute of Science and Technology

- Portfolio: [dharaksh-kataria-site.vercel.app](https://dharaksh-kataria-site.vercel.app/)
- GitHub: [@dharaksh2807-svg](https://github.com/dharaksh2807-svg)
- Email: [dharaksh2807@gmail.com](mailto:dharaksh2807@gmail.com)
