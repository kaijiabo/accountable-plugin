---
name: close-a-month
description: "Work the month's checklist (feeds, categories, reconciliations, report) and close it."
---

# Close a month

Closing locks a month: nothing posts to it again except through one logged reopen, change and relock. `propose_close` closes it; it fails at preview with `CLOSE_BLOCKED` until the checklist is done, and the error lists what is still open.

## Steps
1. `report {name: "close_status"}`: `closed_through` and `next_month_to_close`. Close months in order. `daily.closed_through_day` is the day the books are closed through: each night every bank and card account is tied to its bank's balance for the day. `daily.first_open_day` names why the next day is open ("Brex Card is $45.00 off", "3 questions") with a `fix_url`. `report {name: "day_closes", params: {month}}` lists each day and every account's bank and ledger balance; after fixing a reason, `run {action: "check_day_closes"}` closes the day at once instead of tonight. A month whose every day is closed locks by itself on the 1st when the owner left "Lock automatically" on.
2. `report {name: "close_checklist", params: {month}}`: `blocking` names every open item: uncategorized transactions, transactions to review, accounts that do not tie to their statement, missing statements, and the month-end report.
3. `report {name: "feed_health"}`: a stale or broken feed means missing transactions. Stop and tell the person.
4. Work each blocking item:
   - Uncategorized or to review: `search {kind: "transactions", filters: {from, to, uncategorized_only: true}}`, then load `categorize-for-this-company` or `answer-review-questions`.
   - Reconciliation: `report {name: "reconciliation"}`, then load `reconcile-an-account`.
   - Statements and the month-end report need a person in Accountable: say which ones.
   - What moved: the `get_flux` action lists the month's material accounts; `explain_flux` drafts the missing explanations from the entries. A person marks them reviewed, and reviewed ones go in the month-end report.
   - Accruals: the `list_accrual_suggestions` action shows spend that happened but is not booked. Tell the person which to approve, or `run` `accept_accrual_suggestion` when they asked you to.
5. `report {name: "bs", params: {to: month}}`: `totals.difference` must be $0.00. Read `warnings[]`.
6. `preview {action: "propose_close", input: {month}}`. If it returns `CLOSE_BLOCKED`, go back to step 2. Otherwise `run` it: closing applies at once under the default rules (an owner can make it wait), and the result is `applied`, or `pending_approval` with an `approval_url`.
7. For a waiting close, `get {kind: "proposal", id}` later shows `applied` (closed) or `rejected` with the reason.

## Common errors
- `CLOSE_BLOCKED`: the message and `details.blocking` list what is still open.
- `PERIOD_ALREADY_CLOSED`: nothing to do.
- `FORBIDDEN`: members and viewers cannot close months; an owner, admin or accountant must connect.

## Worked example
```json
[
  { "tool": "report", "args": { "company": "Northwind Labs", "name": "close_status" }, "expect": { "path": "current_month" } },
  { "tool": "report", "args": { "company": "Northwind Labs", "name": "close_checklist", "params": { "month": "{{this_month}}" } }, "expect": { "path": "blocking" } },
  { "tool": "report", "args": { "company": "Northwind Labs", "name": "reconciliation", "params": { "month": "{{this_month}}" } }, "expect": { "path": "accounts.0.account.name" } },
  { "tool": "report", "args": { "company": "Northwind Labs", "name": "bs", "params": { "to": "{{last_month}}" } }, "expect": { "path": "data.totals.difference.amount_cents", "equals": 0 } },
  { "tool": "preview", "args": { "company": "Northwind Labs", "action": "propose_close", "input": { "month": "{{this_month}}" } }, "expect": { "error": "CLOSE_BLOCKED" } }
]
```
