# Quiz: Agent Autonomy and Approvals

## Engineers on a team approve about 40 coding-agent prompts a day and no longer read them. What should change first?

- [x] Sort actions by damage and undo cost into free, ask, and blocked.
- [ ] Allow every command so the prompts stop interrupting their work.
- [ ] Add an instruction-file line asking the agent to prompt less often.
- [ ] Require a second engineer to co-approve each of the forty prompts.

**Why:** A prompt approved unread is worse than none. Let cheap, reversible actions run freely so the remaining prompts get read, and block what must never happen. See [[agent-autonomy]].

## A team wants coding agents to install dependencies without asking. The weekly sample shows one request for a lookalike package name. Should installs run freely now?

- [x] Not yet; keep asking and add an approved-package check first.
- [ ] Yes, since one odd request in a month is an acceptable rate.
- [ ] Yes, as long as the instruction file warns about lookalikes.
- [ ] No, and dependency installs should be blocked for good.

**Why:** Widen autonomy when the record shows an action is safe, not when prompts are annoying. A lookalike package is exactly the risk the sample exists to catch. See [[agent-autonomy]].

## A vendor offers an AI reviewer that approves risky agent actions in place of a person. Where does it fit?

- [x] As a layer inside a sandbox that still sets the hard limit.
- [ ] As the security boundary, replacing the sandbox and permissions.
- [ ] As the approver for deploys and other irreversible actions.
- [ ] Nowhere; model-based checks catch nothing that rules miss.

**Why:** Model-based checks can be misled, so they can't be the only control on irreversible actions. An AI approver can still cut prompts inside a sandbox, which keeps setting the limit. See [[agent-autonomy]].

## When is a written approval policy for coding agents not worth the effort?

- [x] A short session where you watch every step the agent takes.
- [ ] A shared setup where several engineers run the same agent.
- [ ] Scheduled agent runs that work overnight with nobody watching.
- [ ] An agent on a laptop that also holds production credentials.

**Why:** Your tool's default prompts often suffice when you watch every step. A written policy pays off once several people or unattended runs share a setup, and a laptop with production credentials needs the strictest one. See [[agent-autonomy]].
