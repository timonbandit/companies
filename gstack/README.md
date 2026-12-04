# GStack

> Engineering company powered by gstack workflow skills — distinct cognitive modes for product vision, design critique, technical planning, developer-experience review, code review, shipping, deployment, and QA

> An [Agent Company](https://agentcompanies.io) based on [gstack](https://github.com/garrytan/gstack) — engineering workflow skills for headless browsing, QA testing, PR review, shipping, retrospectives, and plan reviews

![Org Chart](images/org-chart.png)

## What's Inside

> This is an [Agent Company](https://agentcompanies.io) package from [Paperclip](https://paperclip.ing)

| Content | Count |
|---------|-------|
| Agents | 5 |
| Skills | 34 |

### Agents

| Agent | Role | Reports To |
|-------|------|------------|
| CEO | CEO | — |
| CTO | CTO | ceo |
| QA Engineer | Engineer | cto |
| Release Engineer | Engineer | cto |
| Staff Engineer | Engineer | cto |

### Skills

| Skill | Description | Source |
|-------|-------------|--------|
| autoplan | Auto-review pipeline: runs CEO, design, eng and DX reviews in order, auto-deciding. Use for: run all reviews, automatic review pipeline. | [github](https://github.com/garrytan/gstack/blob/main/autoplan/SKILL.md) |
| benchmark | Web performance regression detection. Use for: web performance benchmark, check page speed. | [github](https://github.com/garrytan/gstack/blob/main/benchmark/SKILL.md) |
| browse | Drive a real browser via Aside: open pages, click flows, take screenshots, check console. Use for: browse a page, open this url, take page screenshot. | [github](https://github.com/garrytan/gstack/blob/main/browse/SKILL.md) |
| build-check | Use when coding: run the checks and tests /gstack-ship picks until green. Use for: run the checks, make the tests pass, make it green. | [github](https://github.com/garrytan/gstack/blob/main/build-check/SKILL.md) |
| canary | Post-deploy canary monitoring. Use for: monitor after deploy, canary check. | [github](https://github.com/garrytan/gstack/blob/main/canary/SKILL.md) |
| careful | Safety guardrails for destructive commands. Use for: be careful, warn before destructive, safety mode. | [github](https://github.com/garrytan/gstack/blob/main/careful/SKILL.md) |
| codex | OpenAI Codex CLI wrapper — three modes. Use for: codex review, second opinion, outside voice challenge. | [github](https://github.com/garrytan/gstack/blob/main/codex/SKILL.md) |
| design-consultation | Design consultation: researches your space, proposes a complete design system, and previews fonts and colors. Use for: design system, create a brand. | [github](https://github.com/garrytan/gstack/blob/main/design-consultation/SKILL.md) |
| design-review | Designer's eye QA: finds and fixes visual, spacing, hierarchy issues; --build checks UI while you build it. Use for: visual design audit, design qa. | [github](https://github.com/garrytan/gstack/blob/main/design-review/SKILL.md) |
| deslop-shared-libs | Find worthwhile shared-code extractions in recent work. Use for: find code worth sharing. | [github](https://github.com/garrytan/gstack/blob/main/deslop-shared-libs/SKILL.md) |
| devex-review | Live developer experience audit. Use for: live dx audit, test developer experience. | [github](https://github.com/garrytan/gstack/blob/main/devex-review/SKILL.md) |
| digital-twin | Use when testing or verifying external APIs, webhooks, OAuth, billing, email, multi-service workers without live keys or mocks. Use for: digital twin. | [github](https://github.com/garrytan/gstack/blob/main/digital-twin/SKILL.md) |
| document-release | Release documentation audit. Use for: update docs after ship, document what changed. | [github](https://github.com/garrytan/gstack/blob/main/document-release/SKILL.md) |
| freeze | Restrict file edits to a specific directory for the session. Use for: freeze edits to directory, lock editing scope. | [github](https://github.com/garrytan/gstack/blob/main/freeze/SKILL.md) |
| gstack-ship | Ship it: merge the base, run tests, review the diff, bump VERSION and CHANGELOG, push and create a PR. Use for: ship it, create a pr, push to main. | [github](https://github.com/garrytan/gstack/blob/main/ship/SKILL.md) |
| gstack-upgrade | Upgrade gstack to the latest version. Use for: upgrade gstack, update gstack version. | [github](https://github.com/garrytan/gstack/blob/main/gstack-upgrade/SKILL.md) |
| guard | Full safety mode: destructive command warnings + directory-scoped edits. Use for: full safety mode, guard against mistakes. | [github](https://github.com/garrytan/gstack/blob/main/guard/SKILL.md) |
| health | Code quality dashboard. Use for: code health check, quality dashboard. | [github](https://github.com/garrytan/gstack/blob/main/health/SKILL.md) |
| land-and-deploy | Land and deploy workflow. Use for: merge and deploy, land the pr, ship to production. | [github](https://github.com/garrytan/gstack/blob/main/land-and-deploy/SKILL.md) |
| modernize | Bring an aging PR onto its current base and decide: MODERNIZE, REWORK or CLOSE. Use for: modernize this pr, rebase this old pr. | [github](https://github.com/garrytan/gstack/blob/main/modernize/SKILL.md) |
| office-hours | YC Office Hours — two modes. Use for: brainstorm this, is this worth building. | [github](https://github.com/garrytan/gstack/blob/main/office-hours/SKILL.md) |
| plan-ceo-review | CEO/founder-mode plan review. Use for: think bigger, expand scope, strategy review. | [github](https://github.com/garrytan/gstack/blob/main/plan-ceo-review/SKILL.md) |
| plan-design-review | Designer's eye plan review — interactive, like CEO and Eng review. Use for: design plan review, review ux plan. | [github](https://github.com/garrytan/gstack/blob/main/plan-design-review/SKILL.md) |
| plan-devex-review | Interactive developer experience plan review. Use for: developer experience review, dx plan review. | [github](https://github.com/garrytan/gstack/blob/main/plan-devex-review/SKILL.md) |
| plan-eng-review | Use when planning a feature or reviewing a plan: locks in architecture, data flow, edge cases, tests. Use for: plan a feature, review architecture. | [github](https://github.com/garrytan/gstack/blob/main/plan-eng-review/SKILL.md) |
| qa | Use when you test the site, API or CLI and fix bugs. Use for: qa test this, find bugs on site, test the site. | [github](https://github.com/garrytan/gstack/blob/main/qa/SKILL.md) |
| qa-only | Report browser/API/CLI/job/worker/webhook bugs. Use for: qa report only, just report bugs, test but dont fix. | [github](https://github.com/garrytan/gstack/blob/main/qa-only/SKILL.md) |
| retro | Weekly engineering retrospective. Use for: weekly retro, what did we ship. | [github](https://github.com/garrytan/gstack/blob/main/retro/SKILL.md) |
| review | Use when you review a diff before it lands: local changes, a branch or a PR. Use for: review my changes, look over my diff, review this pr. | [github](https://github.com/garrytan/gstack/blob/main/review/SKILL.md) |
| setup-browser-cookies | Import cookies from your real Chromium browser into the headless browse session. Use for: import browser cookies, login to test site. | [github](https://github.com/garrytan/gstack/blob/main/setup-browser-cookies/SKILL.md) |
| setup-deploy | Configure deployment settings for /land-and-deploy. Use for: configure deploy, setup deployment. | [github](https://github.com/garrytan/gstack/blob/main/setup-deploy/SKILL.md) |
| spec | Turn vague intent into a precise, executable spec in five phases. Use for: spec this out, file an issue, write up a ticket. | [github](https://github.com/garrytan/gstack/blob/main/spec/SKILL.md) |
| test-audit | Find low-value or duplicate tests and the test-only code they keep alive. Use for: audit the test suite, find low-value tests. | [github](https://github.com/garrytan/gstack/blob/main/test-audit/SKILL.md) |
| unfreeze | Clear the freeze boundary set by /freeze, allowing edits to all directories again. Use for: unfreeze edits, unlock all directories. | [github](https://github.com/garrytan/gstack/blob/main/unfreeze/SKILL.md) |

## Requirements

Skills reference [gstack](https://github.com/garrytan/gstack) v1.107.0.0 (commit `92d64a9`) and track `main`, so Paperclip flags updates. They call gstack's own helpers and browser, so install gstack on the machine where agents run:

```bash
git clone --depth 1 https://github.com/garrytan/gstack ~/.claude/skills/gstack
cd ~/.claude/skills/gstack && ./setup
```

Changes vs the March 2026 package: `cso` and `investigate` removed (upstream deleted them — a plain prompt beat both, see [cut-skills](https://github.com/garrytan/gstack/blob/main/docs/cut-skills.md)); added `spec`, `plan-devex-review`, `health`, `test-audit`, `deslop-shared-libs`, `modernize`, `build-check`, `devex-review`, `digital-twin`; `ship` renamed to `gstack-ship` (its upstream name; the router calls `/gstack-ship`); `browse` now points at `browse/SKILL.md` (root `SKILL.md` is the gstack router now).

## Getting Started

```bash
npx companies.sh add paperclipai/companies/gstack
```

See [Paperclip](https://paperclip.ing) for more information.

---
Exported from [Paperclip](https://paperclip.ing) on 2026-03-23, updated to gstack v1.107.0.0 on 2026-12-04
