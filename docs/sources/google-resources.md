# Sources: Google and DeepMind's published practice

Raw material from Google Research, Google DeepMind, Google Cloud, and the
Google Developers Blog on engineering with AI assistance and coding agents.
Gathered 2026-11-14. Cited in: agent-autonomy (Díaz, Kern, and Olive);
technical-debt (Nikolov et al.; Ziftci et al.); metric-fixation (Tabachnyk
et al., denominators); navigable-codebases (Saccone and Garikapati). The
counterparts are `anthropic-resources.md` and `openai-resources.md`.

Treat all of it as **vendor accounts**. Google sells Gemini, Antigravity,
and Jules, and every figure is internal. Unlike the other two vendors,
much of Google's material is research with a stated method: online A/B
tests, a difference-in-differences study with confidence intervals, and
footnoted metric definitions. That makes the numbers easier to interpret,
not independent. DORA is also a Google Cloud program; its reports are
already in `coding-with-ai.md` and are not repeated here.

Notes are paraphrased. Short quotes are marked. Each entry ends with the
articles it would feed, by concept owner (see `CLAUDE.md`). Several pages
were read partly verbatim and partly through the fetch tool's summary;
each entry says which, and points that rest on the summary are marked
*(summary)*.

## Recurring themes across sources

- **The bottleneck moves to review.** Authors "increasingly become a reviewer" (2024 Research blog); review speed limited the JUnit migration; Google Cloud's Office of the CTO says writing got fast and reviewing and integrating did not. Same conclusion as Anthropic, OpenAI, and the Harvard and CMU/Stanford studies.
- **Cheap checks first, a human last.** The migration pipeline discards a change at the first failed check (parse, an LLM "was this needed" check, build, tests) before a person sees it. Jules's critic and CodeMender's critique agent review output before the human does. Every migration change and every CodeMender patch still gets human review.
- **Tune suggestion bots for precision.** The review-comment assistant targets 50% precision because wrong suggestions cost time and trust. Same idea as OpenAI's "fewer, high-impact comments".
- **Measure with experiments, and define the metric.** Google is the only vendor here that publishes A/B results and a causal estimate with intervals. Its own "share of code from AI" figure ranges from 28.7% to about 70% depending on the denominator (see the IDE paper), which is a live example of metric-fixation's warning.
- **Stale context costs agents real time.** Old bug-referencing TODOs send agents on detours that add about three-quarters more tokens (Agent Distraction). Codebase hygiene now has an agent-cost argument, which supports navigable-codebases.
- **Context files: hierarchical, focused, pruned.** GEMINI.md loads global, project, and subdirectory files, and can be configured to read AGENTS.md. Same shape as CLAUDE.md and AGENTS.md.
- **Hybrid security: deterministic limits plus model-based defenses.** Google says model-based defenses can't be relied on alone for critical or irreversible actions. That sits between Anthropic's deny-by-default leaning and OpenAI's reviewer agent in place of the approval click; all three keep a hard outer boundary.
- **Split work until each piece can be checked.** DeepMind's "contract-first decomposition" is the same idea as spec-first agent tasks.
- **No org playbook.** Google has published nothing like OpenAI's AI-native engineering guide or Anthropic's org essays. The nearest are Pichai's keynote figures and one Office of the CTO post.

## Org and rollout

### Satish Chandra and Maxim Tabachnyk, "AI in software engineering at Google: Progress and the path ahead" (2024-06-06)

<https://research.google/blog/ai-in-software-engineering-at-google-progress-and-the-path-ahead/>.
Google Research blog. Read in full (figures are images; values not in text).

- **Argument.** AI help for engineers moved from demos to heavily used internal products. Inline code completion came first; review-comment resolution, smart paste, build-fix suggestions, and natural-language edits followed the same pattern. Next: testing, code understanding, maintenance, and agents doing larger tasks.
- **Three shipping rules.** Prioritize by feasibility and impact; iterate fast on UX and model quality; measure against productivity and satisfaction.
- **Inline beats on-demand.** Suggestions accepted with one tab or click. Features users had to remember to trigger "failed to scale".
- **Online experiments over offline metrics.** Offline metrics are "only rough proxies of user value".
- **The opportunity funnel.** Suggestions are lost when the model isn't confident, answers too late, is wrong, or isn't noticed. Teams optimize each step.
- **Numbers.** 37% acceptance for completions (shown for over 750 ms while not typing). About 50% of code characters AI-completed (accepted AI characters over typed plus accepted; paste excluded). Over 8% of review comments addressed with AI help. About 2% of IDE code from smart paste.
- **Caveats.** Internal, self-measured. Says developers still spend time reviewing suggestions. Doesn't discuss how the numbers generalize.
- **Feeds.** adopting-coding-agents, metric-fixation, large-language-models.

### Tabachnyk, Shu, Frömmgen, et al., "Achieving Productivity Gains with AI-based IDE features: A Journey at Google" (2026-01-27)

arXiv:2601.19964, LLM4Code '26 workshop at ICSE '26.
<https://arxiv.org/abs/2601.19964>. Body read verbatim; references only via
the fetch summary.

- **Argument.** Productivity gains need work on five layers at once: UX, integration (latency, context), model tuning on product data, feature metrics, and overall productivity metrics. Covers code completion and "Transform Code", a natural-language edit feature.
- **Metrics defined.** FCML (fraction of code by ML): accepted AI characters over typed, short pastes (under 1,000 characters), and accepted AI characters. Acceptance counts a rejection only if shown 750 ms or more.
- **Completion engineering.** Cache and reuse requests so suggestions stay stable while typing, cancel stale requests, use the smallest model that meets latency and recover quality through fine-tuning, cap tokens.
- **Numbers, completion.** Caching: 35% hit rate, p50 latency −9%, acceptance +17%, FCML +41%. Richer context: acceptance +5%, FCML +11%, median latency +46%. March 2025: FCML 28.7% (70.6% with pastes left out of the denominator), acceptance 45%.
- **Numbers, Transform Code.** A more visible entry point: +40% prompts. Fine-tuning on about 400 user rewrites raised acceptance from 55% to 63% (another section says "O(100)" examples). Acceptance 68%, under 1 s average latency.
- **Productivity study.** Difference-in-differences: 36k adopters vs 18k non-adopters, Nov 2023–Dec 2024. Changelists per user-month +17.5% (95% CI 15.9–19.0%); time away searching internal resources −3.6%; active coding time per changelist not significant. Largest effects in the first two months.
- **Caveats (authors').** Observational, so the size "cannot be definitively guaranteed"; possible novelty effect; only Transform Code was studied this way; acceptance is a proxy. Says agentic tools "have not been in enterprise usage long enough" for a comparable study.
- **Feeds.** adopting-coding-agents, metric-fixation, large-language-models.

### Sundar Pichai, "Cloud Next '26: Momentum and innovation at Google scale" (2026-04-22)

<https://blog.google/innovation-and-ai/infrastructure-and-cloud/google-cloud/cloud-next-2026-sundar-pichai/>.
Read in full.

- **Claim.** 75% of new code at Google is "AI-generated and approved by engineers", up from 50% the previous fall. Google is "shifting to truly agentic workflows".
- **Migration claim.** A complex migration by agents and engineers together finished six times faster than engineers alone could a year earlier.
- **Tool named.** Antigravity, Google's agentic development platform, used to build the first Gemini app for macOS (prototype in a few days).
- **Caveats.** A CEO keynote. No definition of "AI-generated" (compare the IDE paper's denominators), no method for the 6× figure. Press coverage adds earlier baselines (over 25% in Oct 2024) that aren't on this page.
- **Feeds.** adopting-coding-agents, metric-fixation.

### Lee Boonstra (Google Cloud, Office of the CTO), "When AI writes the code, who reviews it?" (2026-04-28)

<https://cloud.google.com/transform/when-ai-writes-the-code-who-reviews-it-cto-google-cloud>.
Read in full.

- **Argument.** Writing code got much faster; reviewing and integrating didn't. Better prompts or models won't fix that; working agreements and tool limits will.
- **Practices.** An AI-written reviewer guide on every pull request (what changed, what might break, risk). Linters, rules, skills, and mandatory generated tests as guardrails. Less style nitpicking on disposable code, more attention to architecture. A "conditional LGTM" (approve if tests pass) across time zones. Quiet hours for approval requests. Weekly sessions to share what agents found.
- **Security.** A policy engine checks permission before any tool runs. Placeholders replace personal data in templates. Old agents retired after a browser agent in auto-approve mode reached a deprecated agent and sent false emails to about fifty colleagues.
- **Numbers.** Only a third-party survey (frequent AI users 45% more likely to report high burnout) and anecdotes.
- **Caveats.** One engineer's first-person account; no throughput or defect data.
- **Feeds.** reviewing-ai-generated-code, code-review, agent-guardrails.

## Migrations

### Celal Ziftci, Stoyan Nikolov, et al., "Migrating Code At Scale With LLMs At Google" (2025-04-13)

arXiv:2504.09691, accepted at FSE 2025. <https://arxiv.org/abs/2504.09691>.
First half read verbatim; discussion and threats to validity via the
fetch summary only.

- **Task.** Moving 32-bit IDs to 64-bit across the monorepo.
- **Pipeline.** Code indexing (Kythe) finds a deliberately over-inclusive set of references. Rules sort them into irrelevant, not-migrated, relevant, and left for a developer. Gemini (prompted, not fine-tuned for the task) proposes a diff for each file, three tries. Checks run cheapest first and stop at the first failure: completed, not whitespace-only, parses and changes the syntax tree, an LLM check that the change was needed, builds, passes tests. Failures go to a human. Runs nightly.
- **Humans.** Experts pick the IDs, review every change, fix failures, and roll out. Code owners approve in Google's review tool.
- **Numbers.** 39 migrations, 12 months, 3 developers. 595 changes: 36% LLM only, 38% LLM then human, 26% human only. 74% of changes and 69% of edits (by edit distance) from the LLM. Developers estimated total time cut by 50%.
- **Caveats.** Time saving is the developers' estimate; edit distance is a proxy for effort; references beyond five hops can be missed. *(Summary)* single company and migration type, tool builders also the users.
- **Feeds.** technical-debt, expand-and-contract, adopting-coding-agents.

### Stoyan Nikolov, Daniele Codecasa, et al., "How is Google using AI for internal code migrations?" (2025-01-12)

arXiv:2501.06972, experience report. <https://arxiv.org/abs/2501.06972>.
First half read verbatim; the rest via the fetch summary.

- **Argument.** LLMs alone aren't enough. Combine syntax-tree tools and heuristics with the model, keep human review and staged rollout, and judge success by end-to-end time including review and landing.
- **Success bar.** At least 50% faster end to end, not just faster code generation.
- **Numbers.** Ads ID migration: 80% of landed modifications fully AI-written; total time cut by an estimated 50%. JUnit3 to JUnit4: 5,359 files, 149,000+ lines in 3 months, about 87% of AI code committed unchanged, and review speed was the bottleneck. *(Summary)* Joda-Time to java.time: about 89% time saved on small clusters only.
- **Caveats (authors').** Not a controlled study; most figures are the authors' estimates; long-term quality effects "yet to be seen"; commit ratio is a rough proxy for time saved.
- **Feeds.** technical-debt, reviewing-ai-generated-code, adopting-coding-agents.

## Review

### Alexander Frömmgen and Lera Kharatyan, "Resolving code review comments with ML" (2023-05-23)

<https://research.google/blog/resolving-code-review-comments-with-ml/>.
Read in full. Paper: Frömmgen et al., ICSE 2024 SEIP (not read).

- **Argument.** Acting on each review comment is a large hidden cost. A model trained on past comments and the edits that resolved them proposes the fix.
- **Precision target.** Tuned to 50% precision: higher shows too few suggestions, lower wastes time and erodes trust.
- **Feedback loop.** A "Was this helpful?" button in beta exposed recurring failures, which became filters at serving time.
- **Numbers.** About 60 minutes of active work per change between sending for review and submitting. Offline, 52% of comments addressed at 50% precision. 40–50% of previewed suggestions applied. A prominent button doubled previews from about 20% to 40%. "Hundreds of thousands of hours" saved a year is a projection.
- **Caveats.** Productivity A/B test planned, results not reported. Supported languages only.
- **Feeds.** code-review, reviewing-ai-generated-code.

### Kathy Korevec, Mehadi Hassen, Yiguang Zhang, "Meet Jules' sharpest critic and most valuable ally" (2025-08-12)

<https://developers.googleblog.com/en/meet-jules-sharpest-critic-and-most-valuable-ally/>.
Google Labs. Read in full.

- **Argument.** Jules, Google's asynchronous coding agent, now has a critic that reviews each proposed change before the user sees it ("critic-augmented generation").
- **How it works.** The critic flags problems but doesn't fix them; Jules revises and the critic re-reviews until clean. Examples: a patch that passes tests but fails on unseen inputs, an unnecessary quadratic algorithm. Positioned as a judge without a reference answer, unlike linters or tests.
- **Caveats.** No evaluation data. One pass for now. An LLM judging LLM output; the page still tells users to review the code.
- **Feeds.** reviewing-ai-generated-code, feedback-loops-for-agents.

## Codebase and context

### Sam Saccone and Madhuri Garikapati, "Agent Distraction" (2026-11-06)

<https://developers.googleblog.com/agent-distraction/>. Read in full.
Secondary coverage (byteiota) adds figures not in the original, such as
"913,000 sessions" and a third-party tool's "41% fewer steps"; those are
excluded here.

- **Finding.** Agents act on inline bug references (TODO or FIXME citing a bug) the developer didn't ask about, often for bugs already closed. Measured from traces of agent sessions across thousands of engineers.
- **Numbers.** 13% of file-reading sessions met such a reference; agents acted on 6% of encounters; 83% of those actions were unprompted. 41% of unprompted detours chased closed tickets. Sessions with a detour took 70% more steps, 77% more tokens, and 105% more wait time than comparable sessions (regression with controls, p<0.0001).
- **Fix.** Agents scanned for references to fixed or obsolete bugs, checked bug and file history, and proposed deletion only when the TODO was confirmed obsolete. Thousands removed in six months; over 95% accepted by human reviewers.
- **Recommendation.** Treat low-value cleanup as worth doing again, since agents act on that debt at scale; aim for "agent friendly codebases".
- **Caveats.** Observational; bug-referencing TODOs are one proxy for stale context; no limitations section.
- **Feeds.** navigable-codebases, technical-debt, feedback-loops-for-agents.

### Gemini CLI docs, "Provide context with GEMINI.md files" and "Manage context and memory" (updated 2026-05 and 2026-06)

<https://www.geminicli.com/docs/cli/gemini-md/>;
<https://www.geminicli.com/docs/cli/tutorials/memory-management>. Read in full.
Both pages say Gemini CLI was replaced by Antigravity CLI for unpaid and
Google One users on 2026-06-18.

- **Hierarchy.** Global (`~/.gemini/GEMINI.md`), then workspace directories and their parents, then just-in-time loading when a tool touches a directory. All found files are concatenated and sent with every prompt.
- **Tools.** `@file.md` imports; `/memory show` displays exactly what's sent; `/memory reload` after edits. The filename is configurable, including AGENTS.md.
- **Guidance.** Keep it focused and actionable; negative constraints ("do not use X") often work better than vague positives; keep one-off facts in chat memory, not the file; periodically remove outdated rules.
- **Caveats.** Vendor docs for a product partly retired.
- **Feeds.** agent-instruction-files, shared-agent-configuration.

## Security and delegation

### Santiago Díaz, Christoph Kern, Kara Olive, "Google's Approach for Secure AI Agents: An Introduction" (May 2025)

<https://research.google/pubs/an-introduction-to-googles-approach-for-secure-ai-agents/>;
PDF <https://storage.googleapis.com/gweb-research2023-media/pubtools/1018686.pdf>.
18-page PDF read in full.

- **Two risks.** Rogue actions (unintended, harmful, or against policy), usually from prompt injection but also from misreading an ambiguous request; and sensitive data disclosure, often via exfiltration through URLs, commit messages, or rendered Markdown images.
- **Three principles.** Agents need well-defined human controllers, with explicit confirmation for critical or irreversible actions. Agent powers must be limited to the current purpose, not just statically minimized, and an agent must never escalate its own privileges. Agent actions, and where feasible planning, must be observable, with actions labelled read-only or state-changing.
- **Two layers.** A deterministic policy engine outside the model checks each action against rules (risk, context, whether untrusted data was just read) and allows, blocks, or asks the user. Model-based defenses (adversarial training, guard classifiers, plan-risk prediction) cover what rules can't. Regression tests, variant analysis, red teams, and bug bounties check both.
- **Why both.** Rules lack context and don't scale; models "cannot provide absolute guarantees" and are inadequate alone for critical or irreversible actions.
- **Caveats.** An introduction; promises a fuller whitepaper. Framed as current thinking. No numbers.
- **Feeds.** agent-guardrails, threat-modeling, observability.

### Raluca Ada Popa and Four Flynn, "Introducing CodeMender: an AI agent for code security" (2025-10-06)

<https://deepmind.google/discover/blog/introducing-codemender-an-ai-agent-for-code-security/>.
Read in full.

- **Argument.** An agent that both patches new vulnerabilities and rewrites code to remove whole classes of them.
- **Verification.** Uses static and dynamic analysis, differential testing, fuzzing, and SMT solvers. A critique agent compares original and modified code to catch regressions. Only patches that fix the root cause, pass checks, and follow style reach a person; human researchers review every patch before it goes upstream.
- **Numbers.** 72 security fixes upstreamed to open-source projects in about six months, the largest project about 4.5 million lines.
- **Caveats.** "Early results"; not generally available at launch; fuller results promised in later papers.
- **Feeds.** reviewing-ai-generated-code, threat-modeling.

### Nenad Tomašev, Matija Franklin, Simon Osindero, "Intelligent AI Delegation" (2026-02-12)

arXiv:2602.11865, Google DeepMind. <https://arxiv.org/abs/2602.11865>.
Companion: Tomasev and Reshu Yadav, "How agents can delegate better",
Google Cloud blog (2026-08-21),
<https://cloud.google.com/blog/products/ai-machine-learning/how-agents-can-delegate-better>.
Paper's first ~40% read verbatim, later sections via the fetch summary;
blog read in full.

- **Argument.** Delegation isn't task splitting. It transfers authority, responsibility, and accountability, and needs clear roles, intent, and calibrated trust. Draws on management theory (principal-agent problem, span of control). Covers human to AI, AI to AI, and AI to human.
- **Contract-first decomposition.** Keep splitting a task until each piece's result can be verified.
- **Other mechanisms.** Sub-delegates get only the permissions they need; just-in-time access for high-stakes work; extra barriers before irreversible actions; re-delegate on failed checks or budget overruns; skip the heavy process for trivial tasks.
- *(Summary)* **Human side.** Warns about humans left holding blame without real control, and about de-skilling, with deliberate hands-on work as a remedy.
- **Caveats.** Conceptual, no experiments. The blog says the paper "proves" its point, which overstates a framework paper.
- **Feeds.** spec-first-agent-tasks, agent-guardrails, adopting-coding-agents.

## Found but not read yet

- Frömmgen et al., "Resolving Code Review Comments with Machine Learning", ICSE 2024 SEIP. The paper behind the 2023 post. Search snippets give "almost 5%" of comments resolved, against the 2024 blog's "over 8%" and a researcher profile's 7.5%, probably from different versions.
- AutoCommenter, Google's model-based best-practice reviewer (paper not located).
- Google and Kaggle whitepapers "Introduction to Agents" (Nov 2025) and "Agents Companion" (2025), which cover agent operations. The copy found is hosted by a third party.
- SAIF 2.0 (Oct 2025), which extends Google's Secure AI Framework to agents.
- The fuller secure-agents whitepaper promised in the introduction above.
- Press on a DeepMind coding "strike team" and internal usage tracking of an agent called "Jetski" (The Information via secondary outlets, 2026). Unverified.
- "How Google DeepMind Runs Agents at Scale" (KP Sawhney, Ian Ballantyne, 2026 conference talk), seen only as a personal-blog writeup.
- Antigravity docs, which replace Gemini CLI for many users.
