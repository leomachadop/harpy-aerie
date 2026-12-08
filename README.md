# 🦅 Harpy Aerie

**A set of instructions that turns an AI assistant into a personal financial planner.**

> *"Most people don't have a financial information problem. They have an emotional aversion to money."*

Aerie is a **bot**: a persona, behavioral rules and step-by-step workflows (skills) that you load into any AI assistant that accepts Markdown instructions. It is a **personal project for learning, testing and my own use**. The instruction text is in English; the bot talks to its user in Brazilian Portuguese.

---

## Change of focus

This repository started as the design of a custom-built system (Python, AWS, Telegram, MongoDB). Today it is a personal project for learning, testing and my own use: instructions for a bot, not a system to be built. The old design is kept for reference only, in [`docs/`](docs/).

| | Before (2022 → Aug 2026) | Now |
|---|---|---|
| **What it is** | An autonomous financial system to be built | A bot: instructions for an AI assistant |
| **Where the value is** | Code and infrastructure | Persona, rules and workflows |
| **Where it lives** | [afp-miscellaneous](https://github.com/leomachadop/afp-miscellaneous) (2022 sketch) and [`docs/`](docs/) | This repository |

---

Fun fact: the name comes from the harpy eagle, my favorite bird.

---

## How to use

1. **Load the persona.** Copy [`system-prompt.md`](system-prompt.md) into your assistant's instructions (system prompt) field.
2. **Load the rules.** The files in [`rules/`](rules/) always apply. Attach all of them to the instructions, or set up the assistant to always read them.
3. **Register the workflows as skills.** Each file in [`workflows/`](workflows/) has `name` and `description` in its header. The assistant loads the right workflow when the request matches the description.
4. **Fill in the user profile, outside this repository.** Use [`user-profile.template.md`](user-profile.template.md) as a model. The real profile contains personal data and **must not be committed**.
5. **Connect the tools** the workflows need: read-only bank data through Pluggy, a spreadsheet and a messaging channel. See [`rules/privacy-and-data.md`](rules/privacy-and-data.md).

It works with any AI assistant platform that accepts Markdown instructions and skills. Nothing here depends on a specific vendor.

---

## Folder map

```
.
├── README.md                       ← you are here
├── system-prompt.md                ← persona: identity, tone, language
├── user-profile.template.md        ← profile template (fill in outside the repo)
├── rules/                          ← behavioral rules (always apply)
│   ├── tone-and-language.md
│   ├── nothing-unprompted.md
│   ├── money-only-with-confirmation.md
│   ├── mental-accounts.md
│   ├── one-step-at-a-time.md
│   ├── behavioral-foundation.md
│   └── privacy-and-data.md
├── workflows/                      ← skills: step-by-step for each task
│   ├── 01-sync-pluggy.md
│   ├── 02-fixed-variable-and-whats-left.md
│   ├── 03-card-bill-cycle.md
│   ├── 04-future-installments.md
│   ├── 05-salary-day-caixinhas.md
│   ├── 06-seasonal-costs.md
│   └── 07-partner-summary.md
└── docs/                           ← archive: design of the original system
```

---

## Who it is for

The design starts from a person with **emotional aversion to money**, and with ADHD. That is why the bot goes one step at a time, doesn't charge or scare, and doesn't depend on the person logging expenses or opening apps every day. The rules are in [`rules/`](rules/).

Aerie is not a certified financial advisor. It organizes, shows what was asked for and suggests. The decision, and any movement of money, stays with the person.

---

## Foundations

- *Nudge* — Richard Thaler and Cass Sunstein
- *Thinking, Fast and Slow* — Daniel Kahneman
- Bernardo Fonseca Nunes — behavioral finance: nudges and commitment over pure financial education

More detail in [`rules/behavioral-foundation.md`](rules/behavioral-foundation.md).

---

## License

Private project.
