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
  - Verifies builds with `ninja -C build` and `meson test -C build --suite syntax-check`.

### 2. `upstream-factory-rebase`
- **Location**: `suse-skills/upstream-factory-rebase/`
- **Purpose**: Modernizes openSUSE Tumbleweed / Factory release packaging by synchronizing upstream master, rebasing the `factory` branch onto new upstream release tags, and reconciling changes from upstream `libvirt.spec.in` into downstream `libvirt.spec`.
- **Features**:
  - Detects current version on `factory` and newest upstream release tag.
  - Fast-forwards `upstream-master` and rebases `factory` onto the new release tag.
  - Analyzes `git diff <old-tag> <new-tag> -- libvirt.spec.in meson_options.txt`.
  - Reconciles version bumps, meson flags, new daemons, logrotate moves, and dependencies while preserving openSUSE customizations.
  - Validates `libvirt.spec` with `rpmspec -P` and syntax-check before committing.

### 3. `upstream-fixes-audit`
- **Location**: `suse-skills/upstream-fixes-audit/`
- **Purpose**: Scans upstream commits for bug fixes (`Fixes:`, `Resolves:`, `Closes:`, CVEs), evaluates whether the underlying bug affects downstream SUSE product branches, outputs a triage matrix, and prompts for confirmation before optionally dispatching `upstream-backport`.
- **Features**:
  - **Read-only and analytical by default**: Never modifies branches or applies patches without explicit user confirmation.
  - **Intelligent breaker evaluation**: Checks whether the commit that introduced a bug (`Fixes: <hash>`) is actually present in downstream branches (via git ancestry or cherry-pick).
  - **Triage matrix**: Produces a structured Markdown table detailing which products need a backport vs. which are unaffected.
  - **Safe hand-off**: Explicitly allows the user to terminate the audit with zero repository modifications, or dispatch `upstream-backport` for selected commits.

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
```

### In Claude Code
Add the skill paths to your workspace configuration or link them into `.claude/skills/`.
