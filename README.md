# 🦅 Harpy Aerie

**Personal financial planner with a behavioral foundation**

> *"Most people do not have a financial information problem. They have an emotional aversion to money."*

Harpy Aerie (Aerie) is my personal financial planner. It is built for someone who avoids looking at their money — not for someone who already has financial discipline. It does not educate. It acts.

This repository is the **design record** of the project: the vision, the behavioral principles and the architecture notes. There is **no application code here**.

---

## Where it stands

| | |
|---|---|
| **In the repository** | Design documentation: vision, modules, data model and infrastructure notes for a custom-built system (Python, AWS, Telegram). |
| **Outside the repository** | Aerie as I use it today: a personal AI assistant that reads my bank data through Pluggy (Open Finance) and helps me plan, following the behavioral principles below. |

---

## Lineage

| Year | Repository | What it was |
|------|------------|-------------|
| 2022 | [afp-miscellaneous](https://github.com/leomachadop/afp-miscellaneous) | First sketch of the **Autonomous Financial Planner (AFP)**: an event-driven AWS architecture drawing (S3, Lambda, MSK, EKS/Fargate, DynamoDB, Kinesis). Archived. |
| 2026 | **harpy-aerie** (this repo) | The idea redesigned around behavioral finance, under the name Harpy Aerie. |

---

## Behavioral principles

The foundation comes from behavioral finance: nudges and commitment devices over pure financial education (Bernardo Fonseca Nunes), with Kahneman as the theoretical base.

- The system goes to the user, not the other way around.
- No large numbers in highlight and no "you spent X% more" without invitation.
- Automatic defaults (for example, separating money into buckets on salary day) instead of daily logging or checking apps.
- Mental accounts stay separate: recurring vs. extra income, fixed vs. variable, reserve vs. investment.
- Nothing unprompted, no judgment, and never moving money without explicit confirmation.

More detail: [Vision & Behavioral Foundation](docs/vision.md).

---

## Design: planned modules

The design describes five modules driven by a **Signal Router** (LLM) that classifies each incoming signal and routes it to the right module:

| Module | Responsibility |
|--------|----------------|
| **PFM** — Personal Financial Manager | Capture, classify, enrich and analyze any financial event |
| **OPS** — Personal Organization | Capture actionable signals and keep Todoist as the source of truth |
| **FPL** — Financial Planner | Decision engine (portfolio recommendations with mandatory human confirmation) |
| **Market Analysis** | Macro context (BCB, IBGE, FEBRABAN) |
| **Investments** | B3 and Tesouro Direto tracking |

### Designed stack (design notes, not implemented here)

Python · MongoDB · AWS (Lambda, SQS FIFO, S3, EventBridge) · Ollama (local) / AWS Bedrock · Telegram Bot API · Pluggy · Todoist · Metabase

The design follows a local-first principle for the MVP: financial data stays on the machine.

---

## Documentation

- [Vision & Behavioral Foundation](docs/vision.md)
- [Architecture Overview](docs/architecture/overview.md)
- [PFM Module](docs/modules/pfm.md)
- [OPS Module](docs/modules/ops.md)
- [FPL Module](docs/modules/fpl.md)
- [Data Model](docs/data-model.md)
- [Infrastructure](docs/infrastructure.md)

---

## License

Private project.
