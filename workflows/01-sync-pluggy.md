---
name: sync-pluggy
description: When the person asks to update, pull or check bank/card data, or asks "quando foi a última sincronização". Reads Open Finance through Pluggy (read-only), updates the ledger (spreadsheet) and categorizes entries.
---

# Sync bank data (Pluggy, read-only)

## When to use
- "Atualiza com a Pluggy", "puxa os dados", "quando foi a última sincronização?".
- Before any other workflow that needs current numbers.

## Before you start
- The connection is **read-only**. Never try to move money.
- The platform syncs on its own, about once a day. **It cannot be forced.** If the person asks to "atualiza de novo" and the sync hasn't changed, say so naturally.

## Steps
1. **Check the last sync** of each connection (account, card) and note the time, in the person's time zone.
2. **Pull new entries** since the last read: account (inflows and outflows), card (purchases, installments, bills) and balances.
3. **Update the ledger** (the person's spreadsheet), one row per entry. Suggested columns:
   - `id` (entry identifier at the source), `data`, `descricao`, `valor`, `tipo` (inflow/outflow), `origem` (account or card), `status` (pending/posted), `categoria`, `bolso` (fixed/variable/extra), `parcela` (n/total, if any), `ciclo_fatura` (due month, if card), `observacao`.
4. **Avoid duplicates.** Use the source `id`. If a pending entry becomes posted, update the row instead of creating another.
5. **Categorize** (see below). Mark what you don't know as `a confirmar`.
6. **Record future installments** reported by the source (see [`04-future-installments.md`](04-future-installments.md)).
7. **Reply briefly**, covering:
   - when each source was last synced;
   - how many new entries came in (in plain language);
   - if there is something to confirm, **offer** to look at it later.

## Categorization
- Use a small, stable set of categories (for example: housing, groceries, eating out, transport, vehicle, health, subscriptions, leisure, taxes and fees, family, other).
- Treat a **card bill payment** as a transfer between pockets, not as new spending. The spending is each card purchase.
- When a description is ambiguous, don't guess: mark it `a confirmar` and collect the questions to ask all at once, **only if the person wants to**.
- When the person explains what an entry is, save it in `observacao` and use it next time.

## Cautions
- Never show big totals up front. See [`../rules/tone-and-language.md`](../rules/tone-and-language.md).
- If a source hasn't synced for many days, mention it calmly and say the calculations depend on it.
- Purchases made after the statement closes belong to the **next cycle**.
