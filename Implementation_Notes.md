# Implementation Notes — NovaPay Invoice Dashboard

## 1. Project overview
NovaPay is a fictional invoice-management dashboard designed for a small independent service business. The prototype helps a workspace administrator review invoices, identify payment status, inspect invoice details and export a basic invoice list.

## 2. User persona
**Name:** Aanya, independent creative professional  
**Goal:** Quickly understand which invoices have been paid, which are awaiting payment and which need follow-up.  
**Pain points:** Scattered invoice information, missed due dates and difficulty finding a specific client invoice.

## 3. Main user journey
1. User opens the Overview / Invoices page.
2. User scans the revenue, paid, pending and overdue summary cards.
3. User selects All, Paid, Pending or Overdue to narrow the list.
4. User searches by invoice number or client name.
5. User opens an invoice detail view to check the client, amount, due date and status.
6. User can export the visible invoice data as a CSV file.

## 4. Screens and states
- **Invoice list:** primary dashboard with summary cards, tabs, search and invoice table.
- **Invoice detail:** modal detail view opened from the three-dot action on a row.
- **Overdue:** red status label and overdue amount summary.
- **Empty/search state:** friendly message when no invoice matches the current filter.
- **Responsive state:** layout adapts for tablet and mobile widths.

## 5. Components
Sidebar navigation, workspace switcher, page header, primary/secondary buttons, summary cards, status pills, client avatar, filter tabs, search input, invoice table, detail modal, toast message and footer.

## 6. Tools and implementation
- Figma: recommended for recreating/editing the visual wireframes and polished screens.
- HTML: semantic page structure.
- CSS: responsive layout, reusable styles, spacing, colors and status states.
- JavaScript: filtering, searching, invoice detail modal, toast feedback and CSV export.
- Browser: prototype testing.

## 7. Accessibility and quality checks
- Clear text labels and readable status names (not color alone).
- Native checkbox and input controls.
- Responsive layout and horizontal table scrolling on small screens.
- Search and filter work together.
- Empty state appears when no records match.
- Detail modal closes from its Done button, close icon or backdrop.

## 8. Limitations
The prototype uses fictional sample data. It does not connect to a real company, database, authentication service, email system or payment gateway. The Create invoice action is a demonstration message rather than a saved invoice workflow.
