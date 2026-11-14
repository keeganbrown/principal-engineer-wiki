# Quiz: Agent Autonomy and Approvals

## Engineers on a team approve about 40 coding-agent prompts a day and no longer read them. What should change first?

- [x] Sort actions into runs freely, asks first, and blocked by what they risk.
- [ ] Allow every command so the prompts stop interrupting their work.
- [ ] Add an instruction-file line asking the agent to prompt less often.
- [ ] Require a second engineer to co-approve each of the forty prompts.

**Why:** A prompt approved unread can be worse than none. Let actions with little reach that are cheap to undo run freely so the remaining prompts get read, and block what no task should need. See [[agent-autonomy]].

## A team wants coding agents to install dependencies without asking. A month of install prompts includes one, approved unread, for a lookalike package. Should installs run freely now?

- [x] Not yet; keep asking and add an approved-package check.
- [ ] Yes, since one odd request in a month is an acceptable rate.
- [ ] Yes, as long as the instruction file warns about lookalikes.
- [ ] No, and dependency installs should be blocked for good.

**Why:** Widen autonomy when the record shows an action is safe, and this record shows a near miss. Blocking installs outright would push people toward unmanaged tools, and an instruction-file warning is advice, not a rule. See [[agent-autonomy]].

## A vendor offers an AI reviewer that decides when a coding agent may act past its sandbox. Where does it fit?

- [x] As a layer, under hard limits it can't grant, like no secrets.
- [ ] As the security boundary, replacing the sandbox and permissions.
- [ ] As the final approver for deploys and other irreversible actions.
- [ ] Nowhere; model-based checks catch nothing that rules miss.

**Why:** It cuts prompts, but it can be misled into approving, so it can't be the only control on irreversible actions. Keep limits it can't grant: no secrets in the agent's reach and deny rules on irreversible steps. See [[agent-autonomy]].

## When is a written approval policy for coding agents usually not needed yet?

- [x] A short session where you watch every step the agent takes.
- [ ] A shared setup where several engineers run the same agent.
- [ ] Scheduled agent runs that work overnight with nobody watching.
- [ ] An agent on a laptop that also holds production credentials.

**Why:** Your tool's default prompts are usually enough when you watch every step. A written policy pays off once several people or unattended runs share a setup, and a laptop with production credentials can't allow what a disposable sandbox can. See [[agent-autonomy]].

## A coding agent needs a token to push to the team's git host. Where should the token live?

- [x] In a secrets manager, added to the push by a proxy outside the agent.
- [ ] In a `secrets/` folder in the repository, with a deny rule on it.
- [ ] In the agent's environment variables, so only its process sees it.
- [ ] In the instruction file, with a line telling the agent not to share it.

**Why:** The agent should never hold a secret. A deny rule doesn't stop a script the agent runs from reading the file, and the environment and instruction file are both in its reach. Inject the credential outside the agent, only into the step that needs it. See [[agent-autonomy]].
