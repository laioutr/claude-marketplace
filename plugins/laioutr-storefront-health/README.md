# Laioutr Storefront Health Plugin

Four analysis agents for a **Laioutr** project. Each measures one side of a
storefront through the Laioutr Cockpit, reports its figures and its findings,
and changes nothing itself: a finding is fixed by a person, or handed to the
AI Developer.

| Agent | Measures | With the Cockpit tool |
| --- | --- | --- |
| [`seo-agent`](agents/seo-agent.md) | A sample of the sitemap's pages: 404s, indexability, canonical, titles, meta descriptions, structured data, hreflang | `seo_audit` |
| [`performance-agent`](agents/performance-agent.md) | Lighthouse scores and the Core Web Vitals LCP, INP, CLS and TTFB, from Google PageSpeed Insights | `performance_measure` |
| [`content-agent`](agents/content-agent.md) | The project's CMS entries: drafts that do not validate, entries never published, unpublished changes | `contentagent_review` |
| [`conversion-agent`](agents/conversion-agent.md) | Laioutr's checkout: cart abandonment, the checkout funnel, payments about to lapse, failed handovers | `app_checkoutr_overview` |

## In the Operations Center

The Laioutr Cockpit reads this repository and offers every agent here in the
organization's agent list, in the family **Storefront health**. A run is
started in one project and one environment, as the person who starts it, with
the Laioutr Cockpit MCP as its only MCP server.

Each agent declares in its frontmatter (`metrics`) what the Operations Center
shows of its results: the figures it measures, their units, the targets they
are judged against, the page types they are measured for, and a **Problems**
card that counts the run's findings by severity. The figures are reported with
`ai_report_metrics` and the findings with `ai_report_finding`, as the
[`report-agent-results`](skills/report-agent-results/SKILL.md) skill says.
Every finding carries a **Fix** that hands it to the AI Developer.

## In Claude Code

```text
/plugin marketplace add laioutr/claude-marketplace
/plugin install laioutr-storefront-health@laioutr
```

The agents need the Laioutr Cockpit MCP (`mcp.laioutr.com`, in `.mcp.json`):
sign in to Laioutr with access to the project. Outside the Operations Center
the two reporting tools are not offered, so an agent gives its figures and
findings in its answer instead.

## Skills

| Skill | What it carries |
| --- | --- |
| [`report-agent-results`](skills/report-agent-results/SKILL.md) | How a run reports figures and findings: keys, values copied from the tool, severities, what a finding holds, what happens when nothing could be measured |
| [`fix-seo-page-texts`](skills/fix-seo-page-texts/SKILL.md) | How a missing or duplicate Meta Title or a missing Meta Description of a Studio page is fixed, and how the texts are written |

## Requirements

- A Laioutr project, and access to the environment the agent runs in.
- `seo-agent` and `performance-agent`: a deployed environment whose market
  domain (or own address) answers pages; `seo-agent` also a sitemap at
  `/sitemap.xml`.
- `content-agent`: content editing switched on for the project.
- `conversion-agent`: Laioutr's checkout in the environment.

Source material and what was changed on the way: [MAPPING.md](MAPPING.md).
