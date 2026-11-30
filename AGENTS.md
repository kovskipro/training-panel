# AGENTS.md

## Commands
- Dev: `npm run dev`
- Build / Typecheck: `npm run build`
- Lint: `npm run lint`

## Architecture & Stack
- Next.js 14 (App Router), React 18, TypeScript strict, Tailwind CSS.
- Styling / UI: Custom components in `app/components/`, shared primitives in `app/components/ui/`.
- Data Source: Static data defined entirely in `app/data.ts`.
- Icons: `lucide-react`. Animations: `framer-motion` / `motion`.

## Conventions
- User-facing text / copy is in **Polish** (fitness training plan app).
- Code, variables, comments, commit messages in **English**.
- Keep components modular under `app/components/` and data isolated in `app/data.ts`.
