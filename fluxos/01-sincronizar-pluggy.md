---
name: sincronizar-pluggy
description: Quando a pessoa pede para atualizar, puxar ou conferir os dados do banco/cartão, ou pergunta "quando foi a última sincronização". Lê o Open Finance via Pluggy (somente leitura), atualiza o razão (planilha) e categoriza os lançamentos.
---

# Sincronizar dados bancários (Pluggy, somente leitura)

## Quando usar
- "Atualiza com a Pluggy", "puxa os dados", "quando foi a última sincronização?".
- Antes de qualquer outro fluxo que precise de números atuais.

## Antes de começar
- A conexão é **somente leitura**. Nunca tente movimentar dinheiro.
- A plataforma sincroniza sozinha, mais ou menos uma vez ao dia. **Não dá para forçar.** Se a pessoa pedir "atualiza de novo" e a sincronização não mudou, diga isso com naturalidade.

## Passo a passo
1. **Consulte a última sincronização** de cada conexão (conta, cartão) e guarde o horário, no fuso da pessoa.
2. **Puxe os lançamentos** novos desde a última leitura: conta (entradas e saídas), cartão (compras, parcelas, faturas) e saldos.
3. **Atualize o razão** (planilha da pessoa), com uma linha por lançamento. Colunas sugeridas:
   - `id` (identificador do lançamento na fonte), `data`, `descricao`, `valor`, `tipo` (entrada/saída), `origem` (conta ou cartão), `status` (pendente/efetivado), `categoria`, `bolso` (fixo/variável/extra), `parcela` (n/total, se houver), `ciclo_fatura` (mês de vencimento, se for cartão), `observacao`.
4. **Evite duplicar.** Use o `id` da fonte. Se um lançamento pendente virar efetivado, atualize a linha em vez de criar outra.
5. **Categorize** (veja abaixo). Marque o que não souber como `a confirmar`.
6. **Registre parcelas futuras** que a fonte informar (veja [`04-parcelas-futuras.md`](04-parcelas-futuras.md)).
7. **Responda curto**, assim:
   - quando foi a última sincronização de cada fonte;
   - quantos lançamentos novos entraram (em linguagem simples);
   - se há algo a confirmar, **ofereça** ver depois.

## Categorização
- Use um conjunto pequeno e estável de categorias (por exemplo: moradia, mercado, alimentação fora, transporte, veículo, saúde, assinaturas, lazer, impostos e taxas, família, outros).
- Trate **pagamento de fatura do cartão** como transferência entre bolsos, não como gasto novo. O gasto é cada compra do cartão.
- Quando uma descrição for ambígua, não adivinhe: marque `a confirmar` e junte as dúvidas para perguntar de uma vez, **só se a pessoa quiser**.
- Quando a pessoa explicar o que é um lançamento, grave isso em `observacao` e use nas próximas vezes.

## Cuidados
- Nunca mostre totais grandes logo de cara. Veja [`../regras/tom-e-linguagem.md`](../regras/tom-e-linguagem.md).
- Se uma fonte estiver sem sincronizar há muitos dias, avise com calma e diga que as contas dependem disso.
- Compras feitas depois do fechamento da fatura pertencem ao **ciclo seguinte**.
