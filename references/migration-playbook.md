---
name: migration-playbook
description: Generic audit-and-migration procedure for retrofitting an existing project to the progress-hygiene methodology. Defines audit_project, classify_finding, migrate_file, and report_findings. Called by the SKILL.md audit_existing and execute_migration sub-EPs. Project-specific inventories live in each project's own backstage, not in this skill.
---

# Migration Playbook — Audit & Retrofit Existing Projects

Applied to any project that has progress-like files predating the `progress-hygiene` methodology. This file defines the **reusable procedure**; the per-project inventory it produces is project-local output and belongs in that project's `<project>-backstage/plan/` (or equivalent), not in this published skill.

## How to Use This File

1. Run `audit_project(project_root)` — scan for progress-like files, classify each by action
2. Run `report_findings(findings)` — render a per-project plan as markdown
3. Save the report to the project's backstage (`<project>-backstage/plan/<project>-progress-migration.md`)
4. For each finding, run `migrate_file(finding)` — one migration per commit
5. Do not batch more than 2-3 migrations per session

## Success Criteria

Migration of a project is complete when:

- [ ] Exactly one progress root exists, located per `location-matrix.md`
- [ ] No `.claude/progress*.md` files remain (except documented workspace-meta exceptions)
- [ ] No uppercase `PROGRESS.md` files remain in active locations
- [ ] Every progress file has valid frontmatter per `frontmatter-spec.md`
- [ ] Every `CLAUDE.local.md` pointing at progress names the correct new path
- [ ] Any drift pairs (two progress files tracking the same project) are resolved to a single Source of Truth

## What Not to Do

- Don't batch migrations — one finding per commit, clean diff each
- Don't migrate projects that another session is actively working in without coordinating
- Don't rewrite history while moving — preserve content verbatim
- Don't delete the old location before the new location is verified working
- Don't skip frontmatter when moving — add it at migration time, using git log for `created` inference

## Execution Procedure

```python
PROGRESS_FILE_PATTERNS = [
    "progress.md",
    "PROGRESS.md",
    "**/.claude/progress.md",
    "**/.claude/progress/*.md",
    "**/progress/README.md",
]

def audit_project(project_root):
    """Scan project_root for progress-like files and return a list of Findings.

    Each Finding is a dict:
      { "path": Path,
        "archetype": "A1" | "A2" | "A3" | "B" | "unknown",
        "drift_flag": bool,
        "target_location": Path,
        "action": "migrate" | "rename" | "delete" | "inspect" | "relocate",
        "blockers": list[str] }
    """
    findings = []
    candidates = find_files(project_root, PROGRESS_FILE_PATTERNS)

    archetype = detect_archetype(project_root)   # inspects sibling repos, backstage presence, etc.
    target_root = locate_progress_root(project_root)  # references/location-matrix.md

    # Drift check: multiple progress files for the same logical project
    drift_pairs = detect_drift_pairs(candidates)

    for path in candidates:
        action = classify_finding(path, archetype, target_root, drift_pairs)
        fm_valid = validate_frontmatter(path.read_text())  # references/frontmatter-spec.md
        findings.append({
            "path": path,
            "archetype": archetype,
            "drift_flag": path in flatten(drift_pairs),
            "target_location": derive_target(path, archetype, target_root),
            "action": action,
            "frontmatter_ok": fm_valid,
            "blockers": detect_blockers(path),
        })

    return findings


def classify_finding(path, archetype, target_root, drift_pairs):
    """Helper — called by audit_project to decide the action for one finding.
    Not invoked directly from SKILL.md.
    """
    if path in flatten(drift_pairs) and is_secondary_copy(path, drift_pairs):
        return "delete"   # non-SoT half of a drift pair

    if path.parent.name == ".claude":
        return "migrate"  # out of CC workspace

    if path.name == "PROGRESS.md" and archetype in ("A2", "A3"):
        return "rename"   # to lowercase progress.md or move into progress/

    if path.parent.name in ("research", "writing"):
        return "relocate" # research artifact, not project progress

    if not archetype_determinable(archetype):
        return "inspect"  # content read required before decision

    return "migrate"


def migrate_file(finding):
    """Execute the action on a single finding. Returns a MigrationResult.

    Actions:
      - migrate:  move content to target_location, add frontmatter, update CLAUDE.local.md
      - rename:   in-place rename to correct case/extension
      - delete:   remove the secondary drift copy (after verifying SoT carries all content)
      - inspect:  write a report flagging the file for human review; take no file action
      - relocate: move to research/ or backstage/ per content type
    """
    assert not finding["blockers"], \
        f"cannot migrate {finding['path']}: {finding['blockers']}"

    if finding["action"] == "delete":
        assert_content_preserved_in_sot(finding)
        finding["path"].unlink()

    elif finding["action"] == "migrate":
        target = finding["target_location"]
        target.parent.mkdir(parents=True, exist_ok=True)
        content = finding["path"].read_text()
        if not has_frontmatter(content):
            content = render_frontmatter(          # references/frontmatter-spec.md
                title=derive_title(finding["path"]),
                created=infer_created_date(finding["path"]),  # git log first commit
                updated=today(),
                status="active",
            ) + "\n" + content
        target.write_text(content)
        finding["path"].unlink()
        update_claude_local_md(finding)

    elif finding["action"] == "rename":
        new_path = finding["path"].parent / finding["path"].name.lower()
        finding["path"].rename(new_path)

    elif finding["action"] == "inspect":
        emit_human_review_flag(finding)

    elif finding["action"] == "relocate":
        target = finding["target_location"]
        target.parent.mkdir(parents=True, exist_ok=True)
        finding["path"].rename(target)

    return MigrationResult(finding=finding, success=True)


def report_findings(findings):
    """Render an audit report as markdown. Saved to <project>-backstage/plan/.

    Structure:
      - Summary count by action
      - Per-finding table (path | archetype | drift | action | target)
      - Blockers section (findings that cannot migrate yet)
      - Recommended execution order (renames → clean migrates → inspections → drift)
    """
    lines = ["# Progress Audit Report", ""]
    lines.append(f"Scanned {count(findings)} files; "
                 f"drift pairs: {count_drift(findings)}; "
                 f"blocked: {count_blocked(findings)}")
    lines.append("")
    lines.append("| Path | Archetype | Drift | Action | Target |")
    lines.append("|------|-----------|-------|--------|--------|")
    for f in findings:
        lines.append(f"| {f['path']} | {f['archetype']} | "
                     f"{'yes' if f['drift_flag'] else 'no'} | "
                     f"{f['action']} | {f['target_location']} |")

    blocked = [f for f in findings if f["blockers"]]
    if blocked:
        lines.extend(["", "## Blockers", ""])
        for f in blocked:
            lines.append(f"- `{f['path']}`: {', '.join(f['blockers'])}")

    lines.extend(["", "## Recommended order", "",
                  "1. Low-risk renames first (rename action)",
                  "2. Clean migrations (migrate with clear archetype)",
                  "3. Inspections (human review before action)",
                  "4. Drift resolution last (delete + SoT declaration)"])
    return "\n".join(lines)
```

Notes:

- `infer_created_date(path)` uses `git log --follow --diff-filter=A --format=%ad --date=short path` to get the first-commit date; falls back to file's `ctime` only if git history is unavailable.
- `update_claude_local_md(finding)` rewrites only the progress-pointer line in `CLAUDE.local.md`; never edits other sections.
- `assert_content_preserved_in_sot(finding)` diffs the two copies before deleting a drift-pair secondary; never delete if content is unique to the secondary — merge first.
- `classify_finding` and `validate_frontmatter` are helpers for `audit_project`. `validate_frontmatter` is also called by `progress-hygiene-rules`'s `verify_compliance()`.
- A concrete invocation of `audit_project` + `report_findings` produces a per-project plan document. That document lives in the audited project's own backstage, not in this skill.
