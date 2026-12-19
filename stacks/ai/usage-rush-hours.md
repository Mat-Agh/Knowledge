# AI usage rush hours

**Status:** Active
**Last updated:** 2026-12-19

Reference for when AI coding tools are most expensive or slowest to use, so agents and humans can plan heavy work for quiet hours. It covers Claude, Gemini in Antigravity, Grok Build (formerly Cursor) and ChatGPT/Codex. Only Claude publishes a time-of-day rule. The other three rows are estimates and are labelled that way. The interactive timetable is [usage-rush-hours.html](usage-rush-hours.html), which switches between weekday and weekend and between UTC and the reader's local clock.

## Rules & invariants

- Only the Claude weekday peak is an official rush hour. Never present the other providers' busy bands as published policy.
- Claude's weekday peak is 05:00–11:00 US Pacific time, from the March 2026 change to session limits. Weekends are off-peak. Re-check the source before relying on this, since one unverified report says peak throttling was removed in May 2026.
- During Claude's peak, each session costs more of the 5-hour allowance. Weekly limits are unchanged. Schedule long agent runs outside the peak.
- Convert times from UTC or Pacific, never from a personal timezone, when writing shared documents.

## Provider summary

| Provider | Published time-of-day rule | Status in this chapter |
|---|---|---|
| Claude (Claude Code, claude.ai) | Weekday 05:00–11:00 PT, 5-hour session limits drain faster | Official, from the March 2026 change |
| Gemini (Antigravity) | None. Pro and Ultra quotas refresh every 5 hours under a weekly cap. Limits depend on available capacity | Busy bands are an estimate |
| Grok Build (formerly Cursor) | None for hours. Super and Ultra get priority access at peak times | Busy bands are an estimate |
| ChatGPT and Codex | None for hours. One rolling 5-hour window plus a weekly cap, shared since December 2026 | Busy bands are an estimate |

## Architecture / structure

The estimated busy band assumes the usual US and European working-day load. Under that load, rate-limit errors and slowdowns are more likely, even where cost per message does not change.

```mermaid
flowchart LR
  A["Time of day (UTC)"] --> B{"Claude weekday 05:00–11:00 PT?"}
  B -- "yes" --> C["Official peak: limits drain faster"]
  B -- "no" --> D{"Working hours in US or Europe?"}
  D -- "yes (estimate)" --> E["Busy: slowdowns and rate limits more likely"]
  D -- "no" --> F["Quiet: best window for long runs"]
```

## Patterns & examples

Open [usage-rush-hours.html](usage-rush-hours.html) in a browser to see the four-row timetable. The last row shows the worst of the four for each half-hour.

```text
stacks/ai/
  usage-rush-hours.md    this chapter
  usage-rush-hours.html  interactive timetable (no external data, fonts from Google Fonts)
```

## Verification & gates

- Every relative link in this chapter resolves: `usage-rush-hours.html`, `README.md`, `skills-and-mcp.md`, `safety-and-trust.md`.
- The HTML contains no personal timezone or location text: `grep -i -E "tehran|iran" stacks/ai/usage-rush-hours.html` returns nothing.
- `git diff --check` passes.

## Anti-patterns

- Presenting estimated busy bands as provider policy.
- Hard-coding one person's timezone into a shared page.
- Assuming the Claude peak window never changes. Re-check the source before each update.

## Sources

- [The Register: Claude peak limits (26 March 2026)](https://www.theregister.com/2026/03/26/anthropic_tweaks_usage_limits)
- [PeakClaude tracker](https://pforret.github.io/PeakClaude/about)
- [Google: Antigravity rate limits for AI Pro and Ultra](https://blog.google/feed/new-antigravity-rate-limits-pro-ultra-subsribers/)
- [Grok Build plans and usage limits](https://www.clearly.sh/blog/cursor-usage-limits-grok-build-plans-explained-2026)
- [Codex shared usage limits (December 2026)](https://www.betterclaw.io/blog/chatgpt-codex-shared-usage-limit)

## Navigation

- Up: [AI stack](README.md)
- Related: [Skills & MCP](skills-and-mcp.md) · [Safety and trust](safety-and-trust.md)
