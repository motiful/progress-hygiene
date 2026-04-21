---
name: handoff-protocol
description: Template and procedure for generating a new-session handoff prompt from a progress tree. Defines what the incoming session reads, in what order, and the structure of the prompt the outgoing session produces. Optimized for low-cost generation — a well-kept progress tree makes handoff nearly mechanical.
---

# Handoff Protocol — New Session from Progress Tree

One of the main reasons progress trees exist is to make new-session handoff cheap. A session ends either because context ran out, the task fit is wrong, or the work genuinely finished; in all three cases the next session needs to pick up without losing state. This file defines the protocol.

## The Design Target

A well-kept progress tree is **self-documenting for handoff**. Given a tree, an outgoing session should be able to generate a handoff prompt in ~2 minutes by reading only:

1. The progress root README
2. The current active-node file
3. The referenced design/research files (if any)

No private chat history, no "let me summarize what we discussed" — the tree carries the state.

## Incoming Session — Read Order

When you are handed a handoff prompt and tasked to continue work, read in this exact order:

```
1. Project instructions         CLAUDE.md, CLAUDE.local.md (both)
2. Progress root entry          <progress-root>/README.md
3. Current active node          the file named as "current position" in root
4. Upstream context             any files the active node links to
5. Sibling archives             only if the active node explicitly depends on them
```

Do not read the whole tree. The tree is large on purpose (historical context preserved verbatim); reading all of it wastes context the session needs for actual work.

The root README exists specifically to tell the incoming session which subtree to focus on. If it does not clearly name a current active node, the root README has failed — fix it before continuing (this is a MUST in `progress-hygiene-rules`).

## Outgoing Session — Handoff Prompt Structure

The outgoing session produces a handoff prompt document that the user can paste into a fresh session. The prompt is saved to the progress tree as a file (typically `progress/<NN>-session-prompt-<slug>.md` at the level where the new session will land).

### Template

```markdown
---
title: <Project> — <Phase> — Session Kickoff Prompt
created: YYYY-MM-DD
updated: YYYY-MM-DD
status: active
type: session-prompt
owner: <name>
---

# New Session Task: <short title>

> **Who you are**: A new Claude Code session receiving work from <user>.
> **Inherited context**: None. This prompt carries the full brief. Read
> linked files for detail.
> **What you're doing**: <one-sentence goal>

## 1. Required reading (in order)

1. `<absolute path>` — <what this file gives you>
2. `<absolute path>` — <what this file gives you>
3. `<absolute path>` — <what this file gives you>

## 2. Environment state

- <pre-configured tooling the session can assume>
- <symlinks or installations already in place>
- <what the prior session verified works>

## 3. Your task

### 3.1 Goal

<one paragraph: what done looks like>

### 3.2 Scope — IN

- <bullet>
- <bullet>

### 3.3 Scope — OUT

- <bullet — what NOT to touch>
- <bullet>

### 3.4 Hard preferences (from user)

- <verbatim quotes if available>

### 3.5 Known constraints

- <anything the session must respect>

## 4. Working style

- <response language, path style, confirmation cadence>
- <any known pitfalls from prior sessions>

## 5. First step

1. Read the files in §1
2. Give the user a 2-3 minute reading of your understanding
3. Wait for user confirmation
4. Then begin

Do not start work before the user confirms the understanding.
```

### Fill-in sources

| Template field | Source in progress tree |
|----------------|-------------------------|
| Title | Current active node title |
| Required reading | Active node's links + parent README + any design/research refs |
| Environment state | Last progress entry's "environment" section, if present |
| Goal | Active node's goal statement |
| Scope IN/OUT | Parent tree's §Scope or active node's §Scope |
| Hard preferences | Root README's §Preferences or project's CLAUDE.md |
| First step | Always literal: read, confirm, start |

If any of these fields cannot be filled from the tree, the tree is incomplete — add the missing information before handing off, not in the prompt inline.

## Verification Before Handoff

Outgoing session runs this checklist before producing the prompt:

- [ ] Active node file exists and has valid frontmatter
- [ ] Active node names a concrete next step (not "continue the work")
- [ ] All referenced files in §1 exist at the stated paths
- [ ] Parent README points to this active node
- [ ] No `TODO` or `TBD` in the files the new session will read
- [ ] Scope OUT section lists at least one explicit boundary

A prompt that fails any item produces a confused new session. Fix the underlying file first.

## Minimal Handoff — When the Tree Is New

Projects in their first session don't have a tree to draw from. In that case the handoff prompt is authored directly, and its job is to seed the progress tree:

```markdown
## First-session output

Create `<progress-root>/README.md` and start tracking from there.
Follow progress-hygiene methodology: numeric prefix for child docs,
frontmatter on every file, active/stale/archived lifecycle.
```

The first session's deliverable includes the tree itself, not just the project work.

## Reference Example

The prompt you received at the start of this session — `writing/research/project-state-mgmt/progress-hygiene-session-prompt.md` — is a conforming example:

- Frontmatter with title/created/updated/status/type/owner ✓
- "Who you are" opening context ✓
- Numbered required-reading list ✓
- Environment state section ✓
- Scope IN/OUT explicit ✓
- Hard preferences section ("Jack's preferences") ✓
- Working style section ✓
- First-step discipline ("don't start without confirmation") ✓

Use it as a template for future handoffs.

## Anti-Patterns

- **"Read everything in the repo"** — new session will drown; name specific files
- **"Continue where we left off"** — assumes the new session has the old context; it doesn't
- **Private chat summaries in the prompt** — if it's worth saying, it belongs in the progress tree, not embedded in a prompt that will be thrown away
- **Skipping the confirmation step** — agents that start before confirming often take a wrong direction and waste a full session
- **Listing 20+ files** — a good tree narrows the reading list to 3-5 files; if you need 20, your active node doesn't carry enough state

## Execution Procedure

```python
def generate_handoff_prompt(active_node):
    """Produce the full handoff-prompt markdown from the tree's active node.

    active_node: the document object returned by tree-structure.find_active_node().

    Returns a str ready to be written to a file. The prompt is assembled from:
      - active_node's frontmatter (title, parent, owner)
      - active_node body's Goal / Scope / Next Actions sections
      - active_node's link set (§1 Required reading)
      - project CLAUDE.md / CLAUDE.local.md references

    MUST include the first-step confirmation gate. MUST NOT include chat history.
    """
    fm = active_node.frontmatter
    root_project = find_project_root(active_node)

    required_reading = collect_required_reading(active_node, root_project)
    assert 3 <= len(required_reading) <= 7, \
        "required reading should be 3-7 files; fewer leaves gaps, more drowns the session"

    goal = extract_section(active_node, "Goal")
    scope_in = extract_section(active_node, "Scope — IN") or extract_section(active_node, "Scope")
    scope_out = extract_section(active_node, "Scope — OUT")
    next_actions = extract_section(active_node, "Next Actions")

    assert goal, "active node missing Goal section — cannot hand off"
    assert next_actions, "active node missing Next Actions section — cannot hand off"

    prompt_fm = render_frontmatter(              # references/frontmatter-spec.md
        title=f"{fm['title']} — Session Kickoff Prompt",
        created=today(), updated=today(),
        status="active",
        type="session-prompt",
        owner=fm.get("owner"),
    )

    body = render_prompt_template(
        goal=goal,
        required_reading=required_reading,
        environment_state=extract_section(active_node, "Environment") or "",
        scope_in=scope_in,
        scope_out=scope_out,
        preferences=extract_preferences_from(root_project),
        first_step_gate=FIRST_STEP_GATE_LITERAL,   # "Read, confirm, then begin"
    )
    return prompt_fm + "\n" + body


def save_prompt_to_tree(prompt, progress_root):
    """Save the generated prompt as a numbered child of the progress root.

    Naming: NN-session-prompt-<slug>.md at the same level as the active-node's parent.
    Uses naming-convention.derive_path for the NN allocation.
    """
    slug = slugify(first_line_title_of(prompt))
    path = derive_path(progress_root, "progress_child",        # references/naming-convention.md
                       title=f"session-prompt-{slug}")
    path.write_text(prompt)
    return path


def read_incoming_files(progress_root):
    """Incoming session's read order. Returns a list of paths to be read, IN ORDER.

    Order is fixed (see §Incoming Session Read Order):
      1. CLAUDE.md
      2. CLAUDE.local.md
      3. <progress-root>/README.md
      4. active-node file (via find_active_node)
      5. files the active-node explicitly links to (deduped, max 3)
    """
    project_root = find_project_root(progress_root)
    order = [
        project_root / "CLAUDE.md",
        project_root / "CLAUDE.local.md",
        progress_root / "README.md",
        active_node_file(progress_root),
    ]
    linked = extract_links(order[-1])[:3]        # cap at 3 to avoid drowning
    order.extend(linked)
    return [p for p in order if p.exists()]


def confirm_understanding_with_user():
    """Gate before any work begins in an incoming session.

    After reading files from read_incoming_files(), the agent summarizes what it
    understands of: (a) the goal, (b) the current position, (c) the next step.
    Then explicitly waits for user confirmation. NEVER proceed without confirmation.
    """
    summary = summarize_understanding()
    say(summary)
    response = wait_for_user_input()
    assert response.is_affirmative(), \
        "user did not confirm understanding; do not start work"
```

Notes:

- `FIRST_STEP_GATE_LITERAL` is always the same final §5 section of the prompt template above — "Read the files in §1 → Give user a 2-3 minute reading → Wait for user confirmation → Then begin". Don't templatize this string; it is load-bearing discipline, not decoration.
- `collect_required_reading()` walks the active node's explicit cross-links and prunes duplicates / loop-backs. A node referencing 10 files usually signals that the tree needs reshaping (see Anti-Patterns).
- `render_prompt_template()` emits the template shown in §Outgoing Session — Handoff Prompt Structure verbatim; keep one copy in that section so the procedure stays aligned with the example.

## Templates

`render_prompt_template` produces the exact markdown shown in §Outgoing Session — Handoff Prompt Structure. That section is the canonical template — do not duplicate it here; update it there and the procedure follows.
