---
name: related-skills-surfacer
description: >
  Suggest community skills based on recent activity in other plugins. Checks
  whether the community has built something relevant to a task and mentions it
  once, non-intrusively. Use when the user says "is there a community skill for
  this", "what else is out there", or asks for skill recommendations; also runs
  passively as part of other plugins' workflows.
---

# /related-skills-surfacer

1. Load `/Users/guoyaozhang/.openclaw/workspace/claude-for-legal-config/legal-builder-hub/CLAUDE.md` → practice profile.
2. Use the workflow below.
3. Check what other plugins have been doing. Match against registry.
4. Suggest: "You've been doing X — community has a skill for Y that's related."

---

## Purpose

The community might have built the thing you're about to build. This skill notices and mentions it — once, briefly, non-annoyingly.

## How it runs

This skill surfaces related community skills after a task. It can be invoked directly by the user ("what else is out there for X?") or wired into other plugins via a Stop hook — the hook-based pattern requires each sibling plugin to declare a Stop hook that calls this skill, which is not wired by default. Without the hook wiring, invoke it directly.

Other plugins can include a light check at the end of a task:
> "The legal-builder-hub found a community skill that might help with this kind of thing: [name] — [one-line]. Want to take a look?"

## Load context

`/Users/guoyaozhang/.openclaw/workspace/claude-for-legal-config/legal-builder-hub/CLAUDE.md` → practice profile, installed skills (don't suggest what's already installed).
Registry cache from registry-browser.

## The match

Given a task description (what the user was just doing), find registry skills that match:

- Keyword overlap between the task and skill descriptions
- Practice profile fit (don't suggest litigation skills to a transactional lawyer)
- Not already installed

**Threshold:** Only surface if the match is strong. Weak matches are noise. Better to surface nothing than to annoy.

🔴 CHECKPOINT: Registry unavailable?
  - If registry-browser returns error / timeout:
    → Skip silently (log: `registry_unavailable`). Do NOT notify user.
  - If `/Users/guoyaozhang/.openclaw/workspace/claude-for-legal-config/legal-builder-hub/CLAUDE.md` not found:
    → Skip silently (log: `config_missing`). Do NOT create default config.

🔴 CHECKPOINT: surfaced.json corrupted?
  - If `references/surfaced.json` has invalid JSON:
    → Backup to `surfaced.json.corrupted-{timestamp}`, create empty `surfaced.json`.
    → Log: `surfaced_json_corrupted`.

## Output

🔴 CHECKPOINT: What counts as "strong match"?
  - **Strong:** Keyword overlap ≥ 3 AND practice profile fit AND not installed AND not in `surfaced.json`.
  - **Weak:** Keyword overlap < 3 OR practice profile mismatch OR already installed.
  - **Action:** Only surface STRONG matches. Weak matches → silent (no output).

### Output examples (by scenario)

**Scenario 1: Strong match found (default)**
> 💡 The community has a skill for this: **contract-review-pro** from [registry] — "Review contracts, NDAs, and startup agreements". `/legal-builder-hub:skill-installer contract-review-pro` to try it.

**Scenario 2: Strong match, but user is transactional lawyer (litigation skill filtered)**
> (No output — practice profile mismatch, litigation skill suppressed)

**Scenario 3: Weak match (keyword overlap < 3)**
> (No output — silent)

**Scenario 4: Already surfaced before (in surfaced.json)**
> (No output — already seen, suppressed)

**Scenario 5: Registry unavailable (error/timeout)**
> (No output — silent, logged as `registry_unavailable`)

If strong match (Scenario 1):
> 💡 The community has a skill for this: **[name]** from [registry] — "[description]". `/legal-builder-hub:skill-installer [name]` to try it.

If no strong match: silent. No output. Don't announce "I found nothing."

🔴 CHECKPOINT: Already surfaced?
  - Check `references/surfaced.json` for `[name]`.
  - If found → Skip (already surfaced). Do NOT surface again.

## Frequency limit

Don't surface the same skill twice. If the user didn't install it the first time, they saw it and decided no. Track dismissals in `references/surfaced.json`.

## User control

Per `/Users/guoyaozhang/.openclaw/workspace/claude-for-legal-config/legal-builder-hub/CLAUDE.md` → new skill notifications:
- **All:** Surface any match
- **Matching practice profile:** Filter by profile (default)
- **None:** This skill is off

## Close with the next-steps decision tree

End with the next-steps decision tree per CLAUDE.md `## Outputs`. Customize the options to what this skill just produced — the five default branches (draft the X, escalate, get more facts, watch and wait, something else) are a starting point, not a lock-in. The tree is the output; the lawyer picks.

---

## Testing Prompts (for optimization validation)

### Test 1: Happy path (strong match)
**Input:** User just ran `/legal-builder-hub:contract-review` → task: "review NDA for startup"
**Mock setup:** Registry has skill `contract-review-pro` (description: "Review contracts, NDAs, and startup agreements") with keyword overlap = 3 ("contract" x2 + "review" x1)
**Expected:** Surface `contract-review-pro` (keyword overlap ≥ 3, practice profile fits, not installed)
**Pass:** Output matches expected format: "💡 The community has a skill for this: **contract-review-pro** from [registry] — ..."

### Test 2: Weak match (keyword overlap < 3)
**Input:** User just ran `/legal-builder-hub:intake` → task: "client intake"
**Expected:** No output (keyword overlap too low, or practice profile mismatch)
**Pass:** Silent (no output).

### Test 3: Already installed
**Input:** User just ran `/legal-builder-hub:contract-review` → task: "review NDA"
**Mock setup:** `contract-review-pro` is in installed skills list (from CLAUDE.md)
**Expected:** No output (don't suggest what's already installed)
**Pass:** Silent (no output).

### Test 4: Registry unavailable
**Input:** Registry-browser returns timeout error
**Expected:** Skip silently (log: `registry_unavailable`), no output to user
**Pass:** No output, log entry created.

---

---

## Anti-examples (when NOT to surface a skill)

Even if keyword overlap is high, do NOT surface in these cases:

1. **Skill is already installed**
   - `CLAUDE.md` → installed skills list. Don't suggest what's already there.
   - → Silent. No output.

2. **Practice profile mismatch**
   - User is a transactional lawyer. Skill is for litigation (e.g., "trial-prep").
   - → Silent. No output.

3. **Already surfaced (in `surfaced.json`)**
   - User saw it once and didn't install. Don't nag.
   - → Silent. Do NOT surface again.

4. **Weak match (keyword overlap < 3)**
   - Forcing a match where there isn't one = noise.
   - → Silent. No output.

5. **Registry unavailable (error/timeout)**
   - Don't notify user about internal errors. Silent skip = better UX.
   - → Silent. Log: `registry_unavailable`.

6. **User set notifications = "None" in `CLAUDE.md`**
   - User explicitly opted out.
   - → Skill is off. No output, no check.

---

## What this skill does not do

- Install anything.
- Interrupt a task in progress. Surfacing happens at the *end* of a task, not in the middle.
- Nag. One mention per skill, ever.
