# Singula — Architecture

## Overview

Singula is a **CV/Resume Maker** single-page application built with **React 19** and **Vite 7**. The codebase is written in JavaScript (JSX) — no TypeScript. Styling uses **CSS Modules** alongside a global stylesheet with custom font-face declarations. Routing is handled by **React Router v7**.

## Tech Stack

| Layer        | Technology                     |
| ------------ | ------------------------------ |
| UI Library   | React 19                       |
| Bundler      | Vite 7 (`@vitejs/plugin-react`) |
| Routing      | React Router 7 (`react-router`) |
| Styling      | CSS Modules (`.module.css`)    |
| Linting      | ESLint 9 (react-hooks, react-refresh plugins) |
| Fonts        | Custom — Makira (400–900), InstrumentSerif, Inconsolata Bold |
| State Mgmt   | None yet (Redux planned per TODOs) |
| Backend      | TBD                            |

## Directory Structure

```
singula/
├── index.html              # HTML shell (includes inline SVG filters for glass effects)
├── package.json
├── vite.config.js
├── eslint.config.js
├── public/
│   └── fonts/              # Custom OTF/TTF font files (Makira, InstrumentSerif, Inconsolata)
└── src/
    ├── main.jsx            # Entry point — mounts <App /> into #root
    ├── index.css           # Global styles: @font-face declarations, CSS reset, CSS variables, color scheme
    ├── app/
    │   ├── App.jsx         # Root component — BrowserRouter + route definitions
    │   └── App.css         # (empty, reserved for app-level styles)
    ├── assets/             # SVG/PNG images (logos, hero images, feature illustrations)
    ├── components/         # Reusable UI components (each in its own folder with CSS Module)
    │   ├── Contact/        # Contact form section
    │   ├── Footer/         # Site footer with logo & copyright
    │   ├── Header/         # Navigation bar with logo, local menu, auth links
    │   ├── Hero/           # Hero banner with headline, image, and liquid bubble overlays
    │   ├── Introduction/   # Features/introduction section with image cards
    │   ├── LiquidBubble/   # Reusable glass-morphism bubble component
    │   └── Pricing/        # Pricing plans section (Free & Pro tiers)
    ├── hooks/
    │   └── useSystemTheme.js  # (empty, reserved for system theme detection hook)
    ├── layouts/
    │   └── MainLayout.jsx  # Shared layout: Header + <Outlet /> + Footer
    └── routes/
        ├── Landing.jsx     # Landing page — composes Hero, Introduction, Pricing, Contact
        ├── Login.jsx       # (empty, placeholder)
        ├── Register.jsx    # (empty, placeholder)
        ├── Dashboard.jsx   # (empty, placeholder)
        └── Editor.jsx      # (empty, placeholder)
```

## Data Flow

```
main.jsx
  └─ <StrictMode>
       └─ <App>                        (app/App.jsx)
            └─ <BrowserRouter>
                 └─ <Routes>
                      └─ <Route element={<MainLayout />}>     (layouts/MainLayout.jsx)
                           │   ├─ <Header />
                           │   ├─ <Outlet />   ← nested route content
                           │   └─ <Footer />
                           │
                           └─ <Route path="/" element={<Landing />}>
                                    ├─ <Hero />
                                    ├─ <Introduction />
                                    ├─ <Pricing />
                                    └─ <Contact />
```

## Routing

Currently a single route is wired:

| Path | Component   | Status       |
| ---- | ----------- | ------------ |
| `/`  | `Landing`   | Implemented  |
| —    | `Login`     | Placeholder  |
| —    | `Register`  | Placeholder  |
| —    | `Dashboard` | Placeholder  |
| —    | `Editor`    | Placeholder  |

All routes share `MainLayout` which wraps content with `Header` and `Footer`.

## Styling Strategy

- **Global styles** live in `src/index.css` — CSS custom properties (design tokens), `@font-face` declarations, and a `prefers-color-scheme` media query for light/dark mode.
- **Component styles** use CSS Modules (`*.module.css`) for scoped, collision-free class names.
- **SVG filters** for glass/liquid distortion effects are defined inline in `index.html` (`#glass`, `#btn-glass`).

### Design Tokens (CSS Variables)

```css
--main-bg-color-light: rgba(244, 243, 240, 1);
--main-bg-color-dark:  rgba(9, 9, 11, 1);
--white:               #d4d2cb;
--white-hover:         #a09f99;
--grey:                #5e5e5e;
--black:               #09090b;
--orange:              #c46225;
--span-text:           #7b7a73;
--input-background-dark: #191919;
```

## Build & Dev

```bash
npm run dev       # Start Vite dev server with HMR (localhost:5173)
npm run build     # Production build to dist/
npm run preview   # Preview production build locally
npm run lint      # Run ESLint
```

No test runner is currently configured.

## ESLint Configuration

- Extends `@eslint/js` recommended + `react-hooks` + `react-refresh` plugins.
- `no-unused-vars` ignores names matching `^[A-Z_]` (uppercase constants/components are exempt).
- Ignores `dist/` directory.
