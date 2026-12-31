---
name: upstream-bug-backport
description: Inspect a SUSE Bugzilla ticket via the bugwarden MCP server, identify referenced upstream commit(s) (including following upstream GitLab issue/MR links), and coordinate with the upstream-backport skill to backport the fix and update libvirt.changes on a downstream SUSE product branch.
---

# Upstream Bug Backport Orchestrator Guide

## Overview

This skill orchestrates backporting bug fixes directly from SUSE Bugzilla tickets (e.g. `bsc#1234567`) to downstream SUSE product branches in this libvirt git repository. It acts as an intelligent coordinator between the **bugwarden** MCP server and the **upstream-backport** skill:

1. **Bug Triage**: Queries Bugzilla via bugwarden (`bug_info`, `bug_comments`) to inspect the report, status, and comments.
2. **Commit Discovery**: Extracts upstream git commit hashes, GitLab commit/MR links, or upstream GitLab issue references from the comments.
3. **Issue Link Resolution**: When a GitLab issue or work item is referenced, it determines the fixing commit(s) using local git log inspection (`Resolves:` / `Closes:` trailers) or the GitLab API.
4. **Plan Confirmation**: Presents the bug summary, target branch, discovered upstream commit(s), and proposed `libvirt.changes` entry to the user before modifying the repository.
5. **Dispatch `upstream-backport`**: Executes or delegates the backport workflow (branch checkout, `git cherry-pick -x`, conflict resolution, `References:` trailer formatting, `libvirt.changes` changelog update, and `ninja -C build && meson test` verification).

---

## Trigger & Usage Examples

You can invoke this skill with natural language prompts such as:
- *"Backport bug 1295718 to v10.0.0-sle15sp6"*
- *"Check bsc#1294012 and backport the fix to v12.4.0-sle16.1"*
- *"Look at bug 1234567, find the upstream commit in the comments, and backport it to sle16.1"*
- *"Backport the fix from bsc#1234567 to factory"*

---

## Step 1: Input Extraction & Branch Discovery

At the start of the session, extract the key parameters from the user's prompt:

1. **Bug Reference**:
   - Extract the numeric Bugzilla ID from strings like `bsc#1234567`, `boo#1234567`, `bug 1234567`, or bare numbers `1234567`.
2. **Target Downstream Branch**:
   - Downstream SUSE product branches follow the naming pattern:
     - `v9.0.0-sle15sp5` — SLES 15 SP5
     - `v10.0.0-sle15sp6` — SLES 15 SP6
     - `v11.0.0-sle15sp7` — SLES 15 SP7
     - `v11.4.0-sle16.0` — SLES 16.0
     - `v12.4.0-sle16.1` — SLES 16.1
     - `factory` — openSUSE Tumbleweed / Factory
     - Future releases: `v<X>.<Y>.<Z>-sle<release>`
   - If the user specifies an abbreviation (e.g. `sle16.1`, `15sp6`), map it to the corresponding product branch.
   - If the branch is omitted or ambiguous, inspect existing branches:
     ```bash
     git branch -a | grep -E 'sle|factory'
     ```
     and ask the user to choose the target branch.

---

## Step 2: Query Bugzilla via Bugwarden MCP

Use the bugwarden MCP server tools to inspect the Bugzilla ticket:

1. **Retrieve Bug Metadata**:
   Call `bug_info`:
   ```json
   {
     "bug_ids": [<BUG_ID>]
   }
   ```
   Extract the bug title/summary, status (e.g. `NEW`, `CONFIRMED`, `RESOLVED`), resolution (`FIXED`), and affected package/product.

2. **Retrieve Bug Discussion**:
   Call `bug_comments`:
   ```json
   {
     "id": <BUG_ID>
   }
   ```
   Scan comments from the reporter, assignees, and maintainers.

*Note: If the bug is restricted or denied by bugwarden's security guard policy, the server returns `Bug <id> is not accessible through this server`. In this case, notify the user that the bug is embargoed, restricted, or nonexistent, and ask for manual commit details.*

---

## Step 3: Upstream Commit Discovery

Scan the comments (especially comments explaining resolution or closing the bug) for upstream fix references:

### Case A: Direct Commit SHA or GitLab Commit URL
- Comments often state:
  > *"Fixed upstream in commit b1a1fd02aca1c22ad66fd64601c7a331b1703e1f"*  
  > or  
  > *"Upstream commit: https://gitlab.com/libvirt/libvirt/-/commit/b1a1fd02aca1c22ad66fd64601c7a331b1703e1f"*
- Extract the 40-character or short hex commit hash.

### Case B: Upstream GitLab Issue or Work Item Reference
Comments often link to the upstream issue rather than a specific commit:
> *"Reported upstream: https://gitlab.com/libvirt/libvirt/-/issues/513"*  
> or  
> *"Tracking in https://gitlab.com/libvirt/libvirt/-/work_items/962"*

When an issue URL is found, resolve the fixing commit(s):

1. **Fast Local Search (Git Trailers)**:
   Upstream libvirt commit policy requires commits that close issues to include a `Resolves:` or `Closes:` trailer. Search local git history on `upstream-master`:
   ```bash
   git log upstream-master --grep="libvirt/-/issues/<ISSUE_ID>" -E --grep="work_items/<ISSUE_ID>" --format="%H %s"
   ```
   If one or more commits match, verify their subjects and diffs.

2. **GitLab API Inspection (Fallback)**:
   If no matching trailer is found locally (e.g. closed via MR without trailer, or local tree needs fetching):
   ```bash
   curl -s "https://gitlab.com/api/v4/projects/libvirt%2Flibvirt/issues/<ISSUE_ID>/closed_by"
   ```
   Inspect the linked merge request (e.g. `!531`), its merge commit SHA, or notes.

### Case C: Upstream GitLab Merge Request Reference
If an MR is linked (e.g. `https://gitlab.com/libvirt/libvirt/-/merge_requests/531`):
1. Query the MR details:
   ```bash
   curl -s "https://gitlab.com/api/v4/projects/libvirt%2Flibvirt/merge_requests/<MR_ID>" | jq -r '.merge_commit_sha // .squash_commit_sha // empty'
   ```
2. Search local commit history for the MR title or branch subject lines:
   ```bash
   git log upstream-master --grep="!531" --format="%H %s"
   ```

### Verifying Candidate Commit(s) Locally
Ensure the commit exists in the local repository:
```bash
git rev-parse --verify <COMMIT_HASH>^{commit}
git log -1 --format="%h %s" <COMMIT_HASH>
```
If the commit is missing locally, update the upstream reference:
```bash
git fetch origin
```

---

## Step 4: Plan Presentation & User Confirmation

Before creating branches or running cherry-picks, compose the proposed changelog summary using the multi-commit heuristics (if a series is backported, pick the lead fix or use the Bugzilla title) and present a clear plan to the user:

```markdown
### Backport Plan
- **Bug**: `bsc#<BUG_ID>`: *<Bug Title / Summary>*
- **Upstream Commit(s)**:
  - `<COMMIT_HASH>`: *<Commit Subject Line>*
- **Target Branch**: `<TARGET_BRANCH>`
- **Topic Branch**: `<TARGET_BRANCH>-bsc<BUG_ID>`
- **Proposed Changelog Entry (`libvirt.changes`)**:
  - [<CVE>: ]<Summary>
    bsc#<BUG_ID>
```

If multiple commits are required (a patch series or prerequisites), list all commits in chronological order. Confirm whether the user wishes to proceed with backporting and if the changelog summary is acceptable.

---

## Step 5: Dispatch `upstream-backport`

Once confirmed, follow the procedures defined in the **`upstream-backport`** skill:

1. **Verify Working Tree**:
   Ensure git status is clean:
   ```bash
   git status --short
   ```
2. **Pre-flight & `Fixes:` Check**:
   - Check if the commit is already present on `<TARGET_BRANCH>`.
   - If the upstream commit has a `Fixes: <BREAKER_HASH>` tag, verify that `<BREAKER_HASH>` is present in `<TARGET_BRANCH>` (via `git merge-base --is-ancestor` or cherry-pick trailer). If not present, alert the user.
3. **Create Topic Branch**:
   ```bash
   git checkout -b <TARGET_BRANCH>-bsc<BUG_ID> <TARGET_BRANCH>
   ```
4. **Cherry-Pick**:
   ```bash
   git cherry-pick -x <COMMIT_HASH>
   ```
   If conflicts occur, resolve them adhering to libvirt coding standards (C89 variable placement, cleanup labels, `-Werror` compliance) and record them under `Conflicts:`.
5. **Format Commit Message**:
   Ensure the following order:
   - Original subject and body
   - `References: bsc#<BUG_ID>`
   - Upstream tags (`Reviewed-by:`, `Fixes:`, etc.)
   - `(cherry picked from commit <COMMIT_HASH>)`
   - `Signed-off-by: <Committer Name> <email>`
   - `[Conflicts: ...]` (if applicable)
6. **Build & Syntax Verification**:
   ```bash
   ninja -C build
   meson test -C build --suite syntax-check
   ```
7. **Downstream Changelog Entry (`libvirt.changes`)**:
   Add the entry following SUSE packaging conventions and commit as a dedicated packaging commit at the top of the topic branch:
   ```bash
   osc vc -m "<summary>
     bsc#<BUG_ID>" libvirt.changes
   NAME=$(git config user.name)
   EMAIL=$(git config user.email)
   git add libvirt.changes
   git commit -m "[openSUSE][RPM] Update changelog for bsc#<BUG_ID>

   Signed-off-by: $NAME <$EMAIL>"
   ```
8. **Report Completion**:
   Provide the user with a summary including commit SHAs, changelog entry details, diffstat (`git log -2 --stat`), and verification status.

---

## Concrete Workflow Examples

### Example 1: Direct Commit Referenced in Bugzilla Comment
- **User Prompt**: *"Please backport bug 1294012 to v12.4.0-sle16.1"*
1. **Query**:
   - Agent calls `bug_info(bug_ids=[1294012])` $\rightarrow$ Summary: *"remote: install tmpfiles rule to clean autostart sentinels on boot"*.
   - Agent calls `bug_comments(id=1294012)` $\rightarrow$ Comment 3 mentions: *"Fixed upstream by commit e9ab469d0b9ca9c6e9b90a886566bac8e1cfdd6e"*.
2. **Verify**:
   - `git rev-parse --verify e9ab469d0b9c^{commit}` confirms commit exists.
3. **Confirm & Execute**:
   - Agent presents plan including proposed changelog entry:
     ```text
     - Install tmpfiles rule to clean autostart sentinels on boot
       bsc#1294012
     ```
   - Creates topic branch `v12.4.0-sle16.1-bsc1294012`.
   - Executes `git cherry-pick -x e9ab469d0b9c`.
   - Formats commit message with `References: bsc#1294012`.
   - Verifies with `ninja -C build` and `meson test -C build --suite syntax-check`.
   - Adds entry to `libvirt.changes` with `osc vc` and commits `[openSUSE][RPM] Update changelog for bsc#1294012`.

### Example 2: Upstream GitLab Issue Referenced in Comment
- **User Prompt**: *"Backport bsc#1295718 to v10.0.0-sle15sp6"*
1. **Query**:
   - Agent calls `bug_info(bug_ids=[1295718])`.
   - Agent calls `bug_comments(id=1295718)` $\rightarrow$ Comment mentions: *"Reported upstream at https://gitlab.com/libvirt/libvirt/-/work_items/962"*.
2. **Resolve Issue**:
   - Agent searches local git history:
     ```bash
     git log upstream-master --grep="work_items/962" --format="%H %s"
     ```
     Result: `b1a1fd02aca1c22ad66fd64601c7a331b1703e1f src: fix permissions on dnsmasq hosts files`.
3. **Confirm & Execute**:
   - Presents plan: commit `b1a1fd02aca1` to `v10.0.0-sle15sp6` with proposed changelog entry:
     ```text
     - Fix permissions on dnsmasq hosts files
       bsc#1295718
     ```
   - Creates topic branch `v10.0.0-sle15sp6-bsc1295718`.
   - Cherry-picks commit, formats `References: bsc#1295718`, verifies build and syntax checks.
   - Updates `libvirt.changes` and creates packaging commit `[openSUSE][RPM] Update changelog for bsc#1295718`.
