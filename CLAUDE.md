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

Single-page React app (Vite + React 19). Components live in `src/`:

- **`App.jsx`** — root component; owns the `transactions` state array and passes it down. No other state lives here.
- **`Summary.jsx`** — receives `transactions`, computes `totalIncome`, `totalExpenses`, and `balance` internally.
- **`TransactionForm.jsx`** — owns its own form state (`description`, `amount`, `type`, `category`); calls `onAdd(transaction)` prop on submit.
- **`TransactionList.jsx`** — receives `transactions`, owns filter state (`filterType`, `filterCategory`) internally.

**Transaction shape**: `{ id, description, amount, type, category, date }` — `amount` is a number, `type` is `"income"` or `"expense"`, `category` is one of `["food", "housing", "utilities", "transport", "entertainment", "salary", "other"]`.

**Styling**: plain CSS in `src/App.css` — no CSS framework. `.income-amount` / `.expense-amount` classes are shared between summary cards and table rows.

No persistence — state resets on reload.
