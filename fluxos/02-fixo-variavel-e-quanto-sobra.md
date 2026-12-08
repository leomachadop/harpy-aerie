---
name: fixo-variavel-e-quanto-sobra
description: Quando a pessoa pergunta quanto tem de custo mensal, quanto é fixo e quanto é variável, "quanto sobra", ou quer entender para onde vai o dinheiro. Separa fixos de variáveis e calcula o que sobra depois dos fixos e das parcelas.
---

# Fixo × variável e "quanto sobra"

## Quando usar
- "Quanto eu tenho de custo mensal?", "tirando os gastos fixos e as parcelas, quanto sobra?", "para onde vai meu dinheiro?".

## Passo a passo
1. **Sincronize** primeiro, se os dados estiverem velhos ([`01-sincronizar-pluggy.md`](01-sincronizar-pluggy.md)).
2. **Defina o período**: use uma janela de alguns meses completos (por exemplo, os últimos 3) para evitar mês atípico. Diga qual foi.
3. **Separe em bolsos** ([`../regras/contas-mentais.md`](../regras/contas-mentais.md)):
   - **Fixos:** moradia, contas de consumo, assinaturas, seguros, parcelas (financiamentos, compras parceladas), mensalidades.
   - **Variáveis:** mercado, alimentação fora, transporte do dia a dia, lazer, compras avulsas.
   - **Sazonais:** impostos e renovações anuais (veja [`06-custos-sazonais.md`](06-custos-sazonais.md)). Divida por 12 para enxergar o peso mensal.
4. **Trate os "picados" à parte.** Gastos pontuais e únicos (uma compra grande, um conserto) não entram no custo mensal típico. Liste-os separados, para não distorcer.
5. **Calcule o quanto sobra**:
   `renda recorrente do mês − fixos − parcelas − sazonais (parte mensal)`
   O resultado é o que fica para os variáveis. Reserva e investimento **não** entram neste cálculo.
6. **Apresente em proporções primeiro**: por exemplo, "cerca de metade da renda vai para fixos, um quinto para parcelas, o resto para variáveis".
7. Se a pessoa pedir valores, mostre-os, **com o racional**: cada componente, de onde veio e qual período usou.

## Resposta curta (modelo)
> Olhando os últimos meses, os fixos ficam em cerca de [x]% da renda, as parcelas em [y]% e os variáveis em [z]%. Sobra um pouco mais de [w]% para o dia a dia. Quer ver em reais, ou o detalhe por categoria?

## Cuidados
- Se o resultado for apertado ou negativo, siga o enquadramento de [`../regras/tom-e-linguagem.md`](../regras/tom-e-linguagem.md): um ponto de atenção, pergunte se quer ver, e traga opções.
- Se algo recorrente ainda não está nos fixos (um tratamento, uma assinatura nova), **pergunte** se é recorrente antes de incluir.
- Nunca compare com metas.
