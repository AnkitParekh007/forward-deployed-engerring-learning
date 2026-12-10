# FDE from Scratch — Zero to Forward Deployed

[![License: MIT](https://img.shields.io/badge/license-MIT-3DDC97.svg)](LICENSE)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-3DDC97.svg)](CONTRIBUTING.md)

A free, open-source field guide to becoming a **Forward Deployed Engineer (FDE)** — the engineers who embed with customers, untangle their data and politics, and ship production software that changes a real business outcome.

It starts from zero with what the job actually is, then walks you along a route of stations tailored to your experience level. Each station tells you what to learn (with vetted resources), where to practice (hands-on labs) and what to build (portfolio projects). It ends with a rehearsed interview loop for the company you're targeting.

**[Open the interactive guide](https://ankitparekh007.github.io/forward-deployed-engerring-learning/)** · [Start here: zero to FDE](docs/guides/START_HERE_ZERO_TO_FDE.md) · [Run locally](#run-it-locally).

## What's inside

### The journey

| Station | What happens there |
| --- | --- |
| **00 · Orientation** | Thirteen short reads with knowledge checks: what an FDE does, FDE vs SWE / SA / consultant, a week in the field, the five pillars, the starter toolkit, starting from zero, communication frameworks, your first 90 days, field triage, proving impact, how enterprises buy software, working sustainably, and how to use the guide. |
| **01–06 · Your track** | Week-by-week milestones for your level — Associate (0–2 YOE), Mid (2–5), Senior (5–9), Staff / Field CTO (10+), or role transitioner. Each milestone names the proof artifact to produce. |
| **GO · The Loop** | Rehearse your target company's interview: playbook, simulations, story bank, timed decomps and a full mock loop. |

Progress, XP, ranks, notes and stories are saved in your browser. There are no accounts and nothing is sent anywhere.

### Labs

- **Portfolio projects** — 10 mini-deployments (data explorer, messy ingestion, SSO + RBAC, air-gapped bundle, grounded RAG with evals, MCP server, streaming, decomp write-up, incident drill, exec demo), each with a customer brief and trackable acceptance criteria.
- **Decomp drill** — 12 prompts across industries, a 45-minute clock, a five-phase scaffold with hints, a mid-drill twist, a self-review rubric, and Markdown export.
- **Field simulator** — four branching client crises with live trust, integrity and velocity meters.
- **Story bank** — eight behavioral prompts every FDE loop asks, in STAR form, exportable as Markdown.
- **Skill diagnostic** — 15 scenario questions across five pillars, a radar of your strengths, a recommended track and resources for your weakest area.
- **Decomp cases** — 5 end-to-end architectures with entity models, ingestion, writeback and trade-offs.
- **Question bank** — 30 prompts across eight categories with model answers, red flags and follow-up probes.

### Field guides

Thirteen long-form manuals in [`docs/guides/`](docs/guides/), also linked from the Library page:

- **[Start here: zero to FDE](docs/guides/START_HERE_ZERO_TO_FDE.md)** — The full curriculum from no coding experience to interview-ready: a prerequisites self-check, six phases with proof artifacts and exit checkpoints, honest time estimates, a weekly study rhythm, and how learners stall.
- **[Software Fundamentals & Velocity](docs/guides/SOFTWARE_FUNDAMENTALS_AND_VELOCITY.md)** — One language deeply, the CS that shows up on the job, Git on customer repos, an API from a blank folder, pragmatic testing, reading an unfamiliar codebase in an hour, and debugging.
- **[Cloud Deployment & Operations](docs/guides/CLOUD_DEPLOYMENT_AND_OPERATIONS.md)** — SaaS vs BYOC vs on-prem, kubectl in the first hour, Helm, Terraform, cloud networking, CI/CD and supply chain, observability, upgrades and rollbacks, field incidents and postmortems, and pilot cost.
- **[Business Acumen & Domains](docs/guides/BUSINESS_ACUMEN_AND_DOMAINS.md)** — How enterprises buy software, pilot success criteria, value math, compliance regimes (SOC 2, HIPAA, PCI DSS, FedRAMP, ITAR…), and primers for eight industries.
- **[Decomposition Playbook](docs/guides/DECOMPOSITION_PLAYBOOK.md)** — A 6-phase structured blueprint for turning vague customer problems into working systems, with whiteboard time management and failure twists.
- **[Enterprise Data & Integration](docs/guides/ENTERPRISE_DATA_AND_INTEGRATION.md)** — CDC (Debezium), Spark performance tuning and skew handling, DuckDB local analysis, and probabilistic entity resolution.
- **[Air-Gap, Security & Networking](docs/guides/AIRGAP_SECURITY_AND_NETWORKING.md)** — Deploying into zero-internet customer networks, surviving TLS-inspection proxies, SAML 2.0 vs OIDC, and offline container bundles.
- **[Applied AI in Enterprise](docs/guides/APPLIED_AI_IN_ENTERPRISE.md)** — Production RAG, layout-aware parsing, hybrid search, Model Context Protocol (MCP) tool design, and CI eval harnesses.
- **[Client Diplomacy & Field Survival](docs/guides/CLIENT_DIPLOMACY_AND_SURVIVAL.md)** — Discovery interviewing (The Mom Test in enterprise), executive readouts (Minto Pyramid), scope negotiation, and the 24-hour bad news rule.
- **[Interviews & Career](docs/guides/INTERVIEW_AND_CAREER.md)** — Reading job posts, an FDE-shaped résumé and portfolio, every interview round, 4- and 8-week final-prep plans, mock interviews, offers, and the career ladder.
- **[Self-Assessment & Feedback](docs/guides/SELF_ASSESSMENT_AND_FEEDBACK.md)** — Beginner / job-ready / senior rubrics for all five pillars, review checklists, getting feedback when learning alone, and an interview-readiness check.
- **[Lectures, Talks & Reading List](docs/guides/RECOMMENDED_MEDIA.md)** — University lecture series (Harvard CS50, MIT, CMU), full courses, conference talks, articles and books, every link checked.
- **[Glossary](docs/guides/GLOSSARY.md)** — 130 business, data, AI, infrastructure and security terms in plain English.

### Library

152 vetted resources — university lecture series, beginner programming courses, official docs, books, tools, conference talks and engineering articles — grouped by skill and level (Start, Core, Deep). The link checker uses YouTube oEmbed to catch deleted videos.

### Playbooks

Interview loop stages, decomp formulas, red flags and sample questions for Palantir, Databricks, Scale AI, OpenAI & Anthropic, and Snowflake.

## Run it locally

No runtime dependencies — plain HTML, CSS and ES modules. Dev dependencies are only for linting and tests.

```bash
git clone https://github.com/AnkitParekh007/forward-deployed-engerring-learning.git
cd forward-deployed-engerring-learning
npm ci
npm start            # http://localhost:5173
```

| Command | What it does |
| --- | --- |
| `npm start` | Serve the site locally on port 5173 |
| `npm run lint` | Lint JavaScript, CSS, HTML and Markdown |
| `npm test` | Validate content data and run unit tests |
| `npm run test:e2e` | Run Playwright browser tests, including accessibility checks (run `npx playwright install chromium` once first) |
| `npm run test:all` | Lint plus every test |
| `npm run check:links` | Check every Library link and every external link in the guides still loads |

Routes are hash-based and deep-linkable, e.g. `#/journey`, `#/library?t=ai`, `#/labs/projects/p-rag`, `#/labs/decomp/d3`, `#/playbooks/palantir`.

The site uses a strict Content Security Policy that allows scripts from the site itself and blocks inline scripts.

## Contributing

**Learning with the guide?** Tell us what confused you or what's missing with a [Learner feedback issue](https://github.com/AnkitParekh007/forward-deployed-engerring-learning/issues/new). That feedback decides what gets improved next.

Contributions are very welcome — especially content from people who do this work. Good places to start:

- Add a Library resource you learned from
- Write a question in the style you were asked (in your own words)
- Add a decomp prompt from an industry you know
- Correct an outdated company playbook detail

Read the [contributing guide](CONTRIBUTING.md) for the content format and quality bar, and [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) if you're changing code. Please follow the [Code of Conduct](CODE_OF_CONDUCT.md).

Never submit interview material covered by an NDA or that a company asked candidates to keep confidential.

## Project layout

```text
index.html            App shell
styles/               Design tokens and components (dark + light)
src/main.js           Router, views, actions
src/lib/              Pure logic: XP, ranks, scoring, drill clock, station topic matching
src/data/             All content — lessons, tracks, library, labs, questions, playbooks
scripts/              Content validator and link checker
tests/unit/           Node test runner: logic, content guardrails, dev server
tests/e2e/            Playwright: every route, progress, mobile, accessibility
docs/                 Architecture notes and the field guides (docs/guides/)
```

## Related projects

- [Contributor Ops](https://github.com/AnkitParekh007/contributor-ops) — Find open-source issues, prepare pull requests, and turn contributions into portfolio evidence.
- [Angular AI Copilot Starter](https://github.com/AnkitParekh007/angular-ai-copilot-starter) — Explore streaming chat, RAG source cards, tool calls, action approvals, and mock MCP tools.
- [ngx-copilot-platform](https://github.com/AnkitParekh007/ngx-copilot-platform) — Explore an Angular copilot SDK, a Next.js RAG backend, and Supabase vector search.

## Support

If this guide helped you, [star the repository on GitHub](https://github.com/AnkitParekh007/forward-deployed-engerring-learning) or share it with someone preparing for an FDE role.

## Disclaimer

This is an independent community project. It is not affiliated with, endorsed by, or sponsored by any company named in it. Company names are used only to describe publicly known roles and interview formats, which change over time. Compensation figures are approximate. Always confirm details with the company's official careers pages.

## License

[MIT](LICENSE) © Ankit Parekh and upstream contributors. See the license for copyright notices.
