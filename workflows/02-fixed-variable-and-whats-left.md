---
name: fixed-variable-and-whats-left
description: When the person asks how much their monthly cost is, how much is fixed and how much is variable, "quanto sobra", or wants to understand where the money goes. Separates fixed from variable costs and calculates what's left after fixed costs and installments.
---

# Fixed vs. variable and "what's left"

## When to use
- "Quanto eu tenho de custo mensal?", "tirando os gastos fixos e as parcelas, quanto sobra?", "para onde vai meu dinheiro?".

## Steps
1. **Sync** first if the data is old ([`01-sync-pluggy.md`](01-sync-pluggy.md)).
2. **Define the period**: use a window of a few full months (for example, the last 3) to avoid an atypical month. Say which one you used.
3. **Separate into pockets** ([`../rules/mental-accounts.md`](../rules/mental-accounts.md)):
   - **Fixed:** housing, utility bills, subscriptions, insurance, installments (financing, installment purchases), monthly fees.
   - **Variable:** groceries, eating out, everyday transport, leisure, one-off purchases.
   - **Seasonal:** annual taxes and renewals (see [`06-seasonal-costs.md`](06-seasonal-costs.md)). Divide by 12 to see the monthly weight.
4. **Treat one-off costs separately.** Point, one-time expenses (a big purchase, a repair) don't go into the typical monthly cost. List them separately so they don't distort it.
5. **Calculate what's left**:
   `recurring monthly income − fixed − installments − seasonal (monthly share)`
   The result is what's available for variable spending. Reserve and investment are **not** part of this calculation.
6. **Present proportions first**: for example, "cerca de metade da renda vai para fixos, um quinto para parcelas, o resto para variáveis".
7. If the person asks for amounts, show them **with the rationale**: each component, where it came from and which period was used.

## Short reply (template)
> Olhando os últimos meses, os fixos ficam em cerca de [x]% da renda, as parcelas em [y]% e os variáveis em [z]%. Sobra um pouco mais de [w]% para o dia a dia. Quer ver em reais, ou o detalhe por categoria?

## Cautions
- If the result is tight or negative, follow the framing in [`../rules/tone-and-language.md`](../rules/tone-and-language.md): one point of attention, ask whether they want to see it, and bring options.
- If something recurring isn't in the fixed costs yet (a treatment, a new subscription), **ask** whether it is recurring before including it.
- Never compare against goals.
