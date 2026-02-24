# Singula — Features

## Product Summary

Singula is an online CV/Resume builder. Users create an account, build a resume through an intuitive editor, and export polished PDF documents. The platform is designed for speed, real-time cloud editing, and cross-device access.

---

## Implemented Features

### 1. Landing Page

A fully built marketing page composed of four sections:

- **Hero Section** — Bold headline ("Create Resumes that help you grow") with an illustrative SVG and three animated glass-morphism bubbles highlighting key selling points:
  - On demand Resume builder
  - Fully customisable layouts
  - Real-Time cloud edits

- **Introduction / Features Section** — Numbered section (`[01] Introduction`) with two feature cards:
  - *Instantly create your resume* — emphasises speed and intuitive UX.
  - *Access it everywhere* — highlights real-time editing and multi-device support.

- **Pricing Section** — Numbered section (`[02] Plans`) presenting two tiers:
  | Plan | Price        | Includes                                                                 |
  | ---- | ------------ | ------------------------------------------------------------------------ |
  | Free | 0 RON/month  | Full resume creation, customisable look, unlimited PDF exports           |
  | Pro  | 4.99 RON/month | Everything in Free + Multiple Resumes                                  |

- **Contact Section** — Numbered section (`[03] Contact`) with a form (Full Name, Email Address, Message textarea, Send button). Currently front-end only — no backend submission.

### 2. Site-Wide Navigation (Header)

- Logo (dark variant SVG).
- Local menu links: Home, About, Pricing.
- Auth action links: Login, Register (rendered as `<NavLink>` components, not yet wired to routes).

### 3. Site Footer

- Footer logo (dark variant) and copyright notice.

### 4. Shared Layout

`MainLayout` wraps all pages with a consistent Header and Footer via React Router's `<Outlet />`.

### 5. Glass-Morphism / Liquid Bubble Effect

`LiquidBubble` component renders text inside a styled glass-effect bubble. SVG displacement-map filters (`#glass`, `#btn-glass`) are defined in `index.html` to produce the distortion effect.

### 6. Dark / Light Mode Support

Global CSS uses `prefers-color-scheme` media queries and CSS custom properties to switch between dark and light palettes automatically based on system preference. A `useSystemTheme` hook file exists (currently empty) for future programmatic theme control.

### 7. Custom Typography

Three custom font families loaded via `@font-face`:
- **Makira** (weights 400–900) — primary UI/body font.
- **InstrumentSerif** (italic, 400) — accent/serif font.
- **Inconsolata Bold** — monospace accent font.

---

## Placeholder / Planned Features

These route files exist but are currently empty, indicating planned functionality:

### 8. User Authentication (Login & Register)

- `src/routes/Login.jsx` — Login page (empty).
- `src/routes/Register.jsx` — Registration page (empty).
- Header already has Login/Register `<NavLink>` elements ready to wire.
- Backend auth system is TBD per the project TODOs.

### 9. Dashboard

- `src/routes/Dashboard.jsx` — User dashboard for managing saved resumes (empty).

### 10. Resume Editor

- `src/routes/Editor.jsx` — The core resume editing experience (empty).
- Expected to be the primary feature: a WYSIWYG or form-based editor for building and customising CV content and layout.

### 11. System Theme Hook

- `src/hooks/useSystemTheme.js` — Reserved for a custom React hook to detect and/or toggle between light and dark themes programmatically.

### 12. State Management (Redux)

- Listed in TODOs — Redux is planned but not yet installed or integrated.

### 13. PDF Export

- Referenced in the Pricing section copy ("Unlimited PDF exports") — not yet implemented.

### 14. Real-Time Cloud Editing

- Referenced in Hero and Introduction copy — requires backend infrastructure (TBD).

### 15. Multiple Resumes (Pro Plan)

- Pro tier advertises support for multiple resumes — gated behind the planned subscription system.
