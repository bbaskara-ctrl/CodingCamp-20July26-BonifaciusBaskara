# Requirements Document

## Introduction

The Expense & Budget Visualizer is a client-side web application that allows users to track personal expenses by category, view a running balance, and visualize spending distribution through a pie chart. The application requires no backend server, stores all data in the browser's Local Storage, and is built with plain HTML, CSS, and Vanilla JavaScript. It can be used as a standalone web page or packaged as a browser extension.

## Glossary

- **App**: The Expense & Budget Visualizer web application.
- **Transaction**: A single expense record consisting of an item name, a monetary amount, and a category.
- **Category**: One of three predefined spending classifications: Food, Transport, or Fun.
- **Transaction_List**: The scrollable UI component that displays all stored transactions.
- **Balance_Display**: The UI component at the top of the page that shows the current total of all transaction amounts.
- **Pie_Chart**: The visual chart component that displays spending distribution broken down by category.
- **Input_Form**: The UI form through which users enter new transaction data.
- **Local_Storage**: The browser's Web Storage API used to persist transaction data client-side.
- **Validator**: The client-side logic responsible for checking that form inputs meet required conditions before a transaction is saved.

---

## Requirements

### Requirement 1: Transaction Input Form

**User Story:** As a user, I want to fill in a form with an item name, amount, and category so that I can record a new expense transaction.

#### Acceptance Criteria

1. THE Input_Form SHALL provide a text field for the item name (maximum 100 characters), a numeric field for the amount, and a dropdown selector containing a no-selection placeholder option followed by the options Food, Transport, and Fun.
2. WHEN the user submits the Input_Form with all fields filled and a valid positive amount, THE App SHALL add a new Transaction to the Transaction_List and persist it to Local_Storage.
3. WHEN the user submits the Input_Form, THE Validator SHALL verify that the item name field is not empty or whitespace-only, the amount field contains a number between 0.01 and 999,999,999.99 with up to two decimal places, and a category option other than the placeholder has been selected.
4. IF the Validator detects that one or more required fields are empty, whitespace-only, or invalid, THEN THE Validator SHALL display an inline error message adjacent to each offending field identifying the specific validation failure and SHALL prevent the Transaction from being saved.
5. WHEN a Transaction is successfully added, THE Input_Form SHALL reset the item name field to empty, the amount field to empty, and the category dropdown to its no-selection placeholder state.

---

### Requirement 2: Transaction List Display

**User Story:** As a user, I want to see a scrollable list of all my recorded transactions so that I can review my spending history.

#### Acceptance Criteria

1. THE Transaction_List SHALL display all stored Transactions ordered most-recent-first, each showing the item name, the amount formatted to two decimal places with a currency symbol, and the category.
2. THE Transaction_List SHALL be scrollable when the number of displayed Transactions exceeds the visible area of the list container.
3. WHEN the list of Transactions is empty, THE Transaction_List SHALL display a placeholder message indicating that no transactions have been added yet.
4. WHEN the user adds a new Transaction, THE Transaction_List SHALL insert the new entry at the top of the list without requiring a page reload.

---

### Requirement 3: Delete Transaction

**User Story:** As a user, I want to delete a transaction from the list so that I can remove incorrect or unwanted entries.

#### Acceptance Criteria

1. THE Transaction_List SHALL render a clearly labelled delete control for each Transaction entry.
2. WHEN the user activates the delete control for a Transaction, THE App SHALL remove that Transaction from the Transaction_List and from Local_Storage before the next user interaction is processed.
3. WHEN a Transaction is deleted, THE Balance_Display SHALL update to reflect the new total before the next user interaction is processed.
4. WHEN a Transaction is deleted, THE Pie_Chart SHALL update to reflect the revised category spending distribution within 1 second of the deletion.
5. IF the Transaction being deleted is the last entry in the Transaction_List, THEN THE Transaction_List SHALL display the empty-state placeholder message after the deletion.

---

### Requirement 4: Total Balance Display

**User Story:** As a user, I want to see the total of all my recorded expenses at the top of the page so that I can quickly understand my overall spending.

#### Acceptance Criteria

1. THE Balance_Display SHALL be positioned at the top of the page and SHALL show the sum of all Transaction amounts.
2. THE Balance_Display SHALL format the displayed total as a number with exactly two decimal places preceded by a currency symbol (e.g., $1,234.56).
3. WHEN a new Transaction is added, THE Balance_Display SHALL update to reflect the new total before the next user interaction is processed.
4. WHEN a Transaction is deleted, THE Balance_Display SHALL update to reflect the revised total before the next user interaction is processed.
5. WHEN no Transactions exist, THE Balance_Display SHALL show a total of zero formatted as the currency value $0.00.
6. WHEN a Transaction with a negative amount is added, THE Balance_Display SHALL include that negative value in the sum, and the displayed total MAY be a negative currency value.

---

### Requirement 5: Spending Distribution Pie Chart

**User Story:** As a user, I want to see a pie chart of my spending broken down by category so that I can understand where my money is going.

#### Acceptance Criteria

1. WHILE Transactions exist, THE Pie_Chart SHALL display spending distribution as segments corresponding to the categories Food, Transport, and Fun, where each segment's size represents the sum of Transaction amounts in that category.
2. WHEN a new Transaction is added, THE Pie_Chart SHALL update automatically to reflect the revised category totals within 1 second of the addition.
3. WHEN a Transaction is deleted, THE Pie_Chart SHALL update automatically to reflect the revised category totals within 1 second of the deletion.
4. WHEN only one or two categories contain Transactions, THE Pie_Chart SHALL render only the segments that have a non-zero value.
5. WHEN no Transactions exist, THE Pie_Chart SHALL display a visible placeholder state (e.g., a labelled empty ring or a text message) instead of a blank canvas or broken chart.
6. THE Pie_Chart SHALL label each visible segment with its category name and the percentage of total spending it represents.

---

### Requirement 6: Data Persistence via Local Storage

**User Story:** As a user, I want my transactions to be saved between browser sessions so that I do not lose my spending history when I close and reopen the page.

#### Acceptance Criteria

1. WHEN a Transaction is added, THE App SHALL serialize the updated Transaction list to Local_Storage before the next user interaction is processed.
2. WHEN a Transaction is deleted, THE App SHALL serialize the updated Transaction list to Local_Storage before the next user interaction is processed.
3. WHEN the App initializes, THE App SHALL read all previously stored Transactions from Local_Storage and populate the Transaction_List, Balance_Display, and Pie_Chart with the loaded data.
4. WHEN Local_Storage contains no previously stored data, THE App SHALL initialize with an empty Transaction list.
5. WHEN Local_Storage contains corrupted or malformed data that cannot be parsed, THE App SHALL discard the corrupted data, initialize with an empty Transaction list, and display an observable error indication to the user.
6. IF a write to Local_Storage fails (e.g., storage quota exceeded), THEN THE App SHALL display an observable error indication to the user and SHALL NOT silently lose the data change.

---

### Requirement 7: Technical Constraints

**User Story:** As a developer, I want the application to be built with plain HTML, CSS, and Vanilla JavaScript so that it requires no build tools, no backend server, and no framework setup.

#### Acceptance Criteria

1. THE App SHALL be implemented using only HTML, CSS, and Vanilla JavaScript with no JavaScript frameworks or UI libraries except for a charting library included as a standalone script file (not via a bundler) used solely for rendering the Pie_Chart.
2. THE App SHALL contain exactly one CSS file located in the `css/` directory and exactly one JavaScript file located in the `js/` directory.
3. THE App SHALL function correctly in the latest stable major release of Chrome, Firefox, Edge, and Safari without requiring any installation or server-side component.
4. THE App SHALL load fully and become interactive within 3 seconds on a connection of at least 10 Mbps.
5. WHERE the App is packaged as a browser extension, THE App SHALL render its full UI and read/write Local_Storage using only browser extension-permitted client-side APIs, with no functionality degraded compared to the standalone web page version.

---

### Requirement 8: Responsive and Accessible UI

**User Story:** As a user, I want the interface to be clean, readable, and easy to use so that I can manage my expenses without confusion.

#### Acceptance Criteria

1. THE App SHALL apply a consistent visual hierarchy in which the Balance_Display, Input_Form, Transaction_List, and Pie_Chart are each rendered in a visually distinct section separated by sufficient whitespace or a visible boundary so that a user can identify each section without reading labels.
2. THE App SHALL use text and background color combinations that meet a minimum contrast ratio of 4.5:1 for normal text and 3:1 for large text as defined by WCAG 2.1 AA across all UI sections.
3. THE App SHALL render correctly on viewport widths from 320px to 1920px without horizontal scrolling or content overlap, reordering sections to a single-column layout at viewport widths below 600px.
4. WHEN the user interacts with the Input_Form or delete controls, THE App SHALL provide an observable visual change (e.g., button state change, highlight, or spinner) within 100ms to indicate the interaction has been registered.

