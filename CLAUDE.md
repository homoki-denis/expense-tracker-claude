# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm install       # Install dependencies
npm run dev       # Start dev server at http://localhost:5173
npm run build     # Production build
npm run preview   # Preview production build
npm run lint      # Run ESLint
```

No test suite is configured.

## Architecture

This is a single-page React app (Vite + React 19) with all logic in one file: `src/App.jsx`.

**State** (all in `App` component):
- `transactions` — array of `{ id, description, amount, type, category, date }`. `amount` is stored as a string, which causes a bug: `reduce` concatenates instead of summing (arithmetic requires `parseFloat(t.amount)`).
- Form state: `description`, `amount`, `type`, `category`
- Filter state: `filterType`, `filterCategory`

**Data flow**: transactions are filtered client-side on render; no persistence (state resets on reload).

**Styling**: plain CSS in `src/App.css` — no CSS framework. `.income-amount` / `.expense-amount` classes are shared between the summary cards and table rows.

This is a course starter project intentionally containing a bug (amount string vs number), poor UI, and messy code.
