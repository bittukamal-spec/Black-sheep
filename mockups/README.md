# POS mockups

- `pos-dashboard.html`: clickable design mockup (open in a browser, phone or desktop).
- `live/`: phone screenshots of the real POS (chatbot repo, branch `claude/pos-group-orders`) walking a three-person group order:
  1. tiles · 2. Latte popup with defaults · 3. Latte customised (Iced · Flair · Vanilla)
  4. tiles with counts and the Review & pay bar · 5. Review & pay · 6. after editing the Cappuccino · 7. paid with one UPI tap

## Sales mockup
- `sales-dashboard.html`: clickable Sales page with all 9 ideas (range chips Today / 7 / 30 / 90 days, hour vs heatmap toggle, quantity vs revenue toggle). Numbers are made up.
- `sales/`: phone screenshots of each section (7-day view).

## Live Sales page
- `sales-live/`: screenshots of the real Sales page (chatbot PR 18) with 70 days of generated test orders.

## POS v3
- `pos-v3.html` / `pos-v3.png`: darker text, popup for items with no options, new Orders cards with colour-coded option tags.

## Expenses & profit
- `expenses.html` / `expenses.png`: Admin → Expenses: list, quick add, partners, profit & loss.

## Inventory
- `inventory.html` / `inventory.png`: Stock tab: board, item actions, waste, shopping list, wastage report, recipes, stock-in via Expenses, setup.

## Billing & customers
- `billing.html` / `billing.png`: optional phone/name at checkout, WhatsApp cash memo, orders card, Customers list and details.

## Admin hub
- `admin-hub.html` / `admin-hub.png`: 3-tab bottom bar, Admin home tiles, swipeable tabs per area, where everything moved.

## Unpaid orders & change by UPI
- `unpaid-and-change.html` / `unpaid-and-change.png`: "Not paid yet" at finish, Unpaid tab in Orders, cash change sent by UPI, Day check with outgoing UPI, and how payments are stored as money-in/money-out lines.

## Day check (end of day)
- `day-check.html` / `day-check.png`: all of the day's orders with UPI tick boxes, edit any order in place, unticked UPI counted as not received, "OK, close the day" with cash count, closed-day summary carrying unpaid orders forward.

## Live Day check
- `live-day-check/`: screenshots of the real Day check (chatbot branch `claude/day-check-close`) with test orders:
  1. top: totals, double-entry warning, From earlier days · 2. every order with UPI ticks · 3. edit an order (Not paid option)
  4. after marking #39 paid in cash · 5. OK, close the day sheet · 6. ticking a UPI there · 7. day closed · 8. earlier-day UPI found

## Live: unpaid orders & change by UPI (`live-unpaid-change/`)

Screenshots from the real app (local test data, iPhone 13):

1. `1-cash-change-by-upi.png`: finish sheet, Cash → ₹500 handed over → change ₹160 → Sent by UPI.
2. `2-not-paid-yet.png`: finish sheet, Not paid yet with who owes it.
3. `3-today-after.png`: Orders → Today after finishing both.
4. `4-unpaid-tab.png`: Orders → Unpaid, total owed, Got UPI / Got cash.
5. `5-got-upi-and-write-off.png`: paid later by UPI; write-off confirm (owner only).
6. `6-unpaid-after.png`: list after collecting and writing off.
7–10. Day check: change sent shows as ↑ line to tick, "Paid today for earlier orders", cash drawer breakdown.
11. `11-close-sheet.png`: close sheet with the outgoing change line and drawer breakdown.

## Vouchers, refunds & bank statement match (`vouchers-refunds-statement.html`)

Full page: `vouchers-refunds-statement.png`; each phone: `vouchers-refunds-statement-1…7.png`.

1. Finish order: Voucher as a payment type (kind, code, covers all or part, rest by UPI/cash).
2. Admin → Vouchers: kinds (prepaid / discount / cost / to claim) and gift voucher balances.
3. Order ⋯ → Cancel or refund: whole or some items, reason, money back by UPI / cash / voucher.
4. Orders list: cancelled and refunded orders crossed out with who, when, why.
5. Day check → Match with bank: upload the GPay / PhonePe Business / bank statement.
6. Match results: auto-ticked, two-order clashes, bank money with no order, orders with no money.
7. Event day summary: sales after refunds, each payment type, drawer, UPI in bank, money to claim.

## Event invoice for coupon orders (`event-invoice.html`)

Full page: `event-invoice.png`; each phone: `event-invoice-1…6.png`. Organiser name and numbers are examples.

1. Orders → Unpaid → Select: filter by dates + note "coupon", select all.
2. Make invoice: bill-to (saved organisers), event, items served or per-coupon rate, GST, due date.
3. The PDF: Black Sheep details, items grouped, total in words, pay-to, page 2 order list.
4. Send: WhatsApp / Email with the PDF and a ready message, Save PDF, or a link.
5. Unpaid tab: one invoice card; Got payment (bank / UPI / cheque, TDS) marks all orders paid; reminder.
6. Admin → Settings: business details, UPI/bank, numbering, saved organisers.

## Event invoice, total only (`event-invoice-total.html`) — replaces the order-based version

Full page: `event-invoice-total.png`; each phone: `event-invoice-total-1…4.png`. Example names and numbers.

1. Admin → Invoices: owed total, New invoice, list with Sent / Paid.
2. New invoice: bill to, what it's for, total amount, GST, due date.
3. The PDF: one line, total in figures and words, pay-to.
4. Share on WhatsApp / Email / PDF; later Got payment (bank / UPI / cheque, TDS), optionally clearing the event's coupon orders from Unpaid.

## Opening cash and the cash box (`opening-cash.html`)

Full page: `opening-cash.png`; each phone: `opening-cash-1…4.png`. Example amounts.

1. First order of the day: "Cash in the box to start?", filled from what was left yesterday; Save / Do it later / No cash today.
2. Do it later: orders still go through; a yellow strip on POS until it's added.
3. Cash box: started with + cash orders − change − cash out (milk, owner took…) = should be in the box; Took cash out / Put cash in.
4. Closing: count, short/over, choose what stays for tomorrow (tomorrow's opening), rest = taken home.
