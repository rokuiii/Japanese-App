# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Artifacts

- `japanese-learn` (`/`) — Mobile-friendly Duolingo-style Japanese language learning app branded **Nihongo Noir**. **138 lessons / 1,883 vocabulary words** organized as Beginner → Intermediate → Advanced (10 modules across 3 levels), parsed from the Japanese CORE 2000 source PDF.
  - **Screens (wouter routes)**: `/` Home (XP/streak dashboard, "continue learning"), `/learn[/:level]` Curriculum, `/module/:id`, `/lesson/:id`, `/quiz/:id`, `/match/:id`, `/review`, `/profile`. Bottom tab nav.
  - **Study tools**: word list (with star), flashcards (bidirectional JP↔EN flip), MCQ quiz (10 Q each, mix of meaning + japanese + fill-in-blank), tap-to-pair Match game, Review deck (learned/starred/all).
  - **Progress**: localStorage-backed XP, levels (100 XP each), daily streak, completed lessons, best quiz scores, starred vocab, achievements. See `src/hooks/useProgress.tsx`.
  - **Visual theme**: single dark "sumi-e + kintsugi" palette — black `#0a0e14` background + crimson `#c4283a` primary + gold `#e8a93a` accent. Tokens in `src/index.css` (`@theme inline`); utilities `.bg-noir`, `.bg-noir-card`, `.bg-crimson-noir`, `.text-shimmer`, `.shadow-gold`, `.shadow-crimson`, `.border-gold-soft`, `.ring-hairline`. Primary CTAs use the gold gradient `from-amber-400 to-amber-600 text-zinc-900`.
  - **PWA / offline**: built via `vite-plugin-pwa` (workbox `generateSW`). Manifest declares standalone display, theme/background `#0a0e14`, dark `日` icon (192/512 PNG + maskable). Service worker precaches all JS/CSS/HTML/icons (~1.5 MB) and caches Google Fonts at runtime. SW registration in `src/pwa.ts`, called from `main.tsx` (production-only). All vocabulary ships in the JS bundle, so the entire app — every lesson, quiz, match game — works offline after first load.
  - **Installable / APK**: the deployed site is an installable PWA on Android (Chrome → "Install app") and iOS (Safari → "Add to Home Screen"). To wrap as a real APK: paste the deployed URL into [pwabuilder.com](https://pwabuilder.com) and download a signed Android Trusted Web Activity, or use `bubblewrap init --manifest=https://your-app/manifest.webmanifest` from the CLI.
  - **Data pipeline**: `scripts/src/parsePdfs.ts` parses raw text from `pdftotext -layout` into `src/data/raw-vocabulary.json`; `src/data/lessons.ts` builds the curriculum (modules → lessons → vocab items) from JSON.
  - Frontend-only; no backend.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5 (unused in current artifact)
- **Database**: PostgreSQL + Drizzle ORM (unused in current artifact)
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/japanese-learn run dev` — run the language learning app

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.
