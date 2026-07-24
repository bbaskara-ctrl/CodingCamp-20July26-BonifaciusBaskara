# Implementation Plan: Expense & Budget Visualizer

## Overview

This plan covers all implementation work for the Expense & Budget Visualizer — a fully client-side SPA built with plain HTML, CSS, and Vanilla JavaScript. Tasks are ordered by dependency: scaffolding first, then markup, styling, JS modules (constants → storage → validation → formatting → chart → rendering → event handlers → init), followed by property-based tests, unit tests, and finally accessibility/cross-browser checks.

## Task Dependency Graph

```json
{
  "waves": [
    {
      "wave": 1,
      "tasks": ["1"]
    },
    {
      "wave": 2,
      "tasks": ["2"]
    },
    {
      "wave": 3,
      "tasks": ["3"]
    },
    {
      "wave": 4,
      "tasks": ["4"]
    },
    {
      "wave": 5,
      "tasks": ["5", "6", "7"]
    },
    {
      "wave": 6,
      "tasks": ["8"]
    },
    {
      "wave": 7,
      "tasks": ["9"]
    },
    {
      "wave": 8,
      "tasks": ["10"]
    },
    {
      "wave": 9,
      "tasks": ["11", "12"]
    },
    {
      "wave": 10,
      "tasks": ["13"]
    }
  ]
}
```

## Tasks

- [ ] 1. Project Scaffolding
  - Create the directory structure: `css/`, `js/`, and `tests/` folders at the project root.
  - Create empty placeholder files: `index.html`, `css/styles.css`, `js/app.js`.
  - Create `tests/pbt.test.js` and `tests/unit.test.js` as empty files.
  - Create a `package.json` with `"type": "module"` and dev dependencies for `fast-check`, `vitest`, and `@vitest/coverage-v8` so the test suite can run in Node without affecting the production build.
  - Add a `test` script in `package.json`: `"test": "vitest run --reporter=verbose"`.
  - Verify that `npm test` exits cleanly with no test files found (no errors expected at this stage).

- [ ] 2. HTML Structure (index.html)
  - Write the full `<!DOCTYPE html>` boilerplate with `lang="en"`, UTF-8 charset, and a responsive viewport meta tag.
  - Add a `<link>` to `css/styles.css` in `<head>`.
  - Add the Chart.js CDN `<script>` tag (`https://cdn.jsdelivr.net/npm/chart.js`) before the closing `</body>`.
  - Add the application `<script src="js/app.js" defer></script>` after the Chart.js tag.
  - Implement the **Balance Display** section: a `<header>` or `<section>` containing `<div id="balance-display">` that shows `$0.00` as initial text.
  - Implement the **Input Form** section: a `<form id="expense-form">` containing:
    - `<input type="text" id="item-name" maxlength="100" required>` with an associated `<label>`.
    - `<span id="error-item-name" role="alert" class="error-msg"></span>`.
    - `<input type="number" id="amount" step="0.01" required>` with an associated `<label>`.
    - `<span id="error-amount" role="alert" class="error-msg"></span>`.
    - `<select id="category">` with `<option value="">-- Select Category --</option>` followed by Food, Transport, Fun options, plus associated `<label>`.
    - `<span id="error-category" role="alert" class="error-msg"></span>`.
    - `<button type="submit" id="submit-btn">Add Transaction</button>`.
  - Implement the **Transaction List** section: a `<section>` containing `<ul id="transaction-list">` and `<p id="empty-state">No transactions added yet.</p>`.
  - Implement the **Pie Chart** section: a `<section>` containing `<canvas id="spending-chart"></canvas>` and `<p id="chart-empty" hidden>No spending data to display.</p>`.
  - Implement the **Error Banner**: `<div id="storage-error" role="alert" aria-live="assertive" hidden></div>` placed near the top of `<body>`.
  - Validate that the HTML is well-formed (no duplicate IDs, correct nesting).

- [ ] 3. CSS Styling (css/styles.css)
  - Define CSS custom properties (variables) for the color palette, font stack, spacing scale, and border-radius.
  - Style the overall page layout: centered max-width container, consistent padding, background color.
  - Style the **Balance Display**: large prominent font, distinct background or border, top placement.
  - Style the **Input Form**: stacked field layout, visible labels, styled inputs/select/button with `:focus` ring, submit button with `:hover` and `:active` states that provide observable visual feedback within 100 ms (Requirement 8.4).
  - Style the **error messages** (`.error-msg`): red or high-contrast color, small font, hidden by default (via `visibility: hidden` or `display: none`), shown when `.has-error` class is present on the parent.
  - Style the **Transaction List**: scrollable container with `max-height` and `overflow-y: auto`, each `<li>` item with name, amount, category badge, and delete button laid out in a row.
  - Style the **category badges**: distinct background colors per category (Food, Transport, Fun).
  - Style the **delete button**: clearly labeled, visible contrast, accessible `:focus` style.
  - Style the **Pie Chart** section: centered canvas, visible empty-state message.
  - Style the **Error Banner** (`#storage-error`): visually distinct (e.g., red background), hidden by default, shown via a `.visible` utility class.
  - Implement **responsive layout**: two-column grid on viewports ≥ 600 px (form + list on left, chart on right); single-column stacked layout below 600 px. Ensure no horizontal scroll from 320 px to 1920 px (Requirement 8.3).
  - Verify all text/background color combinations meet WCAG 2.1 AA contrast ratios: 4.5:1 for normal text, 3:1 for large text (Requirement 8.2).

- [ ] 4. JS Constants & State (js/app.js — top-level declarations)
  - Wrap all code in a `DOMContentLoaded` listener (or an IIFE) to avoid polluting `window`.
  - Declare `const CATEGORIES = ['Food', 'Transport', 'Fun']`.
  - Declare `const STORAGE_KEY = 'expense_transactions'`.
  - Declare `const CURRENCY_SYMBOL = '$'`.
  - Declare `let transactions = []` as the single in-memory source of truth.
  - Cache all DOM element references at the top of the init block (form, inputs, error spans, list, balance, canvas, empty states, error banner).

- [ ] 5. Storage Module (js/app.js — storage functions)
  - Implement `loadFromStorage()`:
    - Read `localStorage.getItem(STORAGE_KEY)`.
    - Wrap `JSON.parse` in a `try/catch`; on parse failure show the error banner and return `[]`.
    - Return the parsed array, or `[]` if the key is absent (Requirement 6.3, 6.4, 6.5).
  - Implement `persistToStorage(transactions)`:
    - Wrap `localStorage.setItem` in a `try/catch`; on quota or other error show the error banner (Requirement 6.6).
    - On success, hide the error banner.
  - Implement `showStorageError(message)` and `hideStorageError()` helpers that toggle the `#storage-error` banner's visibility and set its text content.

- [ ] 6. Validation Module (js/app.js — validation function)
  - Implement `validateForm(name, amount, category)` that returns an object `{ valid: boolean, errors: { name?, amount?, category? } }`.
  - Name validation: trim the value; reject if empty or whitespace-only; reject if length > 100 (Requirement 1.3).
  - Amount validation: parse as float; reject if `NaN`; reject if value < 0.01 or > 999,999,999.99; reject if the string representation has more than 2 decimal places (Requirement 1.3).
  - Category validation: reject if the value is not one of `CATEGORIES` (Requirement 1.3).
  - Implement `showFieldErrors(errors)` that sets `aria-invalid="true"` on each offending field and populates the corresponding `#error-*` span (Requirement 1.4).
  - Implement `clearFieldErrors()` that removes `aria-invalid` attributes and empties all error spans.

- [ ] 7. Formatting Module (js/app.js — formatting functions)
  - Implement `formatCurrency(amount)`:
    - Handle negative amounts: prefix with `-` and use the absolute value.
    - Use `Intl.NumberFormat` (or manual logic) to produce `$X,XXX.XX` with exactly 2 decimal places and thousands separators (Requirement 4.2).
    - Return `$0.00` when `amount` is `0`.
  - Implement `formatAmount(amount)`:
    - Return the amount formatted to exactly 2 decimal places as a plain string (used inside list items).
  - Both functions must be pure (no side-effects) so they are easily testable.

- [ ] 8. Chart Module (js/app.js — chart functions)
  - Implement `getCategoryTotals(transactions)`:
    - Reduce the `transactions` array to a map `{ Food: number, Transport: number, Fun: number }`.
    - Sum amounts per category; categories with 0 total are excluded from the returned object (Requirement 5.4).
  - Implement `initChart()`:
    - Check `typeof Chart === 'undefined'`; if Chart.js failed to load, display a fallback error message in the chart section and return `null`.
    - Create a new `Chart` instance on `#spending-chart` with type `'doughnut'` (or `'pie'`), empty initial data, and appropriate options (legend, tooltips, responsive: true).
    - Store the instance in a module-scoped `let chartInstance` variable.
    - Return the instance.
  - Implement `updateChart(transactions)`:
    - Compute category totals via `getCategoryTotals`.
    - If `transactions` is empty, hide the canvas and show `#chart-empty` (Requirement 5.5).
    - Otherwise show the canvas, hide `#chart-empty`, update `chartInstance.data.labels` and `chartInstance.data.datasets[0].data`, then call `chartInstance.update()` (Requirement 5.2, 5.3).
    - Each label should be formatted as `"Category (XX%)"` (Requirement 5.6).

- [ ] 9. Rendering Module & initApp (js/app.js — rendering + init)
  - Implement `renderTransactionList(transactions)`:
    - If empty, hide `<ul>` and show `#empty-state` (Requirement 2.3, 3.5).
    - Otherwise hide `#empty-state`, show `<ul>`, clear its `innerHTML`, then iterate `transactions` in reverse order (newest-first per Requirement 2.1).
    - For each transaction create an `<li>` with name, `formatCurrency(amount)`, category badge, and a delete `<button>` with `aria-label="Delete [name]"` and `data-id` attribute (Requirement 3.1).
  - Implement `renderBalance(transactions)`:
    - Compute the sum of all amounts; set `#balance-display` text to `formatCurrency(sum)` (Requirement 4.1, 4.2, 4.5).
  - Implement `render()`:
    - Call `renderTransactionList(transactions)`, `renderBalance(transactions)`, and `updateChart(transactions)` in sequence.
  - Implement `mutate(action, payload)`:
    - `action === 'add'`: push `payload` onto `transactions`; call `persistToStorage`; call `render()`.
    - `action === 'delete'`: filter out the transaction with `payload.id`; call `persistToStorage`; call `render()`.
  - Implement `initApp()`:
    - Load transactions from storage: `transactions = loadFromStorage()`.
    - Call `initChart()`.
    - Call `render()`.
  - Register `initApp` on `DOMContentLoaded`.

- [ ] 10. Event Handlers (js/app.js — event handlers)
  - Implement `handleFormSubmit(e)`:
    - Call `e.preventDefault()`.
    - Read trimmed values from `#item-name`, `#amount`, and `#category`.
    - Call `clearFieldErrors()`.
    - Call `validateForm(name, amount, category)`.
    - If invalid: call `showFieldErrors(errors)` and return (Requirement 1.4).
    - If valid: build a `Transaction` object with `id` from `crypto.randomUUID()` (with `Date.now()+Math.random()` fallback), `name`, `amount` as float, `category`, and `timestamp = Date.now()`.
    - Call `mutate('add', newTransaction)`.
    - Call `formElement.reset()` (Requirement 1.5).
  - Implement `handleDelete(id)`:
    - Call `mutate('delete', { id })`.
  - Attach `handleFormSubmit` to the form's `submit` event.
  - Attach a single delegated `click` listener on `#transaction-list` that reads `data-id` from the clicked delete button and calls `handleDelete(id)` (Requirement 3.2).

- [ ] 11. Property-Based Tests (tests/pbt.test.js)
  - Set up the test file to import pure logic functions exported from `js/app.js` (refactor `app.js` to conditionally export `validateForm`, `formatCurrency`, `getCategoryTotals` for testing via ES module named exports).
  - Create a shared `validTransaction` arbitrary using `fc.record({ id: fc.uuid(), name: fc.string({minLength:1, maxLength:100}).filter(s => s.trim().length > 0), amount: fc.float({min: 0.01, max: 999999999.99, noNaN: true}), category: fc.constantFrom('Food','Transport','Fun'), timestamp: fc.integer({min: 0}) })`.
  - **P1 — Whitespace-only names are rejected** (`numRuns: 100`):
    - Generator: `fc.string().map(s => s.replace(/[^\s]/g,'') || ' ')` to produce whitespace-only strings.
    - Assert: `validateForm(wsName, '1.00', 'Food').valid === false` and `errors.name` is non-empty.
    - **Validates: Requirements 1.3, 1.4**
  - **P2 — Out-of-range amounts are rejected** (`numRuns: 100`):
    - Generator: `fc.oneof(fc.float({max: 0, noNaN: true}), fc.float({min: 1000000000, noNaN: true}))`.
    - Assert: `validateForm('Item', String(badAmount), 'Food').valid === false` and `errors.amount` is non-empty.
    - **Validates: Requirements 1.3, 1.4**
  - **P3 — Valid addition grows list and positions new entry at top** (`numRuns: 100`):
    - Generator: `fc.array(validTransaction)` for initial list, plus one additional `validTransaction`.
    - Simulate adding by creating `[newTx, ...list]`; assert length increased by 1 and first element equals `newTx`.
    - **Validates: Requirements 1.2, 2.1, 2.4**
  - **P4 — Balance always equals arithmetic sum of all amounts** (`numRuns: 100`):
    - Generator: `fc.array(validTransaction)`.
    - Implement a local `computeBalance` that mirrors the production logic; assert result equals `transactions.reduce((s,t) => s+t.amount, 0)`.
    - Also simulate interleaved add/delete operations and verify invariant holds after each step.
    - **Validates: Requirements 4.1, 4.3, 4.4, 3.3**
  - **P5 — Currency formatting always produces valid two-decimal-place string** (`numRuns: 100`):
    - Generator: `fc.float({noNaN: true})` including negatives and zero.
    - Assert: output matches `/^-?\$[\d,]+\.\d{2}$/`.
    - **Validates: Requirements 4.2**
  - **P6 — Delete removes exactly the target and preserves all others** (`numRuns: 100`):
    - Generator: `fc.array(validTransaction, {minLength:1})` and `fc.nat()` mapped to a valid index.
    - Simulate deletion by filtering; assert length is `original.length - 1`, target id absent, all other ids present in original order.
    - **Validates: Requirements 3.2**
  - **P7 — localStorage round-trip preserves all fields** (`numRuns: 100`):
    - Generator: `fc.array(validTransaction)`.
    - Assert: `JSON.parse(JSON.stringify(arr))` produces array of equal length with all fields equal.
    - **Validates: Requirements 6.1, 6.2, 6.3**
  - **P8 — Category totals are correct and only non-zero categories included** (`numRuns: 100`):
    - Generator: `fc.array(validTransaction)`.
    - Assert: sum of totals equals sum of all amounts; each category value equals filtered sum; no key with value 0 present.
    - **Validates: Requirements 5.1, 5.4**
  - **P9 — Form resets after every successful submission** (`numRuns: 100`):
    - Generator: `fc.record({ name: fc.string({minLength:1}).filter(s=>s.trim().length>0), amount: fc.float({min:0.01, max:999999999.99, noNaN:true}), category: fc.constantFrom('Food','Transport','Fun') })`.
    - In a jsdom environment, call `handleFormSubmit` with a valid payload and assert that the form's fields are reset to empty/placeholder state.
    - **Validates: Requirements 1.5**
  - Run `npm test` and confirm all property-based tests pass.

- [ ] 12. Unit Tests (tests/unit.test.js)
  - **formatCurrency edge cases**:
    - `formatCurrency(0)` → `'$0.00'`
    - `formatCurrency(1234.5)` → `'$1,234.50'`
    - `formatCurrency(-12.5)` → `'-$12.50'`
    - `formatCurrency(999999999.99)` → `'$999,999,999.99'`
    - `formatCurrency(0.01)` → `'$0.01'`
  - **validateForm — valid inputs**:
    - `validateForm('Coffee', '3.50', 'Food')` → `{ valid: true }`
    - `validateForm('T', '0.01', 'Transport')` → `{ valid: true }`
    - `validateForm('A'.repeat(100), '999999999.99', 'Fun')` → `{ valid: true }`
  - **validateForm — invalid inputs**:
    - Empty name → `valid: false`, `errors.name` non-empty.
    - Whitespace-only name `'   '` → `valid: false`.
    - Amount `'0'` → `valid: false`, `errors.amount` non-empty.
    - Amount `'0.001'` (more than 2 decimal places) → `valid: false`.
    - Amount `'-1'` → `valid: false`.
    - Amount `'1000000000'` → `valid: false`.
    - No category selected (`''`) → `valid: false`, `errors.category` non-empty.
    - Non-numeric amount `'abc'` → `valid: false`.
  - **getCategoryTotals**:
    - Empty array → returns `{}` (no keys).
    - All transactions in one category → only that key present, value equals sum.
    - Mixed categories → each key equals correct sum; zero-total categories absent.
  - **loadFromStorage — corrupted data**:
    - Mock `localStorage.getItem` to return `'not-valid-json'`; assert `loadFromStorage()` returns `[]` and error banner is shown.
  - **loadFromStorage — absent data**:
    - Mock `localStorage.getItem` to return `null`; assert returns `[]`.
  - **persistToStorage — quota exceeded**:
    - Mock `localStorage.setItem` to throw `DOMException`; assert error banner is shown.
  - **Transaction list order**:
    - Given transactions `[A, B, C]` (insertion order), `renderTransactionList` should produce DOM nodes in order `[C, B, A]` (newest-first).
  - Run `npm test` and confirm all unit tests pass.

- [ ] 13. Accessibility & Cross-Browser Checks
  - **Keyboard navigation**: verify that Tab moves through all form fields and the submit button in logical order; verify that each delete button in the transaction list is reachable by Tab and activatable by Enter/Space.
  - **Screen reader announcements**: confirm that `role="alert"` spans for field errors and the `#storage-error` banner are announced by screen readers on change (test with NVDA/VoiceOver or browser accessibility inspector).
  - **ARIA attributes**: verify that `aria-invalid="true"` is set on invalid fields after a failed submit and cleared after a successful one; verify delete buttons have `aria-label="Delete [item name]"`.
  - **Contrast audit**: run an automated axe-core scan on the rendered page and confirm zero WCAG 2.1 AA contrast violations (Requirement 8.2).
  - **Responsive layout smoke test**: manually verify layout at 320 px, 600 px, 768 px, 1280 px, and 1920 px viewport widths — no horizontal scroll, no content overlap, single-column below 600 px (Requirement 8.3).
  - **Cross-browser smoke test**: open `index.html` in the latest stable Chrome, Firefox, Edge, and Safari; verify Chart.js renders, localStorage persists across page reload, and `crypto.randomUUID()` works (or fallback activates on older Safari) (Requirement 7.3).
  - **Performance check**: load the page on a throttled 10 Mbps connection (Chrome DevTools Network throttle); confirm it becomes interactive within 3 seconds (Requirement 7.4).
  - Document any issues found and fix before marking this task complete.

## Notes

- Tasks 5, 6, and 7 (Storage, Validation, Formatting modules) have no interdependencies and can be implemented in parallel within wave 5.
- Pure functions (`validateForm`, `formatCurrency`, `getCategoryTotals`) should be exported at the bottom of `app.js` behind an `if (typeof module !== 'undefined')` guard (or as ES module named exports) so the test suite can import them without executing DOM-dependent code.
- The `tests/` folder and `package.json` are for the test harness only and are not part of the production deliverable — they do not affect Requirement 7.1 (no bundler, no framework).
- All Chart.js interactions are isolated in the Chart Module (task 8); if the CDN fails, the rest of the app remains fully functional per the error handling table in the design.
- Property-based tests (task 11) test logic functions directly in Node.js via vitest; they do not require a browser or DOM.
