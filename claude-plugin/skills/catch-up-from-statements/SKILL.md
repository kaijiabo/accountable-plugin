---
name: catch-up-from-statements
description: "Add the rows a bank or card account is missing from statement PDFs or CSVs already in Documents, without duplicates, and reconcile each statement at its closing date."
---

# Catch an account up from its statements

A founder uploads a year of card or bank statements and asks to "catch up", "fill in what's missing" or "reconcile from the statements". The import does the comparing: it reads every row of the statement, skips each one the books already hold (the same amount within a day, or a few days on a card from the same vendor, each matched once, so two same-day rides both count), and checks that the rows add up to the statement's balances. You never need to compare rows by hand, and an import never posts a row twice.

## Steps
1. `search {kind: "documents", filters: {search: "<card or month>"}}` (or `list_documents`): the statements (`kind: "statement"`), with the period and balances read from each. Work one statement at a time, in date order.
2. `start_import {document_id, account_id}`. It reads the PDF's pages itself, so a statement whose `read_file` text came back garbled or empty still imports: never ask for a CSV or a better copy because of the text. Pick the account from the card's last four digits; a replacement card (new number, same card) continues on the account that holds its history until the new card's own feed starts.
3. `get_import {import_id}`: `balance_check` says whether the rows add up, `counts` how many are new and how many the books already have, and `books_check` whether the books tie to the closing balance after it. Fix a wrong account or period with `update_import`. Rows that don't add up because the reading missed some (`row_count` well under the statement's lines): `start_import` the same document again for a fresh reading, and commit the one that adds up; never fill the gap with journal entries. A card statement on a bank account: switch the account first (`update_account` with type `liability`, subtype `credit_card`; its history stays), then import.
4. `commit_import {import_id}`. Only the new rows post; each import is one change that can be undone. It also files the statement with that month's reconciliation.
5. `get_reconciliation_status {month, account}` for the month the statement closes in, then `propose_reconciliation` with `statement_end` set to the statement's own closing day (a card closing on the 3rd reconciles at the 3rd) and `statement_balance_cents`. Rows the books have on or before that day that the statement shows on the next one go in `uncleared_entry_ids`.
6. A statement that still doesn't tie: say the exact difference and which rows are behind it. Never post a balance-only entry to make it tie, and never guess whether a charge is business or personal: new merchants stay in review for the person.
7. Many statements are long work. Do as many as fit, then say which months are done and which are left; the person replies "continue".

## Worked example
```json
[
  { "tool": "search", "args": { "company": "Northwind Labs", "kind": "documents", "filters": { "limit": 5 } }, "expect": { "path": "documents" } },
  { "tool": "read", "args": { "company": "Northwind Labs", "action": "get_reconciliation_status", "input": { "month": "{{this_month}}", "account": "Brex Card" } }, "expect": { "path": "accounts.0.account" } }
]
```
