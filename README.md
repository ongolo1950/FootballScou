# FootballScout Global

A multi-role football scouting and transfer marketplace that connects **Players, Agents, Clubs, Scouts, and Admins** in one platform.

> ⚠️ **Status: Work in progress.** This project is being built frontend-first, one screen at a time. Backend, authentication, and payments are planned but not yet complete.

## What it does

FootballScout Global lets football talent and the people who scout them find each other:

- **Players** — create a profile, upload photos/videos, add stats, and get discovered.
- **Agents** — manage and represent player profiles.
- **Clubs** — search the transfer marketplace and filter players by position, age, stats, etc.
- **Scouts** — browse the Scouting Center, save reports, and contact players.
- **Admins** — moderate users, verify profiles, and manage the platform.

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | Next.js (React) + TypeScript + Tailwind CSS |
| Backend | Node.js (NestJS) — planned |
| Database | PostgreSQL (via Prisma or Supabase) — planned |
| Auth & Storage | Supabase (free tier) — planned |
| Real-time chat | Socket.io — planned |
| Media | Cloudinary / Supabase Storage — planned |

## Roadmap (MVP phases)

- [ ] **Phase 1** — Player signup, profile, stats, dashboard
- [ ] **Phase 2** — Club & Scout search / transfer marketplace
- [ ] **Phase 3** — Transfer requests + real-time messaging
- [ ] **Phase 4** — Admin panel, verification, subscriptions/payments

## How it's being built

This is a solo, AI-assisted build with **no budget**. The approach is:

1. Convert the UI designs into React/Tailwind components **one screenshot at a time**.
2. Use free tools (Trae, free AI coding agents, Supabase free tier).
3. Get each page working visually before touching the backend.
4. Learn to read and debug the generated code along the way.

## Getting started (local)

```bash
# clone
git clone https://github.com/<your-username>/footballscout-global.git
cd footballscout-global

# install
npm install

# run
npm run dev
