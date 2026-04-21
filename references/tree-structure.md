---
name: tree-structure
description: Progress-as-tree semantics. When to open a child progress doc, how parents reference children (pointer-style, not copy-style), maximum nesting depth, and the full parent-child protocol. Addresses the core Jack insight that a single progress.md cannot carry a real multi-phase project.
---

# Progress as a Tree, Not a File

A single progress file cannot carry a real project. The AppBase boilerplate — frontend + backend + login + payment + IAP + Stripe — forced the move to a tree: each major integration became a sub-progress, each sub-progress opened its own children as end-to-end tests fanned out. The methodology below formalizes what emerged.

## The Tree Shape

```
progress/
├── README.md                         ← root (tree entry)
├── 01-scaffold.md                    ← first-level child
├── 02-stripe-integration.md
│   └── (references further children in its own tree)
├── 02-stripe-integration/            ← sibling directory for children
│   ├── README.md
│   ├── 01-webhook-setup.md
│   └── 02-e2e-tests.md
└── 03-launch.md
```

Two files carry the same slug: the first-level summary (`02-stripe-integration.md`) and the child tree's entry (`02-stripe-integration/README.md`). They are paired — the summary points into the child tree, and the child tree's README points back up.

## When to Open a Child Progress

Three triggers. Any one is sufficient.

### Trigger 1 — Parent file approaches 150 lines

Archive threshold (per `progress-hygiene-rules`, inherited from progress-archive) is ~200 lines. Open a child **before** hitting the limit, at ~150 lines, so you have breathing room without forced archival.

### Trigger 2 — A subtask needs its own session

The strongest signal. If a subtask is complex enough to justify spawning a new agent session, its state won't fit as inline bullets in a parent progress — the session will generate its own progress as it runs, and you need a pre-allocated home for that progress.

Example: "接 Stripe 支付" is expected to take 3-5 sessions. Open `progress/02-stripe-integration/` before the first session starts.

### Trigger 3 — Business-dimension split

When a phase decomposes into parallel work streams along a business axis (frontend/backend/infra, or Stripe/IAP/billing), give each stream its own subtree. The tree then mirrors the mental decomposition — an author or agent can navigate directly to the relevant stream without wading through unrelated streams.

## Parent-Child Reference Format

Parent references child by **pointer**, not by copy. The parent contains a one-line summary plus a link; the detail lives only in the child.

### Parent snippet

```markdown
## 02. Stripe integration

Status: active · Owner: Jack · Last update: 2026-04-21

Driving the Stripe integration for paid upgrades. See
[`02-stripe-integration/`](./02-stripe-integration/README.md) for the
subtree.

Current position: webhook signature validation (2/4 e2e tests passing).
Next: switch to Stripe Tax for EU customers.
```

### Child README snippet

```markdown
---
title: Stripe Integration
created: 2026-04-15
updated: 2026-04-21
status: active
parent: ../README.md
---

# 02 · Stripe Integration

Parent: [../README.md](../README.md)

## Timeline

- [x] 01-webhook-setup.md — signature verification implemented
- [ ] 02-e2e-tests.md — 2/4 passing
- [ ] 03-stripe-tax.md — not started
```

**Critical**: the parent **never** duplicates child content. If the parent summary repeats what's in the child, they will drift. Pointer discipline is what prevents the drift — enforced by `progress-hygiene-rules`.

## Maximum Nesting Depth

Recommended ceiling: **2 levels** below the root. Absolute ceiling: **3 levels**.

```
progress/                       ← level 0 (root)
├── README.md
├── 01-phase-a.md               ← level 1
└── 01-phase-a/
    ├── README.md               ← level 1 tree
    └── 01-subtask.md           ← level 2
        └── 01-subtask/
            └── README.md       ← level 3 — reconsider
```

When you find yourself opening a level-3 child, it usually means the task decomposition itself is pathological. Either:
- The work was not factored cleanly into independent subtasks (flatten the tree)
- The task has grown past "progress tracking" into "project management" (consider breaking it out as its own top-level project)

## Entry Points and Navigation

An agent joining the project reads in this order:
1. `CLAUDE.local.md` — learns where the progress root is
2. Progress root `README.md` — learns the current active node
3. Current active node — learns what to do next

Each level should leave the reader with exactly one next-step decision. If the root README says "everything is active, read all 7 subtrees", it has failed.

## Status Propagation

When a child's status changes, the parent's summary line should reflect it within the same commit:

| Child transition | Parent update |
|------------------|---------------|
| `draft → active` | Change parent summary from "planned" to "active, <short status>" |
| `active → archived` | Mark in parent as "✓ archived YYYY-MM-DD" and move to `archive/` |
| `active → stale` | Mark in parent as "⚠ stale since YYYY-MM-DD, see successor" |

This is the one place the parent carries child-derived state. It is intentional — the parent is a navigation index, and an index must surface status.

## Sibling Ordering

Siblings in a progress directory are ordered by the NN- prefix. Order reflects **creation sequence**, not current priority or execution order. An archived `01-scaffold.md` next to an active `04-launch.md` is correct — the scaffold came first historically.

When you need to convey current priority, use the status field and the parent's summary line, not reordering of filenames. Renaming `04-launch.md → 02-launch.md` to show it's "next" would destroy the chronology signal that the prefix exists to preserve.

## Archiving a Subtree

When a subtree is fully complete, archive the whole directory (not just individual files). See `progress-hygiene-rules` for archive constraints; the move is:

```
progress/02-stripe-integration/   →   progress/archive/02-stripe-integration-2026-05-01/
```

The parent's summary line changes to point at the archive:

```markdown
## 02. Stripe integration ✓ archived 2026-05-01

Complete. See [archive/02-stripe-integration-2026-05-01/](./archive/02-stripe-integration-2026-05-01/README.md).
```

## Example: A Healthy Tree Mid-Project

```
progress/
├── README.md                                  # status: active
├── 01-scaffold.md                             # status: archived
├── 02-core-integration.md                     # status: active
├── 02-core-integration/
│   ├── README.md                              # status: active
│   ├── 01-api-client.md                       # status: archived
│   ├── 02-webhook-handler.md                  # status: active  ← current node
│   └── 03-retries.md                          # status: draft
├── 03-launch-checklist.md                     # status: draft
└── archive/
    └── 00-spike-2026-02-12/                   # pre-project exploration
```

A new session landing here reads root README, sees "02-core-integration is active, current node is webhook-handler", opens `02-core-integration/02-webhook-handler.md`, and knows exactly what to do.

## Anti-Patterns

- **Inline expansion** — treating a child's detail as parent body text; the parent grows without bound
- **Orphan children** — a child doc with no parent reference; nobody finds it
- **Circular references** — child A references child B which references child A; usually a sign the tree should be flat
- **Prefix reshuffling for priority** — see "Sibling Ordering" above; destroys chronology
- **Mixed archetypes** — one project's tree using `progress/` and another part using `.claude/progress.md`; pick one per `location-matrix.md`

## Execution Procedure

```python
CHILD_OPEN_THRESHOLD_LINES = 150   # open a child before parent hits 200-line archive limit
MAX_NESTING_DEPTH = 3              # absolute ceiling; 2 is recommended

def decide_subtree(parent_file, subtask=None):
    """Decide whether a subtree should be opened under parent_file.

    Returns True when ANY trigger fires (OR, not AND):
      1. parent_file line count approaches 150
      2. subtask needs its own Claude Code session
      3. subtask is a business-dimension split from the parent phase

    subtask is an optional dict {"needs_own_session": bool, "business_dimension": str}.
    """
    if line_count(parent_file) >= CHILD_OPEN_THRESHOLD_LINES:
        return True
    if subtask and subtask.get("needs_own_session"):
        return True
    if subtask and subtask.get("business_dimension"):
        return True
    return False


def create_child_tree(parent_file):
    """Create a sibling directory for the parent's subtree. Returns the new directory Path.

    Given `progress/02-stripe-integration.md`, creates `progress/02-stripe-integration/`.
    The parent .md file continues to exist as the summary node; the directory holds children.
    """
    current_depth = count_path_levels(parent_file, anchor="progress/")
    assert current_depth < MAX_NESTING_DEPTH, \
        "max nesting depth exceeded; flatten the tree or factor out as its own project"

    child_dir = parent_file.with_suffix("")   # strip .md to get sibling dir name
    child_dir.mkdir(exist_ok=False)           # never overwrite existing tree
    return child_dir


def scaffold_child_readme(child_dir, parent_file):
    """Write the tree-entry README for a newly-created child subtree.

    Emits README.md with:
      - frontmatter (delegated to frontmatter-spec.render_frontmatter)
      - parent link
      - empty 'Timeline' section ready for children to be added
    """
    readme_path = child_dir / "README.md"
    fm = render_frontmatter(                    # references/frontmatter-spec.md
        title=derive_title_from(parent_file),
        created=today(),
        updated=today(),
        status="active",
        parent="../README.md",
    )
    body = (
        f"# {derive_title_from(parent_file)}\n\n"
        f"Parent: [../{parent_file.name}](../{parent_file.name})\n\n"
        f"## Timeline\n\n"
        f"<!-- children added as NN-<slug>.md siblings of this README -->\n"
    )
    readme_path.write_text(fm + "\n" + body)
    return readme_path


def update_parent_pointer(parent_file, child_dir):
    """Update parent_file to point at the new child subtree by reference (not copy).

    The parent summary section acquires:
      - "See ./<child-dir-name>/ for the subtree."  link
      - a one-line 'Current position:' note that stays in sync with child's active node
    The parent MUST NOT duplicate child content — pointer only.
    """
    pointer_block = (
        f"See [`./{child_dir.name}/`](./{child_dir.name}/README.md) for the subtree.\n\n"
        f"Current position: <short status copied from child's active node>.\n"
    )
    parent_text = parent_file.read_text()
    assert not child_content_duplicated_in(parent_text, child_dir), \
        "parent duplicates child content; pointer-only rule violated"
    parent_file.write_text(insert_after_heading(parent_text, pointer_block))


def find_active_node(root):
    """Walk the progress tree rooted at `root` and return the single 'active' leaf.

    Used when a new session needs to know where to start reading, or when a
    handoff prompt is being generated. Invariant: exactly one active leaf
    in a well-formed tree; more than one means the tree's status propagation
    failed and MUST be repaired before handoff.
    """
    candidates = []
    for doc in walk_tree(root):
        fm = validate_frontmatter(doc.read_text())   # references/frontmatter-spec.md
        if fm["status"] == "active" and is_leaf(doc, root):
            candidates.append(doc)
    assert len(candidates) == 1, \
        f"expected exactly one active leaf, found {len(candidates)}: {candidates}"
    return candidates[0]
```

Notes:

- `today()` returns the current calendar date in the author's local timezone, formatted `YYYY-MM-DD` per frontmatter-spec.
- `walk_tree(root)` yields every `.md` file under `root` that has frontmatter (skip archives and non-document files).
- `is_leaf(doc, root)` returns True when `doc`'s directory contains no further child subtrees. A progress summary file with a sibling subtree directory is not a leaf — its active sub-node is.
- `insert_after_heading` is a primitive for safely inserting content after a `##` heading; exact implementation not specified here.

## Templates

The templates cited by `update_parent_pointer` and `scaffold_child_readme` live in §Parent-Child Reference Format above — they are the Parent snippet and Child README snippet shown earlier. `update_parent_pointer` produces the Parent snippet; `scaffold_child_readme` produces the Child README snippet. Keep the templates in one place (that section) so the procedure stays aligned with the example.
