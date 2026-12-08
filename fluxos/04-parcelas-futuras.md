---
name: parcelas-futuras
description: Quando a pessoa pergunta quais parcelas tem, quando terminam, quanto de parcelas já está comprometido nos próximos meses ou quanto falta de um financiamento. Acompanha parcelas futuras (cartão e financiamentos).
---

# Acompanhamento de parcelas futuras

## Quando usar
- "Quais são as parcelas que tenho?", "quando termina o financiamento?", "quanto já está comprometido nos próximos meses?".

## Passo a passo
1. **Sincronize** ([`01-sincronizar-pluggy.md`](01-sincronizar-pluggy.md)). A fonte informa parcelas futuras do cartão (`parcela n de total`).
2. **Monte a lista de parcelas**, uma linha por compromisso:
   - descrição, **parcela atual / total**, valor da parcela, **mês da primeira e da última parcela**, onde cai (cartão ou conta).
3. **Complete com o que a fonte não vê.** Financiamentos fora do cartão, consórcios e boletos recorrentes podem não aparecer. Pergunte, uma vez, e grave: data de início, número total de parcelas e valor.
4. **Calcule o fim**: `mês da última parcela = mês da primeira + (total − 1)`. Se a pessoa disser só "começamos a pagar em tal mês, em X anos", converta para número de parcelas e confirme.
5. **Parcelas compartilhadas**: se a parcela é dividida com outra pessoa, registre a **parte** da pessoa, não o total.
6. **Linha do tempo**: para cada mês dos próximos 12 (ou até a pessoa pedir mais), some as parcelas que caem nele. Mostre **quando o peso diminui**, porque terminar uma parcela libera folga.
7. **Resumo curto** (em proporção primeiro):
   > Hoje, cerca de [x]% da renda vai para parcelas. Em [mês] termina [descrição] e esse número cai para [y]%. Quer ver a lista?

## Cuidados
- Parcelas **entram nos fixos**, com data de fim. Veja [`../regras/contas-mentais.md`](../regras/contas-mentais.md).
- Seguro anual parcelado no cartão: ele reaparece todo ano. Trate como sazonal ([`06-custos-sazonais.md`](06-custos-sazonais.md)) e não como "parcela que acaba".
- Se a fonte e a pessoa divergirem sobre um número de parcelas, **vale o que a pessoa disser**, anote e siga em frente, sem discutir.
