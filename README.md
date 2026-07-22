<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,40:0f1b35,100:1a0d37&height=180&section=header&text=full-project-rework&fontSize=40&fontColor=a78bfa&fontAlignY=38&desc=Autonomous%20multi-agent%20codebase%20overhaul%20for%20Claude%20Code&descAlignY=57&descColor=8892b0&animation=fadeIn" width="100%" />

<div align="center">

![Claude Code](https://img.shields.io/badge/Claude%20Code-Skill-a78bfa?style=for-the-badge&logo=anthropic&logoColor=white&labelColor=0d1117)&nbsp;
![Multi-Agent](https://img.shields.io/badge/Multi--Agent-Orchestration-64ffda?style=for-the-badge&logoColor=white&labelColor=0d1117)&nbsp;
![License](https://img.shields.io/badge/license-MIT-8892b0?style=for-the-badge&labelColor=0d1117)

</div>

<br>

> [!IMPORTANT]
> **This skill has moved to [`manu-brighter/claude-code-kit`](https://github.com/manu-brighter/claude-code-kit).**
>
> That repository is a Claude Code **plugin marketplace**, so installation is one command instead of a manual clone, and it carries four more skills plus five agents:
>
> ```bash
> /plugin marketplace add manu-brighter/claude-code-kit
> /plugin install dev-workflow
> ```
>
> This repository is **archived**. The skill below is the final standalone release and still works if you have already cloned it — but it will not receive further updates. Development continues in the new repo.

<br>

> A Claude Code skill that runs a **complete, autonomous, three-phase project overhaul** — parallel analyzer subagents scan the codebase for issues, senior-dev reviewer subagents triage what actually ships, and implementer subagents apply the approved changes as clean, atomic commits. One command. No micromanaging.

<br>

---

## What it does

Invoke `/full-project-rework` in any project and it:

1. **Discovers** the project stack, conventions, test commands, and branch state — no guessing.
2. **Spawns parallel analyzer agents** covering 20 categories: security, dead code, outdated deps, logic errors, naming, UI consistency, CSS architecture, accessibility, performance, type safety, and more.
3. **Runs reviewer agents** that autonomously triage findings into Accept / Reject / Strategic Follow-up, using a tiered rubric (Routine → Significant → Sweeping). You opted in to autonomy; they own the call.
4. **Dispatches implementer agents** per category, each producing exactly one commit on a dedicated rework branch. Ordering is enforced: deps first, security second, then parallel waves, then docs sync.
5. **Generates `REPORT.md`** — every accepted finding with its commit SHA, every rejected finding with the reasoning, and full decision-grade briefs for Strategic Follow-ups you can act on later.

<br>

---

## Model tier strategy

The skill routes agents to the right model automatically — frontier reasoning where it pays off, cheap mechanical work where it doesn't:

| Tier | Model | Used for |
|---|---|---|
| **fable** | Fable 5 | Strategic analysis + strategic reviewer (one agent each — max leverage, negligible fan-out cost) |
| **opus** | Opus 4.8 | Security, logic, architecture analyzers · All routine reviewers |
| **sonnet** | Sonnet 4.6 | Most analyzers and implementers |
| **haiku** | Haiku 4.5 | Mechanical work: dep bumps, renames, dead-code deletion, doc edits |

If Fable 5 isn't available, the skill falls back to Opus without blocking.

<br>

---

## Invocation flags

```
/full-project-rework                          # full pipeline
/full-project-rework --dry-run               # analyze + review only, no implementation
/full-project-rework --force-implement F-security-1,F-dead-code-3
/full-project-rework --force-implement SF-1  # implement a Strategic Follow-up
/full-project-rework --skip-docs             # skip docs sync phase
/full-project-rework --resume                # continue a previously interrupted run
```

<br>

---

## Installation

**Install it from the new home** — one command instead of a manual clone, and you get
four more skills plus five agents alongside it:

```bash
/plugin marketplace add manu-brighter/claude-code-kit
/plugin install dev-workflow
```

Then in any project:

```
/full-project-rework
```

<details>
<summary><b>Legacy install from this archived repo</b></summary>

<br>

Still works, but receives no further updates. Clone into your Claude Code skills
directory:

**macOS / Linux:**
```bash
git clone https://github.com/manu-brighter/full-project-rework \
  ~/.claude/skills/full-project-rework
```

**Windows:**
```powershell
git clone https://github.com/manu-brighter/full-project-rework `
  "$env:USERPROFILE\.claude\skills\full-project-rework"
```

> If your Claude Code installation uses a different skills path (e.g., `.claude-private/skills/`), clone there instead.

If you already cloned this repo, `git pull` once to get the final release, then switch
to the marketplace when convenient — the two are the same skill, but only the
marketplace copy will keep improving.

</details>

<br>

---

## Analyzer categories

<table>
<tr>
<td width="50%" valign="top">

**Always runs**
- `security` — injection, auth, secrets, CVEs
- `dead-code` — unused exports, commented blocks, orphaned tests
- `outdated-deps` — version lag, EOL runtimes, CVEs
- `code-cleanliness` — long functions, magic values, duplication
- `logic-errors` — off-by-one, race conditions, null mishandling
- `naming-consistency` — misleading or inconsistent identifiers
- `ui-consistency` — buttons, spacing, copy, modal behavior
- `css-architecture` — `!important` abuse, dead styles, missing tokens
- `code-inconsistency` — same problem solved N different ways
- `complexity` — premature abstractions, god objects, flag spaghetti

</td>
<td width="50%" valign="top">

**Conditional (stack-matched)**
- `strategic-modernization` — runtime upgrades, framework swaps, API modernization
- `frontend-design` — hierarchy, IA, motion, polish (if UI exists)
- `accessibility` — keyboard nav, ARIA, contrast (if UI exists)
- `performance` — N+1 queries, bundle bloat, render blocking (if web/API)
- `architecture` — layering, coupling, boundary violations
- `type-safety` — `any` abuse, missing types, PHPStan/TS strict gaps
- `error-handling` — swallowed exceptions, missing error states
- `i18n` — hardcoded strings, locale-unsafe formatting
- `testing-coverage` — untested critical paths, brittle tests
- `documentation` — outdated README, stale commands, misleading comments

</td>
</tr>
</table>

<br>

---

## Repository structure

```
full-project-rework/
├── SKILL.md                          Main skill — orchestration logic, all phases
└── references/
    ├── analyzer-categories.md        Criteria and heuristics for all 20 analyzers
    ├── reviewer-rubric.md            Tiered accept/reject framework for reviewers
    ├── implementer-guidelines.md     Commit conventions and per-category rules
    └── docs-sync.md                  What to update (and not update) after implementation
```

<br>

---

## Output

After a run, the project has:

- A `chore/full-rework-YYYY-MM-DD` branch with clean, atomic commits
- `.rework/REPORT.md` with the full breakdown
- No auto-push, no auto-PR — you review the diff first

`.rework/` is automatically added to `.gitignore` (internal workspace, not for commits).

<br>

---

## Philosophy

**Opt-in autonomy.** The skill does nothing unless you invoke it by name. It won't trigger on "clean up my code" or "fix everything". It's a deliberate choice, not a background agent.

**Reviewers gate everything.** Every finding passes through a senior-dev reviewer with a concrete accept/reject rubric. Low-severity findings that are genuinely correct ship. Sweeping changes that don't belong in a parallel implementation run get promoted to Strategic Follow-ups with actionable plans.

**One commit per category.** Clean, reviewable, revertable. Not a giant mixed diff.

**Honest about what it can't do.** Strategic Follow-ups exist because some improvements are too large to safely parallelize. The skill produces decision-grade briefs for those — not half-finished migrations.

<br>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:a78bfa,50:64ffda,100:0d1117&height=100&section=footer" width="100%" />
