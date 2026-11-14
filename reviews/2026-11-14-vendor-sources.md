# Review: first articles from the vendor sources (2026-11-14)

Scope: agent-autonomy (new), agent-guardrails, navigable-codebases,
technical-debt, metric-fixation, and their quizzes, on branch
`sources/vendor-practice` (commit 6135cc9). All five reviewers;
wiki-gardener ran over the whole wiki. Reviewer tags: NR newcomer-reader,
TA technical-accuracy, PS principal-skeptic, SE style-editor, WG
wiki-gardener. Agreement between reviewers is noted; it signals priority.

Totals: 4 must-fix, 18 should-fix, 30 consider.

## agent-autonomy

### Must-fix

- **M1. The example policy can be bypassed.** [TA, PS, WG] "Runs freely" includes running tests and editing inside the repository, and the agent writes the tests: test code can read `secrets/` or call any host, getting around the "blocked" and "asks" rules. Edit plus push to `agent/` also lets the agent rewrite CI config and have CI run it with its secrets, though "change CI config" is listed under "asks". No sandbox is mentioned, which contradicts agent-guardrails ("allowing `make test` means allowing anything…") and shared-agent-configuration (deny rules don't stop scripts). The sorting bullet also calls running tests "cheap to undo". Fix: show the policy inside a sandbox with no `secrets/` mount, gate CI paths by a path rule, say agent branches run CI without deploy secrets, and qualify "running tests" as cheap only inside a sandbox.
- **M2. The example contradicts the sampling advice.** [NR must; SE, PS should] The weekly sample reads *auto-approved* actions, but installs are in "asks", so the sample couldn't catch the lookalike request. The story also skips whether the engineer approved it. Quiz Q2's stem and Why ("the risk the sample exists to catch") inherit the slip. Fix: "Before widening, they review a month of install prompts and find one for a lookalike package, approved unread"; update Q2's stem and Why.

### Should-fix

- **S1. The AI approver is misdescribed.** [TA; WG] In OpenAI's design the reviewer decides escalations *past* the sandbox (network, writes outside the workspace), so "the sandbox still sets the limit" is wrong once it approves one. Keep a hard limit it can't grant (no production credentials, deny rules for irreversible actions). Also say this covers the agent's actions, not merging its code, where AI review stays a first pass (reviewing-ai-generated-code). Update quiz Q3 and its Why.
- **S2. "All three vendors" overreaches.** [TA; SE consider] OpenAI's person-on-irreversible-steps advice is from its general agents guide; its coding tool puts an AI reviewer there. No Google source supports "autonomy widened a piece at a time". Narrow the claims and credit widening to Anthropic.
- **S3. The shadow-mode description adds detail not in the notes.** [TA] The notes say new AI code reviewers run in shadow mode and are red-teamed with planted malicious changes. Drop the invented comparison mechanism, restore the red-teaming, and say it's an analogy (code reviewers, not action approvers).
- **S4. Earned autonomy needs its limit.** [PS; NR] A clean record shows an action is usually fine, not that its rare worst case is; it can promote frequent, reversible actions, never irreversible ones. Add how to choose ask vs block ("block what no task should need; ask for what some tasks need").
- **S5. A trap is missing: the safe path made slow.** [PS; NR] A too-tight policy pushes people into skip-permissions mode or unmanaged tools (Clinton: "saying no drives shadow adoption"). This also refutes quiz Q2's "blocked for good" option.
- **S6. Prompt injection is implied but unnamed.** [NR, WG] The context trap and the policy-engine bullet rely on it. Name it and link agent-guardrails.
- **S7. "Reach" is undefined and groups aren't mapped to buckets.** [NR] Define reach; make the action groups map to runs freely / asks first / blocked.
- **S8. Bucket names drift.** [SE] "asks first", "asks", "waits for a person", "free, ask". Use "runs freely / asks first / blocked" everywhere, including quiz Q1.
- **S9. Quiz Q4 overstates.** [SE, TA, PS, WG] Its Why says a laptop with production credentials "needs the strictest" policy; the article says only it "can't" allow nearly everything. Also hedge the stem ("usually not needed yet").

### Consider

- "As the record earns it" → "as its track record earns it". [NR]
- Define "patch-level" and "red-teaming". [NR]
- "Fifty prompts an hour" vs the example's 40 a day. [SE]
- Quote the bucket names in the summary and callout. [SE]
- "All three vendors do, in their own accounts" reads as a fragment. [SE]
- "Core point" → "one of its three principles". [TA]
- "Google calls these policy engines" also sweeps in sandboxes. [TA]
- "Worse than none" → "can be worse than none". [TA]
- Say what "asks" means for unattended runs: blocked or stop and hand off. [PS]
- Name an owner for the policy and the weekly sample. [PS]
- Mention instruction files under "Enforce the policy outside the model", so quiz options citing them are refuted. [WG]
- Quiz Q2: drop "first" in the answer. [TA]

## agent-guardrails

### Should-fix

- **S10. The trimmed bullet lost its substance.** [SE, NR, PS, WG] "Start restrictive and widen on evidence" now has no starting default, and "Remember that" points back at nothing. Restore one concrete sentence (reads, tests, lint allowed; ask before install, delete, push, deploy) or retitle it ("An allow list cuts prompts; only the sandbox limits damage").

### Consider

- "allow list" vs "allowlist": pick one wiki-wide. [SE]
- Link the **Permissions** definition in The idea to agent-autonomy. [WG]
- "Check permission settings into the repository" duplicates shared-agent-configuration, its owner; cut to a clause and a link. [WG]

## technical-debt

### Must-fix

- **M3. A quiz wrong option is unrefuted.** [SE, NR, PS, WG must; TA should] "Have it change all 3,000 files in one commit so the switch is atomic": the article says nothing about batch size. Add "in small batches a reviewer can read" to the article, or replace the option with one it refutes.

### Should-fix

- **S11. The evidence is an LLM step in a pipeline, not coding agents.** [TA, PS] Google ran migrations as a scripted pipeline (Kythe, rules, a prompted model per file, staged checks), and the report says LLMs alone aren't enough; where a codemod can express the change, use it and review the rule. Library swaps (the quiz's date-library case) are mechanical only where behavior matches; Google's date migration saved time only on small clusters. Reword the bullet and move the quiz to the ID-widening case.
- **S12. The time-saved sentence is ambiguous and merges two migrations.** [SE, NR, TA, WG] The ~50% is the authors' estimate for the Ads ID migration; review speed as the bottleneck is from the JUnit migration.

### Consider

- Cheap to do isn't worth doing; the hotspot rule still decides. [PS]
- "Widening an ID type" → "widening an ID from 32-bit to 64-bit integers". [NR]
- Quiz Why: drop "not code generation". [SE]
- Link "cheap checks" to feedback-loops-for-agents. [WG]

## metric-fixation

### Must-fix

- **M4. A quiz wrong option is unrefuted.** [PS must; WG should; NR consider] "Whether the numbers came from each company's most recent quarter": the article never says the period doesn't matter. Replace with an option it refutes.

### Should-fix

- **S13. Tie the bullet to targets.** [NR; PS consider] As written it says "ambiguous metrics are bad", not metric fixation. Add "once a share like this becomes a goal, the denominator is the easiest thing to move", and explain why counting pasted code shrinks the share.

### Consider

- Tighten the bullet; it switches between "in the total" and "denominator". [SE]
- The metric is a share of code characters in the editor, and only short pastes (under 1,000 characters) count. [TA]

## navigable-codebases

### Should-fix

- **S14. "Tokens" is undefined, and "closed" isn't "done".** [SE, NR] Define tokens and why more matters (cost, less room for the task). Say tickets get closed as won't-fix or duplicates, so check the code change actually happened before deleting.

### Consider

- Lean on the method (agents found obsolete TODOs, checked history, proposed deletions; reviewers accepted over 95%) rather than the per-session token figure. [PS]
- Add the rate: under 1% of sessions overall. [TA]
- Name the authors (Saccone and Garikapati). [WG]
- Caveat wording: "the authors' employer sells coding agents". [SE]

## Wiki-wide (wiki-gardener)

### Should-fix

- **G1. Permissions have two owners.** The `CLAUDE.md` table lists "Agent permissions…" under agent-guardrails and "Approval policies…" under agent-autonomy. Rename: "Sandboxing, prompt injection, least access for agents | agent-guardrails" and "Agent permissions and approval policies, earned autonomy, AI approvers | agent-autonomy".
- **G2. shared-agent-configuration doesn't link back.** Its Related line "agent-guardrails — permissions and sandboxing in depth" is now stale; add agent-autonomy there and at its **Permissions** definition.
- **G3. feedback-loops-for-agents doesn't link back.** Its unattended-runs bullet should settle the approval policy in advance and link agent-autonomy.
- **G4. Sources bookkeeping is stale.** All three resource files say "Nothing here is cited in an article yet"; the pointer in `coding-with-ai.md` sits under "Read but not cited yet"; and the three vendor-research claims (Agent Distraction, the migration report, the IDE paper's denominators) belong in the `coding-with-ai.md` claims table under the new convention. Add "Cited in:" lines and a "Vendor accounts" section.

### Consider

- New article `software-supply-chain` (practices): now touched by five articles, and already listed as not done on 2026-11-05.
- Glossary term *shadow mode*, owned by strangler-fig; three articles use it.
- Glossary **Approval policy**: add "and how hard it is to undo" to match the article.
- adopting-coding-agents' "Measuring what's easy" trap could point to the denominator example in metric-fixation.
- Back-links into agent-autonomy from code-review (ship/show/ask), blameless-postmortems (click-through fatigue), strangler-fig (shadow mode).
- Site copy: app.js's "plain-English definitions" label is borderline content but fine to keep.

## Patterns

- Quiz wrong options were checked against common sense, not against the article (M3, M4, S9).
- Vendor claims went a step past the notes: added mechanisms, merged findings, "all three vendors" (S2, S3, S12).
- The parts of sources that cut against simple advice were dropped: codemods with models, "saying no drives shadow adoption", the date migration that only partly worked (S5, S11).
- An example policy wasn't checked for combinations of allowed actions (M1).
- Trims to a new owner removed the concrete sentence a reader needs (S10).
