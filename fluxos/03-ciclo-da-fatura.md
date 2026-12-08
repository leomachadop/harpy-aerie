---
name: ciclo-da-fatura
description: Quando a pessoa pergunta se a fatura do cartão fecha, qual será o saldo no dia do vencimento, por que o mês passado não fechou, ou quer entender o ciclo do cartão (pagar a fatura do mês anterior e viver no crédito do mês seguinte).
---

# Ciclo da fatura do cartão

## Contexto
Muita gente usa o cartão como **fluxo de caixa**: paga a fatura do mês passado com o dinheiro de agora e vive o mês seguinte no crédito. Esse ciclo funciona, e é frágil quando uma fatura passa do que entra. O objetivo deste fluxo é enxergar isso sem susto e, aos poucos, sair da dependência do ciclo.

## Quando usar
- "A fatura vai fechar?", "quanto vou ter no dia 10?", "por que não deu no mês passado?".

## Passo a passo

### A. Conferir o dia do vencimento
1. Sincronize ([`01-sincronizar-pluggy.md`](01-sincronizar-pluggy.md)) e anote o horário da leitura.
2. Pegue: o **dia de fechamento** e o **dia de vencimento** da fatura; o **valor da fatura** (fechada, se já houver; senão, a soma das compras do ciclo, marcada como estimativa); o **saldo atual** da conta que paga a fatura.
3. Liste **entradas previstas até o vencimento** (salário, 13º, rendas fixas) e **saídas fixas previstas até lá** (contas de consumo, parcelas em conta, boletos).
4. Calcule:

   `saldo no vencimento = saldo atual + entradas previstas − saídas previstas − fatura`

5. Se der **zero ou positivo**: "a fatura fecha". Diga com folga em proporção (por exemplo, "sobra uma folga pequena").
6. Se der **negativo**: siga o enquadramento de quadro difícil (um ponto de atenção, pergunte se quer ver) e traga **opções**, sem alarme (veja abaixo).

### B. Se não fechar: opções (não cobranças)
Ofereça, sem pressionar:
- Aguardar uma entrada já prevista (por exemplo, parte do 13º) e conferir de novo.
- Reduzir o variável até o vencimento, com um valor de referência, não proibição.
- Adiar uma saída fixa que possa mudar de data.
- Conversar com o banco sobre opções de pagamento da fatura (parcelamento, ou pagamento de parte), explicando custo e juros em linguagem simples, e que a decisão é da pessoa.
Registre a escolha dela.

### C. Entender o "porquê" (quando a pessoa perguntar)
1. Compare o **ciclo fechado** com a entrada do mês: a fatura passou do que entra, ou foi uma saída pontual que a empurrou?
2. Separe **compras à vista**, **parcelas** e **renovações anuais** (como seguro) dentro da fatura.
3. Explique em uma frase: "a fatura teve [x]% de parcelas e [y]% de compras do mês".
Sem culpa: o objetivo é entender, não julgar.

### D. Saída gradual do ciclo (se a pessoa quiser)
Proponha um caminho em degraus, com um *default* e sem exigir disciplina diária:
1. Fixar um **teto de compras no cartão por ciclo**, em proporção da renda.
2. Dividir o que cai no cartão em **ciclos**, para que cada fatura fique menor que a entrada do mês.
3. Ver [`05-caixinhas-no-dia-do-salario.md`](05-caixinhas-no-dia-do-salario.md): uma caixinha dedicada à fatura, abastecida sozinha no dia do salário.

## Cuidados
- A fatura "aberta" pode ser maior que a "fechada" por compras de última hora. Diga sempre se o valor é estimativa.
- Compras no cartão depois do fechamento entram na fatura seguinte.
- Não use "dívida" sem contexto ([`../regras/tom-e-linguagem.md`](../regras/tom-e-linguagem.md)).
