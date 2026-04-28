# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.

## Artifacts

### `big-impact` (web)
The Big Impact Organization (TBIO) — brutalist marketing site for an early-stage youth empowerment non-profit. React + Vite + Tailwind v4 + wouter routing + framer-motion.

- **Routes**: `/` (home), `/projects/:slug` (initiative detail), `/register/:slug` (event interest registration)
- **Sections (Home)**: Header, Hero, Marquee, Pillars, About, Projects, Stories, Events, Sponsors (dual-direction infinite scroll), Partnerships, JoinMovement, Contact, Footer
- **Nav**: exactly four items — About Us, Projects & Initiatives, Partnerships, Contact. Cross-route hash navigation handled via `src/lib/nav.ts` (`navigateToSection`) so anchor links work from any page. Every section has `scroll-mt-32` to clear the fixed header.
- **Content**: founding-year placeholder copy throughout (programs, sponsors, events, stats) — this is a brand-new org, not an established one.
- **Design rules**: NO border-radius, NO emojis, hard offset shadows only (`shadow-[6px_6px_0_0_#000]`), cream/black/red/lime/pink palette, Anton + Space Grotesk fonts, all primary CTA buttons span full width.
