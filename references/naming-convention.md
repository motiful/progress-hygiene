---
name: naming-convention
description: Naming rules for progress directories, entry files, and child documents. Defines the NN- numeric prefix rule for time/logic-ordered docs and the explicit exception that excludes skill references/ and other functional-module directories.
---

# Naming Convention

Two audiences read progress trees: the author, who wants to see chronology at a glance, and an onboarding agent, who needs to identify the entry point without searching. This file fixes the conventions that serve both.

## Directory Names

| Path | Name | Plural/singular |
|------|------|-----------------|
| Progress root (tree) | `progress/` | plural — contains multiple files |
| Progress root (flat) | `progress.md` | singular — a single file, not a directory |
| Archive subdir | `progress/archive/` | lowercase |
| Research subdir | `research/<topic-slug>/` | per-topic subfolder, lowercase kebab-case |
| Design docs | `design/` | flat inside backstage |

All directory names are lowercase. No `Progress/`, `PROGRESS/`, `docs/Progress/`. The one historical allowance is uppercase `PROGRESS.md` at a repo root — migrate those to `progress.md` or `progress/README.md` per `migration-playbook.md`.

## Entry File Name

Tree entry is always `README.md`, not `index.md` or `PROGRESS.md`:

```
progress/
├── README.md              ← tree entry, rendered by GitHub/GitLab
├── 01-<phase>.md
└── 02-<phase>.md
```

**Why `README.md`**:
- GitHub renders it automatically when the directory is visited — free navigation UX
- Universally understood by humans and tools (skill scanners, readme-craft)
- Consistent with every other directory convention in the ecosystem

**Why not `index.md`**: only meaningful in static-site contexts, and requires explicit tool config to render.

**Why not `PROGRESS.md` at the root of the directory**: redundant — the directory is already named `progress/`.

## Child Document Prefix — The NN- Rule

Documents inside `progress/` and `research/<topic>/` are prefixed with a two-digit number, then a kebab-case slug:

```
progress/
├── README.md
├── 01-scaffold.md
├── 02-methodology-draft.md
├── 03-rule-skill.md
└── 04-migration.md
```

**Rules**:

- Two-digit zero-padded: `01`, `02`, …, `99`
- Ordered by **creation/start time** within the tree (not alphabetical content order)
- Gaps are fine (`01, 02, 05, 06`) — signals something was archived or merged
- When you hit 99, reconsider whether the tree should be split into sub-trees (see `tree-structure.md`); do not roll over to `100`

**Why numeric prefix**:
- One glance reveals chronology in `ls` output, without opening files
- The author's "when did I write this?" question is answered by the filename itself
- Onboarding agents can sort by prefix to reconstruct timeline

This rule was derived from production experience on the AppBase boilerplate (frontend + backend + login + payment + IAP + Stripe, each its own sub-progress). Flat `progress.md` files failed; numbered directories stuck.

## Exceptions — Where NN- Does NOT Apply

The NN- rule applies only to **time/logic-ordered documents**. It does not apply to **functional-module directories**, where each file is a parallel concept and order is meaningless.

| Directory | NN- prefix? | Why |
|-----------|-------------|-----|
| `progress/` | **yes** | Documents are chronological phases |
| `research/<topic>/` | **yes** | Documents follow investigation order |
| `<skill>/references/` | **no** | Modules are parallel concepts, not a timeline |
| `<skill>/scripts/` | **no** | Scripts are named by function |
| `design/` | **no** | Design artifacts are named by subject |
| `plan/` | case-by-case | Use NN- if plans supersede each other over time; skip if each plan is a parallel concern |

**Skills specifically**: never use NN- in `<skill>/references/`. A skill's references are a flat set of modules that the SKILL.md pseudocode imports as functions. Treating them as a timeline is a category error — which concept runs "first" depends on the user's task, not on when you wrote the file.

Correct:
```
progress-hygiene/references/
├── location-matrix.md
├── naming-convention.md
├── frontmatter-spec.md
├── tree-structure.md
└── handoff-protocol.md
```

Wrong:
```
progress-hygiene/references/
├── 01-location-matrix.md     ← would misrepresent as a timeline
└── 02-naming-convention.md
```

If you find yourself wanting to number skill references, it usually means either (a) the references have a true sequential dependency and should be one file, or (b) the SKILL.md execution procedure is unclear about which reference is the entry point — fix the EP, don't paper over it with numbering.

## File Slug Rules

After the prefix (if any), the filename is English kebab-case:

- `01-scaffold-backstage.md` ✓
- `01-scaffoldBackstage.md` ✗ (no camelCase)
- `01-scaffold_backstage.md` ✗ (no snake_case)
- `01-搭建-backstage.md` ✗ (filenames stay in English)

Content language follows the discussion language (Chinese discussions → Chinese body, English → English body). Filenames always English so shell tools, URLs, and CI systems handle them cleanly.

## Casing

| Item | Casing |
|------|--------|
| Directories | lowercase |
| Files | lowercase kebab-case |
| README.md | uppercase (historical convention, not optional) |
| LICENSE | uppercase (historical convention, not optional) |
| Frontmatter fields | lowercase |

## Quick Check

Before naming a new progress document, ask:

1. Is it a time/logic-ordered entry in a progress or research tree? → use `NN-<slug>.md`
2. Is it a parallel module in a skill's references? → no prefix, just `<slug>.md`
3. Is it the tree entry point? → `README.md`
4. Is it neither? → reconsider whether it belongs in this directory at all

## Historical Note

The NN- rule was originally stated as a universal requirement for "all documentation" in the project-state-mgmt research prompt. This file narrows the scope: the rule was always about time-ordered docs; applying it to functional-module directories like skill references was an over-generalization. The correction lives here rather than in the original prompt so that the methodology document is the authoritative source going forward.

## Execution Procedure

```python
def validate_naming(path, kind):
    """Verify path conforms to naming rules for its kind. Raises AssertionError with
    a rule citation on violation; returns True on pass.

    kind ∈ {
        "progress_root",     # the progress/ directory itself
        "progress_flat",     # Archetype A2 single progress.md
        "progress_child",    # NN-<slug>.md under progress/ or subtree
        "research_topic",    # research/<topic>/ directory
        "research_child",    # NN-<slug>.md under research/<topic>/
        "tree_entry",        # README.md of any tree
        "skill_reference",   # <slug>.md under <skill>/references/
        "script",            # under <skill>/scripts/
        "design",            # under <project>-backstage/design/
    }
    """
    # Directory casing
    assert path.parent.name == path.parent.name.lower(), \
        "directory names must be lowercase"

    # Tree entry is always README.md
    if kind == "tree_entry":
        assert path.name == "README.md", \
            "tree entry must be README.md (not index.md or PROGRESS.md)"
        return True

    # Flat progress file
    if kind == "progress_flat":
        assert path.name == "progress.md", \
            "flat progress must be progress.md (lowercase, .md)"
        return True

    # Time/logic-ordered children require NN- prefix
    if kind in ("progress_child", "research_child"):
        assert re.match(r"^\d{2}-[a-z0-9-]+\.md$", path.name), \
            "child must be NN-<slug>.md with two-digit zero-padded prefix"
        return True

    # Functional-module files forbid NN- prefix
    if kind in ("skill_reference", "script", "design"):
        assert not re.match(r"^\d{2}-", path.name), \
            "NN- prefix applies to timelines only, not functional modules"
        assert re.match(r"^[a-z0-9-]+\.md$|^[a-z0-9-]+\.[a-z]+$", path.name), \
            "functional-module file must be lowercase kebab-case"
        return True

    raise ValueError(f"unknown kind: {kind}")


def derive_path(root, kind, title):
    """Compute the target path for a new document of given kind under root.

    root:  Path to the progress root or research topic directory
    kind:  one of the kinds enumerated in validate_naming
    title: human-readable title; slugified to kebab-case for the filename

    Behavior:
      - "progress_flat"       → root/progress.md
      - "tree_entry"          → root/README.md
      - "progress_child"      → root/NN-<slug>.md, NN = next available
      - "research_child"      → root/NN-<slug>.md, NN = next available
      - "skill_reference"     → root/<slug>.md (no prefix)
    """
    slug = slugify(title)

    if kind == "progress_flat":
        return root / "progress.md"

    if kind == "tree_entry":
        return root / "README.md"

    if kind in ("progress_child", "research_child"):
        existing = sorted(p.name for p in root.iterdir()
                          if re.match(r"^\d{2}-", p.name))
        next_num = (int(existing[-1][:2]) + 1) if existing else 1
        assert next_num <= 99, \
            "NN- space exhausted; consider splitting the tree (see tree-structure.md)"
        return root / f"{next_num:02d}-{slug}.md"

    if kind == "skill_reference":
        return root / f"{slug}.md"

    raise ValueError(f"cannot derive path for kind: {kind}")
```

Notes:

- `slugify(title)` is assumed to be a standard utility: lowercase, alphanumeric + hyphen, collapse whitespace, drop diacritics.
- Gap-filling in `derive_path`: after archival, `existing` may contain `01`, `02`, `05`, `06` — `next_num` is `07`, not a gap-fill. This is intentional; see §Child Document Prefix "Gaps are fine".
- `validate_naming` is the enforcement surface called by `progress-hygiene-rules` during pre-commit verification.
