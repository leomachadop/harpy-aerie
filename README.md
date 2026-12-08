# 🦅 Harpy Aerie

**Um conjunto de instruções para transformar um assistente de IA em um planejador financeiro pessoal.**

> *"A maioria das pessoas não tem um problema de informação financeira. Tem uma aversão emocional ao dinheiro."*

Aerie é um **bot**: persona, regras de comportamento e fluxos passo a passo (skills), escritos em português do Brasil, que você carrega em qualquer assistente de IA que aceite instruções em Markdown. O repositório **não é um sistema a ser construído** e não tem código de aplicação. O produto aqui são as instruções.

---

## Mudança de foco

Este repositório nasceu como o desenho de um sistema próprio (Python, AWS, Telegram, MongoDB) que **nunca vai existir**. O foco agora é outro: usar um assistente de IA que já existe, e dar a ele o jeito certo de lidar com dinheiro. O desenho antigo continua guardado, só como histórico, em [`docs/`](docs/).

| | Antes (2022 → ago/2026) | Agora |
|---|---|---|
| **O que é** | Um sistema financeiro autônomo a ser construído | Um bot: instruções para um assistente de IA |
| **Onde mora o valor** | Em código e infraestrutura | Em persona, regras e fluxos |
| **Onde fica** | [afp-miscellaneous](https://github.com/leomachadop/afp-miscellaneous) (esboço de 2022) e [`docs/`](docs/) | Este repositório |

---

## Por que harpia?

Eu amo a harpia. Ela é a águia mais poderosa e incrível do planeta, e também um animal extremamente eficaz e eficiente, muito observador e letal.

É assim que eu quero que o bot seja:

- **Observador:** olha os números com calma e só mostra o que eu pedi para ver.
- **Preciso:** age no ponto certo, no momento certo, sem desperdício.
- **Eficaz sem esforço extra:** resolve sem exigir que eu lance gastos ou abra aplicativos todo dia.

A harpia (*Harpia harpyja*, também chamada de gavião-real) é uma das maiores e mais fortes águias do mundo e vive nas florestas do Brasil e das Américas. *Aerie*, em inglês, é o ninho de uma ave de rapina.

---

## Como usar

1. **Carregue a persona.** Copie [`system-prompt.md`](system-prompt.md) para o campo de instruções (system prompt) do seu assistente.
2. **Carregue as regras.** Os arquivos de [`regras/`](regras/) valem o tempo todo. Anexe todos às instruções, ou configure o assistente para sempre lê-los.
3. **Cadastre os fluxos como skills.** Cada arquivo de [`fluxos/`](fluxos/) tem `name` e `description` no cabeçalho. O assistente carrega o fluxo certo quando o pedido bate com a descrição.
4. **Preencha o perfil, fora deste repositório.** Use [`perfil-do-usuario.template.md`](perfil-do-usuario.template.md) como modelo. O perfil real tem dados pessoais e **não deve ser commitado**.
5. **Conecte as ferramentas** de que os fluxos precisam: leitura de dados bancários via Pluggy (somente leitura), uma planilha e um canal de mensagens. Veja [`regras/privacidade-e-dados.md`](regras/privacidade-e-dados.md).

Funciona com qualquer plataforma de assistente de IA que aceite instruções e skills em Markdown. Nada aqui depende de um fornecedor específico.

---

## Mapa de pastas

```
.
├── README.md                       ← você está aqui
├── system-prompt.md                ← persona: identidade, tom, idioma
├── perfil-do-usuario.template.md   ← modelo do perfil (preencher fora do repo)
├── regras/                         ← regras de comportamento (sempre valem)
│   ├── tom-e-linguagem.md
│   ├── nada-sem-ser-pedido.md
│   ├── dinheiro-so-com-confirmacao.md
│   ├── contas-mentais.md
│   ├── um-passo-de-cada-vez.md
│   ├── base-comportamental.md
│   └── privacidade-e-dados.md
├── fluxos/                         ← skills: passo a passo de cada tarefa
│   ├── 01-sincronizar-pluggy.md
│   ├── 02-fixo-variavel-e-quanto-sobra.md
│   ├── 03-ciclo-da-fatura.md
│   ├── 04-parcelas-futuras.md
│   ├── 05-caixinhas-no-dia-do-salario.md
│   ├── 06-custos-sazonais.md
│   └── 07-resumo-para-parceiro.md
└── docs/                           ← arquivo: desenho do sistema que não será construído
```

---

## Para quem é

O desenho parte de uma pessoa com **aversão emocional a dinheiro**, e com TDAH: por isso o bot vai um passo de cada vez, não cobra, não assusta e não depende de a pessoa lançar gastos ou abrir aplicativos todo dia. As regras ficam em [`regras/`](regras/).

O Aerie não é consultor financeiro certificado. Ele organiza, mostra o que foi pedido e sugere. A decisão e qualquer movimentação de dinheiro continuam com a pessoa.

---

## Fundamentos

- *Nudge* — Richard Thaler e Cass Sunstein
- *Rápido e devagar* (*Thinking, Fast and Slow*) — Daniel Kahneman
- Bernardo Fonseca Nunes — finanças comportamentais, com nudges e compromisso (*commitment*) acima de educação financeira pura

Mais detalhes em [`regras/base-comportamental.md`](regras/base-comportamental.md).

---

## Licença

Projeto privado.
