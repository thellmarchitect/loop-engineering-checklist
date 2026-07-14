# Stop Condition Template

<!--
Fill this out BEFORE the loop runs. Two minutes now saves you an ugly API bill later.
The test: you can say the final sentence out loud, in one breath.
-->

## 1. Success exit — what does DONE look like?

Pick verifiable claims only (a claim a machine can check, not a vibe):

- [ ] All tests pass (`command: ______________`)
- [ ] Lint / type-check clean (`command: ______________`)
- [ ] Build succeeds (`command: ______________`)
- [ ] Other verifiable claim: ______________

## 2. Failure exit — when do we give up?

- Max cycles: ______ *(start with 10 — raise it only after audited runs)*
- If the same test fails ______ cycles in a row → stop and surface it *(start with 3; repeated identical failures mean the loop is stuck, not working)*

## 3. Budget exit — what's the cap?

- Max spend: $______ *(or)* max wall-clock time: ______ min

## 4. Blast radius — what is the loop allowed to touch?

- Allowed paths: ______________
- Never touch: ______________ *(e.g., migrations, .env, CI config, anything under /prod)*

---

## ✍️ Now write it as ONE sentence:

> Stop when **[success exit]**, or after **[N] cycles**, or at **[$X / Y minutes]** — whichever comes first — and never touch **[forbidden paths]**.

**Example:**
> Stop when all tests pass and lint is clean, or after 10 cycles, or at $15 — whichever comes first — and never touch migrations or .env.

If your sentence doesn't fit this shape, the loop isn't ready. That's the template working.

**On Claude Code?** Put the success exit into `/goal` (e.g., `/goal all tests pass and lint is clean`) — a separate model will verify it after every turn, so the maker never gets to declare victory.

---

*Part of the [Loop Engineering Starter Checklist](../README.md) · [@TheLLMArchitect](https://www.youtube.com/@TheLLMArchitect)*
