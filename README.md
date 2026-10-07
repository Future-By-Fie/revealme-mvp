# RevealMe — A New Way to Connect

> Meet before you reveal.

RevealMe is a social/dating concept where profile photos start visually obscured and become clearer as two people interact. Connection first, appearance second.

**Status: MVP prototype running in demo mode.** All other people are fictional with generated photos.

## Current MVP scope
- Landing page with concept explainer
- Onboarding (name, 18+ age check, optional identity/preference, bio, photo upload, privacy note)
- Discover: blurred demo profiles with Pass / Connect
- Reveal Session: answer prompts together; each answer moves reveal 0 → 25 → 50 → 75 → 100
- Mutual connection state → Messages (simple chat, simulated replies)
- Profile: edit, privacy toggles, blocked list, reports, reset demo
- Report / Block / End session throughout

Not included (by design): payments, AI matching, video, push notifications, real auth.

## Architecture
- TanStack Start (React 19 + TypeScript), Tailwind v4, Vite
- `src/lib/reveal.ts` — reveal engine (stages, blur mapping, mutual rule). Swap for a rules engine later.
- `src/lib/demo-data.ts` — fictional profiles, prompts, seeded connection & messages. Demo only.
- `src/lib/store.tsx` — demo-mode state persisted to `localStorage`. Shape mirrors the planned DB tables.
- `docs/schema.sql` — planned data model (profiles, connections, reveal_sessions, interactions, messages, reports, blocks).
- `src/routes/` — one file per screen; `src/components/` — shared UI.

## Setup
```
bun install
bun run dev
```

## Moving to a real backend
1. Enable a database + email/password auth.
2. Apply `docs/schema.sql` with GRANTs and RLS.
3. Replace `useStore` calls with server functions, keeping screen components unchanged.
4. Serve **server-side blurred** image variants per reveal level.

## Known limitations
- **The blur is not secure.** The full image is sent to the browser and blurred with CSS. Do not use with real photos.
- Data lives in one browser; no accounts, no real other users.
- Demo replies and "connects back" behaviour are simulated.
- Reports are stored locally and not reviewed.
