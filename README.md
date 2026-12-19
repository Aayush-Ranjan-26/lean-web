# lean-web

An Agent Skill that helps AI coding agents build, fix and extend websites with less code and verified results.

- **Everyday users** get a guided flow in plain words: a short spec, examples and a working site.
- **Developers** get a terse Expert mode: no questions unless needed, short reports, fewer wasted tokens.

`SKILL.md` is written for the AI and kept as short as possible. This README is the human guide.

## How it works

```mermaid
flowchart TD
    R[Request] --> B[Main brain<br/>mode · size · spec · plan]
    B --> S[S: small change<br/>inline, no agents]
    B --> M[M: few files<br/>short plan]
    B --> L[L: large or risky<br/>plan + approval]
    M -. heavy reading only .-> SC[Scout<br/>finds files]
    L -.-> SC
    SC --> W
    S --> W[Main brain builds<br/>the only writer]
    M --> W
    L --> W
    W --> C[Checker<br/>tests + browser checks]
    W -. L tasks .-> RV[Reviewer<br/>fresh eyes on the diff]
    C --> P{Pass?}
    RV --> P
    P -- yes --> H[Hand over<br/>user approves any deploy]
    P -- no --> F[Fix, max 2 rounds<br/>then re-plan once or stop and report]
```

| Part | What it does |
|---|---|
| **Main brain** | Picks the mode, sizes the task, plans and writes all code. Only one writer, so there are no conflicting edits. |
| **Scout** | Read-only. Finds relevant files when a task would otherwise read 5+ files. |
| **Checker** | Runs tests and browser checks against the acceptance checks. Never edits. |
| **Reviewer** | Used on large tasks. Sees only the changes, the checks and the spec, so its review is independent. |

Small agents are used only when they save context. On hosts without subagents, the same steps run inline.

## Modes

| | Guided (default) | Expert |
|---|---|---|
| Switches on | By default | File paths, code, technical terms, or "expert"/"terse" |
| Questions | Up to 3, then a confirmed spec | Only if a wrong guess would mean a rebuild |
| Report | How to use it, limits, next step | Files changed · checks · risk |

## Task sizes

| Size | Example | What happens |
|---|---|---|
| S | Change a button colour | Built and checked inline. No plan. |
| M | Add a contact form | Short plan, then build and check. |
| L | Multi-page site, logins, payments | Written plan, approval, staged build, independent review. |

## Rules it always keeps

- **Least code first:** is it needed? → already in the project? → a built-in browser feature? → an installed package? → only then new code.
- **Never cut:** input validation, safe text output, no secrets in code, accessibility, a mobile layout (375px), and error handling that prevents data loss.
- **Evidence, not claims:** the user's examples become acceptance checks. Code that hasn't run is never called verified.
- **Asks before risky changes** in existing projects: deleting files, changing shared behaviour, adding dependencies, or changing build, deploy or database setup.
- **Never deploys** without the user's approval.

## Install

Copy `SKILL.md` into a folder named `lean-web`, then copy that folder into your agent's skills directory:

| Agent | Location |
|---|---|
| Claude Code | `~/.claude/skills/lean-web/` |
| Gemini CLI | `~/.gemini/skills/lean-web/` or `.gemini/skills/lean-web/` in a project |
| Antigravity CLI | `.agents/skills/lean-web/` in a project, or `~/.gemini/antigravity-cli/skills/lean-web/` |

The skill may not switch on by itself. For reliable use, name it in your request: "Use the lean-web skill to …".

## Benchmark

Tested on 10 website tasks (4 small, 4 medium, 2 large), with 3 runs per task with and without the skill, using Antigravity CLI and Gemini. Full data and method: [benchmark method and results](BENCHMARK.md).

| Metric | With lean-web | Without | Result |
|---|---:|---:|---|
| Lines of code (median) | 307 | 565 | **46% less, on all 10 tasks** |
| Tests passed | 30/30 | 29/30 | Same quality (within noise) |
| Total tokens (median) | 69,814 | 75,298 | 7% less, inconsistent across tasks |
| Time (median) | 86 s | 90 s | 4% less, inconsistent across tasks |

**Main finding:** about half the code with the same results. Token and time savings are not established.

That benchmark tested an earlier, longer version of `SKILL.md`. The current version has the same rules in about 38% fewer words. This shortens the instructions the agent reads; it is not a measured per-task saving.

## Limitations

- Small sample: 10 tasks, 3 runs each, one model.
- Guided mode is untested, because automated runs can't answer questions.
- Only static websites were benchmarked.
- Automated accessibility checks find only some issues.

## Updated skill smoke test

One Antigravity CLI 1.6.1 run with Gemini Helium High built a quantity counter. It passed all five browser checks, with zero console errors and zero axe violations. This single run does not establish comparative savings.
