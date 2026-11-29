# Contracts and costs

![Contract page with cost history and reminder](https://raw.githubusercontent.com/BrainX9/contracts-manager/main/docs/screenshots/contract-detail.png)

## A contract

A contract has a name, a **contract partner** and a **category**; consumer, payment method, start date, term, contract number, a short description and notes are optional. Every contract gets an automatic **reference** per year, e.g. `20260001`, which is also used for the folder of its documents.

Notes support **Markdown** (headings, lists, links, tables) – see [Notes with Markdown](https://github.com/BrainX9/contracts-manager/blob/main/docs/configuration.md#notes-with-markdown).

## Costs and price changes

Costs are stored as **cost entries**, each with an amount, a **valid from** date and a **payment interval** (weekly, monthly, quarterly, yearly).

- When the price changes, **add a new entry** with the date from which the new price applies – do not overwrite the old one. The contract always uses the newest entry that is not in the future, and the cost history shows how the price developed.
- Totals are calculated per month and per year from all intervals (e.g. a yearly amount counts as one twelfth per month).
- A cost entry can be linked to a document of the contract, e.g. the invoice or the letter announcing the price change.

## Status

| Dot | Status | Use it when |
|---|---|---|
| 🟢 | Active | the contract runs (default) |
| 🟠 | Notice sent | you have sent the cancellation and wait for the confirmation |
| 🔴 | Cancelled | the cancellation is confirmed; set **Cancelled as of** |
| ⚪ | Archived | the contract has ended and is only kept for reference |

Cancelled contracts still count in the totals, because you usually pay until the end. **Archive** them once they have ended: archived contracts disappear from the overview, are hidden in the contract list by default, never count in totals and send no reminders. [Details](https://github.com/BrainX9/contracts-manager/blob/main/docs/configuration.md#contract-status)

## Term and notice period

Since 0.13.0 a contract can also have a **notice period** (days, weeks or months) and an **automatic renewal** (e.g. 12 months). With start date and term, the contract page then shows **Current term until** and **Cancel by** – also after renewals. Example: start 1 July 2025, 24 months, 1 month notice → term until 30 June 2027, cancel by 30 May 2027. A [reminder](Reminders-and-Email) can email you before that date. The calculation goes back exactly by the notice period; check your contract for special rules and cancel early if in doubt. [Details](https://github.com/BrainX9/contracts-manager/blob/main/docs/configuration.md#term-and-notice-period)

## Predecessor and successor

When a contract replaces another (new tariff, new insurer), link them in the contract form under **Predecessor and successor**. Both contracts then show the link. Only contracts you can edit can be linked. [Details](https://github.com/BrainX9/contracts-manager/blob/main/docs/configuration.md#predecessor-and-successor)

## Finding contracts

![Contracts with live search, filters and totals](https://raw.githubusercontent.com/BrainX9/contracts-manager/main/docs/screenshots/contracts.png)

The contract list searches while you type and filters by category, consumer, contract partner, payment method and status. Since 0.12.0 every filter except the status takes **several values**: tick for example the consumers *Me* and *Household* to see the contracts of both. Within one filter, contracts matching any ticked value are shown; different filters combine (consumer *and* contract partner). The total below the list always matches the filter – for example, filter by the category *Insurance* to see what all insurance policies cost per month.
