# Sources: OpenAI's published practice

Raw material from OpenAI's guides, docs, and alignment-blog posts on
running engineering with coding agents (Codex). Gathered 2026-11-13.
Cited in (as OpenAI's own account): agent-autonomy (Trębacz et al.,
auto-review of agent actions). The Anthropic counterpart is
`anthropic-resources.md`.

Treat all of it as **vendor practitioner accounts**, not research. OpenAI
sells the tools it describes, the figures are internal and unaudited, and
the guides end in a sales pitch. Under the wiki's position (see
`coding-with-ai.md`), a number from here can show what one firm says it
watches, never what to expect.

Notes are paraphrased. Short quotes are marked. Each entry ends with the
articles it would feed, by concept owner (see `CLAUDE.md`). openai.com
refuses automated fetches, so its blog posts were read through coverage
or not at all; each entry says which. OpenAI's developer docs now redirect
to learn.chatgpt.com.

## Recurring themes across sources

- **The bottleneck moves to verification.** Agents become the first-pass implementer and humans the reviewers and source of direction (AI-native guide; code verification post). Same conclusion as Anthropic and the Harvard and CMU/Stanford studies in `coding-with-ai.md`.
- **AI review is a first pass, not a gate.** OpenAI calls its reviewer "a support tool, not a replacement" and warns against reading a clean review as a guarantee. The AI-native guide admits AI review doesn't necessarily make PRs faster. This matches the wiki's rule that a human approves every merge.
- **Precision beats recall for review bots.** Noisy reviewers get ignored, so OpenAI tunes for fewer, high-impact comments (code verification post; AI-native guide).
- **Persistent context goes in AGENTS.md, layered by directory.** Add a rule after the agent repeats a mistake, not up front (best practices; How OpenAI uses Codex). Same idea as Anthropic's CLAUDE.md loop.
- **Plan first, then code, and size tasks to about an hour.** Ask/Plan mode before code mode (How OpenAI uses Codex; best practices).
- **Start with one agent.** Split into several only when instructions or tool choice break down (building agents guide). Agrees with Anthropic's "fold subagents back in" advice.
- **Bound the agent with a sandbox, then automate the approvals.** OpenAI puts a reviewer agent where the human approval click was (auto-review). Anthropic's material leans on deny-by-default and credentials outside the sandbox; both keep the sandbox as the hard limit.

## Org design and rollout

### "Building an AI-Native Engineering Team" (date and author not stated)

Subtitle: "How coding agents speed up the software development lifecycle."
<https://learn.chatgpt.com/guides/build-ai-native-engineering-team>
(redirected from developers.openai.com/codex/guides/build-ai-native-engineering-team;
PDF at <https://cdn.openai.com/business-guides-and-resources/building-an-ai-native-engineering-team.pdf>).
Read in full.

- **Argument.** Coding agents now handle the mechanical, multi-step work in every phase of the software development lifecycle (SDLC). Engineers keep architecture, product intent, and quality. Adopt incrementally, starting with well-scoped tasks.
- **Every phase splits into delegate, review, and own.** Plan, Design, Build, Test, Review, Document, Deploy and Maintain. In Plan, for example, the agent does a first feasibility pass while estimates, priorities, and trade-offs stay human.
- **Tests come from a separate session.** Write tests in a different session from the feature, confirm they fail first, and check the agent didn't write stubbed or shortcut tests.
- **Review bots must be terse.** Tune for P0/P1 bugs with short output, because "overly verbose responses are ignored." The guide concedes AI review "doesn't necessarily make the pull request process faster."
- **Docs are drafted by agents and checked by people.** Agents write summaries and PR descriptions. Humans review service overviews, public API docs, and runbooks before publishing.
- **Operations stays human at the decision point.** Agents parse logs, find suspect commits, and propose hotfixes over MCP connections. Engineers confirm root cause and make the production call. Define access scopes and rehearse simulated incidents.
- **Rollout.** Start with well-scoped tasks, add guardrails (AGENTS.md, a PLAN.md, passing test and lint loops), and widen scope as reliability shows. Track reactions to review comments, and keep a set of gold-standard PRs as an evaluation set.
- **Numbers.** Cites METR (Aug 2025): leading models finish about 2 h 17 min of work at ~50% success, doubling about every seven months. Says developers spend 2–5 hours a week on review (no source). Says work that took weeks now takes days (no measurement).
- **Caveats.** Undated, unsigned marketing. Outcome claims have no method or baseline. Customer stories (Cloudwalk, Sansan, Virgin Atlantic) are one-paragraph testimonials.
- **Feeds.** adopting-coding-agents, reviewing-ai-generated-code, spec-first-agent-tasks, test-driven-development, incident-response.

### "How OpenAI uses Codex" (undated, 13-page PDF)

<https://cdn.openai.com/pdf/6a2631dc-783e-479b-b1a4-af0cfbd38630/how-openai-uses-codex.pdf>;
landing page <https://openai.com/business/guides-and-resources/how-openai-uses-codex/>
(refused automated fetch). PDF read in full. It describes Codex as "still in
research preview," so it predates the 2026 material.

- **Argument.** Built from interviews and internal usage data, it lists how teams (Security, Product Engineering, Frontend, API, Infrastructure, Performance) use Codex.
- **Seven use cases.** Code understanding (on-call triage: paste a stack trace and ask where the flow lives), refactors and migrations across many files, performance hot spots, test coverage for thin modules, scaffolding and last-mile release tasks, capturing interrupted work, and exploring design alternatives or finding sibling bugs.
- **Ask before you code.** For large changes, get a plan in Ask mode and feed it to Code mode.
- **Size tasks to about an hour.** Or a few hundred lines. Expect that to grow as models improve.
- **Invest in the agent's environment.** Startup scripts, environment variables, and network access "significantly" cut the error rate. Fix build errors in the environment config as they show up.
- **Write prompts like a GitHub issue.** File paths, component names, diffs, doc snippets, and "do it the way module X does."
- **Use the task queue as a backlog.** Fire off tangents and drive-by fixes and review the PRs later.
- **AGENTS.md holds what code can't show.** Naming conventions, business logic, known quirks, dependencies.
- **Best-of-N.** Generate several attempts and pick or combine the best.
- **Numbers.** Anecdotes only: "save 30 minutes … by spending 5 minutes on a prompt," and four PRs merged on a day of meetings.
- **Caveats.** Unattributed quotes chosen by the vendor, no data, and a product tour of features that may have changed.
- **Feeds.** adopting-coding-agents, spec-first-agent-tasks, agent-instruction-files, reproducible-dev-environments.

### Ryan Lopopolo (OpenAI), "Harness engineering: leveraging Codex in an agent-first world" (2026-02)

Original: <https://openai.com/index/harness-engineering/> (refused automated
fetch; **not read**). Notes come from Leela Kumili, "OpenAI Introduces Harness
Engineering…", InfoQ, 2026-02-21:
<https://www.infoq.com/news/2026/02/openai-harness-engineering-codex>.
InfoQ quotes Lopopolo but doesn't name the post's author; search results
attribute it to him and date it 2026-02-11.

- **Argument.** Engineers design the environment, state intent, and give feedback while Codex writes the code, opens PRs, and iterates. The team's job becomes making agents effective.
- **Docs are the agent's source of truth.** A structured docs directory holds maps, execution plans, and design specs. Linters and CI check that the cross-linked docs stay valid.
- **Architecture is enforced by tests.** Dependencies flow one way through fixed layers (types, config, repo, service, runtime, UI), and structural tests block violations.
- **Agents get the telemetry.** Logs, metrics, and spans let agents reproduce bugs in isolated environments.
- **Numbers.** About a million lines of code in five months for an internal beta, with no hand-written source, by "a small team." Search snippets (not verified against the post) add about 1,500 merged PRs, 3.5 PRs per engineer per day, a team growing from three to seven, and roughly 20% of time early on spent cleaning up low-quality output.
- **Third-party reaction.** Martin Fowler (LinkedIn, quoted by InfoQ) groups harness engineering into context engineering, architectural constraints, and garbage collection.
- **Caveats.** Secondhand. Greenfield product, vendor self-report, no defect, review, or quality data. Lines of code is an output measure.
- **Feeds.** feedback-loops-for-agents, navigable-codebases, agent-instruction-files.

## Review and safety

### Maja Trębacz et al., "A Practical Approach to Verifying Code at Scale" (2025-12-01)

OpenAI Alignment Research Blog. Authors: Trębacz, Sam Arnesen, Albin Cassirer,
Max Johnson, Xin Lin, Thibault Sottiaux, with the Codex team.
<https://alignment.openai.com/scaling-code-verification/>. Read in full.

- **Argument.** Human review can't keep up with AI-written code, so an agentic reviewer acts as one output monitor in a defense-in-depth stack. It must favor signal and developer trust over catching everything.
- **Precision over recall, on purpose.** They accept "modestly reduced recall" for high signal; a defense too noisy to use fails.
- **Comment only when it pays.** A finding is worth posting when the expected saving beats the cost of checking it plus the cost of a false alarm. Style nits can be worth less than nothing. Teams steer this through instructions or AGENTS.md.
- **Repo access and execution help.** Diff-only review is fast but misses context. Giving the reviewer the whole repo and the ability to run code caught more critical issues with fewer false alarms.
- **Training graders and shipped reviewers differ.** A grader used in training can be oversensitive. One verifier for both jobs risks a generator that learns to please the grader.
- **Checking is cheaper than writing.** In a sweep of reviewer budget, the reviewer caught a large share of known severe bugs at a small fraction of the generator's tokens.
- **Risks the authors name.** Over-reliance (a clean review read as a guarantee), generator and reviewer sharing one model (capabilities and blind spots may rise together; "no clean direct measurement"), and differences between human and agent PRs.
- **Numbers (internal).** Reviews every internal PR. Comments on 36% of PRs fully written by Codex cloud. 52.7% of comments lead to a code change (46% on Codex PRs vs 53% on human PRs). Over 100,000 external PRs a day (Oct 2025). Over 80% of reactions positive ("early signals").
- **Caveats.** Vendor self-report with no samples or intervals. The budget study only covers bugs humans already found. Ends with a product call to action.
- **Feeds.** reviewing-ai-generated-code, code-review, large-language-models (evaluation).

### Trębacz et al., "Auto-review of agent actions without synchronous human oversight" (2026-04-30)

OpenAI Alignment Research Blog. Authors: Maja Trębacz, Sam Arnesen, Ollie
Matthews, Dylan Hurd, Won Park, Owen Lin, Joe Gershenson.
<https://alignment.openai.com/auto-review>. Read in full.

- **Argument.** A separate reviewer agent replaces the human approval click at the sandbox boundary. It is a safer default than constant manual approval or full access, but "should not be treated as a guarantee of security."
- **The sandbox does the bounding.** The default is workspace-write, approval on request, no network. Only escalations (network, writes outside the workspace, leaving the sandbox) go to review.
- **A separate reviewer is easier to trust.** The main agent is optimized to finish; a reviewer that only decides yes or no is simpler to evaluate. It weighs user intent, environment, policy, and impact.
- **What it blocks.** Data exfiltration, exposing secrets, deletion, weakening security settings, running untrusted code, and following untrusted content that conflicts with the user.
- **Denials carry a reason.** The agent finds a safe alternative in "more than half of cases." Repeated denials stop the run, to limit gaming the reviewer.
- **Why humans weren't enough.** Full-access mode, over-broad allow rules (for example, everything starting with `python`), and users approving commands they don't understand.
- **Known failures.** Red-teaming found cases where the reviewer could be misled into approving. It doesn't protect against a scheming model that makes benign-looking escalations or misbehaves inside the sandbox.
- **Numbers.** About 200× fewer approval stops than manual mode. About 99% of escalated actions approved (99.1% on sampled March 2026 traffic; 99.93% of all actions). Synthetic safety sets: 90.3% of overeager actions denied, 99.3% of prompt-injection attacks denied (90.2% across all categories), 96.1% recall on MonitoringBench Hard. Illustrative snapshot: of 10,000 actions, 720 reviewed and 7 denied.
- **Caveats.** Usability data from internal traffic; safety data from sets the same team built. No sample sizes. The reviewer model is GPT-5.4 Thinking at low effort.
- **Feeds.** agent-guardrails, feedback-loops-for-agents (unattended runs), threat-modeling.

### Codex docs, "Auto-review" (undated)

<https://learn.chatgpt.com/docs/sandboxing/auto-review> (redirected from
developers.openai.com/codex/auto-review). About 80% read verbatim; points
marked *(summary)* came from the fetch tool's summary of the rest and need
checking.

- **It only reviews what would have prompted a human.** Already-allowed actions skip review, and modes without approvals (full access, "never") skip it entirely, so it needs an enforceable sandbox.
- **Admins can pin it.** A managed requirements file can restrict approval policies, reviewers, and sandbox modes *(summary)*.
- **The reviewer sees a compact transcript.** User messages, tool calls and outputs, and the pending action, but not hidden reasoning. It can run read-only checks *(summary)*.
- **Denials stop runaway retries.** Three denials in a row, or 10 in the last 50, interrupt the turn; a single denial does for cybersecurity-designated models *(summary)*.
- **Caveats.** Product docs, with configuration that will change; no evaluation data.
- **Feeds.** agent-guardrails, shared-agent-configuration.

## Agent engineering

### Codex docs, "Best practices" (undated)

<https://learn.chatgpt.com/guides/best-practices> (redirected from
developers.openai.com/codex/learn/best-practices). The prompt section was
read verbatim; the rest is from the fetch tool's summary and needs checking.

- **Prompts state four things.** Goal, context (files, docs, errors), constraints, and "done when."
- **AGENTS.md is short and earned.** Repo layout, run/build/test/lint commands, conventions, don'ts, and what "done" means. Add rules after repeated mistakes. Layers: global in `~/.codex`, repo root, then subdirectories, with the closest file winning *(summary)*.
- **Plan hard tasks first.** Plan mode, let the agent interview you, or a PLANS.md template for multi-step work *(summary)*.
- **Verify before you trust.** Tests, lint, types, a diff review, and a `/review` pass that can follow a team `code_review.md` *(summary)*.
- **One chat per unit of work.** Pick reasoning effort by task difficulty *(summary)*.
- **Skills and automations.** A skill does one job and says when to use it. Schedule only workflows that already work by hand, in their own worktree *(summary)*.
- **Caveats.** Product docs with no evidence behind the advice.
- **Feeds.** agent-instruction-files, spec-first-agent-tasks, shared-agent-configuration, feedback-loops-for-agents.

### "A practical guide to building agents" (undated, 34-page PDF)

<https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf>;
landing page <https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents/>
(refused automated fetch). PDF read in full. It names o1 and o3-mini, so it
dates from 2025.

- **Argument.** About LLM agents in general, not coding. Build one only where rules engines struggle: nuanced judgment, unwieldy rule sets, or unstructured input. Otherwise "a deterministic solution may suffice."
- **Three parts.** A model, tools (data, action, and other agents as tools), and instructions.
- **Baseline with the best model, then trade down.** Set up evals, hit the accuracy target with the most capable model, then swap in smaller models where they still pass.
- **Write instructions from existing procedures.** Turn runbooks and policy docs into numbered steps with explicit actions and edge cases.
- **One agent first.** Add tools before adding agents. Split when prompts fill with branching logic or similar tools get confused (some agents handle 15+ distinct tools; others fail with under 10 overlapping ones).
- **Two multi-agent shapes.** A manager calling specialist agents as tools, or peers handing control to each other.
- **Every run needs an exit.** A final-output tool, a reply with no tool calls, an error, or a turn limit.
- **Guardrails are layered.** Relevance and safety classifiers, PII filters, moderation, regex rules, output checks, and a low/medium/high risk rating per tool. They supplement, not replace, authentication, access control, and normal security.
- **Hand back to a human on two triggers.** Too many failed attempts, or a high-risk action (irreversible, financial) until trust is earned.
- **Caveats.** Vendor guidance; code samples use OpenAI's Agents SDK. The guardrail diagram includes a sample injection attempt as an illustration, which is example content, not an instruction.
- **Feeds.** large-language-models, agent-guardrails, feedback-loops-for-agents.

## Found but not read yet

- "Running Codex safely" (<https://openai.com/index/running-codex-safely/>): sandbox, approvals, identity and credentials, and security-triage telemetry. Refused automated fetch.
- "How we used Codex to build Sora for Android in 28 days" (2025-12-12, <https://openai.com/index/shipping-sora-for-android-with-codex/>). Search snippets: a small team, 18 days to an internal build, about 5 billion tokens, and a switch from one big prompt to plan-first work with many AGENTS.md files. Refused automated fetch.
- The original harness engineering post (see above).
- Codex Security (research preview, March 2026), custom code review rules, and a post on securing persistent agents, all listed on the developer blog (<https://developers.openai.com/blog>).
- Secondary accounts of how the Codex team works (Pragmatic Engineer, Engineering Leadership newsletter, Every). Paywalled or secondhand; claims such as "4–8 parallel agents per engineer" are unverified.
