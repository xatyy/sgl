# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev       # Start dev server with HMR (localhost:5173)
npm run build     # Production build to dist/
npm run preview   # Preview production build locally
npm run lint      # Run ESLint
```

No test runner is configured.

## Project Context & Documentation
Do not guess how the app works. If you are starting a new task, need to understand the data flow, or want to review business logic, read the in-depth files in the .claude/docs/ directory:
- *Core Architecture & Data Flow:* Read .claude/docs/architecture.md
- *Features & User Flows:* Read .claude/docs/features.md

## Architecture

React 19 + Vite 7 single-page app. JavaScript (not TypeScript) with JSX.

- `src/main.jsx` — entry point, mounts `<App />` into `#root`
- `src/App.jsx` — root component
- `src/App.css` / `src/index.css` — component and global styles

## Code Style

Prettier is configured (enforced via `.prettierrc`):
- Single quotes, semicolons, trailing commas (ES5), 100-char print width, 2-space indent, LF line endings

ESLint rules of note:
- `no-unused-vars` ignores names matching `^[A-Z_]` (uppercase constants/components are exempt)
- react-hooks and react-refresh plugins are active
