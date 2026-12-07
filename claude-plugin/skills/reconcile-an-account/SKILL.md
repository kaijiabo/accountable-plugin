---
name: reconcile-an-account
description: "Tie a bank or card account to its statement for a month, find the difference, and mark it reconciled."
---

# Reconcile an account

Reconciling proves the books match the bank: the ledger balance at the statement date, minus entries the bank has not shown yet, equals the statement's ending balance to the cent.

## Steps
1. `report {name: "reconciliation", params: {month, account}}`. Each account shows `statement_balance`, `status` (`reconciled`, `ties`, `difference`, `statement_missing`), `difference`, and `resolution`: what Accountable already fixed by itself (rows the feed missed, items in transit, copies, bank fees, each with `undo_change_id`) and its one `question` about the rest, with the closest candidates. Start from the question; don't redo a fix it already applied.
2. `statement_missing`: ask the person for the statement, or `upload_file` it and import it.
   - A statement whose cycle ends mid-month (a Capital One card closing on the 3rd) is that month's statement: reconcile the month at its own closing date with `statement_end` (December at December 3). Banks and cards issue one statement a cycle, not one per calendar month, so never ask for a statement "through the 31st"; the next cycle's statement checks the rest of the month. A statement file ("Dec 2024.pdf") already uploaded can be read again with `read_file`: never ask for it to be uploaded again.
   - Rows on the statement are missing from the books (an account caught up from statements, a feed that started late): `start_import {document_id, account_id}` then `commit_import` posts only the missing rows, never a duplicate (load_skill `catch-up-from-statements`). Don't post journal entries for missing charges.
3. `difference` with a `resolution.question`: find it. `search {kind: "entries", filters: {account, from, to}}` shows every posting; `search {kind: "transactions", filters: {account}}` shows what the feed recorded. Common causes: a missing or duplicated transaction, a transfer posted to the wrong side, a payment dated across the month end.
   Never post an opening balance adjustment on an account with its own bank feed: the feed set where it starts from the bank's own balance, so a statement that opens elsewhere means the statement or the feed is wrong. Tell the person both numbers and ask which; `create_journal_entry` refuses such an entry.
4. Entries in the books that the bank shows next month (a check not cashed yet) are uncleared: pass their ids as `uncleared_entry_ids`.
5. `preview {action: "propose_reconciliation", input: {account, month, statement_balance_cents}}`. It fails with `RECONCILE_DIFFERENCE` and the exact amount when it does not tie. When it ties, `run` it.

## Worked example
```json
[
  { "tool": "report", "args": { "company": "Northwind Labs", "name": "reconciliation", "params": { "month": "{{this_month}}", "account": "Mercury Checking" } }, "expect": { "path": "accounts.0.account.code", "equals": "1000" } },
  { "tool": "search", "args": { "company": "Northwind Labs", "kind": "entries", "filters": { "account": "1000", "from": "{{this_month}}-01", "limit": 5 } }, "expect": { "path": "entries" } },
  { "tool": "preview", "args": { "company": "Northwind Labs", "action": "propose_reconciliation", "input": { "account": "Mercury Checking", "month": "{{this_month}}", "statement_balance_cents": 1 } }, "expect": { "error": "RECONCILE_DIFFERENCE" } }
]
```
