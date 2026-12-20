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
