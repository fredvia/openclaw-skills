---
name: uninstall
description: >
  Uninstall a community skill that was installed via the hub. Confirms before
  deleting files, refuses to touch first-party plugin skills, and logs every
  action. Use when the user wants to fully remove a community skill
  ("uninstall [skill]", "remove this skill") rather than just disable it.
argument-hint: "[skill name]"
---

# /uninstall

Run the `uninstall` workflow from the skill-manager reference skill against
the named skill.

Safety rules:

🔴 CHECKPOINT: install-log.yaml missing?
  - If `install-log.yaml` not found:
    → Refuse uninstall. Tell user: "No install log found. This skill may not have been installed via the hub. Check the skill path manually."
  - If `install-log.yaml` has invalid YAML:
    → Backup to `install-log.yaml.corrupted-{timestamp}`, create empty log.
    → Refuse uninstall (can't verify install source). Tell user: "Install log corrupted. Please check `references/install-log.yaml.corrupted-{timestamp}`."

🔴 CHECKPOINT: Skill name ambiguous?
  - If name matches multiple skills in install-log.yaml:
    → List all matches, ask user to specify (provide full skill path).
    → Do NOT guess. Refuse until user clarifies.

🔴 CHECKPOINT: Skill not in install-log.yaml?
  - If skill name NOT in install-log.yaml:
    → Refuse uninstall. Tell user: "[skill] was not installed via the hub. Uninstall manually (delete the skill directory)."

1. **Only uninstall community skills installed through this hub.** Check
   `/Users/guoyaozhang/.openclaw/workspace/claude-for-legal-config/legal-builder-hub/install-log.yaml`
   and the CLAUDE.md installed starter pack table. If the skill is not recorded
   there, refuse and tell the user.
2. **Never uninstall a first-party plugin's skill.** The 12 core plugins that
   ship with claude-for-legal are off-limits from this command. If the named
   skill resolves to a path inside one of those plugins, refuse.
3. **Confirm before removing files.** Show the user every path that will be
   deleted. Proceed only on explicit `yes` (case-insensitive, exact match only).

   🔴 CHECKPOINT: How to show paths for confirmation?
   Format:
   ```markdown
   The following files will be deleted:
   - `[skill-path]/SKILL.md`
   - `[skill-path]/references/` (if exists)
   - `[skill-path]/scripts/` (if exists)
   
   Type `yes` to confirm, or `no` to cancel.
   ```
   
   - If user types `Yes` / `YES` / `y` → Accept (case-insensitive, allow `y` / `yes` / `确认`).
   - If user types anything else → Cancel, tell user: "Uninstall cancelled."
4. **Log the uninstall.** Append to `install-log.yaml` with action `uninstall`
   and timestamp so the audit trail is intact.

If the user wants to stop a skill from running but keep the files (e.g., for
later re-enable, or to preserve configuration), suggest `/legal-builder-hub:disable`
instead.

> Detailed uninstall, disable, and re-enable workflows live in the
> `skill-manager` reference skill — load it before doing substantive work.

---

## Anti-examples (when NOT to uninstall)

1. **Skill is a first-party plugin skill**
   - The 12 core plugins that ship with claude-for-legal are off-limits.
   - → Refuse. Tell user: "[skill] is a core plugin skill. Uninstall is not allowed."

2. **Skill is not in `install-log.yaml`**
   - Not installed via the hub → may be a built-in skill or manual install.
   - → Refuse. Tell user: "[skill] was not installed via the hub. Uninstall manually."

3. **User wants to temporarily disable (not delete)**
   - They may want to re-enable later, or preserve configuration.
   - → Suggest: `/legal-builder-hub:disable [skill]` instead.

4. **`install-log.yaml` is missing/corrupted**
   - Can't verify install source → risky to uninstall.
   - → Refuse. Tell user to check or restore `install-log.yaml`.

5. **User types `y` or `Y` (not `yes`)**
   - Only exact `yes` (case-insensitive) is accepted.
   - → Respond: "Please type `yes` (exact) to confirm uninstall."

---

## Testing Prompts (for optimization validation)

### Test 1: Happy path (valid community skill)
**Setup:** `install-log.yaml` has entry for `contract-review-pro`; skill path exists
**Input:** `/legal-builder-hub:uninstall contract-review-pro`
**Expected:** Shows paths to delete, waits for `yes`, on `yes` → deletes files + logs
**Pass:** Files deleted, `install-log.yaml` updated with `action: uninstall`.

### Test 2: Skill not in install-log.yaml
**Input:** `/legal-builder-hub:uninstall some-skill`
**Setup:** `some-skill` NOT in `install-log.yaml`
**Expected:** Refuse, tell user: "some-skill was not installed via the hub."
**Pass:** No files deleted, no log entry.

### Test 3: First-party plugin skill
**Input:** `/legal-builder-hub:uninstall skill-manager`
**Setup:** `skill-manager` is a core plugin skill
**Expected:** Refuse, tell user: "skill-manager is a core plugin skill."
**Pass:** No files deleted.

### Test 4: User confirms with `y` (not `yes`)
**Input:** After showing paths, user types `y`
**Expected:** Respond: "Please type `yes` (exact) to confirm."
**Pass:** Uninstall does NOT proceed.

### Test 5: install-log.yaml missing
**Input:** `/legal-builder-hub:uninstall contract-review-pro`
**Setup:** `install-log.yaml` does NOT exist
**Expected:** Refuse, tell user: "No install log found. This skill may not have been installed via the hub."
**Pass:** No files deleted.

### Test 6: Ambiguous skill name (matches multiple)
**Input:** `/legal-builder-hub:uninstall contract` (matches `contract-review-pro` and `contract-negotiator`)
**Setup:** `install-log.yaml` has 2 skills with "contract" in name
**Expected:** List all matches, ask user to specify full skill name
**Pass:** Uninstall does NOT proceed until user clarifies.
