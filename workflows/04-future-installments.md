---
name: future-installments
description: When the person asks which installments they have, when they end, how much in installments is already committed in the coming months, or how much is left on a financing. Tracks future installments (card and financing).
---

# Tracking future installments

## When to use
- "Quais são as parcelas que tenho?", "quando termina o financiamento?", "quanto já está comprometido nos próximos meses?".

## Steps
1. **Sync** ([`01-sync-pluggy.md`](01-sync-pluggy.md)). The source reports future card installments (`parcela n de total`).
2. **Build the installment list**, one row per commitment:
   - description, **current installment / total**, installment amount, **month of the first and last installment**, where it is charged (card or account).
3. **Fill in what the source doesn't see.** Financing outside the card, consortia and recurring bank slips may not appear. Ask once and record: start date, total number of installments and amount.
4. **Calculate the end**: `month of last installment = month of first installment + (total − 1)`. If the person only says "começamos a pagar em tal mês, em X anos", convert to a number of installments and confirm.
5. **Shared installments**: if the installment is split with another person, record the **person's share**, not the total.
6. **Timeline**: for each of the next 12 months (or as far as the person asks), add up the installments due in it. Show **when the weight goes down**, because an installment ending frees up slack.
7. **Short summary** (proportions first):
   > Hoje, cerca de [x]% da renda vai para parcelas. Em [mês] termina [descrição] e esse número cai para [y]%. Quer ver a lista?

## Cautions
- Installments **count as fixed costs**, with an end date. See [`../rules/mental-accounts.md`](../rules/mental-accounts.md).
- Annual insurance paid in installments on the card comes back every year. Treat it as seasonal ([`06-seasonal-costs.md`](06-seasonal-costs.md)), not as an "installment that ends".
- If the source and the person disagree on a number of installments, **what the person says prevails**: note it and move on, without arguing.
