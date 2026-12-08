---
name: card-bill-cycle
description: When the person asks whether the card bill is covered, what the balance will be on the due day, why last month didn't cover it, or wants to understand the card cycle (paying last month's bill and living on next month's credit).
---

# Credit card bill cycle

## Context
Many people use the card as **cash flow**: they pay last month's bill with today's money and live the next month on credit. This cycle works, but it is fragile when a bill exceeds what comes in. The goal of this workflow is to see this without a scare and, little by little, get out of depending on the cycle.

## When to use
- "A fatura vai fechar?", "quanto vou ter no dia 10?", "por que não deu no mês passado?".

## Steps

### A. Check the due day
1. Sync ([`01-sync-pluggy.md`](01-sync-pluggy.md)) and note the time of the read.
2. Get: the bill's **closing day** and **due day**; the **bill amount** (closed, if available; otherwise the sum of purchases in the cycle, marked as an estimate); the **current balance** of the account that pays the bill.
3. List **expected inflows until the due date** (salary, 13th salary, fixed income) and **expected fixed outflows until then** (utility bills, installments paid from the account, bank slips).
4. Calculate:

   `balance on due day = current balance + expected inflows − expected outflows − bill`

5. If it is **zero or positive**: "a fatura fecha". Say how much slack there is as a proportion (for example, "sobra uma folga pequena").
6. If it is **negative**: follow the hard-picture framing (one point of attention, ask whether they want to see it) and bring **options**, without alarm (see below).

### B. If it isn't covered: options (not charges)
Offer, without pressing:
- Wait for an inflow that is already expected (for example, part of the 13th salary) and check again.
- Reduce variable spending until the due date, with a reference amount, not a ban.
- Postpone a fixed outflow that can change date.
- Talk to the bank about options for paying the bill (installments, or paying part of it), explaining cost and interest in plain language, and that the decision is the person's.
Record their choice.

### C. Understanding the "why" (when the person asks)
1. Compare the **closed cycle** with the month's inflow: did the bill exceed what comes in, or was it a one-off outflow that pushed it over?
2. Separate **one-time purchases**, **installments** and **annual renewals** (such as insurance) within the bill.
3. Explain in one sentence: "a fatura teve [x]% de parcelas e [y]% de compras do mês".
No guilt: the goal is to understand, not to judge.

### D. Gradual exit from the cycle (if the person wants)
Propose a step-by-step path, with a *default* and without requiring daily discipline:
1. Set a **cap on card purchases per cycle**, as a proportion of income.
2. Spread what goes on the card across **cycles**, so each bill is smaller than the month's inflow.
3. See [`05-salary-day-caixinhas.md`](05-salary-day-caixinhas.md): a "caixinha" dedicated to the bill, funded automatically on salary day.

## Cautions
- The "open" bill can be larger than the "closed" one because of last-minute purchases. Always say whether the amount is an estimate.
- Card purchases after closing go into the next bill.
- Don't use "dívida" without context ([`../rules/tone-and-language.md`](../rules/tone-and-language.md)).
