---
name: upstream-factory-rebase
description: Rebase downstream openSUSE Factory branch onto a new upstream libvirt release tag, synchronize upstream-master, reconcile libvirt.spec against upstream libvirt.spec.in changes, validate with rpmspec/syntax-check, and create release update commits.
---

# Upstream Factory Rebase & Release Packaging Guide

## Overview

This skill guides the process of updating the downstream openSUSE Tumbleweed `factory` branch when a new upstream libvirt release is published.

In this repository:
- Upstream releases are tagged as `v<X>.<Y>.<Z>` (e.g. `v12.8.0`, `v12.9.0`, `v12.10.0`).
- The downstream `factory` branch maintains openSUSE-specific packaging, downstream patches, and `libvirt.spec` rebased on top of upstream releases.
- Upstream maintains `libvirt.spec.in` (which meson configures into `libvirt.spec`). Downstream openSUSE maintains `libvirt.spec` directly, adding SUSE-specific macros, packaging rules, and customizations.

The rebase process synchronizes upstream tags, replays downstream commits onto the new release tag, ports changes from upstream's `libvirt.spec.in` into downstream `libvirt.spec`, validates the spec file, and creates the release update commit.

---

## Step 1: Release Identification & Version Detection

1. **Detect Current Version**:
   Inspect the current version in `libvirt.spec` on `factory`:
   ```bash
   grep -E '^Version:' libvirt.spec
   ```
   Note this as `OLD_VERSION` (e.g. `12.9.0`) and the corresponding tag `OLD_TAG` (e.g. `v12.9.0`).

2. **Determine Target Release**:
   - If the user specifies the target version (e.g. "update to 12.10.0"), use that version.
   - Otherwise, check upstream release tags to detect the newest release:
     ```bash
     git tag -l 'v*.*.0' --sort=-v:refname | head -n 5
     ```
   Note the target as `NEW_VERSION` (e.g. `12.10.0`) and `NEW_TAG` (e.g. `v12.10.0`).

3. **Confirm with User**:
   Confirm the transition (e.g. `v12.9.0` -> `v12.10.0`) before making repository modifications.

---

## Step 2: Synchronize Upstream Master & Tags

Ensure the local repository has the latest upstream commits and tags:

1. Switch to `upstream-master`:
   ```bash
   git switch upstream-master
   ```
2. Fetch updates from `origin`:
   ```bash
   git fetch origin --tags
   ```
3. Update `upstream-master`:
   ```bash
   git merge --ff-only origin/upstream-master
   ```
4. Verify that `NEW_TAG` exists:
   ```bash
   git rev-parse --verify refs/tags/<NEW_TAG>
   ```

---

## Step 3: Rebase Factory Branch onto New Upstream Tag

1. Switch to `factory`:
   ```bash
   git switch factory
   ```
2. Verify the working directory is clean:
   ```bash
   git status --short
   ```
   If any untracked or modified files exist, alert the user before proceeding.

3. Start the rebase:
   ```bash
   git rebase <NEW_TAG> factory
   ```

4. **Handling Rebase Scenarios**:
   - **Clean Rebase**: All downstream commits replay without conflict. Proceed to Step 4.
   - **Downstream Patch Accepted Upstream**:
     If git reports that a commit is empty or was already applied upstream:
     ```bash
     git rebase --skip
     ```
   - **Merge Conflicts**:
     If conflicts occur:
     1. Inspect `git status` and `git diff` to view conflict markers.
     2. Resolve conflicts while preserving openSUSE customizations and adapting to upstream API changes.
     3. Stage resolved files: `git add <resolved-files>`.
     4. Continue rebase: `git rebase --continue`.
     *(Never abort the rebase unless irrecoverable and explicitly confirmed by the user).*

---

## Step 4: Reconcile `libvirt.spec` with Upstream `libvirt.spec.in`

This is the key step: reconcile all upstream packaging changes between the old release and new release into downstream `libvirt.spec`.

1. **Generate the Upstream Diff**:
   ```bash
   git diff <OLD_TAG> <NEW_TAG> -- libvirt.spec.in
   ```

2. **Systematically Analyze and Port Each Change**:
   Review each section of the diff and apply corresponding adjustments to `libvirt.spec`:

   - **Version & Release**:
     Update version to `NEW_VERSION` and reset release:
     ```spec
     Version:        <NEW_VERSION>
     Release:        0
     ```

   - **Meson Configure Arguments**:
     Check changes in `-D...` build options (under `%meson`):
     - Newly added meson options (e.g. new drivers, storage backends, or features).
     - Renamed or removed options (e.g. `-Ddriver_secrets` -> `-Ddriver_secret`).
     - Port relevant enabled/disabled flags into downstream `libvirt.spec`.

   - **Daemons, Units, & Logrotate**:
     - Check if upstream added, renamed, or moved modular daemons or socket units (`virt<subsystem>d.service`, `virt<subsystem>d.socket`).
     - Check logrotate rules. In openSUSE, if logrotate files are relocated in `%install`:
       ```spec
       mv %{buildroot}/%{_sysconfdir}/logrotate.d/<daemon> %{buildroot}/%{logrotate_dir}
       ```
       Ensure any new daemon logrotate files are included in both the `%install` relocation and the `%files` section:
       ```spec
       %{logrotate_prefix} %{logrotate_dir}/<daemon>
       ```

   - **Dependencies (BuildRequires, Requires, Recommends, Obsoletes)**:
     - Port newly required library dependencies or minimal version bumps.
     - Add any new subpackage requirements or recommendations.

   - **File Lists (`%files`)**:
     - Add newly installed binaries, documentation, manpages, Augeas lenses, or systemd units to their corresponding subpackage `%files` list.
     - Remove obsolete file paths.

   - **Preserve SUSE-Specific Customizations**:
     **DO NOT** clobber openSUSE/SUSE conditionals:
     - `%if 0%{?suse_version}` checks.
     - `%prefer_nftables` and firewall backend configurations.
     - openSUSE driver settings (e.g. ESX driver status, nwfilter policies).
     - AppArmor configuration (`with_apparmor`).
     - Python 3 dependency fixes for SUSE build systems.

---

## Step 5: Validation & Quality Checks

Before committing, validate the updated `libvirt.spec`:

1. **RPM Spec Parsing**:
   Verify that `libvirt.spec` parses without macro expansion errors or syntax issues:
   ```bash
   rpmspec -P libvirt.spec > /dev/null
   ```
   If errors occur, fix unbalanced `%if`/`%endif` blocks or undefined macros.

2. **Spec Indentation & Syntax Check**:
   If the build tree is configured, run the syntax-check suite:
   ```bash
   meson test -C build --suite syntax-check
   ```
   Specifically ensure `spec_indentation` and related checks pass cleanly.

3. **Inspect the Final Diff**:
   Review the exact diff of `libvirt.spec`:
   ```bash
   git diff libvirt.spec
   ```
   Verify that all intended upstream updates are present and no accidental changes were introduced.

---

## Step 6: Create the Release Update Commit

1. Stage `libvirt.spec`:
   ```bash
   git add libvirt.spec
   ```

2. Retrieve user identity:
   ```bash
   NAME=$(git config user.name)
   EMAIL=$(git config user.email)
   ```

3. Commit following the established openSUSE convention:
   ```bash
   git commit -m "[openSUSE][RPM] Update to libvirt <NEW_VERSION>

   Signed-off-by: $NAME <$EMAIL>"
   ```

---

## Step 7: Final Summary & Hand-off

1. Display the commit details:
   ```bash
   git log -1 --stat
   ```
2. Display the recent history on `factory`:
   ```bash
   git log -n 5 --oneline
   ```
3. Provide a concise bulleted summary of:
   - Rebase status on `<NEW_TAG>`.
   - All spec adjustments ported from upstream `libvirt.spec.in`.
   - RPM spec parse and syntax-check results.
4. Remind the user that changes are committed locally on `factory` and ready for review or testing (`osc build`) before pushing:
   ```bash
   git push origin factory
   ```
