# Design Document

## Overview

The Expense & Budget Visualizer is a fully client-side single-page web application. Users can record expense transactions by category, view a live running balance, browse their transaction history, and inspect a Chart.js pie chart showing spending distribution per category. All data is persisted to the browser's `localStorage` — no network requests are ever made.

The application is delivered as three static files:

| File | Role |
|---|---|
| `index.html` | Page structure and CDN script tag |
| `css/styles.css` | All visual styling and responsive layout |
| `js/app.js` | All application logic (state, DOM, events, storage) |

Chart.js is loaded as a standalone CDN `<script>` tag before `js/app.js`. No bundler, no transpiler, no framework.

### Design Goals

- **Zero dependencies beyond one CDN script** — works offline once cached (or when served locally).
- **Single source of truth** — an in-memory `transactions` array drives every UI component; the DOM and `localStorage` are derived outputs.
- **Synchronous render loop** — every state mutation immediately calls a unified `render()` function, so no component can be stale.
- **Graceful degradation** — corrupted `localStorage`, quota errors, or a missing Chart.js CDN are handled with visible user feedback, never a silent failure.

---

## Architecture

```mermaid
graph TD
    USER[User Interaction] -->|submit / delete| EVENTS[Event Handlers\napp.js]
    EVENTS --> VALIDATE[Validator\nvalidateForm()]
    VALIDATE -->|valid| STATE[State Mutation\ntransactions array]
    VALIDATE -->|invalid| ERRORS[Inline Error Messages\nDOM]
    STATE --> PERSIST[persistToStorage()]
    STATE --> RENDER[render()]
    RENDER --> DOM_LIST[renderTransactionList()]
    RENDER --> DOM_BALANCE[renderBalance()]
    RENDER --> DOM_CHART[renderChart()]
    PERSIST --> LS[(localStorage)]
    LS -->|page load| INIT[initApp()]
    INIT --> STATE
```

**Key design decision — no MVC framework, explicit render fan-out:**  
Rather than building an event-bus or reactive system, every mutation flows through a single `mutate(action)` helper that (1) updates the `transactions` array, (2) calls `persistToStorage()`, and (3) calls `render()`. This keeps the code predictable and debuggable without adding framework complexity.

### Module Boundaries (inside `app.js`)

```
app.js
├── constants            (CATEGORIES, STORAGE_KEY, CURRENCY_SYMBOL)
├── state                (let transactions = [])
├── storage              (loadFromStorage, persistToStorage)
├── validation           (validateForm)
├── formatting           (formatCurrency, formatAmount)
├── chart                (initChart, updateChart)
├── rendering            (renderTransactionList, renderBalance, render)
├── event handlers       (handleFormSubmit, handleDelete)
└── init                 (initApp → called on DOMContentLoaded)
```

All symbols are declared at module scope inside an IIFE or a top-level `DOMContentLoaded` callback, so nothing pollutes `window`.

---

## Components and Interfaces

### 1. Input Form (`#expense-form`)

**HTML elements:**
- `#item-name` — `<input type="text" maxlength="100">`
- `#amount` — `<input type="number" step="0.01">`
- `#category` — `<select>` with placeholder `<option value="">-- Select --</option>` followed by Food, Transport, Fun options
- `#submit-btn` — `<button type="submit">`
- `#error-item-name`, `#error-amount`, `#error-category` — `<span role="alert">` inline error containers

**Behaviour:**
- `submit` event calls `handleFormSubmit(e)`.
- On success: state is updated, form is reset via `formElement.reset()`.
- On failure: per-field error spans are populated; `aria-invalid="true"` is set on each offending field.

**Validation rules (enforced by `validateForm`):**

| Field | Rule |
|---|---|
| Item Name | Non-empty, not whitespace-only, ≤ 100 chars |
| Amount | Numeric, 0.01 – 999,999,999.99, ≤ 2 decimal places |
| Category | One of `"Food"`, `"Transport"`, `"Fun"` |

### 2. Balance Display (`#balance-display`)

Renders the sum of all transaction amounts as `$X,XXX.XX`. Updates synchronously inside `render()` on every state change.

```
renderBalance(transactions) → void
  sum = transactions.reduce((acc, t) => acc + t.amount, 0)
  balanceEl.textContent = formatCurrency(sum)
```

### 3. Transaction List (`#transaction-list`)

An `<ul>` or `<ol>` element. Each transaction is an `<li>` containing:
- Item name
- Amount (formatted to 2 d.p. with currency symbol)
- Category badge
- Delete `<button>` with `aria-label="Delete [item name]"`

Rendered newest-first (array is stored in insertion order; list is iterated in reverse). When empty, a `<p id="empty-state">` placeholder is shown.

### 4. Pie Chart (`#spending-chart`)

A `<canvas id="spending-chart">` element. Chart.js is instantiated once in `initChart()` and the same instance is updated (not destroyed/recreated) via `chartInstance.data = ...` + `chartInstance.update()` on every render cycle.

**Empty state:** When `transactions` is empty, the chart is hidden and a sibling `<p id="chart-empty">` message is shown.

**Labels:** Each segment shows `"Category (XX%)"` using Chart.js `datalabels` plugin or the built-in `tooltip` + `legend` combination. Segments with a value of 0 are excluded from the dataset entirely.

### 5. Notification / Error Banner (`#storage-error`)

A visually distinct `<div role="alert" aria-live="assertive">` that is hidden by default. Shown when `localStorage` write fails or data is corrupted on load. Auto-dismissible or contains a close button.

---

## Data Models

### Transaction Object

```js
/**
 * @typedef {Object} Transaction
 * @property {string}  id        - UUID v4 (crypto.randomUUID() or Date.now() fallback)
 * @property {string}  name      - Item name (1–100 chars, trimmed)
 * @property {number}  amount    - Positive float, up to 2 decimal places
 * @property {string}  category  - "Food" | "Transport" | "Fun"
 * @property {number}  timestamp - Unix ms (Date.now()) at creation time
 */
```

### localStorage Schema

```js
// Key: "expense_transactions"
// Value: JSON-serialized array of Transaction objects
localStorage.setItem("expense_transactions", JSON.stringify(transactions));

// On load:
const raw = localStorage.getItem("expense_transactions");
transactions = raw ? JSON.parse(raw) : [];
```

### In-Memory State

```js
let transactions = []; // single source of truth; mutated synchronously
```

Chart.js holds a reference to its own data arrays, but these are always replaced (not mutated in-place) during `updateChart()` to prevent stale references.

### Category Aggregation (for chart)

```js
function getCategoryTotals(transactions) {
  return CATEGORIES.reduce((acc, cat) => {
    acc[cat] = transactions
      .filter(t => t.category === cat)
      .reduce((sum, t) => sum + t.amount, 0);
    return acc;
  }, {});
}
```

Only categories with a total `> 0` are passed to Chart.js to satisfy Requirement 5.4.

---

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Whitespace-only names are rejected

*For any* string composed entirely of whitespace characters (spaces, tabs, newlines), submitting it as the item name SHALL be rejected by the Validator, the transaction list SHALL remain unchanged in length, and the inline error container for the name field SHALL be non-empty.

**Validates: Requirements 1.3, 1.4**

---

### Property 2: Out-of-range amounts are rejected

*For any* numeric value that is ≤ 0 or > 999,999,999.99, submitting it as the amount SHALL be rejected by the Validator, the transaction list SHALL remain unchanged in length, and the inline error container for the amount field SHALL be non-empty.

**Validates: Requirements 1.3, 1.4**

---

### Property 3: Valid addition grows the list and positions the new entry at the top

*For any* transaction list of arbitrary size and any valid (name, amount, category) triple, calling `addTransaction()` SHALL cause the list length to increase by exactly one, and the first element of the resulting list SHALL have the same name, amount, and category as the submitted triple.

**Validates: Requirements 1.2, 2.1, 2.4**

---

### Property 4: Balance always equals the arithmetic sum of all transaction amounts

*For any* transaction list (including empty, single-element, and multi-element lists), the value produced by `computeBalance()` SHALL equal the arithmetic sum of all `amount` fields, and this equality SHALL hold after every add and every delete operation.

**Validates: Requirements 4.1, 4.3, 4.4, 3.3**

---

### Property 5: Currency formatting always produces a valid two-decimal-place string

*For any* numeric total (positive, zero, or negative), `formatCurrency()` SHALL return a string that matches the pattern `$[digits with optional commas].[exactly 2 digits]` (e.g., `$0.00`, `$1,234.56`, `-$12.50`).

**Validates: Requirements 4.2**

---

### Property 6: Delete removes exactly the target and preserves all others

*For any* transaction list containing at least one transaction, calling `deleteTransaction(id)` with a valid id SHALL produce a list whose length is `original.length − 1`, that contains every original transaction except the one with the given id, and whose remaining elements preserve their original relative order.

**Validates: Requirements 3.2**

---

### Property 7: LocalStorage round-trip preserves all transaction fields

*For any* array of valid Transaction objects, serializing it with `JSON.stringify` and then deserializing with `JSON.parse` SHALL produce an array of objects with identical length and with every field (id, name, amount, category, timestamp) carrying an equal value to the original.

**Validates: Requirements 6.1, 6.2, 6.3**

---

### Property 8: Category totals are correct and only non-zero categories are included

*For any* transaction list, `getCategoryTotals()` SHALL return a map in which (a) the sum of all category values equals the sum of all transaction amounts, (b) each category value equals the sum of amounts for transactions in that category, and (c) no category with a zero total is included in the returned map.

**Validates: Requirements 5.1, 5.4**

---

### Property 9: Form resets completely after every successful submission

*For any* valid (name, amount, category) triple, after `handleFormSubmit()` succeeds, the item name input value SHALL be an empty string, the amount input value SHALL be an empty string, and the category select value SHALL equal the placeholder option value (`""`).

**Validates: Requirements 1.5**

---

## Error Handling

| Failure Scenario | Detection Point | User-Visible Response | Data Safety |
|---|---|---|---|
| Empty / whitespace item name | `validateForm()` | Inline error under name field | Transaction not saved |
| Amount out of range or non-numeric | `validateForm()` | Inline error under amount field | Transaction not saved |
| No category selected | `validateForm()` | Inline error under category field | Transaction not saved |
| `localStorage` quota exceeded on write | `try/catch` around `localStorage.setItem` | Error banner (`#storage-error`) shown | In-memory state preserved; user warned |
| Corrupted `localStorage` on load | `try/catch` around `JSON.parse` | Error banner shown; app initializes empty | Corrupted data discarded; fresh start |
| Chart.js CDN fails to load | `window.onerror` / `typeof Chart === 'undefined'` check in `initApp` | Chart section replaced with error message | Rest of app fully functional |
| `crypto.randomUUID` unavailable | Feature-detect with `Date.now() + Math.random()` fallback | None (silent fallback) | No data loss |

All error banners are rendered into `<div role="alert" aria-live="assertive">` so screen readers announce them automatically.

---

## Testing Strategy

### Dual Testing Approach

Both unit/example-based tests and property-based tests are used for comprehensive coverage.

**Unit tests** focus on:
- Specific examples demonstrating correct behavior (e.g., `formatCurrency(1234.5)` → `"$1,234.50"`)
- Edge cases: empty transaction list, single transaction, exactly 0.01 amount, exactly 999,999,999.99 amount
- Error conditions: corrupted JSON, localStorage quota error simulation
- Integration points: `initApp()` reading from a mocked `localStorage`

**Property-based tests** verify universal properties (Properties 1–8 above) across hundreds of randomly generated inputs.

### Property-Based Testing Setup

The project targets Vanilla JS with no bundler. The recommended PBT library is **[fast-check](https://fast-check.dev/)** loaded as a standalone CDN script in a test HTML harness, or via `npm` in a dedicated test environment (Node.js + fast-check, without affecting the production build).

Each property test:
- Runs a **minimum of 100 iterations** (fast-check default is 100; configured explicitly via `{ numRuns: 100 }`).
- Is tagged with a comment referencing the design property:
  ```js
  // Feature: expense-budget-visualizer, Property 4: Balance equals sum of all transaction amounts
  ```

### Test Coverage Map

| Design Property | Test Type | Key Generators |
|---|---|---|
| P1: Whitespace name rejection | Property | `fc.string()` filtered/mapped to whitespace-only (spaces, tabs, newlines) |
| P2: Amount range rejection | Property | `fc.oneof(fc.float({max: 0}), fc.float({min: 1e9}))` |
| P3: Valid add grows list + top position | Property | `fc.array(validTransaction)`, `fc.record({name, amount, category})` |
| P4: Balance equals sum | Property | `fc.array(validTransaction)` with interleaved add/delete operations |
| P5: Currency format validity | Property | `fc.float()` including negative and zero values |
| P6: Delete removes exactly one | Property | `fc.array(validTransaction, {minLength:1})`, `fc.nat()` for index selection |
| P7: localStorage round-trip | Property | `fc.array(validTransaction)` |
| P8: Category totals correct + no zeros | Property | `fc.array(validTransaction)`, generators cover 1–3 active categories |
| P9: Form resets after submit | Property | `fc.record({name: fc.string({minLength:1}), amount: validAmount, category: validCategory})` |

### Cross-Browser Compatibility

Manual smoke tests covering Chrome, Firefox, Edge, and Safari for:
- Chart.js rendering on all four engines
- `localStorage` read/write
- `crypto.randomUUID()` availability (Safari 15.4+ supports it; older fallback is tested)
- Responsive layout at 320px, 600px, 768px, 1280px, 1920px viewports

### Accessibility Checks

- Automated: axe-core scan for WCAG 2.1 AA violations.
- Manual: keyboard-only navigation through form and delete controls; screen-reader announcement of error messages and balance updates.
