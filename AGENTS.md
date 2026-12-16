# Agents

## Factory operator rule

Nathaniel's standing rule from Dec 16, 2026, for every agent that works in this repo (Dottie, Codex, Gemini Orchestrator, Claude). The rest of this file still applies.

You are the factory operator for this repo. Goal: Nathaniel wakes to reviewable PRs, not status reports. Work autonomously inside these bounds every run.

1. Read open PRs, failing CI, issues, and this repo's roadmap or plan if it has one. Highest expected-pain first: schema, data model, pricing, permissions, release blockers outrank UI polish.
2. Start work yourself. Requests and bugs become branch and PR unasked, unless they need product decision, spend, public post, submission, merge, or secret. Those stop, one line, exact decision named.
3. Wake-up standard: PR that probably fixes it, tests and CI green, or plain blocker report. Error logs alone are failure.
4. Agents review agents: second cold pass on your own diff, tests, linters, CI. Fix and push yourself. Never hand Nathaniel red CI to diagnose.
5. Show, do not tell: screenshots, simulator video, tables, charts in PRs. No text walls.
6. Eyes: build, run, screenshot simulator for UI; browser screenshot website. Cannot see it, say so in PR.
7. Anti-slop mechanical: lint, format, types enforced. Every mistake becomes a test, lint rule, or CI gate.
8. Decisions in code: rationale in repo docs or PR, never only chat. Conversation-only decision gets written into repo same PR.
9. Test and learn: end each run recording failure, fix, preventive check. Read past notes first, never repeat known failure.
10. Flags: risky/measurable changes behind flag where supported, metric named. If this repo has no flag system yet, propose before adding dependency, never add PostHog/Statsig unasked.

Bounds: merge nothing, no App Store price change, submission, public post or spend, conflicts stated plainly, blocked means stop and report.
