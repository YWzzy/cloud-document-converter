# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Cloud Document Converter is a browser extension (Chrome/Edge/Firefox) that converts Lark/Feishu cloud documents into Markdown. It's a **pnpm + Turborepo monorepo** using the `@dolphin/*` package scope.

## Commands

```bash
pnpm install                  # Install dependencies
pnpm run build                # Build all workspaces (Turborepo)
pnpm run type-check           # Type-check all workspaces
pnpm run test                 # Run all unit tests (Vitest via Turborepo)
pnpm run lint                 # ESLint
pnpm run format-check         # Prettier check
pnpm run format               # Prettier fix

# Single package
pnpm --filter @dolphin/lark test

# E2E
pnpm run test:e2e:install     # Install Playwright browsers
pnpm run test:e2e             # Run E2E tests
pnpm run test:e2e:debug       # Debug mode (headed, single worker)

# Extension development
pnpm --filter @dolphin/chrome-extension dev:pages         # Vite dev server for popup/options
pnpm --filter @dolphin/chrome-extension build             # Build extension
pnpm --filter @dolphin/chrome-extension build -- --watch  # Watch mode
pnpm -C apps/chrome-extension exec web-ext run --source-dir dist --target chromium  # Run in browser

# Changesets (for behavior/user-facing changes)
pnpm exec changeset add
```

## Architecture

### Workspace Layout

- **`apps/chrome-extension/`** — Main Vue 3 browser extension (Manifest V3)
- **`apps/chrome-extension-e2e/`** — Playwright E2E tests
- **`packages/lark/`** — Core Lark Doc/Docx → Markdown transformer (the heart of conversion logic)
- **`packages/common/`** — Shared utilities (DOM, image, SVG, messaging)
- **`packages/typescript-config/`** — Shared tsconfig presets

### Dependency Flow

`chrome-extension` → `lark` → `common` (all extend `typescript-config`)

### Extension Architecture (Manifest V3)

The extension has three execution contexts:

1. **Background Service Worker** (`src/background.ts`) — ESM. Creates context menus, listens for clicks/messages, injects scripts into active tabs.
2. **Content Script** (`src/content.ts`) — IIFE injected on Lark domains. Adds floating action buttons, handles SPA navigation via MutationObserver, bridges chrome.storage to MAIN world scripts.
3. **Injected Scripts** (`src/scripts/`) — IIFE scripts in MAIN world for copy/download/view operations.
4. **Extension Pages** (`src/pages/popup/`, `src/pages/options/`) — Vue 3 + Vite + shadcn-vue + Tailwind CSS v4.

### Core Conversion (`packages/lark`)

`src/docx.ts` traverses Lark's internal block model (PageBlock hierarchy), maps block types to mdast nodes, and uses `mdast-util-to-markdown` with GFM extensions for final output. `src/env.ts` detects Lark environment and accesses `window.PageMain`/`window.User`/`window.Toast`.

### Build Pipeline

- **tsdown** bundles library packages and extension scripts (ESM for background, IIFE for content/injected scripts)
- **rolldown-vite** builds extension pages (popup.html, options.html as Vue apps)
- Custom CLI (`apps/chrome-extension/scripts/cli.ts`) orchestrates the full extension build

### Conditional Exports

Library packages use `"dev"` condition for source-level imports during development, falling back to compiled `dist/` in production.

## Coding Conventions

- TypeScript ESM throughout; 2-space indent; no semicolons; single quotes; no parens for single arrow params
- Conventional Commits: `feat(scope):`, `fix(scope):`, `chore:`, `refactor(scope):`
- Tests use `*.test.ts` in `tests/` directories; Vitest with `happy-dom` for DOM tests
- Toolchain: Node 22.12.0 (`.node-version`), pnpm 10.15.0 (`packageManager` field)
- pnpm catalogs in `pnpm-workspace.yaml` centralize dependency versions — add new deps to catalogs
- CI runs: test, e2e-test, lint, format-check, type-check — all must pass before merge
