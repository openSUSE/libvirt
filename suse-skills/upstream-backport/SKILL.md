---
name: upstream-backport
description: Cherry-pick upstream libvirt commits to downstream SUSE product branches (e.g. SLES 15 SP5+, SLES 16.x, factory, and future SLES releases), handling conflict resolution, commit message formatting (References:, Signed-off-by:, cherry pick notes), downstream changelog (libvirt.changes) updates, and meson/ninja build and syntax-check verification.
---

# Upstream Backporting Guide for SUSE Libvirt Branches

## Instructions

Your primary task is to backport upstream libvirt commits to downstream SUSE product branches in this libvirt git repository. The workflow proceeds through the following steps:

0. **Interview & Configuration**: Gather or confirm the upstream commit(s) to backport, the target downstream SUSE branch (e.g. `v9.0.0-sle15sp5`, `v10.0.0-sle15sp6`, `v11.0.0-sle15sp7`, `v11.4.0-sle16.0`, `v12.4.0-sle16.1`, or future releases), the reference identifier (e.g. `bsc#123456`, `jsc#PED-1234`, `CVE-xxxx-yyyy`), whether to work on a dedicated topic branch, and the proposed `libvirt.changes` summary.
1. **Target Branch Preparation**: Verify the target branch exists. Set up the working branch (preferably a topic branch derived from the target branch, e.g. `<target-branch>-<reference>`). Ensure the working tree is clean.
2. **Pre-flight & Prerequisite Evaluation**:
   - Check if the commit is already present in the target branch.
   - If the upstream commit has a `Fixes:` tag, verify whether the target branch actually contains the commit that introduced the bug. If not, notify the user and confirm whether backporting is still desired.
   - Check if the commit depends on missing prerequisite commits or newer APIs. Propose backporting prerequisites if needed.
3. **Cherry-Pick & Conflict Resolution**:
   - Apply the commit using `git cherry-pick -x <commit>`.
   - If conflicts arise, resolve them cleanly while adhering strictly to libvirt coding conventions and preserving upstream logic.
4. **Commit Message Formatting**:
   - Include the `References:` tag.
   - Preserve `(cherry picked from commit ...)` line.
   - Append backporter's `Signed-off-by:` line.
   - Document any conflict resolutions or adjustments under `Conflicts:` or in backport notes.
5. **Compilation & Syntax-Check**:
   - Compile the tree with `ninja -C build`. Fix any warnings or errors (libvirt builds with `-Werror`).
   - Run the syntax check suite with `meson test -C build --suite syntax-check`.
   - Run affected subsystem tests if applicable.
6. **Downstream Changelog Entry (`libvirt.changes`)**:
   - Determine the changelog entry summary using the multi-commit heuristics if backporting a series.
   - Add the changelog entry following SUSE packaging conventions using `osc vc`, `/usr/lib/build/vc`, or manual formatting.
   - Commit `libvirt.changes` as a dedicated packaging commit at the top of the topic branch.
7. **Patch File Generation (Optional)**:
   - If requested, generate standalone patch file(s) with `git format-patch` (excluding the changelog commit).
8. **Final Verification**:
   - Confirm commit format, changelog entry, git status, and clean test pass before concluding.

## Configurations & User Interview

At the start of the backport session, interview the user (or inspect the user's initial prompt) to determine the following key parameters:

1. **Upstream Commit(s)**:
   - The commit hash, range, or list of commit hashes to backport from upstream (e.g. `upstream-master` or release tags).
2. **Target SUSE Branch**:
   - The downstream product branch to backport to (e.g. `v9.0.0-sle15sp5`, `v10.0.0-sle15sp6`, `v11.0.0-sle15sp7`, `v11.4.0-sle16.0`, `v12.4.0-sle16.1`, `factory`, or a future SLES branch).
   - If the user does not specify a branch, list the available branches in the repo matching `*sle*` or `factory` and ask them to choose.
3. **Reference Text**:
   - The bug or task reference string, e.g.:
     - Bugzilla: `bsc#1234567`
     - Jira / Features: `jsc#PED-1234`
     - Security: `CVE-2026-xxxxx`
   - If not applicable or not provided, it can be left blank or `none`.
4. **Proposed Changelog Summary**:
   - A concise summary for `libvirt.changes`. Propose a default derived from the lead commit subject or ticket title and confirm with the user.
5. **Working Branch Strategy**:
   - Default recommendation: create a dedicated topic branch based on the target branch (e.g. `<target-branch>-<reference_tag>`, such as `v12.4.0-sle16.1-bsc123456`).
   - Alternatively, work directly on the target branch if explicitly preferred by the user.

If any of these items are missing or ambiguous, ask the user explicitly before making repository modifications.

## Downstream SUSE Branches

### Branch Naming Conventions
In this libvirt repository, downstream branches are maintained for various SUSE products. Each product branch is typically branched from an upstream libvirt release tag:

- `v9.0.0-sle15sp5` — SLES 15 SP5 (based on upstream v9.0.0)
- `v10.0.0-sle15sp6` — SLES 15 SP6 (based on upstream v10.0.0)
- `v11.0.0-sle15sp7` — SLES 15 SP7 (based on upstream v11.0.0)
- `v11.4.0-sle16.0` — SLES 16.0 (based on upstream v11.4.0)
- `v12.4.0-sle16.1` — SLES 16.1 (based on upstream v12.4.0)
- `factory` — openSUSE Tumbleweed / SUSE Factory

### Supporting Future SLES Releases
Future product branches will follow the same pattern:
`v<X>.<Y>.<Z>-sle<release>` (e.g. `v13.0.0-sle16.2`, `v13.4.0-sle16.2`, `v14.0.0-sle17.0`, etc.).

Do **NOT** hardcode a fixed list of product releases. Always inspect the repository to discover available branches:
```bash
git branch -a | grep -E 'sle|factory'
```

### Working Branch Setup
Before starting a cherry-pick:
1. Ensure the working tree is clean (`git status`). If untracked files or unstaged changes are present, do not overwrite or lose them.
2. Check if the target product branch exists locally. If it exists only on remote (e.g. `origin/<branch>`), track it:
   ```bash
   git checkout -b <branch> origin/<branch>
   ```
3. When using a topic branch:
   Create the topic branch branched off the target product branch:
   ```bash
   git checkout -b <target-branch>-<reference-slug> <target-branch>
   ```
   For example:
   ```bash
   git checkout -b v12.4.0-sle16.1-bsc1234567 v12.4.0-sle16.1
   ```

## Duplicate & `Fixes:` Tag Verification

### 1. Check for Duplicate Backports
Before cherry-picking, check whether the upstream commit (or its equivalent) is already present in the target branch:
```bash
# Check by commit hash recorded in cherry-pick trailers
git log --grep="cherry picked from commit <COMMIT_HASH>" <TARGET_BRANCH>

# Check by commit subject
git log --grep="<COMMIT_SUBJECT>" -n 5 <TARGET_BRANCH>
```
If the commit is already present, inform the user immediately and do not duplicate the backport.

### 2. Check for `Fixes:` Tag
When the upstream commit message contains a `Fixes:` tag (e.g. `Fixes: 34f2d0319d20... ("subject...")`), it indicates that the patch is fixing a regression or bug introduced by that specific commit (the "breaker" commit).

1. Extract the breaker commit hash from the `Fixes:` tag:
   ```bash
   git show -s --format=%B <UPSTREAM_COMMIT> | grep -i "^Fixes:"
   ```
2. Verify whether the breaker commit is included in the target branch:
   - Check if the breaker commit is in the target branch's git ancestry:
     ```bash
     git merge-base --is-ancestor <BREAKER_HASH> <TARGET_BRANCH> 2>/dev/null && echo "Included in base"
     ```
   - Check if the breaker commit was backported earlier via cherry-pick:
     ```bash
     git log --grep="cherry picked from commit <BREAKER_HASH>" <TARGET_BRANCH>
     ```
3. If the breaker commit is **NOT** present in the target branch:
   - The bug/vulnerability introduced by that breaker commit may not exist in the target product!
   - Alert the user:
     > "The target branch `<TARGET_BRANCH>` does not appear to contain the breaker commit `<BREAKER_HASH>` referenced by `Fixes:`. This backport may not be necessary. Do you still wish to proceed with this backport?"
   - Wait for user confirmation before proceeding.

## Prerequisite Commits & API Differences

### Evaluating Prerequisites
Because downstream branches are based on older upstream libvirt versions (e.g. `v9.0.0`, `v10.0.0`, `v11.0.0`), the codebase may lack intermediate refactorings, new data structures, helper functions, or XML schema definitions introduced between the base version and the target upstream commit.

1. Inspect the upstream commit diff:
   ```bash
   git show <UPSTREAM_COMMIT>
   ```
2. Check for symbols, functions, or macros used in the patch that may not exist in the target branch:
   - Run grep in the target tree for referenced functions or macros.
3. If dependencies are missing:
   - Identify the upstream commit(s) that introduced the necessary prerequisites (`git log -S<symbol>`, `git log -L...`).
   - Assess whether:
     - **Option A**: Backport the prerequisite commit(s) first in chronological order. This is preferred when the prerequisites are small, clean, or self-contained.
     - **Option B**: Adapt the target patch to use the existing downstream API (e.g. using older helper functions or structs).
4. Never make a unilateral decision on substantial prerequisite backports:
   - Present the options to the user with commit hashes and rationale, and confirm how to proceed.
   - If backporting prerequisites, cherry-pick and compile-test each prerequisite commit individually in sequence.

## Cherry-Picking & Conflict Resolution

### Cherry-Picking
To cherry-pick the upstream commit while automatically appending the cherry-pick origin trailer, always use:
```bash
git cherry-pick -x <UPSTREAM_COMMIT>
```

### Resolving Conflicts
If `git cherry-pick -x` encounters conflicts:
1. Identify the conflicted files:
   ```bash
   git status --short
   ```
2. Inspect the conflict diff:
   ```bash
   git diff
   ```
3. Resolve each conflict carefully:
   - **Preserve upstream logic**: Keep the upstream code as much as possible. Only adjust lines necessary to adapt to the downstream context.
   - **Adhere strictly to libvirt coding style**:
     - Variable declarations: In older libvirt releases, declare variables at the top of the function or block (C89 style), not inline in loops or after statements.
     - Error handling & cleanups: Use the established libvirt pattern with `goto cleanup` or `goto error` and a single cleanup exit point.
     - Memory handling: Prefer `g_autofree`, `g_autoptr`, `VIR_FREE()`, or appropriate free helpers depending on what the downstream branch uses.
     - Spacing: No space between function name and opening bracket (e.g. `func(arg)` not `func (arg)`).
     - No compiler warnings: The build uses `-Werror`. Do not introduce unused variables, uninitialized pointers, or signed/unsigned mismatches.
4. Stage resolved files:
   ```bash
   git add <resolved_files>
   ```
5. Document conflict resolution:
   - When completing the cherry-pick (`git cherry-pick --continue`), include a `Conflicts:` section or backport note in the commit message.

## Commit Message Formatting

Downstream commits in SUSE libvirt branches follow an established format. When cherry-picking, ensure the commit message contains all required sections and tags in the correct order.

### Standard Format Structure

```text
<original subject line>

<original commit body description>

References: <reference-id>

<original tags: Signed-off-by, Reviewed-by, Fixes, Closes, Reported-by, etc.>
(cherry picked from commit <full-upstream-commit-sha>)
Signed-off-by: <Committer Name> <committer-email>
[Conflicts:
    <file1>
    <file2>]
```

### Tag Rules

1. **Subject Line**:
   - Keep the original upstream subject line intact.
   - Do not add downstream prefixes unless explicitly instructed.
2. **References Tag**:
   - Format: `References: <reference>` (e.g. `References: bsc#1275863` or `References: jsc#PED-8780`).
   - If multiple references apply, separate with a comma or list them on subsequent `References:` lines.
   - Place this line after the commit body description, above the original `Signed-off-by` / `Reviewed-by` / `Reported-by` trailers.
3. **Cherry Pick Marker**:
   - `(cherry picked from commit <sha>)` is automatically generated by `git cherry-pick -x`.
   - Never remove this trailer.
4. **Committer Sign-off**:
   - Append `Signed-off-by: <Name> <Email>` of the user carrying out the backport.
   - Retrieve the user's identity from git configuration:
     ```bash
     NAME=$(git config user.name)
     EMAIL=$(git config user.email)
     echo "Signed-off-by: $NAME <$EMAIL>"
     ```
   - Can also be appended automatically via `git commit --amend -s`.
5. **Conflicts Note**:
   - If merge conflicts were resolved, list the affected files or describe key adaptations:
     ```text
     Conflicts:
         src/qemu/qemu_driver.c
     ```
   - Or if significant adaptations were made:
     ```text
     [ backport note: adjusted virCommandSetUmask caller for older libvirt API ]
     ```

## Build & Test Verification

After cherry-picking and formatting the commit, you must verify that the codebase compiles cleanly and passes all tests.

### 1. Compile with Ninja
Libvirt compiles with `-Werror`, meaning any compiler warning will fail the build:
```bash
ninja -C build
```

If the `build/` directory does not exist or requires reconfiguring:
```bash
meson setup build --prefix=/usr -Dsystem=true -Ddriver_libxl=disabled
ninja -C build
```
*(Note: `-Ddriver_libxl=disabled` is recommended if xen headers are not installed in the environment).*

If compilation fails:
- Diagnose the error (e.g. incompatible API, changed struct member, missing declaration).
- Fix the code adhering to libvirt conventions.
- Re-run `ninja -C build`.
- Amend the commit: `git commit -a --amend --no-edit`.

### 2. Syntax-Check
Libvirt includes an extensive syntax-check test suite enforcing code formatting, naming, and rules:
```bash
meson test -C build --suite syntax-check
```
All syntax-checks must pass (OK). If any check fails, fix the offending lines and re-run.

### 3. Subsystem Unit Tests
Run the relevant test cases for the subsystem touched by the patch:
- For general test suite:
  ```bash
  ninja -C build test
  ```
- For specific unit tests:
  ```bash
  VIR_TEST_DEBUG=1 ./build/tests/<testname>
  ```
  Examples:
  - QEMU XML / conf: `VIR_TEST_DEBUG=1 ./build/tests/qemuxmlconftest`
  - Domain XML: `VIR_TEST_DEBUG=1 ./build/tests/domainconftest`
  - CPU tests: `VIR_TEST_DEBUG=1 ./build/tests/cputest`
  - AppArmor helper: `VIR_TEST_DEBUG=1 ./build/tests/virt-aa-helper-test`

If test output data needs updating due to intentional XML changes:
```bash
VIR_TEST_REGENERATE_OUTPUT=1 ./build/tests/<testname>
```
Review any updated test files with `git diff tests/` before amending the commit.

## Downstream Changelog Management (libvirt.changes)

`libvirt.changes` is maintained directly in each downstream branch in this repository. When backporting a fix or feature, a corresponding entry must be added to `libvirt.changes`.

### 1. Changelog Entry Conventions
Entries follow standard openSUSE/SUSE packaging conventions:
- **Header**:
  ```text
  -------------------------------------------------------------------
  <Date in UTC> - <Committer Name> <committer-email>
  ```
  Generated as: `date -u +"%a %b %e %H:%M:%S UTC %Y"` followed by ` - ` and the committer name/email.
- **Body**:
  - Each entry begins with a bullet `- `.
  - If a CVE applies: `- CVE-YYYY-NNNNN: <summary>` or `- CVE-YYYY-NNNNN: <subsystem>: <summary>`.
  - Otherwise: `- <summary>`.
  - Indent references by 2 spaces directly under the bullet:
    ```text
    - CVE-2026-77158: qemu: agent: clear stale pointer in qemuAgentGetDisks
      bsc#1297675
    ```
    or for Jira / feature backports:
    ```text
    - Add support for 'preserve-running' option for the on_crash action
      bsc#1296876
    ```
  - Wrap long lines at ~70–76 columns, indenting wrapped lines by 2 spaces.

### 2. Multi-Commit Series Heuristics
When more than one commit is backported to fix a bug or satisfy a feature/Jira request (e.g. prerequisite refactorings plus the primary fix), do not create separate changelog entries for each intermediate refactoring. Instead, determine `<summary>` using one of the following heuristics:

- **Strategy 1: "Lead / Punchline" Commit Selection (Default)**:
  Identify the primary fix commit in the series (typically the last commit carrying the `CVE-`, `Fixes:`, `Closes:`, or `Resolves:` tag). Use its subject as the single changelog bullet, omitting purely internal preparatory commits.
- **Strategy 2: Ticket Summary Fallback**:
  If the upstream commit subject lines are overly granular or internal, use the Bugzilla bug title (from `bug_info.summary`) or the Jira feature summary as the `<summary>`.
- **Strategy 3: Multi-Bullet Listing**:
  If the series delivers multiple distinct, user-visible changes (e.g. a code capability plus a packaging adjustment), list separate `- ` bullets under the same header:
  ```text
  - qemu: Add support for 'preserve-running' on guest panic
  - spec: Adjust guest shutdown timeout configuration
    bsc#1296876
  ```

Always present the proposed `<summary>` to the user during the initial plan/interview for confirmation before creating the commit.

### 3. Dedicated Packaging Commit Strategy
To keep upstream cherry-picked code commits completely clean, do not amend `libvirt.changes` into cherry-picked code commits:
1. Apply and verify all upstream code cherry-picks first.
2. Use `osc vc` or `/usr/lib/build/vc` (or manual editing) to add the entry:
   ```bash
   osc vc -m "<summary>
     <reference>" libvirt.changes
   ```
   *(Or `/usr/lib/build/vc -m "..." libvirt.changes`)*.
3. Commit `libvirt.changes` as a dedicated packaging commit at the top of the topic branch:
   ```bash
   NAME=$(git config user.name)
   EMAIL=$(git config user.email)
   git add libvirt.changes
   git commit -m "[openSUSE][RPM] Update changelog for <reference>

   Signed-off-by: $NAME <$EMAIL>"
   ```

**Advantages of this strategy**:
- Keeps upstream cherry-picked commits pure, allowing clean cherry-picking between downstream branches without changelog conflicts.
- Prevents packaging metadata from leaking into exported patch files.
- Accurately groups multi-commit series under a single changelog update.

## Patch File Generation (Optional)

In some packaging or bug tracking workflows, standalone patch files are required in addition to git commits.

If patch files are requested:
1. Generate the patch using `git format-patch` for the cherry-picked code commit(s) only (**exclude the changelog commit**):
   ```bash
   # If there is a single cherry-picked commit and one changelog commit on the topic branch:
   git format-patch -1 HEAD^ -o .
   ```
2. For multiple backported code commits on the topic branch:
   ```bash
   git format-patch <TARGET_BRANCH>..HEAD^ -o .
   ```
3. If a specific patch file name is desired (e.g. `<subject-slug>.patch`):
   ```bash
   git format-patch -1 HEAD^ --stdout > <desired_filename>.patch
   ```

Verify that the generated patch preserves all trailers (`References:`, `(cherry picked from commit ...)`, `Signed-off-by:`) and does not contain `libvirt.changes` diffs.

## Final Verification & Checklist

Before concluding the backport session, perform the following final checks:

- [ ] **Clean git status**: Working directory has no unexpected uncommitted changes or debris (`git status`).
- [ ] **Commit message accuracy**:
  - Original subject line preserved on code cherry-pick(s).
  - `References: <reference>` included.
  - `(cherry picked from commit <sha>)` present.
  - `Signed-off-by: <Committer>` present.
  - Conflict resolution noted if applicable.
- [ ] **Downstream changelog updated**:
  - Entry added to `libvirt.changes` following SUSE formatting rules.
  - Dedicated packaging commit `[openSUSE][RPM] Update changelog for <reference>` created at the tip of the topic branch.
- [ ] **Clean build**: `ninja -C build` succeeds with zero errors and zero warnings.
- [ ] **Syntax-check passed**: `meson test -C build --suite syntax-check` passes 100%.
- [ ] **Tests passed**: Relevant subsystem tests execute cleanly.

Display the final commit details to the user:
```bash
git log -1 --stat
```
Report a concise summary of the branch name, commit hash, and verification status.
