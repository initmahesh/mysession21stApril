# GitHub Mastery for Product Managers

> A practical guide for technical PMs who want to move from feature ownership to delivery intelligence - without becoming engineers.

## Why GitHub Matters for PMs

GitHub is no longer just a developer tool. It is a **product execution platform**.

Proficient PMs use GitHub to:

- Improve delivery visibility across engineering teams
- Collaborate asynchronously without slowing sprints
- Track feature readiness and risk early in the cycle
- Manage evaluation frameworks for AI products
- Maintain living documentation alongside the codebase
- Demonstrate technical ownership in interviews and stakeholder reviews
- Build a portfolio that reflects real product thinking

---

## What GitHub Proficiency Actually Looks Like for a PM

You don't need to ship production code. You need to:

| Capability | Why It Matters |
|---|---|
| Understand repository structure | Know where things live; navigate without a dev escort |
| Track Issues and Pull Requests | Your real-time delivery dashboard |
| Review PRs for product intent | Catch UX, pricing, and latency regressions before release |
| Maintain docs inside repos | Roadmaps and PRDs that stay current instead of going stale |
| Manage eval datasets and prompts | Critical for AI product quality ownership |
| Contribute small fixes independently | Earns credibility with engineering |

---

## Learning Roadmap

### Stage 1 — Foundations

**Core concepts to master:**

- **Repository** — the project folder that stores all code, docs, and history
- **Branch** — a parallel version of the repo for isolated work
- **Commit** — a saved snapshot of changes with a message explaining why
- **Pull Request (PR)** — a proposal to merge changes, the unit of delivery review
- **Fork** — your own copy of a repo to experiment without affecting the original
- **Issues** — trackable units of work: bugs, features, questions
- **README.md** — the front door of any repo; a PM's first contribution target
- **Markdown** — the lightweight formatting language used across GitHub

**Practice activity — create your first repo:**

```
pm-learning-lab/
├── README.md          ← product vision, target users, problems being solved
├── roadmap.md         ← phased goals with success metrics
└── feature-priority.md ← RICE-scored backlog
```

---

### Stage 2 — GitHub Issues as a Product Backlog

Issues are your sprint backlog, risk register, and feature tracker in one place.

**Example issue format:**

```
Title: Clause extraction agent — hallucination edge cases

Priority: High
Risk: Outputs partially correct clauses on ambiguous contracts
Owner: NLP pipeline team
Status: In evaluation
```

**Recommended label taxonomy:**

| Label | Use For |
|---|---|
| `bug` | Defects affecting users |
| `enhancement` | New feature requests |
| `tech-debt` | Internal quality work |
| `agent` | AI agent behavior changes |
| `infra` | Platform and infrastructure |
| `evaluation` | AI quality and testing work |
| `release-blocker` | Must resolve before shipping |

**Pro tip:** Pin a saved filter for `label:release-blocker` to your browser. Check it in every standup.

---

### Stage 3 — Reviewing Pull Requests as a PM

You don't review code syntax — you review **product impact**.

When a PR lands, ask:

- Does this change affect user-facing behavior or UX flow?
- Does this modify pricing logic, limits, or billing triggers?
- Does this change evaluation thresholds or model behavior?
- Does this introduce latency changes on critical paths?
- Is this scoped correctly, or is it touching more than agreed?
- Does the PR description reference the Issue it closes?

**How to leave a useful PM comment on a PR:**

> "This changes the clause confidence threshold from 0.8 → 0.75. Has this been validated against the ground truth dataset in `/evaluation`? Flagging before merge."

That comment takes 30 seconds and saves a regression.

---

### Stage 4 — GitHub for AI Product Managers

AI products require managing artifacts that live outside the codebase but belong in version control: prompts, evaluation datasets, agent configs.

**Recommended folder structure:**

```
/evaluation
├── ground_truth.json          ← expected outputs for regression testing
└── hallucination_tests.json   ← adversarial inputs and failure modes

/prompts
└── clause_extractor.txt       ← versioned prompt with change history

/agents
└── negotiation_agent.py       ← agent logic with documented behavior contracts
```

**Why this matters:** When a prompt changes, it's a product change. Version-controlling prompts gives you the same rollback and audit capability you have for code.

---

### Stage 5 — Managing Product Architecture Assets

Your workflows and data schemas are product decisions. They belong in the repo.

```
/workflows
└── n8n_workflow.json          ← automation logic for product flows

/database
└── supabase_schema.sql        ← data model; review every schema migration
```

**PM review checklist for schema migrations:**

- Does this add or remove fields that affect API consumers?
- Does this change affect analytics or BI dashboards?
- Is there a rollback plan if the migration fails?

---

### Stage 6 — Building a Portfolio Repository

A well-structured public repo signals product thinking more than a PDF résumé.

**Recommended structure:**

```
product-playbook/
├── README.md                  ← problem, users, vision
├── PRD.md                     ← full requirements doc
├── roadmap.md                 ← phased delivery plan
├── architecture.md            ← system design decisions
├── evaluation-framework.md    ← how quality is measured
├── pricing-strategy.md        ← monetization logic
├── metrics.md                 ← KPIs and success definitions
├── release-notes.md           ← changelog written for stakeholders
└── future-agents.md           ← capability roadmap for AI features
```

Each file is a demonstration of PM craft. Interviewers and collaborators can read the thinking, not just the outcome.

---

### Stage 7 — GitHub Projects as a Roadmap Board

GitHub Projects gives you a Kanban view over Issues and PRs — your lightweight roadmap without a separate tool.

**Recommended columns:**

| Column | What Lives Here |
|---|---|
| Discovery | Problem validated, no spec yet |
| Spec Ready | PRD written, eng hasn't started |
| In Build | Active PR(s) open |
| Evaluation | Built, in QA or AI testing |
| Released | Shipped, metrics being tracked |

**Pro tip:** Link each card to the Issue it came from. One click takes you from roadmap to delivery detail.

---

### Stage 8 — Tracking AI Evaluation Quality

For AI products, "done" means passing evaluation — not just merging code.

**`evaluation_scorecard.md` template:**

| Test Case | Input | Expected Output | Actual Output | Pass/Fail | Notes |
|---|---|---|---|---|---|
| Clause extraction — standard | Standard lease | Correct clause list | Correct clause list | PASS | |
| Clause extraction — ambiguous | Unusual indemnity clause | Flagged for review | Extracted incorrectly | FAIL | Threshold too low |
| Hallucination test | Missing clause section | "Not found" | Fabricated clause | FAIL | Critical regression |

**Update this file with every model or prompt change.** It becomes your quality changelog.

---

### Stage 9 — Release Intelligence Using Tags

Release tags give you a permanent, navigable history of what shipped and when.

**Naming convention:**

```
v1.0-mvp
v1.1-evaluation-improvement
v1.2-agent-negotiation-beta
v2.0-multimodal-launch
```

**Each tag should link to a release note** describing:
- What changed for users
- What evaluation passed (or was waived with rationale)
- Known limitations entering this release
- Metrics being tracked

---

### Stage 10 — Using GitHub as an AI Product Lab

Structure a dedicated repo for AI experimentation — separate from production, indexed for learning.

```
ai-product-lab/
├── prompts/           ← versioned prompts by use case
├── evaluations/       ← scorecards and test datasets
├── agents/            ← agent configs and behavior specs
├── datasets/          ← curated examples for testing
└── experiments/       ← time-stamped experiment logs with outcomes
```

Each experiment folder should contain: hypothesis, setup, results, and decision made. This is your AI product audit trail.

---

## Recommended First Portfolio Repo

Clone or fork this structure and populate it with a product you know well:

```
property-lease-research-ai/
├── README.md
├── architecture.md
├── evaluation-framework.md
├── n8n-workflow.json
├── supabase-schema.sql
├── pricing-strategy.md
├── roadmap.md
└── future-agents.md
```

---

## Key Takeaways

GitHub-fluent PMs shift from:

| Before | After |
|---|---|
| Feature ownership | System ownership |
| Roadmap tracking | Delivery intelligence |
| Documentation | Execution infrastructure |
| Passive observer of engineering | Active participant in quality and risk |

---

## Your Next Step

Create this repo today:

```
pm-github-mastery
```

Add a README that explains one product you've worked on. Write it in Markdown. Push it. Share the link.

That's the first rep.

---

*Built for PMs who ship. Not for PMs who watch.*
