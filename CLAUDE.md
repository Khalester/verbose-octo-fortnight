# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
pnpm dev          # Start dev server on port 3000
pnpm build        # Production build
pnpm test         # Run tests (vitest run)
pnpm preview      # Preview production build
```

No separate lint command is configured. TypeScript strict mode is enforced via `tsconfig.json` (`strict: true`, `noUnusedLocals`, `noUnusedParameters`).

Vitest uses the default config from `vite.config.ts` (no separate vitest config file). No tests exist yet.

## Architecture

This is a **TanStack Start** (SSR React framework) app built with Vite, using Nitro as the server engine.

### Stack

- **Framework**: TanStack Start + TanStack Router (file-based routing)
- **Styling**: Tailwind CSS v4 with `@tailwindcss/vite` plugin, `@tailwindcss/typography`
- **Server**: Nitro (via `nitro/vite` plugin)
- **Package manager**: pnpm

### Path aliases

- `#/*` and `@/*` both resolve to `./src/*` (configured in both `tsconfig.json` and `package.json` imports)

### Key files

- `vite.config.ts` — Plugin chain: devtools → nitro → tsconfigPaths → tailwindcss → tanstackStart → viteReact
- `src/router.tsx` — Router factory using auto-generated `routeTree.gen` (do not edit `routeTree.gen` manually)
- `src/routes/__root.tsx` — Root layout with Header, Footer, theme init script, and TanStack devtools
- `src/styles.css` — Global styles with custom CSS variables for a light/dark "lagoon" theme

### Routing

Routes live in `src/routes/` as files. TanStack Router auto-generates the route tree. To add a route, just create a new file in `src/routes/`.

### Theming

Light/dark mode uses CSS custom variables (e.g., `--sea-ink`, `--lagoon`, `--surface`). Theme is initialized via an inline script in `__root.tsx` that reads from `localStorage('theme')` and supports `'light'`, `'dark'`, or `'auto'` values. The `ThemeToggle` component in `src/components/` handles user toggling.
