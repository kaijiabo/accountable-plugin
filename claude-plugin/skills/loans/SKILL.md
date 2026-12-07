---
name: loans
description: "Give a loan its starting balance and split every payment into principal and interest from the lender's own statement, so interest reaches the P&L and the loan balance is right."
---

# Loans

The books never wait on a loan's documents. A loan below zero (payments booked, amount borrowed missing) is started by the daily close from its payments, against Opening Balance Equity, and its payments stay principal. The lender's own numbers make it exact: they replace that starting balance and split each payment into principal and interest. Uploading them is the founder's choice, never a step the books wait on. Nobody from Accountable is needed.

## Find what needs it
1. `read {action: "list_loans"}`. Each loan with `needs` set has an optional to-do: payments booked as all principal, or a starting balance taken from the payments (`openingEstimated`).
2. When the founder asks about a loan, or uploads a document, offer to make it exact: the loan's transaction history or statements, a payoff letter, or Form 1098 (interest for a year). Uploads land in Documents; `read_file` reads them. Never tell the founder the books are blocked or wrong without them.

## Set it up from the lender's numbers
- `preview {action: "set_up_loan"}` with the `account`, the `lender` and the `payments` the document lists, each with `date`, `amount_cents`, `principal_cents` and `interest_cents` copied from the lender's rows. Leave out rows that move no money (an interest cancellation, a fee waived).
- Add `opening` (principal owed on a date before the first payment in these books) only when the amount borrowed isn't already booked: a loan below zero needs it, a loan whose deposit landed in a linked bank does not. A loan whose starting balance the daily close took from the payments (`openingEstimated`) is no longer below zero but still needs `opening` whenever the document shows what was owed (a starting balance, or the balance before its first row): the lender's replaces the estimate in the same change. With only payment rows, leave `opening` out: the next daily close recomputes the estimate from the split payments.
- A lender payment not in the books (paid from an account that isn't linked) is refused until it has `paid_from_account`. Ask the founder which account paid it; Owner Contributions when they paid it personally. Never guess.
- A payment from outside the books known only by its amount (a bank screenshot or a personal account the founder keeps unlinked) goes in with no `principal_cents` or `interest_cents`: the loan's rate splits it. Read the dates and amounts from the file; never invent the split.
- A yearly rate from the loan agreement goes in `rate_bps` (12.5% = 1250): later payments are then split every day without a statement.
- Read the preview: the loan should end where the lender says (zero after a payoff), and the year's interest should match the lender's letter or Form 1098. Then `run`.
- Closed months need `closed_month_reason`; the change then waits for an owner.

## A loan with no interest (a related company, a partner, family)
There is no lender statement to ask for. Only when the founder says the loan carries no interest: `set_up_loan` with the `account`, the `lender` and `rate_bps: 0`, no `payments`. Every payment stays principal and the loan's question stops. A loan below zero still needs its starting balance (`opening`): ask how much was borrowed and when. If the company lent the money instead, the account is an asset (a loan receivable): move it with `update_account` after the founder confirms. Never assume a loan is interest-free.

## Only a yearly interest figure (Form 1098, a bank's interest letter)
Ask for the statement or transaction history: one yearly number can't say which payments it came from. If the founder has nothing else, a journal entry for the year's interest is the fallback (`post_a_journal_entry`), with the letter attached.

## Worked example
```json
[
  { "tool": "read", "args": { "company": "Northwind Labs", "action": "list_loans", "input": {} }, "requires": "set_up_loan", "expect": { "path": "loans" } }
]
```
