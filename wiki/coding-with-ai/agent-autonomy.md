---
title: Agent Autonomy and Approvals
category: coding-with-ai
summary: Sort what a coding agent may do into runs freely, asks first, and blocked, by how much damage each action could do and how hard it is to undo, and widen autonomy only as the record earns it.
tags: [ai, coding-agents, autonomy, approvals, security]
---

# Agent Autonomy and Approvals

> **In one sentence:** Sort what a coding agent may do into runs freely, asks first, and blocked, by how much damage each action could do and how hard it is to undo, and widen autonomy only as the record earns it.

## The idea

A **coding agent** is an AI tool that reads code, runs commands, and edits files in a loop toward a goal. Every action it takes lands in one of three buckets: it runs freely, it waits for a person to approve it, or it's blocked. Which actions go where is your **approval policy**, and it's the main dial for how much the agent does on its own.

Set the dial too tight and people approve fifty prompts an hour without reading them. Set it too loose and one bad step deletes data or leaks a secret. The way out is to sort actions by what they could break, not by how often they come up, and to move an action toward "runs freely" only when its record shows it's safe.

Anthropic, OpenAI, and Google each describe this shape in accounts of their own engineering (2025–2026): limits enforced outside the model, a person or a hard block on irreversible steps, and autonomy widened a piece at a time. These are vendors describing their own practice, not independent studies.

## Why it matters

- **Approval fatigue turns a check into a rubber stamp.** A prompt approved unread is worse than none, because everyone believes it was checked.
- **Damage is bounded by what the agent may do.** Google's 2025 secure-agents paper (Díaz, Kern, and Olive) makes this its core point: a confused or hijacked agent can only do what it's allowed, so limit actions to the task at hand.
- **More agents run with nobody watching.** Scheduled runs, review bots, and background tasks have no one to click "allow" ([[feedback-loops-for-agents]]), so their policy must be settled in advance.

## How to apply it

- **Sort actions by reach and reversibility.** Reading files, running tests, and editing inside the working copy are cheap to undo. Installing packages, pushing branches, and calling outside services can spread or leak. Deleting data, deploying, changing permissions, and spending money are hard to undo ([[reversible-decisions]]).
- **Enforce the policy outside the model.** A permission file, rule engine, or sandbox decides, not the agent's judgment. Google calls these *policy engines*: they check each action against its risk and context, such as whether the agent just read untrusted content, then allow it, block it, or ask. Keep the rules in the repository, reviewed like code ([[shared-agent-configuration]]).
- **Keep a person or a hard block on irreversible steps.** All three vendors do, in their own accounts. Make the prompt say what will happen ("drop table `orders_old`, 2.1M rows"), not just which command will run.
- **Widen autonomy one task type at a time.** Pick a narrow action, such as lint fixes or patch-level dependency bumps, and let it run freely once its record is clean. Anthropic's security team (Jason Clinton, 2026) runs each new automated reviewer in *shadow mode* first: it decides, a person still makes the real call, and the two are compared before it gets any authority.
- **Sample what runs freely.** Have someone read a few auto-approved actions each week, weighted toward riskier code. That's how you notice when a safe rule stops being safe.
- **Treat an AI approver as a layer, not the boundary.** OpenAI (Trębacz and others, 2026) describes a reviewer agent that approves or denies risky actions in place of a person, and its own red-teaming found cases where the reviewer was misled into approving. Google's paper says model-based checks can't be relied on alone for critical or irreversible actions. An AI approver can cut prompts inside a sandbox; the sandbox still sets the limit ([[agent-guardrails]]).

## Example

On a platform team, each engineer approves about 40 agent prompts a day, mostly package installs, pushes to their own branch, and test runs. Nobody reads them any more.

They write a policy file and check it into the repository:

- **Runs freely.** Read, edit inside the repository, run tests and linters, push to branches under `agent/`.
- **Asks.** Add or upgrade a dependency, change continuous integration (CI) config, call any host other than the package registry.
- **Blocked.** Push to `main`, read the `secrets/` folder, run database migrations.

Prompts drop to about five a day, and people read them again. A month later they consider letting installs run freely. The weekly sample shows the agent once asked to install a package whose name was one letter off from the real one, a likely malicious lookalike. Installs stay in "asks," and they add a check that new packages come from an approved list.

The cost: two days to write and test the policy, an approved list someone now maintains, and agents that still stall waiting for a person on installs.

## Common traps

- **Widening out of frustration.** Moving an action to "runs freely" because the prompts are annoying, not because the record shows it's safe.
- **Policy that lives in people's heads.** "We never let it push to `main`" means nothing until a rule blocks it.
- **Judging the command, not the context.** Posting a comment is fine after summarizing your own notes and risky after reading a stranger's issue. Rules that ignore what the agent just read miss the dangerous case.
- **One policy for every environment.** A disposable sandbox can allow nearly everything; a laptop with production credentials can't.
- **Never revisiting.** New tools and models change what's safe. Review the policy whenever you change either.

## When it doesn't apply

In a short session where you watch every step, your tool's default prompts are often enough; a written policy pays off once several people or unattended runs share a setup. In a disposable environment with no credentials and nothing of value, let the agent run freely, since the sandbox is the policy. And approvals cover what the agent *does*, not whether its change is right; that's still review's job ([[reviewing-ai-generated-code]]).

## Related

- [[agent-guardrails]] — sandboxes and permissions set the hard outer limit.
- [[shared-agent-configuration]] — where the policy file lives and gets reviewed.
- [[feedback-loops-for-agents]] — unattended runs need their policy settled in advance.
- [[reversible-decisions]] — the one-way or two-way door test, applied to actions.
- [[threat-modeling]] — least privilege and trust boundaries in general.
- [[reviewing-ai-generated-code]] — checking what the agent produced, not what it did.
