# SUSE Maintenance Skills for Libvirt

This directory contains AI agent skills (for Gemini CLI, Claude Code, and compatible agents) designed to streamline SUSE and openSUSE downstream maintenance for libvirt.

## Available Skills

1. **`upstream-backport`**:
   - Location: `suse-skills/upstream-backport/`
   - Purpose: Cherry-picks upstream libvirt commits to downstream SUSE product branches (`v9.0.0-sle15sp5`, `v10.0.0-sle15sp6`, `v11.0.0-sle15sp7`, `v11.4.0-sle16.0`, `v12.4.0-sle16.1`, `factory`, and future SLES releases).
   - Features: Checks for `Fixes:` breaker commits, resolves merge conflicts according to libvirt style, enforces SUSE commit trailer formats (`References:`, `(cherry picked from...)`, `Signed-off-by:`), and verifies builds with `ninja -C build` and `meson test -C build --suite syntax-check`.

2. **`upstream-factory-rebase`**:
   - Location: `suse-skills/upstream-factory-rebase/`
   - Purpose: Modernizes openSUSE Tumbleweed / Factory release packaging by synchronizing upstream master, rebasing the `factory` branch onto new upstream release tags, and reconciling changes from upstream `libvirt.spec.in` into downstream `libvirt.spec`.

## How to Link & Use

### In Gemini CLI
To link a skill into your current workspace:
```bash
gemini skills link ./suse-skills/upstream-backport --scope workspace
gemini skills link ./suse-skills/upstream-factory-rebase --scope workspace
```

### In Claude Code
Add the skill paths to your workspace configuration or link them into `.claude/skills/`.
