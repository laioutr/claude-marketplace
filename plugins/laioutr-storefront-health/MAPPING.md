# Source Mapping

Tracks where the agents of this plugin come from and what changed on the way.

Current composition (2026-12-10): 10 agents in five families, 2 skills, 1 MCP server config.

## Source

The four agents succeed the analysis agents built into the Laioutr Cockpit (its
`ai-agent-seo`, `ai-agent-performance`, `ai-agent-content` and
`ai-agent-conversion` plugins). Their purpose, the Cockpit tools they call,
their thresholds and their finding types are carried over; their signals became
the `metrics` of each agent's frontmatter.

| Source | Plugin path | Action |
| --- | --- | --- |
| SEO agent: instructions, signals, finding types | `agents/seo-agent.md` | carried over |
| SEO agent: its fix of page texts | `skills/fix-seo-page-texts/` | carried over as a skill the AI Developer uses on a Fix |
| Performance agent: instructions, signals, scopes, finding types | `agents/performance-agent.md` | carried over |
| Content agent: instructions, signals, finding type | `agents/content-agent.md` | carried over; one finding type per kind of problem |
| Conversion agent: purpose, group, `cartAbandonment` | `agents/conversion-agent.md` | rewritten: the Cockpit's agent only declared planned signals; this one reads Laioutr's checkout |
| How every run reports | `skills/report-agent-results/` | new, shared by the four agents |

## Rewrites

- **Metric keys in snake_case.** The contract allows `[a-z0-9_]`, so
  `schemaCoverage` is `schema_coverage`, `lighthouseMobile` is
  `lighthouse_mobile`, `invalidDrafts` is `invalid_drafts`, and so on. The
  tools still answer the old keys; each agent maps them in a table.
- **Units.** The Lighthouse score's `score100` is `score`.
- **Severity.** `low`, `medium` and `high`, the Cockpit's findings vocabulary; a
  finding of any other severity is refused. The SEO agent's `noTitle` and
  `unreachable` had no severity of their own and got `medium` and `high`.
- **Labels.** A signal with one card took that card's title as its label and its
  hint as its description; a signal with one card per page type kept its own
  label.
- **Groups.** SEO's group is `seo`, labelled "SEO" (its GEO signals are not
  carried over); Performance's is `performance`; Content got `content`;
  Conversion's is `commerce`.
- **Problems card.** Every agent declares an `issues` metric `problems`, so the
  Operations Center counts its findings by severity beside its figures.
- **Fixes.** The SEO agent no longer proposes page texts itself: a person hands
  the finding to the AI Developer, which uses `fix-seo-page-texts`.

## New agents, 2026-12-10

Six agents written for the marketplace, not carried over from the Cockpit. Each family of the Operations Center has at
least two agents now, so a family is never one agent's block. Every one reads through tools that exist today and
was run by hand against a real project before it was written down.

| Agent | Family (`group`) | Reads with | What it counts |
| --- | --- | --- | --- |
| `design-reviewer` | `design` | `studio_list_pages`, `studio_get_page_tree`, `studio_get_section` | images without alt text, texts in one language only, values for languages the project does not have |
| `shared-sections-agent` | `design` | `studio_list_global_sections`, `studio_list_pages` | global sections, unused ones, ones missing from a few pages |
| `seo-meta-agent` | `seo` | `seo_list_page_variants` | missing Meta Descriptions, titles over 60 characters, titles the same in every language |
| `cloud-health-agent` | `performance` | `cloudmetrics_get_metrics`, `cloudmetrics_list_slow_requests` | share of failed requests, p95 response time, restarts |
| `page-hygiene-agent` | `content` | `studio_list_pages` | pages at a generated address, names with stray spaces |
| `email-delivery-agent` | `commerce` | `channels_read_overview` | emails sent, delivered, not arrived |

The `design` group moved here from `laioutr-design-manager`: `ui-designer` and `ux-designer` make designs and pages on
request, measure nothing, and declare no `metrics`, so the Operations Center shows them in no family.

## Not carried over

- **Planned signals with no source**: SEO's "Mentions in AI answers" and
  "Average position", and Conversion's conversion rate, average cart value,
  revenue per session, average order value, revenue per user and add-to-cart
  rate. Nothing answers them yet, so no card is declared for them.
- **What the Cockpit decides around a run**: the checks before a run
  (`requires`), the run's credit limit, the throttle of each tool, measuring
  without a model. These stay with the Cockpit and its tools; the agents only
  say what to do when a tool refuses.
