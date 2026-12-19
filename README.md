# lean-web

![lean-web — verified web building](assets/lean-web-banner.svg)

**Verified web building for AI coding agents.** lean-web makes the agent prove a site works before handing it over. It checks behaviour in a real browser, zero console errors, a 375px mobile layout and accessibility, using the minimum code.

- **For non-developers and indie builders:** a safe Guided mode in plain words. It confirms a short spec with examples, refuses to build risky features (logins, payments) alone, and never deploys without approval.
- **For developers:** a terse Expert mode with the same verification and no extra questions.

General "write less code" skills such as Ponytail cover any kind of coding. lean-web focuses on the web: the browser, DOM and mobile checks are what it adds.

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

## Install (one command)

Run from your project folder. 

**Codex, Cursor, Gemini CLI, Antigravity CLI** (all read `.agents/skills/`):
```bash
mkdir -p .agents/skills/lean-web && curl -fsSL https://raw.githubusercontent.com/Aayush-Ranjan-26/lean-web/main/SKILL.md -o .agents/skills/lean-web/SKILL.md
```

**Claude Code:**
```bash
mkdir -p .claude/skills/lean-web && curl -fsSL https://raw.githubusercontent.com/Aayush-Ranjan-26/lean-web/main/SKILL.md -o .claude/skills/lean-web/SKILL.md
```

To install for all your projects, use the user-level folder instead: `~/.claude/skills/` for Claude Code, `~/.cursor/skills/` for Cursor, `~/.agents/skills/` for Codex, `~/.gemini/skills/` for Gemini CLI.

Skill discovery can vary by version. If Cursor does not detect the shared folder, try `.cursor/skills/lean-web/`.

Restart the agent, then name the skill in your request for reliable use: "Use the lean-web skill to …". In Codex you can also type `$lean-web`.

**Tools without skill support:** copy `AGENTS.md` into your project root. It is a two-line pointer that tells the agent to read `SKILL.md` only for web tasks, so it doesn't add the full instructions to every request.

### Installation verification

Both Bash installation commands downloaded the published skill successfully in Git Bash. The downloaded files matched.

| Agent | Verification |
|---|---|
| Antigravity CLI | Skill activated and produced a working counter page. |
| Codex | Download verified. Model requests were rejected in the local environment. |
| Cursor | Download verified. Agent discovery remains untested. |
| Gemini CLI | Download verified. CLI unavailable in the test environment. |
| Claude Code | Download verified. API connection refused during the agent test. |

These results cover project-level installation. User-level installation remains untested.

## Benchmark

Tested on 10 website tasks (4 small, 4 medium, 2 large), with 3 runs per task with and without the skill, using Antigravity CLI and Gemini. Full data and method: [benchmark results and method](https://github.com/Aayush-Ranjan-26/lean-web-benchmark).

| Metric | With lean-web | Without | Result |
|---|---:|---:|---|
| Lines of code (median) | 307 | 565 | **46% less, on all 10 tasks** |
| Tests passed | 30/30 | 29/30 | Same quality (within noise) |
| Total tokens (median) | 69,814 | 75,298 | 7% less, inconsistent across tasks |
| Time (median) | 86 s | 90 s | 4% less, inconsistent across tasks |
| Zero console errors | 30/30 | 30/30 | Same |
| Mobile layout (375px) | 30/30 | 30/30 | Same |
| Accessibility (axe) | 30/30 | 29/30 | Same within noise |

**Main finding:** about half the code with the same results. Token and time savings are not established.

These tasks gave full specs to an agent running without supervision, so both versions passed the browser checks. lean-web's main purpose is protecting beginners who give vague requests. That needs a separate Guided-mode benchmark, which hasn't been run yet.

That benchmark tested an earlier, longer version of `SKILL.md`. The current version has the same rules in about 38% fewer words. This shortens the instructions the agent reads; it is not a measured per-task saving.

## Limitations

- Small sample: 10 tasks, 3 runs each, one model.
- Guided mode is untested, because automated runs can't answer questions.
- Only static websites were benchmarked.
- Automated accessibility checks find only some issues.
