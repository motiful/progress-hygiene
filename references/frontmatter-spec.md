---
name: frontmatter-spec
description: YAML frontmatter standard for progress, research, and design documents. Defines required fields (title/created/updated/status), status enum, optional parent-child fields for tree traversal, and date-format rules (absolute YYYY-MM-DD, never relative).
---

# Frontmatter Specification

Every progress, research, and design document carries a YAML frontmatter block at the top. The block is how an agent — or a human months later — identifies what this document is, when it was written, and whether it is still current, **without reading the body**.

Filesystem `mtime` is not a substitute. It reflects last edit, not creation; it gets clobbered by `git clone`, format-on-save, and IDE indexers. The frontmatter carries the truth.

## Required Fields

Every document that participates in a progress or research tree:

```yaml
---
title: <human-readable title>
created: YYYY-MM-DD
updated: YYYY-MM-DD
status: draft | active | stale | archived
---
```

All four fields are required. A document without frontmatter is invalid — enforced as a MUST in `progress-hygiene-rules`.

### title

One line, human-readable. May include project name, phase name, and a short descriptor. No Markdown formatting, no emoji. Used by agents to generate handoff prompts and by humans scanning directory listings.

Good: `title: Progress-Hygiene Skill — Scaffold & Core References`
Bad: `title: progress-hygiene-scaffold` (slug, not title)
Bad: `title: "**Scaffold**"` (markdown in title)

### created

Date the document was **first authored**. Never updated after creation. Format: `YYYY-MM-DD`. Uses the current date at the moment the file is written — do not backdate or use relative phrasing.

### updated

Date of the last substantive edit. Update **every time** you make a meaningful change. Same format as `created`. Typo fixes and formatting cleanup do not count as substantive.

When a document reaches terminal state (archived, shipped, superseded), `updated` holds the final date and stops changing.

### status

Enum with exactly four values. No synonyms, no custom states.

| Value | Meaning | Agent behavior |
|-------|---------|----------------|
| `draft` | Being written, not yet authoritative | Treat as provisional; do not act on instructions yet |
| `active` | Current authoritative state | Read and follow |
| `stale` | Known to be outdated; content may mislead | Read only for historical context; do not act on |
| `archived` | Phase complete; preserved verbatim in archive subdir | Do not act on; surface only when explicitly asked |

Transitions are one-way in practice: `draft → active → stale → archived`. A `stale` document never returns to `active`; instead, a new `active` document supersedes it and the stale one eventually gets archived.

## Date Format Rules

- **Absolute dates only**: `2026-04-21`, never `Thursday`, `yesterday`, `last week`
- **ISO 8601 calendar form**: `YYYY-MM-DD`, never `04/21/2026` or `21-Apr-2026`
- **UTC-agnostic**: use the author's local calendar date; don't worry about timezone precision
- **No time component**: dates only, not datetimes

Rationale: relative dates decay the moment the session ends. A document that says "updated yesterday" is meaningless a week later. Absolute dates remain interpretable forever.

## Optional Fields

Add these when they carry information the four required fields cannot:

### type

Classifies document kind when the directory alone is ambiguous.

```yaml
type: progress | session-prompt | design-decisions | research | plan | retrospective
```

Use when:
- The file lives in `research/` but is actually a session prompt (common)
- A progress node documents a design decision worth flagging

### parent

Relative path from this document to the parent progress document in the tree.

```yaml
parent: ../README.md
```

Makes tree traversal explicit without grep. See `tree-structure.md` for full parent-child semantics.

### owner

The person responsible. Rarely needed in single-author contexts; useful for team projects or when multiple contributors share a tree.

```yaml
owner: Jack
```

### supersedes

When this document replaces an older one, name the predecessor. Enables agents to reconstruct history without reading archives.

```yaml
supersedes: 02-first-attempt.md
```

### tags

Freeform keywords for search. Optional, often skipped.

```yaml
tags: [migration, rule-skill, drift-case]
```

## Complete Example

```yaml
---
title: Progress-Hygiene Skill — Scaffold & Core References
created: 2026-04-21
updated: 2026-04-21
status: active
type: progress
parent: ../README.md
owner: Jack
---
```

## Minimum Example

When in doubt, fewer fields are better than wrong fields:

```yaml
---
title: Research — existing progress files audit
created: 2026-04-21
updated: 2026-04-21
status: draft
---
```

## What Not to Include

- `mtime`, `ctime`, `fs-modified` — filesystem metadata, not document metadata
- `author-email`, `git-committer` — git already tracks this
- `word-count`, `line-count` — derivable, decays fast
- `dependencies`, `imports` — not documentation concerns; live in SKILL.md pseudocode instead
- `version: 1.0.0` — documents are not software; updates and supersedes handle this

## Enforcement

`progress-hygiene-rules` enforces:
- MUST include `title`, `created`, `updated`, `status`
- MUST use `YYYY-MM-DD` format for dates
- MUST use one of four `status` enum values
- NEVER use filesystem `mtime` as a substitute

An agent editing a progress file without valid frontmatter is required to fix the frontmatter before continuing.

## Execution Procedure

```python
VALID_STATUSES = {"draft", "active", "stale", "archived"}
DATE_PATTERN = r"^\d{4}-\d{2}-\d{2}$"

def render_frontmatter(title, created, updated, status, **optional):
    """Emit a valid YAML frontmatter block for a progress/research document.

    Required args:
      title:   single-line human-readable title (str)
      created: YYYY-MM-DD (str or date)
      updated: YYYY-MM-DD (str or date)
      status:  one of VALID_STATUSES

    Optional kwargs (emitted only when provided, in this fixed order):
      type, parent, owner, supersedes, tags

    Returns: str, the rendered YAML block wrapped in '---' delimiters.
    """
    # Precondition checks — same rules the rule-skill enforces at verify_compliance
    assert title and "\n" not in title, "title must be single-line and non-empty"
    assert not any(ch in title for ch in "*_`"), \
        "title must not contain markdown formatting"
    assert re.match(DATE_PATTERN, str(created)), \
        f"created must be YYYY-MM-DD, got: {created}"
    assert re.match(DATE_PATTERN, str(updated)), \
        f"updated must be YYYY-MM-DD, got: {updated}"
    assert status in VALID_STATUSES, \
        f"status must be one of {VALID_STATUSES}, got: {status}"

    lines = ["---",
             f"title: {title}",
             f"created: {created}",
             f"updated: {updated}",
             f"status: {status}"]

    # Optional fields in a fixed order so emitted YAML is stable diff-wise
    for key in ("type", "parent", "owner", "supersedes"):
        if key in optional and optional[key] is not None:
            lines.append(f"{key}: {optional[key]}")
    if optional.get("tags"):
        tags_str = ", ".join(optional["tags"])
        lines.append(f"tags: [{tags_str}]")

    lines.append("---")
    return "\n".join(lines) + "\n"


def validate_frontmatter(doc_text):
    """Parse and verify frontmatter of an existing document. Used by
    progress-hygiene-rules.verify_compliance() and by audit_project().

    Returns a parsed dict on success; raises AssertionError with the specific
    rule citation on any violation.
    """
    fm = parse_yaml_frontmatter(doc_text)   # stdlib yaml; stops at second '---'
    assert fm is not None, "frontmatter missing — every progress/research doc MUST have one"

    required = {"title", "created", "updated", "status"}
    missing = required - set(fm.keys())
    assert not missing, f"required frontmatter fields missing: {missing}"

    assert re.match(DATE_PATTERN, str(fm["created"])), \
        "created must be absolute ISO date YYYY-MM-DD"
    assert re.match(DATE_PATTERN, str(fm["updated"])), \
        "updated must be absolute ISO date YYYY-MM-DD"
    assert fm["status"] in VALID_STATUSES, \
        f"status must be one of {VALID_STATUSES}"

    return fm
```

Notes:

- `render_frontmatter` is called at document creation time; `validate_frontmatter` at audit and pre-commit time. They share the same rule set so a rendered block always passes validation.
- Optional-field ordering (`type` → `parent` → `owner` → `supersedes` → `tags`) is fixed to keep diffs stable when fields are later added.
- `tags` is emitted as a flow-style list (`[a, b, c]`) because single-line is easier to grep and read in `ls -la`–style contexts than block-style.
