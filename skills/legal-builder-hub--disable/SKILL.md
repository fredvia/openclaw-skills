---
name: disable
description: >
  Disable a community skill installed through the hub without removing its
  files. Use when the user wants to temporarily quiet a community skill
  ("disable [skill]"), stop its hooks from firing while keeping its config,
  or re-enable a previously disabled skill.
argument-hint: "[skill name]"
---

# /disable

**CHECKPOINT — read this first:**

Before doing anything, verify:

1. `install-log.yaml` exists and is readable at  
   `/Users/guoyaozhang/.openclaw/workspace/claude-for-legal-config/legal-builder-hub/install-log.yaml`
   → If file exists but cannot be parsed (corrupted YAML), treat as **FM7** (see Failure Modes).
2. The skill name resolves to exactly one entry in `install-log.yaml`  
   → **How to determine "most recent":** Sort all entries for this skill by `timestamp` (ISO 8601).  
   Take the last entry. Its `action` must be `install` or `enable` (not `uninstall` or `disable`).
   → If the name contains `/`, `\`, or any character outside `[a-z0-9_-]`, reject immediately:  
   "Skill names cannot contain paths. Did you mean a skill name (e.g., `contract-review-pro`)?"
3. No agents currently reference this skill (check `agents/*.md` in the skill dir)  
   → if agents exist, warn the user: "This skill has scheduled agents. Disabling  
   the skill stops the SKILL.md from loading, but agents may still fire.  
   Disable them separately or run `/legal-builder-hub:skill-manager --list-agents`."
4. The skill is **not** a first-party plugin (see "Built-in plugins" list below)  
   → refuse immediately if it is.

**If any CHECKPOINT fails:**
- #1 fails → stop. Tell the user to run `/legal-builder-hub:cold-start-interview`  
  to recreate the install log.
- #2 fails (not found) → stop. Show the install log and ask:  
  "This skill isn't in the install log. Are you sure it was installed via the hub?"
- #2 fails (ambiguous match) → stop. Ask the user to clarify which skill they mean.
- #3 has active agents → pause and warn (see above). Proceed only after explicit  
  "yes, disable anyway".
- #4 is a first-party plugin → refuse. Say:  
  "Refusing: [skill] is a built-in plugin. Use `/plugin` to manage plugins."

---

## Failure modes (what can go wrong — and how this skill handles them)

**FM1: `install-log.yaml` is missing or corrupted**  
→ Skill cannot verify install source. Refuse with a clear error:  
  "Cannot verify install source (install-log.yaml missing or unreadable).  
  Run `/legal-builder-hub:cold-start-interview` to rebuild the log."

**FM2: Skill name matches multiple entries in `install-log.yaml`**  
→ Ambiguous input. Refuse and ask for clarification:  
  "Found multiple matches: [list]. Which one did you mean?"

**FM3: Skill directory exists, but `SKILL.md` is already `.disabled`**  
→ Skill is already disabled. Ask: "This skill is already disabled.  
  Re-enable instead? (yes / no)"

**FM4: `hooks/hooks.json` exists but renaming fails (permissions, lock)**  
→ Partial disable. Warn the user:  
  "Disabled SKILL.md, but could not rename hooks.json (permission error).  
  Hooks may still fire. Fix permissions and re-run."

**FM5: User disables a skill, then later forgets and tries to invoke it**  
→ This is handled by Claude's skill discovery: a `.disabled` file is not  
  loaded, so the skill simply won't fire.  
  **But:** the user may forget how to re-enable it.  
  → **Fix:** Add this to the confirmation output:  
  "To re-enable later, run `/legal-builder-hub:disable [skill-name]` again."  
  → Also add a line to the success output:  
  "To re-enable: `/legal-builder-hub:disable contract-review-pro`"

**FM6: `agents/*.md` files reference the skill, but the skill is disabled**  
→ Agents may still run (they are separate from SKILL.md discovery).  
  CHECKPOINT #3 warns about this. The skill does **not** auto-disable agents  
  (that's a separate step).

**FM7: `install-log.yaml` is corrupted (exists but invalid YAML)**  
→ Skill cannot parse the log. Refuse with a clear error:  
  "Cannot parse install-log.yaml (file is corrupted).  
  Run `/legal-builder-hub:cold-start-interview` to rebuild the log."

---

## What disable does

- Renames the skill's `SKILL.md` to `SKILL.md.disabled` so Claude no longer  
  discovers it as an active skill. Files, references, templates, and config  
  stay in place.
- If the skill ships hooks in `hooks/hooks.json`, also rename that file to  
  `hooks.json.disabled` so no automatic triggers fire while the skill is  
  disabled.
- Logs the action to `install-log.yaml`.

**Re-enable** by running the command again with the same skill name — the  
skill-manager workflow recognizes a disabled skill and flips the rename back.

> Detailed uninstall, disable, and re-enable workflows live in the  
> `skill-manager` reference skill — load it before doing substantive work.

---

## Built-in plugins (do NOT touch)

The 12 core plugins that ship with claude-for-legal are off-limits from this  
command. The canonical list lives in the hub's CLAUDE.md under "Built-in  
plugins." Examples include `commercial-legal`, `corporate-legal`,  
`employment-legal`, `privacy-legal`, `product-legal`, `regulatory-legal`,  
`ai-governance-legal`, `litigation-legal`, `law-student`, `legal-clinic`,  
and the hub itself (`legal-builder-hub`). If the caller names a skill that  
resolves into any of these, refuse.

---

## Confirmation format

When the user confirms, show:

```
## Disabling: [skill-name]

**Files to rename:**
- SKILL.md → SKILL.md.disabled
- hooks/hooks.json → hooks/hooks.json.disabled (if present)

**Agents still active:**
- [list agent files, or "None"]

**Config preserved at:**
- /Users/guoyaozhang/.openclaw/workspace/claude-for-legal-config/...

Type `yes` to proceed, or `no` to cancel.
```

**Only accept:** `yes` (case-insensitive). Anything else = cancel.

---

## Example interactions

**Example 1: Successful disable**

> **User:** `/legal-builder-hub:disable contract-review-pro`  
> **Claude:**  
> CHECKPOINT passed: `contract-review-pro` found in install log (installed 2026-05-15).  
> No active agents found.  
>   
> [Shows confirmation format]  
>   
> **User:** `yes`  
> **Claude:**  
> Disabled `contract-review-pro`.  
> - Renamed: `SKILL.md` → `SKILL.md.disabled`  
> - Renamed: `hooks/hooks.json` → `hooks/hooks.json.disabled`  
> - Logged to `install-log.yaml` (action: disable, timestamp: 2026-05-31T21:02:00Z)  
>   
> To re-enable, run `/legal-builder-hub:disable contract-review-pro` again.

---

**Example 2: CHECKPOINT failure (first-party plugin)**

> **User:** `/legal-builder-hub:disable commercial-legal`  
> **Claude:**  
> REFUSING: `commercial-legal` is a built-in plugin. This skill cannot disable it.  
> Use `/plugin` to manage built-in plugins.

---

**Example 3: Already disabled**

> **User:** `/legal-builder-hub:disable contract-review-pro`  
> **Claude:**  
> CHECKPOINT passed, but `contract-review-pro` is already disabled  
> (`SKILL.md.disabled` exists).  
>   
> Re-enable instead? (yes / no)

---

## Anti-examples (what NOT to do)

**❌ Don't disable first-party plugins**  
User says: "Disable commercial-legal"  
→ Refuse. Built-in plugins are off-limits.

**❌ Don't proceed when the install log is missing**  
User says: "Disable some-skill"  
→ CHECKPOINT #1 fails. Stop. Tell them to rebuild the log.

**❌ Don't accept ambiguous "y" or "sure" as confirmation**  
User says: "y" after the confirmation prompt  
→ Only accept `yes` (case-insensitive). Anything else = cancel.

**❌ Don't forget to warn about active agents**  
User says: "Disable contract-review-pro"  
→ CHECKPOINT #3: warn if agents exist. Disabling the skill doesn't stop  
  agents from firing.

**❌ Don't disable a skill then forget how to re-enable**  
User says: "Disable contract-review-pro" (then 2 weeks later: "How do I turn it back on?")  
→ The confirmation and success output **must** include re-enable instructions  
  (see FM5 fix above). Without this, the user is stuck.

**❌ Don't disable multiple dependent skills at once**  
User says: "Disable contract-review-pro and license-tracker"  
→ This skill only disables **one skill per invocation**.  
  Disabling two dependent skills may break workflows.  
  Refuse: "This skill only disables one skill at a time.  
  Disable them separately to see dependency warnings."

**❌ Don't silently skip hooks.json**  
User says: "Disable contract-review-pro"  
→ If `hooks/hooks.json` exists, rename it. If renaming fails, warn loudly.

---

## Test prompts (use these to verify the skill works)

**Test 1: Normal disable (happy path)**  
Input: `/legal-builder-hub:disable contract-review-pro`  
Expected: CHECKPOINT passes, confirmation shown, `yes` proceeds,  
  files renamed, log entry added.

**Test 2: First-party plugin (should refuse)**  
Input: `/legal-builder-hub:disable commercial-legal`  
Expected: REFUSE immediate. No file operations.

**Test 3: Not in install log (should fail CHECKPOINT)**  
Input: `/legal-builder-hub:disable not-installed-skill`  
Expected: CHECKPOINT #2 fails. Stop with clear error.

**Test 4: Already disabled (should offer re-enable)**  
Input: `/legal-builder-hub:disable contract-review-pro` (when already disabled)  
Expected: CHECKPOINT passes, but detects `.disabled` file. Offers re-enable.

**Test 5: Hooks.json rename fails (should warn)**  
Input: `/legal-builder-hub:disable contract-review-pro` (with hooks.json locked)  
Expected: Proceeds with SKILL.md rename, but warns about hooks.json failure.

**Test 6: Skill name with path separator (should reject)**  
Input: `/legal-builder-hub:disable /absolute/path/to/skill`  
Expected: CHECKPOINT #2 fails immediately.  
  Error: "Skill names cannot contain paths. Did you mean a skill name?"

**Test 7: Corrupted install-log.yaml (should trigger FM7)**  
Input: `/legal-builder-hub:disable contract-review-pro` (with corrupted YAML)  
Expected: FM7 fires. Refuse with clear error and rebuild instruction.

---

## What this skill does NOT do

- **Uninstall.** It disables (renames files). To remove files, use  
  `/legal-builder-hub:uninstall`.
- **Disable first-party plugins.** Use `/plugin` instead.
- **Stop agents.** It warns about active agents but does not disable them.  
  That's a separate step.
- **Modify config.** Config files in `claude-for-legal-config/` are preserved.  
  The user can delete them manually if desired.
