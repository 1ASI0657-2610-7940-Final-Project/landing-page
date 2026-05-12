# GigU Landing Page

Standalone landing page for GigU built with Vue 3 + Vite + TypeScript.

## Stack

- Vue 3
- Vite
- TypeScript
- Component-based structure with scoped responsibilities

## Setup

1. Install dependencies:

```bash
npm install
```

2. Create `.env` from `.env.example` and adjust values if needed.

3. Run development server:

```bash
npm run dev
```

4. Build for production:

```bash
npm run build
```

5. Preview production build:

```bash
npm run preview
```

## Environment Variables

- `VITE_MAIN_APP_URL` (default fallback: `http://localhost:5173`)
- `VITE_MARKETPLACE_API_URL` (default: `http://localhost:8082/api/v1/marketplace`)

CTA and navigation links are generated from `VITE_MAIN_APP_URL`:

- `/marketplace`
- `/register`
- `/login`
- `/support`

Category loading optionally uses:

- `GET {VITE_MARKETPLACE_API_URL}/categories`

If the categories API fails, the landing page falls back to static categories:

- Design
- Programming
- Writing
- Marketing
- Tutoring

## Design Style

- Blue/white professional enterprise visual identity
- Manrope for headlines and Inter for body/labels
- Clean SaaS marketplace layout
- Responsive behavior across mobile, tablet, and desktop

## Known Constraints

- Landing page does not implement authentication logic
- Landing page redirects users to the main app for platform flows
- No payments
- No WebSockets
- No Firebase
- No Resend
