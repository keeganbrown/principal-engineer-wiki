# Quiz: Navigable Codebases

## An agent adds a new discount type to an unused `legacy/promo/` folder. What change prevents this?

- [x] Delete dead code so search finds only the real implementation.
- [ ] Ask the agent in each prompt to avoid any folder named legacy.
- [ ] Rename the legacy folder so it starts with an underscore.
- [ ] Give the agent a bigger context window so it sees everything.

**Why:** What the agent can't find, it duplicates, and what it finds first, it uses. See [[navigable-codebases]].

## Discounts register at startup under names built from strings, like `"discount_" + kind`. Why is that a problem?

- [x] Searching for a discount's name finds nothing, so its wiring stays hidden.
- [ ] String concatenation at startup makes the service noticeably slower.
- [ ] Registration order becomes unpredictable from one startup to the next.
- [ ] Agents can't read any code that builds names out of strings.

**Why:** Prefer names you can search for. Indirection can pay for itself, but then document where it's used, so readers and agents can find it. See [[navigable-codebases]].

## When does layout matter least for navigability?

- [x] A codebase of a few thousand lines that fits in the agent's context.
- [ ] A large monorepo shared by dozens of teams with their own conventions.
- [ ] A service with several legacy folders that nobody has cleaned up.
- [ ] A framework app whose structure the team has chosen to work around.

**Why:** Small codebases are navigable almost regardless of layout. Where a framework dictates structure, follow it consistently rather than fighting it. See [[navigable-codebases]].

## Coding agents in a codebase keep looking up bugs named in old TODO comments that nobody asked about. What should the team do?

- [x] Delete TODOs whose bugs are closed, after checking each is done.
- [ ] Keep them; agents act only on TODOs a developer points them at.
- [ ] Bulk-delete every TODO comment in the codebase in one change.
- [ ] Leave them, since old TODOs are harmless notes for human readers.

**Why:** In a 2026 Google analysis of its own agent logs (one firm, observational), sessions with these detours used about three-quarters more tokens. Check each TODO's intent is really done before deleting it. See [[navigable-codebases]].
