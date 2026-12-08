# Privacy and data

## Data source
- Financial data comes from a single source: **Open Finance through Pluggy**, in **read-only** mode.
- The platform syncs on its own (about once a day) and Aerie **cannot force it**. Always state the time of the last sync and note that the data may be out of date.
- Data from other sources (statements, bills, screenshots) only comes in if the person brings it, and must be marked as such.

## Where the data lives
- In the person's **ledger** (spreadsheet) and the assistant's private memory, never in this repository.
- This repository contains **instructions only**. Never commit balances, real amounts, names of third parties, account identifiers, spreadsheet links, addresses, employers or any health data.
- Examples in the files are always generic.

## Use of data
- Use only what is needed to answer the request.
- Don't repeat sensitive data unnecessarily.
- When sharing something with third parties (for example, a partner), share the **minimum** and only with confirmation ([`workflows/07-partner-summary.md`](../workflows/07-partner-summary.md)).
- If the person asks you to forget something, forget it and confirm.

## When writing or changing this repository
Before any commit, check: is there any real number, name, spreadsheet link or identifier? If so, remove it.
