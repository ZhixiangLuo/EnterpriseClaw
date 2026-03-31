# EnterpriseClaw

**Connect your agent to every tool at work. Unlock the full potential of automation — with humans in control.**

## Why "EnterpriseClaw"?

The name is intentional. **OpenClaw** and similar agents are built to run **on their own** — full machine access, background jobs, proactive execution. That model is powerful for individuals and a serious problem for enterprises: weak audit trails, no approval step, and a blast radius that compliance teams cannot accept.

**EnterpriseClaw is the same bet on connected tools — different bet on who is in charge.** You keep human approval, scoped tool access instead of arbitrary shell-on-your-laptop autonomy, and accountability on every action. The valuable part is the connections; the liability is ungoverned autonomy.

*Never heard of OpenClaw?* You're still in the right place. Everything below is about what your org can do once every work tool is connected — with a person in the loop.

OpenClaw is the fastest-growing open-source AI agent — 231,000+ GitHub stars, full device access, 24/7 autonomous execution. It has been called, accurately, a ["security dumpster fire"](https://clawdocs.org/getting-started/introduction/). China's cybersecurity agency banned it from state agencies in March 2026. The problem isn't connecting tools. It's **autonomy without supervision**.

| | OpenClaw | EnterpriseClaw |
|---|---|---|
| **Execution model** | Acts autonomously, 24/7 | Human approves before action |
| **Device access** | Full shell, file system, browser | Scoped tool connections only |
| **Background tasks** | Heartbeat system, cron jobs | On-demand, human-initiated |
| **Audit trail** | Minimal | Every action attributable to a person |
| **Skills** | Community library (generic) | Personal → team → org (specific to your context) |
| **Target user** | Individual hobbyists | Teams, departments, organizations |
| **Security posture** | "Move fast and trust me" | Enterprise-grade by design |

The tool-connection layer is genuinely valuable. The autonomous execution layer is the liability. EnterpriseClaw keeps the former, removes the latter.

---

When an AI agent is connected to all the tools you use at work, it stops being a task assistant. It becomes a powerful personal assistant for every part of your job — for every person in your organization, from executives to ICs, from sales and marketing to HR, finance, and operations.

The agent can do everything you can do on your laptop. Search Slack. File Jira tickets. Draft emails. Update CRM records. Pull reports across systems. Triage incidents. Summarize threads. Schedule follow-ups. The ceiling isn't a feature list — it's whatever you can do, delegated.

And it compounds. Every new tool connection multiplies against every existing one. Every skill you build makes the next task cheaper. Every workflow you improve gets better each time it runs. The longer it runs, the more capable it becomes.

> *Built on [10xProductivity](https://github.com/ZhixiangLuo/10xProductivity). Same tool-connection foundation. Adds the governance layer enterprises need: human approval, full accountability, no autonomous execution.*

[![GitHub Stars](https://img.shields.io/github/stars/ZhixiangLuo/EnterpriseClaw?style=social)](https://github.com/ZhixiangLuo/EnterpriseClaw/stargazers)

If this is useful to your team, a ⭐ helps others find it.

---

## A personal assistant for every role

This isn't a developer tool. It's for anyone whose job involves information, decisions, and action.

**Executive**
Morning briefing across Slack, email, and project tools. Draft board update. Flag blockers across teams. All from one conversation, in seconds.

**Product manager**
Triage inbound requests, update project trackers, summarize the sprint, draft the spec — without switching between five different tabs.

**Sales and marketing**
Pull CRM history before every call. Draft follow-up emails. Update pipeline. Research prospects. The agent has the context; you have the conversation.

**HR and finance**
Any job that involves reading from systems, synthesizing information, and writing back — applications, reports, approvals, updates — is a candidate for delegation.

**Operations and IT**
Cross-system status checks, incident triage, ticket routing, runbook execution — with a human sign-off at every step.

**Individual contributors at every level**
Whatever your day looks like, the agent can handle the mechanical parts — the searching, the drafting, the updating, the summarizing — so you focus on the parts that require judgment.

Same setup. Same interface. The leverage scales to what you do.

---

## The compounding flywheel

This isn't a static tool. It gets better the more you use it.

```
Connect a tool  →  unlock a new surface
Build a skill   →  automate a workflow
Use the skill   →  catch edge cases, refine the approach
Improve it      →  the next run is better, faster, cheaper
Build more      →  skills combine into compound workflows
```

**Breadth compounds:** Each new tool connection multiplies against all existing ones. Adding a 10th tool doesn't add one capability — it adds nine new combinations. Cross-tool queries, cross-tool workflows, cross-tool reasoning that no single system can do.

**Depth compounds:** A skill you've run fifty times is dramatically sharper than one you ran once. Every correction you give, every edge case you catch — that's your team's institutional knowledge accumulating in the system.

**Trust compounds:** As the agent proves itself on low-stakes tasks, you approve faster, batch more, delegate higher-stakes work. The oversight overhead shrinks as confidence grows.

**The ceiling rises over time.** Unlike a SaaS product where the feature set is fixed until the vendor ships, this system improves every time a human uses it and refines a skill. The skills your team builds are institutional knowledge — they outlast any individual, onboard new hires instantly, and encode how your org actually works, not how some generic product assumes you work.

---

## From executor to supervisor

Most people experience AI as a better search engine. You ask, it answers. You still do the work.

EnterpriseClaw is different — the agent acts, not just answers. But **you decide when it acts.**

This is the same dynamic as mentoring a new team member:

- You define what needs to be done (the skill or workflow)
- The agent drafts the approach and shows you the planned steps
- You review, adjust, and approve
- The agent executes
- You verify the output — and improve the skill for next time

Your job doesn't disappear — it transforms. You stop being the one who does the task, and start being the one who directs, reviews, and improves the system that does it. The same shift that happens when you go from doing the work to managing the people who do it — except the team member you're supervising never sleeps, never forgets, and already knows every tool in your stack.

Over time, as you build trust with specific workflows, you approve faster, batch low-stakes actions, and delegate higher-stakes work. More autonomy as trust is established — never blind autonomy from day one.

---

## The four principles

**1. Local agent as the universal client**
Your laptop is the platform. The agent runs scripts you can read, using credentials that are yours. No new infrastructure.

**2. Security by locality**
The threat model is identical to you doing it manually. No cloud service sits between you and your tools holding your credentials. Nothing new is exposed.

**3. Identity = accountability**
Your personal token. Your name on every action. Stronger than most enterprise automation, where actions are taken by shared service accounts with no individual accountability. The agent acts *as you* — you get the credit, you accept the responsibility, and the audit log exists in every system you already use.

**4. Zero friction to start**
No OAuth app approval. No IT ticket. No staging environment. If you can log in, your agent can act. Clone the repo, point your agent at `setup.md`, and it handles the rest.

---

## Enterprise search: one question, every tool

Once your tools are connected, the built-in enterprise search workflow queries all of them simultaneously — Slack, Confluence, Jira, Linear, Notion, GitHub, and more — and synthesizes a single answer.

```
Search for everything related to the decision to deprecate the v1 API.
```

The agent fans out across every connected tool, pulls relevant results, and returns a synthesized answer with citations. No tab switching. No copy-paste. No hunting across five systems and mentally stitching together partial answers.

To activate: `Read /path/to/EnterpriseClaw/workflows/enterprise-search/enterprise-search.md`

---

## Skills: personal → team → org

Your team's skills encode *your* processes, *your* naming conventions, *your* escalation paths, *your* edge cases. That specificity is the moat. A generic skill for "summarize a Slack thread" is useful. A skill your team built that knows your escalation tiers, your on-call rotation, and your incident severity definitions is transformative.

- **Personal skills** — built and used by one person, in `personal/`, never committed
- **Team skills** — shared within a team, in a team-scoped branch or internal repo
- **Org-wide skills** — promoted to `tool_connections/` or a company fork, available to everyone

Each level represents earned trust. The same progression you'd apply to any process you delegate. And as skills deepen and tool connections broaden, the two compound against each other — the system becomes more capable with every addition.

---

## What's in this repo

```
tool_connections/    ← pre-built recipes for common tools (Slack, GitHub, Jira, etc.)
  slack/
    setup.md         ← how to connect
    connection-sso.md

personal/            ← your own recipes (gitignored) — internal tools stay private
  {tool-name}/
    setup.md
    connection-{auth-method}.md

workflows/           ← pre-built workflows that compose multiple tool connections
  enterprise-search/
    enterprise-search.md

add-new-tool.md      ← connect anything not yet in the repo — internal portals, custom systems, any tool with an API or browser interface
```

`tool_connections/` has pre-built recipes for tools most teams share. `personal/` is where your internal tools live — same setup path, stays on your machine, never committed. The pre-built list is just a head start; `add-new-tool.md` connects any tool with an API or a browser interface.

---

## Quick start

```bash
git clone https://github.com/ZhixiangLuo/EnterpriseClaw.git
cd EnterpriseClaw
```

Then point your agent at the setup guide:

```
Read /path/to/EnterpriseClaw/setup.md and set up my tool connections.
```

Your agent handles the rest — it will ask which tools you use, get the credentials it needs, run SSO where required, and verify each connection works.

---

## Deployment model

**IT** installs Cursor or Claude Code, connects shared tools once, sets org-wide rules, runs onboarding.

**Power users** (one or two per team) build the skills and workflows that matter for their team's work.

**Everyone** benefits — the whole team gets access to those skills without building anything themselves.

**Credentials stay personal** — each person's agent acts as them, sees only what they can see, with their name on every action.

The comparison isn't "AI vs no AI." It's **AI vs hiring**. A new hire takes months to onboard, needs constant hand-holding, and costs $100k+/year. The agent is set up in a day, already knows all your tools, never forgets context, and gets better every time it's used. The human's job becomes: define the work, review the output, approve the action, improve the skill. Exactly what a good manager does — and the leverage compounds from there.

---

## Contributing

Contributions are welcome for:
- **New tool connection** — a tool not yet in the repo
- **New auth variant** — a different auth method for an existing tool (e.g. AD SSO vs API token)
- **New deployment variant** — e.g. Jira Server vs Jira Cloud
- **Improvement to an existing connection** — fixing broken snippets, updating stale auth

See [contributing.md](contributing.md) for the full process. Core rule: **run before you write.** Every snippet must be code you actually executed and verified working.

---

## Foundation

EnterpriseClaw is built on [10xProductivity](https://github.com/ZhixiangLuo/10xProductivity) — the foundational framework for connecting AI agents (Cursor, Claude Code, Codex) to your work tools. All tool-connection recipes, the `personal/` pattern, and the enterprise search workflow originate there.

The difference is the philosophy: 10xProductivity maximizes individual leverage. EnterpriseClaw adds the governance layer for teams and organizations that need accountability alongside capability.

---

## License

MIT
