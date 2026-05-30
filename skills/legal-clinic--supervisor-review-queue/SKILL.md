---
name: supervisor-review-queue
description: >
  Professor's review queue — student output waits here for professor approval
  before going to clients or courts. Only active if "formal review queue"
  supervision style was chosen at setup; otherwise dormant. Use when the
  professor wants to see what's waiting for review, approve, edit-then-approve,
  or return an item.
argument-hint: "[--approve ID | --return ID 'note' | --edit ID]"
---

# /supervisor-review-queue

1. Check `/Users/guoyaozhang/.openclaw/workspace/claude-for-legal-config/legal-clinic/CLAUDE.md` → supervision style. If NOT "formal review queue": explain the clinic is set up for [flags/lighter-touch], no formal queue exists, and how to switch.
2. Use the workflow below.
3. Default: show what's waiting, by urgency, by student.
4. Actions: approve / edit-then-approve / return with note. All logged.

```
/legal-clinic:supervisor-review-queue
```

```
/legal-clinic:supervisor-review-queue --approve Q-003
```

```
/legal-clinic:supervisor-review-queue --return Q-004 "Check the service requirement — local rules changed"
```

---

# Supervisor Review Queue (Optional)

## Purpose

Some clinics want a formal gate: student drafts, professor reviews, output releases. Others find that too prescriptive — they supervise through case rounds and one-on-ones, not through a queue.

**This skill is only active if `/Users/guoyaozhang/.openclaw/workspace/claude-for-legal-config/legal-clinic/CLAUDE.md` → Supervision style is "formal review queue."** Otherwise it's dormant — the cold-start interview asks the professor which model they want, and this is one of three options.

Whether to use a formal review workflow is genuinely an open question for clinic adoption. It depends on student experience level, caseload, and how the professor already runs supervision. The professor decides at setup and can change it later.

## Load context

`/Users/guoyaozhang/.openclaw/workspace/claude-for-legal-config/legal-clinic/CLAUDE.md` → supervision style. If NOT "formal review queue": respond with "The clinic is set up for [flags/lighter-touch] supervision — there's no formal queue. [Professor] reviews through [the clinic's existing structure]. To switch to a formal queue, edit CLAUDE.md → Supervision style."

If formal queue IS enabled → read flag triggers and proceed.

🔴 CHECKPOINT: Config or queue file missing?
  - If `CLAUDE.md` not found:
    → Respond: "Config not found. Run `/legal-clinic:setup` to configure supervision style."
  - If `references/review-queue.yaml` not found:
    → Respond: "No review queue found. Students haven't submitted anything yet."
  - If `review-queue.yaml` has invalid YAML:
    → Backup to `review-queue.yaml.corrupted-{timestamp}`, create empty queue.
    → Log: `queue_yaml_corrupted`. Notify professor: "Queue file was corrupted, restored to empty. Backups: `references/review-queue.yaml.corrupted-{timestamp}`."

🔴 CHECKPOINT: Supervision style mismatch?
  - If `CLAUDE.md` → Supervision style is NOT "formal review queue":
    → Respond: "The clinic is set up for [{style}] supervision — there's no formal queue. To switch, edit CLAUDE.md → Supervision style."
    → EXIT (do NOT show queue).

## The queue

Lives at `references/review-queue.yaml`. Each entry:

```yaml
- id: Q-001
  type: "draft"  # intake | draft | memo | status | client-letter
  client: "[name or ID]"
  student: "[name]"
  submitted: [timestamp]
  flags:
    - rule: "Court filing"
      detail: "Eviction answer — always queued"
  content_path: "[path to the document]"
  status: "pending"  # pending | approved | edited-approved | returned
```

## Modes

### What's waiting

```markdown
## Review Queue — [date]

**Pending:** [N] | **Oldest:** [N] hours

🔴 CHECKPOINT: Which table to check first?
  - **Deadline-sensitive items exist?** → Check that table FIRST (court filings, urgent client docs).
  - **Oldest waiting > 48 hrs?** → Check "By student" table — who's slowing down?
  - **No urgent items?** → Proceed to Standard table.

### 🔴 Deadline-sensitive
| ID | Type | Client | Student | Why flagged | Waiting |
|---|---|---|---|---|---|

### Standard
[same table]

### By student

Breakdown by student — spot patterns (who's queueing a lot, who might need a check-in).

Format:

```markdown
### By student

| Student | Pending | Approved | Returned | Avg wait (hrs) | Pattern alert |
|---|---|---|---|---|---|
| Alice | 3 | 5 | 1 | 12 |  |
| Bob | 0 | 1 | 2 | 48 | ⚠️ High return rate |

**Pattern alerts:**
- ⚠️ "High return rate" → returned / (approved + returned) > 50%
- ⚠️ "Slow submissions" → avg wait > 48 hrs
- ⚠️ "Batching too much" → pending > 5 items
```

> 💡 Use this table to decide: who needs a 1-on-1? who's doing great?

```

### Review an item

Show full content + why it was flagged + student notes.

### Approve / edit-then-approve / return

- **Approve:** Status → approved, student notified, logged.
- **Edit then approve:** Professor edits inline, approved version is the edited one, original preserved in log so student sees the diff (teaching moment).
  
  🔴 CHECKPOINT: How to show diff to student?
    - After professor edits, generate a **side-by-side diff** (original vs edited) in the notification to student.
    - Format:
      ```
      ## Edit Summary (for your learning)
      
      **Original:**
      > [original text]
      
      **Edited:**
      > [edited text]
      
      **Why:** [professor's note]
      ```
    - Store original + edited + note in `references/review-log.yaml` under `edits:`.
- **Return:** With a note. Student revises and resubmits.

## Logging

Every action logged. Approval logs are clinic records — they document that a licensed attorney, solicitor, barrister, or other authorised legal professional in the clinic's jurisdiction reviewed student work before it went to a client or court. That matters for the clinic's own compliance and for student evaluation.

## Teaching signal

The queue is also data. Pattern in returns ("Student X keeps missing the service requirement") is a coaching conversation. Pattern in edits ("Everyone's demand letters are too long") is a `/ramp` update for next semester.

## Anti-examples (when NOT to use this skill)

This skill is ONLY for the "formal review queue" supervision model. Do NOT use it when:

1. **Supervision style is "flags" or "lighter-touch"**
   - Professor reviews through case rounds / one-on-ones, not through a queue.
   - → Use `/legal-clinic:case-round` or `/legal-clinic:one-on-one` instead.

2. **Professor wants to give verbal feedback in a meeting**
   - Queue is for async review. Verbal feedback → meeting notes.
   - → Use `/legal-clinic:meeting-notes` instead.

3. **Emergency court filing (no time for queue)**
   - Queue adds process. Emergency → professor reviews directly.
   - → Professor reviews + files directly. Log in `references/review-log.yaml` after the fact.

4. **Professor is testing the system (submitting as student)**
   - No need to queue your own work.
   - → Test with a separate student account, or use `--bypass-queue` flag.

---

---

## Testing Prompts (for optimization validation)

### Test 1: Happy path (formal queue enabled, show waiting items)
**Setup:** `CLAUDE.md` → Supervision style = "formal review queue"; `review-queue.yaml` has 2 pending items
**Input:** `/legal-clinic:supervisor-review-queue`
**Expected:** Shows "Review Queue — [date]" with 🔴 Deadline-sensitive and Standard tables
**Pass:** Output matches expected format with pending items listed.

### Test 2: Supervision style mismatch
**Setup:** `CLAUDE.md` → Supervision style = "flags"
**Input:** `/legal-clinic:supervisor-review-queue`
**Expected:** "The clinic is set up for [flags] supervision — there's no formal queue..."
**Pass:** Output explains style mismatch, does NOT show queue.

### Test 3: Queue file missing
**Setup:** `CLAUDE.md` → "formal review queue"; `review-queue.yaml` does NOT exist
**Input:** `/legal-clinic:supervisor-review-queue`
**Expected:** "No review queue found. Students haven't submitted anything yet."
**Pass:** Output explains empty queue, no error.

### Test 4: Approve an item
**Setup:** `review-queue.yaml` has Q-001 with status: pending
**Input:** `/legal-clinic:supervisor-review-queue --approve Q-001`
**Expected:** Q-001 status → approved, student notified, logged
**Pass:** `review-queue.yaml` updated, log entry in `references/review-log.yaml`.

### Test 5: Edit-then-approve (diff shown to student)
**Setup:** Q-002 pending, professor edits content
**Input:** `/legal-clinic:supervisor-review-queue --edit Q-002` (professor makes edits)
**Expected:** Student receives notification with **side-by-side diff** (original vs edited + why)
**Pass:** `review-log.yaml` stores original + edited + note; student sees diff.

---

## What this skill does NOT do

- **Run unless the professor chose it.** It's one of three supervision models, not the only one.
- **Auto-approve.** The professor approves.
- **Replace the clinic's existing supervision structure.** It's a gate for work product, not a substitute for case rounds, one-on-ones, or watching students in action.
