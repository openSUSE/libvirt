# SUSE Maintenance Skills for Libvirt

This directory contains AI agent skills (for Gemini CLI, Claude Code, and compatible agents) designed to streamline SUSE and openSUSE downstream maintenance for libvirt.

---

## Available Skills

### 1. `upstream-backport`
- **Location**: `suse-skills/upstream-backport/`
- **Purpose**: Cherry-picks upstream libvirt commits to downstream SUSE product branches (`v9.0.0-sle15sp5`, `v10.0.0-sle15sp6`, `v11.0.0-sle15sp7`, `v11.4.0-sle16.0`, `v12.4.0-sle16.1`, `factory`, and future SLES releases).
- **Features**:
  - Checks if the upstream commit contains a `Fixes:` tag and verifies whether the breaker commit is present in the target branch.
  - Automatically avoids duplicate cherry-picks.
  - Resolves merge conflicts adhering to libvirt coding style.
  - Formats commit messages with SUSE tags (`References:`, `(cherry picked from commit ...)`, `Signed-off-by:`).
  - Updates downstream `libvirt.changes` following SUSE formatting conventions, multi-commit series heuristics, and creates a dedicated packaging commit.
  - Verifies builds with `ninja -C build` and `meson test -C build --suite syntax-check`.

### 2. `upstream-factory-rebase`
- **Location**: `suse-skills/upstream-factory-rebase/`
- **Purpose**: Modernizes openSUSE Tumbleweed / Factory release packaging by synchronizing upstream master, rebasing the `factory` branch onto new upstream release tags, and reconciling changes from upstream `libvirt.spec.in` into downstream `libvirt.spec` and `libvirt.changes`.
- **Features**:
  - Detects current version on `factory` and newest upstream release tag.
  - Fast-forwards `upstream-master` and rebases `factory` onto the new release tag.
  - Analyzes `git diff <old-tag> <new-tag> -- libvirt.spec.in meson_options.txt`.
  - Reconciles version bumps, meson flags, new daemons, logrotate moves, and dependencies while preserving openSUSE customizations.
  - Adds a new release update entry to `libvirt.changes` with CVE lists and upstream news links.
  - Validates `libvirt.spec` with `rpmspec -P` and syntax-check before committing.

### 3. `upstream-fixes-audit`
- **Location**: `suse-skills/upstream-fixes-audit/`
- **Purpose**: Scans upstream commits for bug fixes (`Fixes:`, `Resolves:`, `Closes:`, CVEs), evaluates whether the underlying bug affects downstream SUSE product branches, outputs a triage matrix, and prompts for confirmation before optionally dispatching `upstream-backport`.
- **Features**:
  - **Read-only and analytical by default**: Never modifies branches or applies patches without explicit user confirmation.
  - **Intelligent breaker evaluation**: Checks whether the commit that introduced a bug (`Fixes: <hash>`) is actually present in downstream branches (via git ancestry or cherry-pick).
  - **Triage matrix**: Produces a structured Markdown table detailing which products need a backport vs. which are unaffected.
  - **Safe hand-off**: Explicitly allows the user to terminate the audit with zero repository modifications, or dispatch `upstream-backport` for selected commits.

### 4. `upstream-bug-backport`
- **Location**: `suse-skills/upstream-bug-backport/`
- **Purpose**: Bridges Bugzilla issue tracking with git maintenance by reading SUSE Bugzilla tickets via the **bugwarden** MCP server, discovering referenced upstream fix commits (including following upstream GitLab issue/MR links), and coordinating with `upstream-backport` to backport the fix to a target SUSE branch and update `libvirt.changes`.
- **Features**:
  - **Bugwarden integration**: Safely inspects bug summary, status, and comments using the read-only bugwarden MCP server.
  - **Upstream commit resolution**: Extracts direct git hashes or follows upstream GitLab issue (`libvirt/-/issues/<id>`, `work_items/<id>`) and MR references to find fixing commits.
  - **Plan confirmation**: Shows bug details, identified commits, and proposed `libvirt.changes` entry for user approval before modifying the repository.
  - **Automated orchestration**: Delegates the cherry-pick, conflict resolution, `References:` trailer formatting, `libvirt.changes` changelog update, and build verification to `upstream-backport`.

---

## `upstream-bug-backport` in Practice

### Trigger Examples
You can invoke the bug backport orchestrator with prompts such as:
- *"Backport bug 1294012 to v12.4.0-sle16.1"*
- *"Check bsc#1295718 and backport the fix to v10.0.0-sle15sp6"*
- *"Look at bug 1234567, find the upstream commit in the comments, and backport it to sle16.1"*
- *"Backport the fix for bsc#1234567 to factory"*

### Practical Workflows

#### Example 1: Direct Commit Mentioned in Bugzilla
1. **Trigger**: You ask the agent: *"Backport bug 1294012 to v12.4.0-sle16.1"*.
2. **Bugzilla Query**: The agent queries `bugwarden` MCP tools (`bug_info` and `bug_comments`) for bug 1294012.
3. **Commit Discovery**: It scans the comments and finds:
   > *"Fixed upstream by commit e9ab469d0b9ca9c6e9b90a886566bac8e1cfdd6e"*
4. **Plan Presentation**: The agent verifies the commit exists locally on `upstream-master` and presents:
   ```markdown
   ### Backport Plan
   - **Bug**: `bsc#1294012`: remote: install tmpfiles rule to clean autostart sentinels on boot
   - **Upstream Commit**: `e9ab469d0b9c` (remote: install tmpfiles rule to clean autostart sentinels on boot)
   - **Target Branch**: `v12.4.0-sle16.1`
   - **Topic Branch**: `v12.4.0-sle16.1-bsc1294012`
   - **Proposed Changelog Entry**:
     - Install tmpfiles rule to clean autostart sentinels on boot
       bsc#1294012
   ```
5. **Execution**: Upon your confirmation, the agent creates the topic branch, runs `git cherry-pick -x`, formats `References: bsc#1294012`, updates `libvirt.changes` via `osc vc`, commits the changelog update, and verifies the build with `ninja -C build && meson test -C build --suite syntax-check`.

#### Example 2: GitLab Issue Referenced in Bugzilla
1. **Trigger**: You ask the agent: *"Backport bsc#1295718 to v10.0.0-sle15sp6"*.
2. **Bugzilla Query**: The agent queries bug 1295718 and discovers a comment referencing an upstream issue:
   > *"Tracking upstream in https://gitlab.com/libvirt/libvirt/-/work_items/962"*
3. **Issue Resolution**: The agent searches local git log for `work_items/962` or `issues/962` (and falls back to GitLab API if needed), resolving it to upstream commit `b1a1fd02aca1c22ad66fd64601c7a331b1703e1f` (*"src: fix permissions on dnsmasq hosts files"*).
4. **Execution**: The agent dispatches `upstream-backport` to cherry-pick `b1a1fd02aca1` to a new topic branch `v10.0.0-sle15sp6-bsc1295718`, updates `libvirt.changes`, creates the packaging commit, and verifies the build cleanly.

---

## `upstream-fixes-audit` in Practice

### Trigger Examples
You can invoke the audit skill using prompts such as:
- *"Audit upstream commits between v12.9.0 and v12.10.0 for fixes that affect maintained SLES releases."*
- *"Check if any recent fixes on upstream-master are relevant to v11.0.0-sle15sp7 or v10.0.0-sle15sp6."*
- *"Find all 'Fixes:', 'Resolves:', or 'Closes:' commits in the last month and tell me which SUSE branches need them."*
- *"Run a fixes audit on upstream-master and generate a triage report."*

### Practical Workflow
1. **Periodic Triage**:
   You prompt the agent to audit upstream fixes across maintained SLES branches.
2. **Automated Discovery**:
   The agent inspects git logs in the specified range, extracts `Fixes:`, `Resolves:`, `Closes:`, and CVE references, and runs `git merge-base` against each product branch to determine if the breaker commit exists downstream.
3. **Review Report**:
   The agent outputs a triage matrix:
   ```markdown
   | Upstream Commit | Summary | Tags | Product Branch | Status |
   | `a1b2c3d4e5` | `qemu: fix snapshot leak` | `Fixes: 789abc` | `v10.0.0-sle15sp6` | Needs Backport |
   | `a1b2c3d4e5` | `qemu: fix snapshot leak` | `Fixes: 789abc` | `v11.0.0-sle15sp7` | Needs Backport |
   | `1234567890` | `ch: fix shutdown crash`  | `Fixes: def123` | `v10.0.0-sle15sp6` | Not Applicable |
   ```
4. **User Choice**:
   The agent asks whether you want to terminate or backport:
   - **Option A (Terminate)**: You reply *"Thanks, terminate the audit"*. The agent exits with zero repository changes.
   - **Option B (Backport)**: You reply *"Backport commit `a1b2c3d4e5` to `v10.0.0-sle15sp6` for `bsc#1234567`"*.
5. **Execution**:
   The agent dispatches `upstream-backport` to create the topic branch, cherry-pick the commit, resolve any conflicts, and verify with `ninja -C build`.

---

## How to Link & Use

### In Gemini CLI
To link skills into your current workspace:
```bash
gemini skills link ./suse-skills/upstream-backport --scope workspace
gemini skills link ./suse-skills/upstream-factory-rebase --scope workspace
gemini skills link ./suse-skills/upstream-fixes-audit --scope workspace
gemini skills link ./suse-skills/upstream-bug-backport --scope workspace
```

### In Claude Code
Add the skill paths to your workspace configuration or link them into `.claude/skills/`.
