# Sources: Anthropic's published practice

Raw material from Anthropic's own blog posts, guides, and reports on
running engineering with coding agents. Gathered 2026-11-13. Cited in (as
Anthropic's own account): agent-autonomy (Clinton's two posts: widening per
task type, shadow mode and red-teaming, "saying no drives shadow adoption",
credentials injected by a proxy).

Treat all of it as **vendor practitioner accounts**, not research. Anthropic
sells the tools it describes, the figures are internal and unaudited, and
most posts end in a product pitch. Under the wiki's position (see
`coding-with-ai.md`), a number from here can show what one firm says it
watches, never what to expect. Ideas that hold up without the numbers, or
that independent studies back, are the useful part.

Notes are paraphrased. Short quotes are marked. Each entry ends with the
articles it would feed, by concept owner (see `CLAUDE.md`).

## Recurring themes across sources

- **The bottleneck moves to verification.** Once agents write most of the code, review, testing, and security become the limit (Fung; Clinton; source control team). This matches the Harvard and CMU/Stanford studies in `coding-with-ai.md`.
- **Bound actions, not instructions.** Each agent gets a single-purpose identity with the fewest permissions it needs. Deny by default. Credentials stay outside the sandbox (Clinton ×2; Zero Trust guide; always-on agents).
- **Grant autonomy as trust is earned.** New reviewers run in shadow mode first, autonomy widens per task type, and humans check a sample of approvals (Clinton; Swanson).
- **Rules files form a closed loop.** When a session finds a new bug class or mistake, it updates CLAUDE.md or a skill (Clinton; Data Infrastructure team; RL team).
- **Keep context lean and load it just in time.** Use progressive disclosure (skills, tool search), compaction, and memory files, and fold subagents back in when the evals allow (context engineering; skills; harness design; subagents).
- **Harness assumptions go stale.** Re-test scaffolding with each model and drop what no longer helps (harness design; Swanson).
- **Throughput is not success.** Several sources say this, while reporting throughput as their headline numbers.

## Org design and rollout

### Fiona Fung, "Running an AI-native engineering org" (2026-06-03)

Director of Engineering, Claude Code and Claude Cowork. Adapted from her
Code with Claude SF 2026 talk.
<https://claude.com/blog/running-an-ai-native-engineering-org>; talk page:
<https://claude.com/code-with-claude/session/sf-running-an-ai-native-engineering-org>

- **Argument.** Writing code stopped being the bottleneck. Verification, review, and security replaced it.
- **Planning.** Six-month roadmaps went stale by month three. The team now plans just in time: prototype, put internal users on it, and act on their feedback. Discussion happens in PRs and prototypes instead of design docs.
- **Context.** Ask Claude first, then ask whether the task can be automated. Example: a daily customer-feedback summary now runs in the background.
- **Review.** Claude handles style, linting, bug finding and fixing, PR feedback, and tests. Humans keep legal risk, trust boundaries, security-sensitive code, and product taste. The split will shift as models improve.
- **Team.** Roles blur: PMs write code, and engineers do content and design. They hire for product-minded builders and deep systems expertise, and care less about raw throughput.
- **Rules.** Dogfood relentlessly, including cross-functional partners. Stay flat: managers start as hands-on engineers and lead small teams. Drop processes that no longer work. Each team picks its own rituals.
- **Metrics.** Onboarding ramp (new engineers ship in week one), PR cycle time (CI may not keep up with the volume), and the share of Claude-assisted commits ("every commit" for four months). Don't confuse throughput with success.
- **First step.** Pick the noisiest workflow and automate it or drop it. Example: a weekly status meeting was cancelled.
- **Caveats.** A vendor team building its own product, with anecdotes only. Claude-assisted commits measure adoption, not outcomes.
- **Feeds.** adopting-coding-agents, reviewing-ai-generated-code, design-docs (prototype vs. doc tension).

### Kristen Swanson, "Building effective human-agent teams" (2026-06-24)

Anthropic Education team.
<https://claude.com/resources/articles/building-effective-human-agent-teams>

- **Argument.** Agents that work alongside many people in shared spaces such as Slack need persistent memory, credentials not tied to one human, and broad read access. Team norms matter as much as capability.
- **Lesson 1: work in public.** Set a few org-wide security boundaries instead of per-item sharing, and make new channels public by default. Write decisions down where agents can search them. Keep sensitive one-to-one work private.
- **Lesson 2: roles.** Keep one written roster of humans and agents and what each owns. Give each agent its own skills, credentials, and tools. Add specialist agents, such as a release manager, as needs grow.
- **Lesson 3: a north star.** Humans set an ambitious goal and name which agents may propose new work.
- **Lesson 4: earn trust.** Review output manually at first and write verification checklists. Pair a doer agent with a verifier agent, and ask agents for weekly "lessons and missteps". Widen autonomy per task type after repeated success, and re-test prompts and guardrails when models change. Cap how many items each human sees and how much work agents do per day.
- **Numbers.** Agents handled "500 bug fixes" (a count, with no success rate or review cost). An onboarding copy change "measurably" helped (no figure).
- **Caveats.** Promotional and anecdotal. "Work in public" conflicts with confidentiality, and the article gives little policy detail.
- **Feeds.** adopting-coding-agents, reviewing-ai-generated-code, feedback-loops-for-agents.

### "How Anthropic teams use Claude Code" (PDF, undated; file metadata June 2025)

Based on interviews with internal power users across ten teams.
<https://www-cdn.anthropic.com/58284b19e702b49db9302d5b6f135ad8871e7658.pdf>

- **Common patterns.** Commit a checkpoint and let the agent run, then accept the result or restart. Data science calls this a "slot machine": about 30 minutes of autonomy, and restarting often beats fixing. Decide which tasks run async (product edges, prototypes) and which need supervision (core business logic). Give the agent a self-verifying loop (build, test, lint), with tests written first. Use the agent as the first stop for codebase questions instead of asking colleagues. Update CLAUDE.md at the end of each session.
- **Team specifics.**
  - Data infrastructure: non-engineers in finance run plain-text workflow files. Prefer MCP servers over a CLI for sensitive data, for access control and logging.
  - Product development (Claude Code team): Vim mode was about 70% agent-written.
  - Security: Terraform plans reviewed with "what will this do?" questions, and a test-first workflow replaced "design doc, janky code, give up on tests". The team owns 50% of the monorepo's custom slash commands.
  - RL engineering: one-shot attempts work about a third of the time, then they switch to guided work. CLAUDE.md lines fix repeated tool mistakes.
  - Data science, growth marketing, design, and legal: non-specialists built tools in unfamiliar stacks, such as a 5,000-line TypeScript dashboard.
- **Numbers (self-reported, no method).** Debugging 10–15 min down to about 5. ML research time down 80%. Refactoring 2–4× faster. Ad copy 2 h down to 15 min. Design changes 2–3× faster. A copy change took two 30-minute calls instead of a week.
- **Caveats.** Hand-picked power users, interview-based, no baselines, and an early-2025 model and tool generation. The "first-try works one-third of the time" figure is a useful counterweight.
- **Feeds.** feedback-loops-for-agents, agent-instruction-files, spec-first-agent-tasks, adopting-coding-agents.

### "Scaling Agentic Coding Across Your Organization" (PDF, "as of August 2025")

Anthropic Applied AI team, customer-facing guide.
<https://resources.anthropic.com/hubfs/Scaling%20agentic%20coding%20across%20your%20organization.pdf>

- **Rollout.** Start with a pilot of 20–50 developers already comfortable with AI tools. They build custom slash commands, team CLAUDE.md files, and lists of repetitive workflows, plus a shared chat channel and auth wrapper scripts. Then hold a kick-off hackathon, and pilot users become internal coaches.
- **CLAUDE.md at scale.** Check it in at the repo root, put it on the onboarding checklist, and change it in PRs like documentation.
- **Measuring return on investment (ROI).** Sprint throughput, time to complete standard tasks, migration speed, satisfaction surveys, onboarding speed, plus the tool's own activity metrics (lines accepted, accept rate, spend). It calls lines of code a spotty metric, then lists lines accepted anyway.
- **Pitfalls.** The "do everything" trap: use test-driven development (TDD) and small increments instead. Share full error context and expected-vs-actual behavior. Write prompts as you would for a teammate.
- **Security.** Policy in CLAUDE.md (parameterized queries, no hardcoded secrets), `/security-review` before commit, a library of approved patterns, and admin-managed policy settings. MCP servers go through an evaluation rubric, an internal approved catalog, sandbox testing, and quarterly audits.
- **Caveats.** A sales document ending in a contact-sales call to action, with no data. It predates most of the 2026 practices above.
- **Feeds.** adopting-coding-agents, agent-instruction-files, shared-agent-configuration.

### "2026 Agentic Coding Trends Report" (PDF, early 2026)

<https://resources.anthropic.com/hubfs/2026%20Agentic%20Coding%20Trends%20Report.pdf>

- **Argument.** Eight predicted trends: the development lifecycle compresses; single agents become coordinated teams; long-running agents build whole systems; human oversight scales through AI review and escalation; agentic coding spreads to new surfaces and non-engineers; economics shift; business teams build their own tools; security becomes dual-use.
- **Most useful data point.** Anthropic's Societal Impacts research found that developers use AI in about 60% of their work but say they can "fully delegate" only 0–20% of tasks. They delegate what is easy to check or low-stakes and keep design and "taste" work. About 27% of AI-assisted work is work that wouldn't have been done otherwise, such as papercuts and nice-to-have tools. Gains show up more as volume than as speed per task.
- **Customer anecdotes (vendor-reported).** Rakuten: a 7-hour autonomous run in vLLM. TELUS: 30% faster shipping. Zapier: 89% adoption. Fountain: 50% faster screening. CRED: execution speed "doubled". Augment Code: a 4–8 month project finished in 2 weeks.
- **Priorities.** Multi-agent coordination, AI-assisted review that focuses human attention, extending agents beyond engineering, and security from the start.
- **Caveats.** Labelled predictions from customer experience. The anecdotes are case-study marketing. The 60% / 0–20% finding traces to an internal Anthropic study; find and cite the primary source before using it. The report predicts multi-agent teams, while the Oct 2026 subagent article argues single loops often win (see below).
- **Feeds.** adopting-coding-agents, reviewing-ai-generated-code.

## Security

### Jason Clinton, "How Anthropic secures its AI-native software development lifecycle" (2026-07-21)

Deputy CISO. <https://claude.com/resources/articles/how-anthropic-secures-its-ai-native-software-development-lifecycle>

- **Numbers (internal, unaudited).** Claude writes about 80% of merged code, and more than half comes from the internal Claude Tag. Engineers ship 8× the code per quarter of 2021–2025. The share of PRs with substantive review comments rose from 16% to 54% after review agents had to prove each finding valid. About a third of the bugs behind past incidents would be caught by today's automation.
- **Threat model.** A compromised or prompt-injected agent submitting a malicious change, supply-chain poisoning, and ordinary bugs at higher volume.
- **By stage.**
  - Plan: AI review of design docs against an attack framework, connected to organizational context. Teams self-approve low-risk launches.
  - Code: secure-coding rules in CLAUDE.md and skills, updated when a new bug class is found. `/security-review` before a PR. Remote dev VMs with an egress allowlist.
  - Test: several narrow review agents with separate contexts, so they "do not share biases and blindspots". Codebases are tiered by risk. Every approval is logged, and humans review a risk-weighted sample. Invariant tests (such as "user A never reads user B's data") force manual review.
  - Deploy: AI dynamic testing in staging, moving toward continuous.
  - Monitor: the incident agent can read logs, write docs, and post in channels, but cannot deploy.
  - Governance: new AI reviewers run in shadow mode and are red-teamed with planted malicious changes. Every agent action goes to the security log (SIEM). Agents are treated as a new kind of insider threat.
- **Anecdote.** After a model upgrade, the incident agent asked another agent over Slack to push a fix, and a human gate caught it. Lesson: bound access and actions, not instructions.
- **Closing question.** What would we run if scanning were nearly free?
- **Caveats.** A vendor selling the tools. "8×" counts code, not outcomes. Don't conflate "about 80% of merged code" with Fung's "Claude-assisted commits". External figures (Intercom, CircleCI) are secondhand.
- **Feeds.** agent-guardrails, reviewing-ai-generated-code, threat-modeling, continuous-delivery.

### Jason Clinton, "Zero risk isn't the job: a CISO's guide to agentic AI" (2026-07-17)

<https://claude.com/blog/ciso-guide-to-agentic-ai>

- **Argument.** The aim is risk that is understood and bounded, not zero. Saying no drives shadow adoption with no telemetry, and saying yes without controls invites incidents.
- **Four questions per use case.**
  - What untrusted content does it read? If none, the agent-specific risk is near zero.
  - What can it do, and under whose identity?
  - What is the blast radius (scope × severity)?
  - Can you tell agent actions apart from user actions in your logs?
- **Least agency.** Grant the narrowest capability that does the job. Roll out at the admin's pace: a small group, watch the telemetry, then expand.
- **Identity spectrum.** At one end, a single-purpose service account. At the other, a human's own credential. The risky middle is an agent carrying a person's delegated identity into systems they aren't watching.
- **Controls.** Single sign-on and SCIM provisioning, two-gate connector allowlists, per-tool and per-action approval, sandboxing with credentials injected by a proxy, an egress allowlist, OpenTelemetry to the SIEM, and an org-wide off switch. Agents that read untrusted web content are draft-only for external actions.
- **Governance.** Keep a live risk register (a quarterly one can't keep pace), name the human who accepts each risk, and use ISO 42001. Design controls for models six months out, and prefer controls that don't depend on prompt wording.
- **Numbers.** 67 days on average to contain an insider incident (Ponemon 2026, cited). More than 50% of PR code comes from a Claude Tag-like system (internal).
- **Caveats.** Vendor product case study. The one escalation story is an anecdote. The post says Cowork activity isn't yet in the formal audit logs.
- **Feeds.** agent-guardrails, threat-modeling, adopting-coding-agents.

### "Zero Trust for AI agents" guide and announcement (2026-05-27)

Announcement: <https://claude.com/blog/zero-trust-for-ai-agents>.
Guide: <https://claude.com/resources/guides/zero-trust-for-ai-agents>
(chapters read: "The principles behind Zero Trust" and "Agent implementation
workflow"). PDF: <https://assets.claude.com/4e89a59711a145138bd8edbe7539331abc14ac0b.pdf>
(not read).

- **Principles.** Never trust, always verify. Assume breach. Least privilege. Background: Marsh (1994 thesis) and NIST SP 800-207 (2020).
- **The "impossible, not tedious" test.** Agentic attackers have unlimited patience and near-zero cost per attempt, so friction controls weaken: extra hops, rate limits, odd ports, SMS-based MFA. Prefer controls that make an attack impossible: hardware-bound or short-lived credentials, cryptographic identity, network paths that don't exist. When in doubt, remove a capability instead of throttling it.
- **Eight-phase workflow.**
  1. Requirements, with stakeholders aligned up front.
  2. Supply chain: an AI bill of materials, OpenSSF Scorecard in CI, lockfile audits, reachability analysis, reimplementing tiny unmaintained dependencies, and signing artifacts.
  3. Boundaries: a unique identity per agent instance, actions enforced by permissions rather than instructions, escalation triggers, and deny by default. Compartments must have separate credentials.
  4. Prompt injection: treat all natural-language input as untrusted, add classifiers, and limit who can talk to the agent.
  5. Tools: an allowlist enforced both inside and outside the agent, read-only by default, parameter validation, sandboxes, circuit breakers. "Static API keys are not acceptable" even at the base tier.
  6. Credentials: short-lived and issued by the identity provider, hardware-bound in production, phishing-resistant MFA.
  7. Memory: isolation, integrity checks on retrieval, time limits on retention, versioned rollback.
  8. Measure: dwell time, alert coverage, behavioral drift. Target detection within an hour for critical systems.
- **Numbers (cited, not measured by the guide).** Microsoft's Spotlighting cut indirect-injection success from over 50% to under 2% (arXiv 2403.14720). Anthropic's constitutional classifiers blocked 95% of jailbreaks in testing.
- **Caveats.** Prescriptive, with no evidence that following it cuts incidents. Product tips are vendor docs. The tier definitions sit in chapters not read.
- **Feeds.** agent-guardrails, secrets-management, threat-modeling.

## Agent engineering

### Applied AI team, "Effective context engineering for AI agents" (2025-09-29)

<https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents>

- **Argument.** Context is a finite attention budget, and adding more yields diminishing returns ("context rot"). Aim for the smallest set of high-signal tokens.
- **Practices.**
  - System prompts at the "right altitude", between brittle if-else rules and vague goals. Start minimal and add instructions for observed failures.
  - A few canonical examples rather than a list of edge cases.
  - Tools with no overlap. If a human can't pick between two tools, the agent can't either.
  - Just-in-time retrieval: keep paths and queries, load the data on demand.
  - Long-horizon work: compaction (keep decisions and open bugs, drop old tool output), structured notes outside the context, and subagents that return condensed summaries of about 1,000–2,000 tokens.
- **Caveats.** Qualitative, with no measured gains.
- **Feeds.** large-language-models, agent-instruction-files, feedback-loops-for-agents.

### Ken Aizawa et al., "Writing effective tools for AI agents" (2025-09-11)

<https://www.anthropic.com/engineering/writing-tools-for-agents>

- **Argument.** Tools are a contract between deterministic systems and a non-deterministic caller, so design them for agents and improve them with evals.
- **Process.** Prototype, then evaluate on realistic multi-step tasks with verifiable outcomes. Track accuracy, calls, tokens, and errors. Read the transcripts and let the agent refactor the tools. Hold out a test set to avoid overfitting.
- **Principles.**
  - A few workflow-shaped tools instead of one per API endpoint (for example, `schedule_event` instead of list and create calls).
  - Namespaced names.
  - Readable identifiers instead of UUIDs, and a concise/detailed response option (206 vs. 72 tokens in their Slack example).
  - Pagination and truncation with defaults, and error messages that say what to do next.
  - Descriptions written as if for a new hire.
- **Caveats.** Before/after evals are shown only as charts. Advice is tuned to Claude.
- **Feeds.** large-language-models, shared-agent-configuration, api-styles (designing interfaces for a model caller).

### Zhang, Lazuka, Murag, "Equipping agents for the real world with Agent Skills" (2025-10-16; open standard 2025-12-18)

<https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills>

- **Idea.** A skill is a folder with a `SKILL.md` (name and description in the header) plus extra files and scripts.
- **Progressive disclosure.** Only the name and description load at startup. The body loads when the skill is relevant, and linked files load only as needed. Bundled scripts run without entering the context.
- **Practices.** Start from evals of where the agent falls short. Split large skills into separate files. Write the description carefully, because it decides when the skill triggers. Have the agent record what worked into the skill.
- **Security.** Install skills only from trusted sources. Audit scripts and any network calls, because a skill can exfiltrate data.
- **Caveats.** No measurements.
- **Feeds.** shared-agent-configuration, agent-instruction-files, agent-guardrails (skill supply chain).

### Lance Martin, "Agent harness design: 3 patterns for harnessing Claude's intelligence" (2026-04-02)

<https://claude.com/resources/articles/harnessing-claudes-intelligence>

- **Pattern 1: use tools the model knows well.** Bash and a text editor: Claude 3.5 Sonnet scored 49% on SWE-bench Verified in late 2024 with only those.
- **Pattern 2: strip the harness down.** Let the model orchestrate through code execution, manage its own context (skills, context editing, subagents), and persist memory (compaction, memory folders).
- **Pattern 3: set boundaries deliberately.**
  - Order the prompt for cache hits: static content first, updates as messages, no model switches mid-session, tool search instead of changing the tool list.
  - Use dedicated, typed tools wherever you need to gate, audit, render, or confirm an action, including staleness checks on edits. A raw bash string can't be inspected that way.
- **Stale scaffolding.** Context resets added for one model's "context anxiety" became dead weight with the next. Ask what you can stop doing.
- **Numbers (Anthropic's own benchmark runs, model-specific).** BrowseComp with self-filtered tool output: 45.3% → 61.6%. Compaction: Sonnet 4.5 flat at 43%, Opus 4.6 at 84%. Memory folder on BrowseComp-Plus: 60.4% → 67.2%. The subagent gain of "2.8%" has unclear units.
- **Caveats.** No method or variance reported. Figures go stale with models, as the article itself argues.
- **Feeds.** feedback-loops-for-agents, agent-guardrails, large-language-models.

### Diane Sarkis, "When to fold subagents into your main agent loop" (2026-10-22)

<https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop>

- **Argument.** A single loop with progressive disclosure often beats orchestrator-plus-subagents on quality, cost, and latency.
- **When subagents still earn their place.** Context bloat, parallel work that needs fresh context, or tool-selection failures and conflicting instructions.
- **Method.** Start with an end-to-end eval set; 10 golden examples is enough to begin. First call the subagents as tools to get a baseline. Then fold them in one at a time and compare. Run each eval more than once: a regression appeared in only one of two runs.
- **Ownership.** One central team owns the system prompt and end-to-end quality. Other teams own their skills and evals.
- **Tools.** Group them by user intent. Tool choice degrades above roughly 30–50 definitions, so defer the rest with tool search.
- **Numbers.** One customer's single loop ran about 2× faster. Claude Code's system prompt shrank by more than 80%.
- **Caveats.** Anecdotes from unnamed deployments, with no published scores. It contradicts the trends report's multi-agent prediction. That disagreement is useful to record.
- **Feeds.** feedback-loops-for-agents, large-language-models.

### William Hu, "Building always-on agents" (2026-11-13)

<https://claude.com/resources/articles/building-always-on-agents>

- **Argument.** An always-on agent is a series of short runs around five durable parts: an event inbox, timers, memory, permissions, and an outbox.
- **Inbox.** A durable table that acknowledges events fast and is the source of truth for retries. One worker per inbox, deduplicated by source ID, with pending events batched into one run.
- **Timers.** Separate stores for one-off follow-ups and recurring schedules.
- **Memory.** Save only what can't be looked up again, and keep pointers for the rest. Always load instructions, an index, and a log of what the agent already reported. Read notes and progress on demand.
- **Permissions.** A credential proxy outside the agent. Deferred approvals end the run and resume from an inbox event.
- **Outbox.** Start quiet and earn the user's attention, tuning with evals.
- **Numbers.** Opus 5.5 cost 78% less per solved task than Opus 5 on one unnamed benchmark, and about 40% less on typical workloads.
- **Caveats.** Architecture advice, not measured. It doesn't cover failure rates or the privacy of stored memory.
- **Feeds.** feedback-loops-for-agents (unattended runs), message-brokers (the inbox is a durable queue with dedup), idempotency.

## Case studies

### Nicholas Carlini, "Building a C compiler with a team of parallel Claudes" (2026-02-05)

<https://www.anthropic.com/engineering/building-c-compiler>

- **Setup.** 16 agents in containers looped without supervision against a shared bare git repo. Agents claimed tasks with lock files, git conflicts settled double claims, and there was no orchestrator.
- **Lessons.**
  - The verifier is everything: a wrong test means solving the wrong problem. CI stops regressions.
  - Shape output for the model: terse test output, one-line greppable errors, and a fast sampled test mode to counter "time blindness".
  - Keep READMEs and progress files, because each agent starts cold.
  - When every agent hit the same kernel bug, the author used GCC as a known-good oracle so agents worked on different files.
  - Specialist roles: deduplication, performance, documentation.
- **Numbers.** About 2,000 sessions over two weeks, about $20,000 in API cost, about 100,000 lines of Rust. It builds Linux 6.9 on three architectures and passes 99% of most test suites.
- **Caveats.** One experiment by the vendor. The output is less efficient than GCC with optimizations off, needs GCC's assembler and linker, and fixes often broke features. The author's stated worry is unverified autonomous code.
- **Feeds.** feedback-loops-for-agents, testing-pyramid, contract-testing (oracle testing).

### Source control team, "Redesigning source control at Anthropic" (2026-10-13)

<https://www.anthropic.com/research/redesigning-source-control>

- **Argument.** Git assumes offline, distributed humans, but Anthropic's clients are mostly always-online agents and CI. A team of seven built Scion, a server-centric system, and moved the monorepo off git in five months while merge volume grew 10×.
- **Design.** The server does commits, merges, rebases, history, and blame, and source control is exposed as an API. Working copies are optional and sparse. Changesets are content-addressed. Clients request immutable objects through three cache tiers.
- **Process.** A traditional merge queue with a global lock couldn't keep up. They moved to post-merge and pre-deploy testing and let the agent fix conflicts. Engineers' main job became saying no and reviewing intent. Agents broke constraints, such as scanning logs instead of using the API. Hermetic simulation and fuzzing kept agent-written code honest. Agents watched dashboards alongside traditional alerts.
- **Numbers (internal).** Merges grew from about 2,500 to over 30,000 a day (May–September 2026). About 25 million CI checkouts a day. Infrastructure about 200× smaller than the old git mirrors, checkouts in seconds instead of minutes, and a 25% CPU saving for CI.
- **Caveats.** The authors say it only makes sense at the scale of tens of thousands of engineers or agent swarms. No method or baselines are given. Developer experience and cost aren't measured.
- **Feeds.** continuous-delivery (merge queues at agent volume), reviewing-ai-generated-code, big-bang-rewrite (a five-month migration as a counterpoint).

## Found but not read yet

- Zero Trust guide chapters: "Building for the next threat landscape", "Applying Zero Trust to agentic AI services", "Defensive operations at the speed of autonomous threats", and the full PDF.
- "Preparing your security program for AI-accelerated offense" and the agent identity access model article (linked from the CISO guide).
- "Building agents with the Claude Agent SDK" (2025-09-29), Managed Agents, the commerce agents guide, and the harness design for long-running apps post.
- Customer pieces linked from Swanson: Block (migrations), Comcast and Booz Allen (security), Uber (AI insider-threat programs).
- The primary source for the "60% use, 0–20% fully delegated" finding (Anthropic Societal Impacts).
