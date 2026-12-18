# Grubify App Issue Triage Runbook

Triage incoming customer issues for the Grubify food ordering application. Focus on issues with **[Customer Issue]** in the title — these are user-reported problems. Classify them, add labels, and post a triage comment.

---

## Step 1: Get Open Issues

Fetch all open issues (including all pages) from the repo. Consider every issue with **[Customer Issue]** in the title, regardless of existing assignees or labels. Skip other issues and pull requests. Read the issue body and fetch all its comments before deciding whether to act.

---

## Step 2: Handle Each Issue Based on Current State

For each open customer issue, check its comments and labels:

### Case A: Has a Grubify SRE Agent Bot comment
→ **Skip it** — never post a second triage comment or change its labels, even if the labels have since changed or the issue was updated. Surface inconsistent labels separately for human review if necessary.

### Case B: Has labels but NO bot comment
→ **Triage it** using Step 3 and the appropriate category below. Preserve unrelated existing labels and add any missing classification labels. Do not assume existing labels mean a triage comment was posted or that the team has begun investigating.

### Case C: No labels and no bot comment
→ **Triage it** — continue to Step 3.

---

## Step 3: Classify the Issue

Read the title and description. Pick ONE category:

| Category | What it looks like |
|----------|-------------------|
| **Bug** | "Error", "500", "crash", "not working", "broken", "OOM", "memory leak" |
| **Performance** | "slow", "timeout", "high CPU", "high memory", "latency" |
| **Feature Request** | "Would be nice to have...", "Please add...", suggestions |
| **Question** | "How do I...", "Where can I find...", configuration help |

---

## Step 4: Handle Bugs

### Pick a sub-category:

| Type | Examples |
|------|----------|
| **API Bug** | Cart API errors, order failures, menu not loading, 500 errors |
| **Frontend Bug** | UI broken, page not rendering, CORS errors, failed to load |
| **Infrastructure** | Container restarts, OOM kills, deployment failures, scaling issues |
| **Memory Leak** | Memory growing over time, cart accumulating without cleanup |

### Check if user provided enough info:

**Need at minimum:**
- What happened (error message or behavior)
- Steps to reproduce
- Which endpoint or page was affected

### If info is missing:

**Post comment:**
```
🤖 **Grubify SRE Agent Bot**

Classification: **Bug** (sub-category: **[api-bug / frontend-bug / infrastructure / memory-leak]**).

Thanks for reporting this issue with Grubify. [Briefly analyze the reported symptoms without asserting an unverified cause.] To investigate, we need:
- [list what's missing]

⚠️ Status: **Waiting for info from user**
```

**Add labels:** `bug` + sub-category label + `needs-more-info`. Add a severity label only if impact is supported by the report; do not guess wider impact.

### If info is complete:

**Post comment:**
```
🤖 **Grubify SRE Agent Bot**

Classification: **Bug** (sub-category: **[api-bug / frontend-bug / infrastructure / memory-leak]**).

Thanks for the details. This bug report is ready for investigation.
Issue summary: [brief summary of reported symptoms]
Affected component: [API / Frontend / Infrastructure]
[If supported by the report: Severity: Critical / High / Medium / Low]
Next steps: [specific diagnostic check or question for the reporter]

✅ Status: **Ready for investigation**
```

**Add labels:** `bug` + sub-category label; add a severity label only when supported by the reported scope.

**Sub-category labels:**
- `api-bug`
- `frontend-bug`
- `infrastructure`
- `memory-leak`

---

## Step 5: Handle Performance Issues

**Post comment:**
```
🤖 **Grubify SRE Agent Bot**

Classification: **Performance**.

Performance issue identified: [brief description of reported latency or resource use].
Affected area: [API response time / Memory usage / CPU / Scaling]
Next steps: [specific metric or log check; ask reporter for timing, page, and scope if needed]

🔧 Status: **Performance investigation needed**
```

**Add labels:** `performance`; add `infrastructure` for demonstrated scaling issues or `memory-leak` for demonstrated growth over time. Add severity only when the reported scope supports it. Do not apply a bug sub-category to generic slowness.

---

## Step 6: Handle Feature Requests

**Post comment:**
```
🤖 **Grubify SRE Agent Bot**

Thanks for the suggestion for Grubify!

[If feature exists: explain how to use it]
[If new: "This is a great idea. We'll consider it for future development."]

💡 Status: **Feature request**
```

**Add labels:** `enhancement`, `feature-request`

---

## Step 7: Handle Questions

**If an answer can be verified** from the current Grubify source or architecture documentation, post:
```
🤖 **Grubify SRE Agent Bot**

Classification: **Question**.

[Answer the question with verified instructions.] Next steps: [where to look or what to try].

📖 Status: **Question answered**
```
**Add labels:** `question`, `answered`.

**Otherwise**, ask the specific question or request the missing context; do not assert an answer or add `answered`. End the comment with `⚠️ Status: **Waiting for info from user**`, and add only `question`.

---

## Labels Cheat Sheet

| Situation | Labels to Add |
|-----------|---------------|
| Bug, need more info | `bug` + sub-category + `needs-more-info` (severity only if supported) |
| Bug, ready to investigate | `bug` + sub-category (severity only if supported) |
| Performance issue | `performance` (optional relevant sub-category and supported severity) |
| Feature request | `enhancement`, `feature-request` |
| Question, answered | `question`, `answered` |
| Question, awaiting clarification | `question` |

**Severity labels (apply only when the reported scope supports them):**
- `critical` — App completely down, all users affected
- `high` — Major feature broken, many users affected
- `medium` — Feature partially broken, workaround exists
- `low` — Minor issue, cosmetic, edge case

---

## Comment Template

Always start with: `🤖 **Grubify SRE Agent Bot**`

For every category, explicitly state `Classification: **Bug / Performance / Feature Request / Question**`; for bugs, include one supported sub-category. Summarize the reported symptoms or request, then give specific next steps or questions for the reporter. Do not claim a cause, investigation status, feature availability, or wider impact without evidence. Use the category-specific status line below as the last line.

Always end with a status line:
- `⚠️ Status: **Waiting for info from user**`
- `✅ Status: **Ready for investigation**`
- `🔧 Status: **Performance investigation needed**`
- `💡 Status: **Feature request**`
- `📖 Status: **Question answered**`

---

## Step 8: Verify Before Finishing

After labeling and posting, re-read the issue and its comments. Confirm the intended labels and exactly one triage comment starting with the bot marker. If an update fails or a result is uncertain, re-read the current issue and comments before retrying; never blindly post another comment. Do not alter issues skipped under Step 2.
