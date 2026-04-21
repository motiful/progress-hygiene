---
name: location-matrix
description: Single-source-of-truth location for progress trees across three project archetypes (Single-repo, Private monorepo, Public OSS split). Gives exactly one answer per archetype — no "either is fine". MUST read before deciding where a progress file belongs.
---

# Location Matrix — Where Progress Trees Live

Every project has **exactly one** progress root. This file tells you which root, based on project archetype. Alternatives are wrong, not preferences.

## The Archetypes

`repo-scaffold` defines two project archetypes. Progress hygiene adds a finer-grained cut because skill repos have constraints that applications do not.

| Archetype | Git layout | Progress root (exactly one) |
|-----------|------------|-----------------------------|
| **A1. Public code repo + backstage** (application projects) | `<project>/` public + `<project>-backstage/` private | `<project>-backstage/progress/` |
| **A2. Standalone skill repo** (no backstage) | `<skill-name>/` public only | `<skill-name>/progress.md` (flat, single file) |
| **A3. Augmented skill workspace** (primary + augmenters + backstage) | `<project>-project/` parent with `<primary>/`, `<primary>-rules/`, `<primary>-backstage/` | `<primary>-backstage/progress/` |
| **B. Private monorepo** | Single repo with `docs/` | `docs/progress/` |

## Why Exactly One Root

Two progress files in the same project — even in different repos — inevitably drift. The 2026-04-18 `design-playbook` incident is the reference case: `design-playbook-skills/.claude/progress.md` (55 lines) and `design-playbook-backstage/PROGRESS.md` (280 lines) both tracked 3.0/3.1/3.2/3.3 phases. A flag added to the backstage file the same afternoon was not propagated to the skill-repo file. Drift happened on day zero.

The root cause is not discipline. It is that **two locations create two Schelling points**. An agent or human editing progress guesses which one is authoritative, and guesses wrong half the time. Eliminating the ambiguity at the location level is structurally stronger than enforcing update discipline.

## Archetype A1 — Public Code + Backstage

Progress lives in the backstage, never in the public code repo.

```
<project>-project/
├── <project>/                        # Public, published to GitHub
│   ├── src/
│   ├── CLAUDE.md                     # No progress reference
│   └── CLAUDE.local.md               # Points to backstage progress (gitignored)
└── <project>-backstage/              # Private
    └── progress/                     # ← THE progress root
        ├── README.md                 # Tree entry point
        ├── 01-<phase>.md             # Time/logic-ordered children
        └── archive/                  # Completed phases (see progress-hygiene-rules)
```

**Why not in `<project>/.claude/progress.md`**: `.claude/` is Claude Code's workspace (skills, rules, settings), not project documentation. Mixing project state into `.claude/` is the anti-pattern that created 4 of the 9 existing drift cases (see `migration-playbook.md`).

**Why not in `<project>/docs/progress/`**: For public repos, progress is not part of the product. It leaks internal state to users, and forces public commits for every status update.

**CLAUDE.local.md bridge** (required):
```markdown
## Execution State
Read `../<project>-backstage/progress/README.md` for current phase and next steps.
```

## Archetype A2 — Standalone Skill Repo (No Backstage)

Small skills without internal design docs use a single flat progress file.

```
<skill-name>/
├── SKILL.md
├── references/
├── README.md
└── progress.md                       # ← THE progress file (flat, no tree)
```

**When flat is enough**:
- Skill is a single-author maintenance job, not a multi-phase build
- No design/research/plan documents exist separate from SKILL.md
- Lifetime expected < 200 lines total

**When to graduate to A3**: as soon as you need a second progress document or a design doc — at that point create a backstage and migrate to Archetype A3.

## Archetype A3 — Augmented Skill Workspace

When a skill grows into a primary + augmenter collection (this project is an example), the structure matches A1 with the skill collection taking the place of a single code repo.

```
<primary>-project/
├── <primary>/                        # Primary skill repo (public)
├── <primary>-rules/                  # Augmenter rule-skill repo (public)
└── <primary>-backstage/              # Backstage (private)
    ├── design/
    ├── research/
    └── progress/                     # ← THE progress root
        └── README.md
```

Both skill repos reference the backstage progress via their own `CLAUDE.local.md` (gitignored).

## Archetype B — Private Monorepo

Single repo, no split. Docs live inside.

```
<project>/
├── src/
├── docs/
│   ├── design/
│   ├── research/
│   └── progress/                     # ← THE progress root
│       └── README.md
├── CLAUDE.md
└── CLAUDE.local.md                   # Points to docs/progress/README.md
```

**Why `docs/progress/` not `.claude/progress.md`**: same reason as A1 — `.claude/` is agent workspace, not project state. In a monorepo this distinction still matters because agent config stays in sync across team members while project state follows release cycles.

## Decision Procedure

```
def locate_progress_root(project):
    if project.has_separate_backstage_repo:
        return f"{project.backstage}/progress/"

    if project.is_standalone_skill_repo and project.has_no_backstage:
        return f"{project.root}/progress.md"   # flat, single file

    if project.is_monorepo_private:
        return f"{project.root}/docs/progress/"

    if project.is_standalone_skill_with_growing_docs:
        # graduate to A3
        scaffold_backstage(project)
        return f"{project.backstage}/progress/"

    raise AmbiguousArchetype(
        "Project archetype unclear. Ask the user which of A1/A2/A3/B applies "
        "before creating any progress file."
    )
```

## Forbidden Locations

These are all wrong, regardless of archetype:

- `<anywhere>/.claude/progress.md` — `.claude/` is CC workspace, not project state
- `<project>/PROGRESS.md` (repo root, public) — leaks internal state to users
- Two progress files with mutual references — always drifts
- Progress in the home directory or `/tmp/` — not version-controlled with the project

## Verification Checklist

Before you finalize a progress location, confirm:

- [ ] Exactly one progress root exists in the project
- [ ] The root lives in the location this matrix prescribes for the archetype
- [ ] If the project has a public code repo, the root is **not** inside it
- [ ] If the project has `.claude/`, no progress files live under it
- [ ] `CLAUDE.local.md` names the progress root by relative path

Fail any check → fix the location first. Don't layer process fixes on a wrong location.
