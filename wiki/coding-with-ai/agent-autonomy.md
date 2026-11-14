---
title: Agent Autonomy and Approvals
category: coding-with-ai
summary: Sort what a coding agent may do into "runs freely", "asks first", and "blocked", by how far each action reaches and how hard it is to undo, and widen autonomy only as its track record earns it.
tags: [ai, coding-agents, autonomy, approvals, security]
---

# Agent Autonomy and Approvals

> **In one sentence:** Sort what a coding agent may do into "runs freely", "asks first", and "blocked", by how far each action reaches and how hard it is to undo, and widen autonomy only as its track record earns it.

## The idea

A **coding agent** is an AI tool that reads code, runs commands, and edits files in a loop toward a goal. Each action it takes either **runs freely**, **asks first** (waits for a person to approve it), or is **blocked**. Which actions go where is your **approval policy**, the main dial for how much the agent does on its own.

Too tight, and people approve dozens of prompts a day unread. Too loose, and one bad step deletes data or leaks a secret.

Anthropic, OpenAI, and Google each describe parts of this in their own engineering accounts (2025–2026): vendor practice, not independent studies.

## Why it matters

- **Approval fatigue turns a check into a rubber stamp.** A prompt approved unread can be worse than none, because everyone believes it was checked.
- **Damage is bounded by what the agent may do.** Google's 2025 secure-agents paper (Díaz, Kern, and Olive) makes this one of its three principles: an agent that is confused, or hijacked by *prompt injection* (text it reads and treats as instructions; see [[agent-guardrails]]), can only do what it's allowed.
- **More agents run with nobody watching.** Scheduled runs and review bots have no one to click "allow" ([[feedback-loops-for-agents]]). Decide in advance whether "asks first" means stop and hand off, or blocked.

## How to apply it

- **Sort actions by reach and reversibility.** *Reach* is how far an action's effects spread beyond the agent's working copy. Inside a sandbox, reading, editing, and running tests reach nothing else and are cheap to undo: they usually run freely. Installing packages, pushing branches, and calling outside services reach other people or systems: they usually ask first. Deleting data, deploying, and changing permissions are hard to undo ([[reversible-decisions]]). Block what no task should need; ask about what some tasks need.
- **Never let the agent hold a secret.** Keep credentials in a secrets manager and inject each one outside the agent, only into the step that needs it: a proxy outside the sandbox adds the git token to a push, and the agent never sees it ([[secrets-management]]). Anthropic describes this setup for its own agents. A deny rule on a secrets folder isn't enough, since a script the agent runs can still read it.
- **Enforce the policy outside the model.** A permission file, rule engine, or sandbox decides, not the agent's judgment; an instruction-file line asking it to be careful is advice, not a rule ([[agent-instruction-files]]). Google's paper calls the rule layer a *policy engine*: it checks each action against its risk and context, such as whether the agent just read untrusted content. Keep the rules in the repository, reviewed like code, with a named owner ([[shared-agent-configuration]]).
- **Put irreversible steps behind a person or a hard block.** Google's paper says model-based checks alone can't be relied on for them. Make the prompt say what will happen ("drop table `orders_old`, 2.1M rows"), not just which command runs.
- **Widen autonomy one task type at a time.** Pick a narrow, frequent, reversible action, such as lint fixes, and let it run freely once its track record is clean. A clean record shows an action is usually fine, not that its rare worst case is, so it never promotes an irreversible one. Anthropic (Jason Clinton, 2026) describes widening per task type, and runs new AI code reviewers in *shadow mode*, alongside people without authority, after red-teaming them (attacking them on purpose) with planted malicious changes.
- **Sample what runs freely.** The policy's owner reads a few auto-approved actions weekly, weighted toward riskier code, to notice when a safe rule stops being safe.
- **Treat an AI approver as a layer, not the boundary.** OpenAI (Trębacz and others, 2026) describes a reviewer agent that decides, in place of a person, when its coding agent may go past the sandbox. It cuts prompts, but OpenAI's own red-teaming found it could be misled into approving. Keep hard limits it can't grant: no secrets in reach, and deny rules on irreversible actions. Judging the code the agent writes is separate; there AI review stays a first pass ([[reviewing-ai-generated-code]]).

## Example

On a platform team, each engineer approves about 40 agent prompts a day, mostly installs, pushes to their own branch, and test runs. Nobody reads them any more.

They move the agent into a sandbox that sees only the repository and the package registry and holds no secrets; a proxy outside it adds git credentials to pushes. One engineer writes a policy file, which the team reviews and checks in:

- **Runs freely.** Read, edit inside the repository, run tests and linters, push to branches under `agent/`.
- **Asks first.** Add or upgrade a dependency; edit continuous integration (CI) config.
- **Blocked.** Push to `main`, deploy, run database migrations, call any other host.

CI runs `agent/` branches without deploy credentials, so nothing the agent wrote can reach production from there.

Prompts drop to about five a day, and people read them again. A month later they consider letting installs run freely. The owner first reads the month's install prompts and finds one for a package one letter off from the real name, a likely malicious lookalike, approved unread. Installs stay in "asks first," and new packages must now come from an approved list.

The cost: three days to set up the sandbox, proxy, and policy, a list someone maintains, and agents that still stall on installs.

## Common traps

- **Widening out of frustration.** Moving an action to "runs freely" because prompts annoy, not because the record shows it's safe.
- **Making the safe path so slow people leave it.** A policy that asks about everything pushes people into "skip all permissions" mode or unmanaged tools. Clinton warns that saying no drives this kind of shadow use.
- **Judging the command, not the context.** Posting a comment is fine after summarizing your own notes and risky after reading a stranger's issue, which may carry injected instructions.
- **One policy for every environment.** A disposable sandbox can allow nearly everything; a laptop with production credentials can't.
- **Never revisiting.** New tools and models change what's safe; review the policy with each.

## When it doesn't apply

In a short session where you watch every step, your tool's default prompts are usually enough; a written policy pays off once several people or unattended runs share a setup. In a disposable environment with no credentials and nothing of value, let the agent run freely: the sandbox is the policy.

## Related

- [[agent-guardrails]] — sandboxes and prompt injection set the hard outer limit.
- [[secrets-management]] — where credentials live and how they're injected.
- [[shared-agent-configuration]] — where the policy file lives and gets reviewed.
- [[feedback-loops-for-agents]] — unattended runs need their policy settled in advance.
- [[reversible-decisions]] — the one-way or two-way door test, applied to actions.
- [[reviewing-ai-generated-code]] — checking what the agent produced, not what it did.
