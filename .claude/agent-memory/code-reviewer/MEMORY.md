# Code Reviewer Memory — Expense Tracker

## Project Snapshot
- Stack: Vite + React 19, plain CSS, no test suite, no persistence
- Components: App.jsx, Summary.jsx, TransactionForm.jsx, TransactionList.jsx, SpendingChart.jsx, ConfirmModal.jsx
- Styling: App.css (component styles), index.css (global reset + CSS custom properties, dark "Night Desk" theme)
- Transaction shape: { id, description, amount, type, category, date }
  - amount is stored as a NUMBER in the transactions array
  - type: "income" | "expense"
  - category: food | housing | utilities | transport | entertainment | salary | other

## Confirmed Architectural Decisions
- All transactions state lives in App.jsx only
- Filter state (filterType, filterCategory) lives inside TransactionList.jsx
- Form state lives inside TransactionForm.jsx
- No external state management; prop drilling is intentional at this scale
- No persistence — state resets on reload (by design)

## Recurring Issues Found (First Full Review)
See patterns.md for details.

- `amount` is stored as a string from TransactionForm (input value not parsed to Number before calling onAdd)
- Summary.jsx defensively calls parseFloat on amount, masking the string bug above
- SpendingChart.jsx also defensively calls parseFloat, same reason
- `categories` array is duplicated in both TransactionForm.jsx and TransactionList.jsx — should be a shared constant
- Seed data bug: transaction id:4 "Freelance Work" has type "expense" but category "salary" — logical inconsistency
- `Date.now()` used as id — collision risk is very low in practice but not zero
- No form validation beyond empty check: negative amounts, zero amounts, and very large amounts are accepted
- TransactionList filter runs on every render without useMemo
- SpendingChart data computation runs on every render without useMemo
- Summary totals computed on every render without useMemo
- ConfirmModal lacks focus trap, Escape key handler, and aria-modal/role="dialog" for accessibility
- Modal rendered inline inside TransactionList rather than portaled to document body (z-index risk)
- `index` used as key for Cell elements in SpendingChart Bar (should use category name)
- CSS uses bare element selectors (form, table, th, td) which will bleed into any future nested components
- Hardcoded "January 2025" subtitle in App.jsx — not derived from data
- Balance card does not change color when negative (always uses --text color)
- Empty state: TransactionList renders an empty table with no message when filters match nothing
- No accessible labels on form inputs (placeholder only, not label elements)
- delete-btn has no focus-visible style (unlike form button which does)
- input[type="number"] accepts negative values and "e" (scientific notation) — no min or step attribute

## Developer Style Observations
- Consistent use of CSS custom properties for theming
- Semicolons omitted at end of export default statements (style preference)
- Component files are small and focused — good single-responsibility habit
- Good responsive breakpoint at 600px
- prefers-reduced-motion handled in index.css
