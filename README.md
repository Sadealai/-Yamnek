# Yemnak (يمنك)

A bilingual (Arabic/English, RTL/LTR) luxury tourism website for Yemen, inspired by Booking.com, Airbnb, and Visit Saudi. Built with React + Vite + TypeScript + Tailwind CSS.

## Features

- 17 pages: Home, Destinations, Destination Details, Activities, Activity Details, Hotels, Hotel Details, Restaurants, Restaurant Details, Events, Event Details, Blog, Blog Details, About Us, Contact Us, Login, Register
- Arabic/English language switcher with persistence (localStorage) and full RTL/LTR layout switching
- Dark mode toggle
- Dark emerald green + gold + white color palette, glassmorphism, rounded cards, animations
- Fully responsive
- Static/mock data only — no backend required

## Getting started

```bash
npm install
npm run dev
```

The site will be available at `http://localhost:5173`.

## Scripts

- `npm run dev` — start the local dev server
- `npm run build` — build for production (outputs to `dist/`)
- `npm run serve` — preview the production build locally
- `npm run typecheck` — run TypeScript checks

## Project structure

```
src/
  components/    # layout (Header, Footer) and UI primitives
  hooks/         # shared React hooks
  lib/           # mock data, i18n translations, dark mode context, utils
  pages/         # one file per route (17 pages)
  App.tsx        # router
  main.tsx       # entry point
attached_assets/ # images referenced by mock data
public/          # static files served as-is (favicon, opengraph image, and a
                  # copy of attached_assets for pages that reference images by
                  # absolute URL)
```

## Notes

- This project uses mock/static data (see `src/lib/mock-data.ts`) — there is no backend or database. Forms (login, register, contact, newsletter) simulate submission states without persisting data.
- Built with Tailwind CSS v4 (via `@tailwindcss/vite`), Radix UI primitives, Framer Motion for animation, and `wouter` for routing.
