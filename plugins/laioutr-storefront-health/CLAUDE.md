# laioutr-storefront-health — Plugin Maintenance Guide

For the person editing the agents and skills of this plugin. Users read [`README.md`](./README.md).

## The Cockpit reads these files

The Laioutr Cockpit syncs this repository and offers every `agents/<name>.md` as an agent of the Operations Center: it
shows the frontmatter's `name`, the **first sentence** of `description`, and draws the agent's results from `metrics`.
So:

- **The first sentence of `description` stands alone.** Detail follows it.
- **`metrics` is checked when the Cockpit syncs.** An invalid block is refused for that agent, never drawn half. Each
  entry:

  | Field | Value |
  | --- | --- |
  | `key` | `[a-z0-9_]{1,40}`, unique within the agent |
  | `label`, `labels` | the card's title; `labels: { de: "…" }` for other locales (quote values in flow mappings) |
  | `description` | one sentence: what it measures and where the number comes from |
  | `kind` | `value`, `comparison` or `issues` |
  | `chart` | `number`, `series`, `comparison` or `issues` |
  | `unit` | `count`, `percent`, `milliseconds`, `seconds`, `score` or `currency` |
  | `target` | optional `{ good, poor }` |
  | `group` | cards of one group form one block; its label is the plugin's `groups` in `marketplace.json` |
  | `scopes` | optional page types, one card each |

- **An `issues` metric is never reported as a number**: the Cockpit counts it from the run's findings.
- **The family** is the plugin's `category` in `.claude-plugin/marketplace.json` ("Storefront health"); a new group
  key needs an entry under the plugin's `groups` there.

## Changing an agent

- A metric key that changes loses its history in the Operations Center: add a key rather than rename one.
- A finding `type` that changes stops lining up with the findings of earlier runs: keep the types.
- A new figure is declared only when a tool answers it. A card nothing fills is not declared.
- Values come from the tools' answers, never from the model; each agent keeps the table that maps a tool's `signals`
  key to its metric key.
