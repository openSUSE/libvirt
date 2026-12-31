---
name: upstream-fixes-audit
description: Audit upstream libvirt commits for "Fixes:", "Resolves:", "Closes:", or CVE tags, evaluate cross-branch relevance across downstream SUSE product branches (e.g. SLES 15 SP5+, SLES 16.x, factory), generate a triage matrix, and optionally dispatch the upstream-backport skill upon explicit user confirmation.
---

# Upstream Fixes Audit & Triage Guide

## Overview

This skill scans upstream libvirt commits to identify bug fixes, regressions, and CVE resolutions, cross-checks them against maintained downstream SUSE product branches, evaluates whether the underlying bug exists in downstream code bases, and produces a structured triage report.

By default, this skill is **strictly read-only and analytical**. It never mutates git branches or applies patches without explicit user confirmation. Once the audit report is presented, the user has the choice to either:
1. **Terminate the audit** with no changes made, or
2. **Dispatch `upstream-backport`** to backport one or more confirmed commits to target product branches.

---

## Step 1: Configuration & Scan Range

At the start of the session, determine the audit scope from the user's prompt or ask for clarification:

1. **Upstream Commit Range**:
   - Tag comparison (e.g. `v12.9.0..v12.10.0` or `v12.8.0..upstream-master`).
   - Time window (e.g. `--since="2 weeks ago"` or `--since="1 month ago"`).
   - Commit count (e.g. last 50 commits on `upstream-master`).
   - Default if unspecified: the commits between the previous upstream release and the latest upstream release tag (e.g. `v12.9.0..v12.10.0`).

2. **Target Downstream Branches**:
   - Specific branches requested (e.g. `v11.0.0-sle15sp7`, `v10.0.0-sle15sp6`).
   - Or all maintained SUSE product branches. Discover them dynamically:
     ```bash
     git branch -a | grep -E 'sle|factory'
     ```
   - Standard product branches include `v9.0.0-sle15sp5`, `v10.0.0-sle15sp6`, `v11.0.0-sle15sp7`, `v11.4.0-sle16.0`, `v12.4.0-sle16.1`, `factory`, and any future SLES branches (`v*-sle*`).

---

## Step 2: Discover Upstream Fix Commits

Scan the specified upstream range for commits indicating bug fixes:

1. **Tag Filters**:
   Find commits containing any of the following trailers or keywords:
   - `Fixes: <hash>`
   - `Resolves: https://gitlab.com/libvirt/libvirt/-/issues/<id>` or `work_items/<id>`
   - `Closes: https://gitlab.com/libvirt/libvirt/-/issues/<id>` or `work_items/<id>`
   - `CVE-XXXX-YYYY`
   - `Bug-*: ...`

2. **Command to Query Candidate Commits**:
   ```bash
   git log <RANGE> --grep="^Fixes:" --grep="^Resolves:" --grep="^Closes:" --grep="CVE-" -E \
       --format="%h%x09%s%x09%b%x1e"
   ```

3. **Extract Metadata per Commit**:
   - `FIX_HASH`: Upstream commit hash and title.
   - `BREAKER_HASH`: The commit referenced in `Fixes: <hash> ...` (if present).
   - `ISSUE_REF`: Issue URLs (Resolves/Closes) or CVE identifiers.
   - `SUBSYSTEM`: Subsystem touched (e.g. `src/qemu/`, `src/security/`, `src/conf/`).

---

## Step 3: Evaluate Cross-Branch Relevance

For each discovered candidate fix and each target downstream branch, evaluate relevance using the following logic:

### Check A: Is the Fix Already Present?
Check if the fix was already backported to the downstream branch:
```bash
git log --grep="cherry picked from commit <FIX_HASH>" <BRANCH> -n 1 --format="%h"
```
Or check if the exact subject line already exists on `<BRANCH>`:
```bash
git log --grep="<EXACT_SUBJECT>" <BRANCH> -n 1 --format="%h"
```
- If found: **Status: Already Backported** (or included in base release).

### Check B: Is the Breaker Commit Present?
If the upstream commit has a `Fixes: <BREAKER_HASH>` tag:
1. Check if the breaker commit is in the downstream branch's ancestry:
   ```bash
   git merge-base --is-ancestor <BREAKER_HASH> <BRANCH> 2>/dev/null && echo "Ancestor"
   ```
2. Check if the breaker commit was previously backported via cherry-pick:
   ```bash
   git log --grep="cherry picked from commit <BREAKER_HASH>" <BRANCH> -n 1 --format="%h"
   ```
- **If the breaker commit IS present AND the fix is absent**:
  $\rightarrow$ **Status: Needs Backport** (the downstream branch inherited the broken code and is vulnerable to the bug/regression).
- **If the breaker commit is NOT present**:
  $\rightarrow$ **Status: Not Applicable** (the downstream branch never had the bug/regression introduced; backport is unnecessary).

### Check C: Resolves / Closes / CVE Without `Fixes:` Tag
If the commit addresses a CVE or issue (`Resolves:`, `Closes:`) but has no `Fixes:` trailer:
- Inspect whether the affected files and functions exist in `<BRANCH>`.
- If the vulnerable code path exists and the fix is absent:
  $\rightarrow$ **Status: Needs Backport** or **Review Required**.

---

## Step 4: Present the Triage Matrix

Present a clean, structured Markdown table summarizing the findings:

```markdown
### Upstream Fixes Triage Report: <RANGE>

| Commit | Summary | Tags / References | Product Branch | Status | Details / Rationale |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `<hash>` | `qemu: fix memory leak in snapshot rollback` | `Fixes: <breaker>` | `v10.0.0-sle15sp6` | **Needs Backport** | Breaker commit present; fix missing |
| `<hash>` | `qemu: fix memory leak in snapshot rollback` | `Fixes: <breaker>` | `v11.0.0-sle15sp7` | **Needs Backport** | Breaker commit present; fix missing |
| `<hash>` | `virt-aa-helper: allow rw access to nvram` | `CVE-2026-XXXX` | `v9.0.0-sle15sp5` | **Review Required** | AppArmor helper present; requires review |
| `<hash>` | `ch: fix crash on domain shutdown` | `Fixes: <breaker>` | `v10.0.0-sle15sp6` | **Not Applicable** | Breaker commit not in branch |
```

Include a summary count:
- Total candidate fixes scanned.
- Commits needing backport per product branch.
- Commits already backported or not applicable.

---

## Step 5: User Confirmation & Dispatch

**Crucial Mandate**: Do NOT automatically begin backporting. Prompt the user explicitly:

> **Audit Complete.**
>
> Would you like to:
> 1. **Terminate the audit** (no changes will be made).
> 2. **Backport one or more commits** using the `upstream-backport` skill.
>
> If backporting, please specify which commit(s), target branch(es), and optional reference IDs (e.g. `bsc#...`).

### Handling User Response:

- **If User Chooses to Terminate**:
  Conclude the session immediately. Leave the working tree untouched.
  ```text
  Audit concluded. No modifications were made to the repository.
  ```

- **If User Requests Backporting**:
  Invoke or guide the `upstream-backport` skill:
  1. Confirm target commit hash, target branch, and reference ID.
  2. Switch to / create the appropriate topic branch.
  3. Execute `git cherry-pick -x <COMMIT_HASH>`.
  4. Format the commit message (`References:`, `Signed-off-by:`).
  5. Validate build with `ninja -C build` and `meson test -C build --suite syntax-check`.
  6. Add entry to `libvirt.changes` using discovered tags (e.g. `- CVE-YYYY-NNNNN: <summary>` or `- <summary>` with reference indented) and commit `[openSUSE][RPM] Update changelog for <reference>` as a packaging commit.
