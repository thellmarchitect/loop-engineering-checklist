# Loop Engineering Starter Checklist

**Build your first AI agent loop this week — without burning your API budget.**

This is the exact setup from my video on loop engineering: the stop-condition template, the verification setup, and the state file I use to run Claude Code loops unsupervised.

📺 Watch the video: https://youtu.be/9LTG28SFNF0
🎥 More like this: [@TheLLMArchitect](https://www.youtube.com/@TheLLMArchitect)

---

## The one rule before you start

A loop is just four moves, repeating: **gather context → take action → verify the work → repeat.**

"Take action" comes free — that's the agent itself (Claude Code already edits files, runs commands, executes tests). The other three are on you. This checklist builds them in the right order:

**Verification first. Generation second.** If you define what "done" looks like before the loop ever runs, you get autonomy. If you don't, you get a money furnace.

---

## ✅ The Checklist

### 1. Write the goal down — outside the loop

- [ ] The task lives in a spec file — fill out `templates/SPEC.md`, not your prompt
- [ ] The spec describes **outcomes**, not steps ("users can reset passwords via email" — not "edit auth.py")
- [ ] A fresh agent with zero context could read the spec and know what to build
- [ ] The prompt itself stays tiny: *"Read SPEC.md and LOOP_STATE.md. Pick one unfinished task. Do it. Update LOOP_STATE.md."*

> Why: every cycle starts a fresh-ish agent. The goal has to live somewhere every instance can find it.

### 2. Set up verification the agent can't sweet-talk

The maker never grades its own work. An AI grading its own homework always gives itself an A. Your verifier must be **external**:

- [ ] Tests exist **before** the loop runs (even 5 tests beats 0)
- [ ] Tests run via one command the agent can execute (`npm test`, `pytest`, `make check`)
- [ ] A linter or type-checker backs them up (`lint clean` is a verifiable claim)
- [ ] The build itself is a gate — it compiles or it doesn't
- [ ] *(Optional, powerful)* A second agent whose only job is skeptical review — it never writes code, only grades it
- [ ] If you're on Claude Code: encode the condition with `/goal` (e.g., `all tests pass and lint is clean`) so a **separate model** checks done-ness after every turn

> Reality check: even with a verifier, "done" is a claim, not a proof. Tests can be weak. Audit the first few runs yourself before you trust the green.

### 3. Write your stop condition — in one sentence

- [ ] Fill out `templates/STOP_CONDITIONS.md` (takes 2 minutes)
- [ ] It has a **success exit** (what done looks like)
- [ ] It has a **failure exit** (max iterations — start with 10)
- [ ] It has a **budget exit** (max spend or max time)
- [ ] You can say it out loud in one sentence

> If you can't write your stop condition down in one sentence, you don't have a loop. You have a money furnace. And if you skip this step, congratulations: **you** are the stop condition — you'll be watching the terminal, ready to hit Ctrl-C. You're right back to being the loop.

### 4. Give the loop memory on disk

- [ ] Copy `templates/LOOP_STATE.md` into your repo
- [ ] The agent **reads it at the start** of every cycle
- [ ] The agent **writes to it at the end** of every cycle: what's done, what failed, what's next
- [ ] Git history is your second memory — commit every cycle, small and honest

> The agent forgets everything between runs. The repo doesn't.

### 5. Run it — then audit it

- [ ] First run: stay nearby. Watch LOOP_STATE.md update between cycles
- [ ] When it stops green: **read every line it wrote.** Run the tests yourself
- [ ] Check the git log — do the commits tell a coherent story?
- [ ] Only after a few audited runs do you earn the right to walk away and make coffee

---

## 🚫 When NOT to build a loop

Three rules, learned the expensive way:

1. **If the task takes five seconds — don't build a loop.** Just prompt it.
2. **If you can't define success in one sentence — don't build a loop.** Do the thinking first.
3. **If there's no real way to check the work — don't build a loop.** It will loop forever. Confidently.

A bad prompt fails once. A bad loop fails on repeat — and bills you for every lap.

---

## Files in this repo

| File | What it is |
|---|---|
| `README.md` | This checklist |
| `templates/SPEC.md` | The goal, written outside the loop — outcomes, not steps |
| `templates/LOOP_STATE.md` | The state file — the loop's memory on disk |
| `templates/STOP_CONDITIONS.md` | Fill-in-the-blank stop condition template |

## Credit where due

The framing was popularized by [Addy Osmani's *Loop Engineering*](https://addyosmani.com/blog/loop-engineering/), which credits Peter Steinberger and Anthropic's Boris Cherny. The loop itself — gather context → take action → verify work → repeat — comes from [Building agents with the Claude Agent SDK](https://claude.com/blog/building-agents-with-the-claude-agent-sdk). The gloriously dumb original: Geoffrey Huntley's [Ralph loop](https://ghuntley.com/ralph/) (July 2025).

---

*Built by [@TheLLMArchitect](https://www.youtube.com/@TheLLMArchitect) — videos where I actually build these things, so you don't have to learn from my API bill.*
