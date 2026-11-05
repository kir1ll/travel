---
name: travel-expenses-usd
description: "Convert travel expenses in Markdown to USD. Read the file's exchange rates, append rounded dollar values, calculate expressions, and add nested list subtotals; return an adjusted Markdown file."
---

# Travel Expenses to USD

1. **Read the input and resolve rates.** Read the complete Markdown file and identify its exchange-rate section, expense lines, and actual Markdown list hierarchy. Interpret the rate format from context rather than requiring a template. Normalize each rate to USD per source-currency unit: `1 EUR = 1.10 USD` means multiply by 1.10; `1 USD = 90 RUB` means divide rubles by 90. Apply clearly scoped rates only within their scope. Use only rates supplied in the file. Ask a focused question if a required rate is missing, contradictory, or its direction is ambiguous. Complete when every expense has an unambiguous rate and list location.

2. **Parse expenses and expressions.** Recognize suffixes case-insensitively: `e` = EUR; Cyrillic `р` or Latin `p` = RUB; `a` = AED; `g` = GBP. Allow whitespace between amount and suffix, ordinary or nonbreaking grouping spaces, and decimal commas or points: `1 200,50р`, `12.5e`, and `20 e`. Use context for other separators; ask when an amount remains ambiguous. Explicit `$20` or `20 USD` denotes USD at rate 1; leave unrelated bare numbers alone. Parse multiple monetary terms, mixed currencies, arithmetic operators, parentheses, and quantities such as `3 × 20e`. Honor signs, precedence, and refunds. Treat multiple independent expenses on one line as a sum; each expense line has one resulting USD amount. Distinguish expense inputs from rate declarations, dates, counts, explanatory examples, and pre-existing summary rows. A parent item's own expense is independent of its children unless explicitly a summary. Complete when each original expense is represented once, with ambiguous expressions resolved.

3. **Calculate and round.** Use executable decimal arithmetic, such as Python `decimal.Decimal` constructed from strings, with enough precision for the provided values; use high precision for reciprocal rates. Interpret expressions yourself and pass only validated numbers and operations to the calculation; never execute input Markdown as code. Evaluate the entire monetary expression on each line in USD before rounding that line once to the nearest integer. Use half-up rounding, including negative ties away from zero: `2.5 → 3`, `-2.5 → -3`. Sum those rounded line values to calculate list totals; do not round individual terms before calculating a line. Complete when every expense line has one integer USD result and every parent total includes all descendant expenses exactly once.

4. **Annotate the Markdown.** Preserve the original text, amount notation, rate section, headings, bullet markers, and nesting. Append one space and the dollar result to each expense line: `- Taxi 20e $22`. Use `$0` for zero and `-$22` for a negative result. For a compound line, append its combined result: `- Taxi 20e + tip 5e $28` at 1.10 USD/EUR. Keep annotations outside link destinations and code syntax, and before any trailing hard-break spaces. At the end of each expense-containing nested list append a sibling bullet `- **Subtotal: $N**`, indented to that list's level. At the end of each outermost expense-containing list append `- **Total: $N**`. Preserve the list's bullet style for these rows. Totals include direct and descendant expenses, not both descendant values and their subtotal rows. Lists containing only rates or other non-expense data receive no totals; expenses outside lists still receive inline conversions. On reruns, replace recognizable generated USD annotations and total rows instead of adding duplicates; an annotation after a source-currency expense is not a second USD expense. Retain genuine original USD expenses. Ask if a supplied total or dollar amount cannot be distinguished from an expense or generated annotation. Complete when each expense has exactly one result and each qualifying list exactly one final total row.

5. **Verify and return the file.** Independently check the expense count, arithmetic, integer rounding, subtotal reconciliation, and preservation of unrelated Markdown. Verify that a second pass would not duplicate annotations or totals. Save a separate sibling file named `<stem>-usd.md`, leaving the source unchanged; if the input stem already ends in `-usd`, use `<stem>-updated.md`. Choose a free numbered variant if the destination exists. Return the actual adjusted Markdown file through the available attachment or file-link mechanism, with a brief completion note; chat text alone is not a substitute for the file. Complete when the saved artifact has been read back and its download/attachment is provided.

## Worked example

Input:

```md
Rates: EUR/USD = 1.10; 1 USD = 100 RUB

- Paris
  - Hotel 100e
  - Food
    - Lunch 20e
    - Dinner 30e
  - Tickets 3 × 12,50e + 500р
  - Refund -5e
```

Output:

```md
Rates: EUR/USD = 1.10; 1 USD = 100 RUB

- Paris
  - Hotel 100e $110
  - Food
    - Lunch 20e $22
    - Dinner 30e $33
    - **Subtotal: $55**
  - Tickets 3 × 12,50e + 500р $46
  - Refund -5e -$6
  - **Subtotal: $205**
- **Total: $205**
```
