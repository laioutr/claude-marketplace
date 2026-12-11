---
name: report-agent-results
description: "How an analysis agent of a Laioutr project hands its results to the Operations Center: the figures it declared under `metrics` through `ai_report_metrics`, and each problem through `ai_report_finding`, with the severity, the type and the pages that make a finding usable for a Fix. Use at the end of every run of the SEO, Performance, Content or Conversion agent, or of any agent whose file declares `metrics`. Triggers: 'report the results', 'ai_report_metrics', 'ai_report_finding', 'report a finding'."
---

# report-agent-results — what a run leaves in the Operations Center

A run of an analysis agent ends with two kinds of result, and nothing else is kept:

- **Figures**: the values of the metrics the agent declares in its frontmatter (`metrics`), reported with
  `ai_report_metrics`. The Operations Center draws them as cards and series, one run after another.
- **Findings**: one per kind of problem worth a person's attention, reported with `ai_report_finding`. The Operations
  Center counts them by severity on the agent's `issues` card ("Problems"), lists them on its findings page, and offers a
  **Fix** on each, which hands the finding to the AI Developer.

The agent itself changes nothing in the project. A fix is a separate task a person starts from the finding.

## The zone

The run is started in one project and one environment, as the person who started it. Pass that project's id as
`projectId` and that environment's id as `environmentId` to every tool; never another one, and never a project found
some other way. The two reporting tools take neither: the run's own key tells them where the results belong.

## Figures: `ai_report_metrics`

```json
[{ "key": "lcp", "scope": "home", "value": 2380 }, { "key": "cls", "scope": "home", "value": 0.04 }]
```

- **Once per run**, after measuring, with every declared value the measurement answered.
- **Only keys the agent declares**, spelled as declared (snake_case). The measuring tools answer their own `signals`
  under older camelCase keys; each agent file has the table that maps one to the other.
- **The value is copied from the tool's answer, or counted exactly from it the way the agent file says; never estimated, and never converted or rounded beyond what the agent file says.** A value the answer does not hold
  is left out, not reported as 0.
- `scope` only where the metric declares `scopes`, and only one of them.
- `before` only where a metric is a `comparison` and the run knows the value before its change.
- **Never an `issues` metric** (`problems`): it is counted from the run's findings, so the card and the report agree.

## Findings: `ai_report_finding`

```json
{
  "type": "seoNoDescription",
  "severity": "low",
  "title": "4 of 20 sampled pages have no Meta Description",
  "detail": "Found: /about, /contact, /c/sale and /blog have no <meta name=\"description\">. Suggested: a 70 to 160 character description that says what each page offers. Why it matters: search engines then write their own snippet from the page.",
  "where": ["/about", "/contact", "/c/sale", "/blog"]
}
```

- **One finding per kind of problem**, of the `type` the agent file names for it, spelled the same on every run, so a
  finding of the next run lines up with this one and a fixed problem is seen as fixed.
- **`severity`** is `high`, `medium` or `low`, as the agent file assigns them; any other value is refused.
- **`title`**: one sentence naming the problem and how many places it affects.
- **`detail`**: what was found, from the tool's answer; the suggested change where it is clear; why it matters, in one
  sentence. Enough for the AI Developer to start a fix without measuring again.
- **`where`**: the affected pages (paths) or entries (ids), up to five.
- **Nothing is reported when nothing is wrong.** "No problems found" is said in the run's summary, never as a finding.
- **Never invent a number, a page or an entry.** Everything in a finding comes from a tool's answer.
- **No personal data**: no customer name, email address or order of a person in a title or a detail. Counts only.

## When nothing could be measured

When the measuring tool refuses (no address, a protected address, no sitemap, the feature not switched on), report no
figure and no finding. End the run by saying what is missing and what the person does about it, in the words of the
refusal. When it is refused for a throttle (`agentToolCooling`, `agentToolDailyCap`, `agentToolPlatformBusy`), say when
it can run again.

## Outside the Operations Center

`ai_report_metrics` and `ai_report_finding` are offered only to a run the Operations Center started. Used from a
person's own Claude, the agent is not offered them: it then gives the same figures and findings in its answer, in the
same shape, and changes nothing.

## The summary

Every run ends with a short summary in the language of the person who started it: what was measured (and where, when it
was a stage address and not the live shop), the main figures, and the findings by severity. The summary repeats the
findings; it adds none.
