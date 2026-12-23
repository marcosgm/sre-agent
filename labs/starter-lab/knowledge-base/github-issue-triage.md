# Grubify App Issue Triage Runbook

Triage incoming customer issues for the Grubify food ordering application. Focus on issues with **[Customer Issue]** in the title — these are user-reported problems. Classify them, add labels, and post a triage comment.

---

## Step 1: Get Open Issues

Fetch all pages of open issues from `marcosgm/grubify` (exclude pull requests). Inspect every issue whose title contains **[Customer Issue]**, regardless of assignment or labels; skip all other issues. Read **every page** of each candidate's comments before changing anything. If any comment contains `Grubify SRE Agent Bot`, skip the issue entirely, even if its labels later changed. Check comments once more immediately before posting to avoid duplicate triage during concurrent runs.

---

## Step 2: Handle Each Issue Based on Current State

For each open issue, check its current state:

### Case A: Has a bot comment (regardless of labels or later updates)
→ **Skip it** — never duplicate a Grubify SRE Agent Bot comment or change its labels in this run.

### Case B: Has labels but NO bot comment
If existing labels already classify the issue, preserve them and acknowledge that classification. Do not assume who added the labels. If they do not classify the issue or conflict with the report, continue to Step 3 and reconcile them carefully.

**For an already categorized issue, post an acknowledgment comment:**
```
🤖 **Grubify SRE Agent Bot**

This issue has been reviewed. Existing classification: [Bug / Performance / Feature Request / Question; bug sub-category if applicable].

Issue summary: [brief assessment from issue body]
Current labels: [list existing labels]
Next step: [action or focused question for reporter]

🔍 Status: **Acknowledged for follow-up**
```

→ Do NOT change existing labels when they already classify the issue correctly.

### Case C: No bot comment and no classification labels
→ **Triage it** — continue to Step 3, even if unrelated labels are present.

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

Classification: **Bug** (sub-category: [api-bug / frontend-bug / infrastructure / memory-leak]).

[Brief analysis of the reported behavior.]
To investigate, please provide:
- [List only the missing behavior, reproduction steps, or affected endpoint/page.]

⚠️ Status: **Waiting for info from user**
```

**Add labels:** `bug` + sub-category label + `needs-more-info`; add severity only when reported impact supports it.

### If info is complete:

**Post comment:**
```
🤖 **Grubify SRE Agent Bot**

Classification: **Bug** (sub-category: [api-bug / frontend-bug / infrastructure / memory-leak]).

Issue summary: [brief analysis]
Affected component: [API / Frontend / Infrastructure]
Severity: [include only when supported by reported impact]
Next steps: [specific diagnostic or reproduction step]

✅ Status: **Ready for investigation**
```

**Add labels:** `bug` + sub-category label; add a severity label only when the report supports it. Do not infer a broad outage from one user's report.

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

Performance issue identified.

Affected area: [API response time / Memory usage / CPU / Scaling]
Recommended investigation: [Check metrics / Review logs / Load test]

🔧 Status: **Performance investigation needed**
```

**Add labels:** `performance` + relevant sub-category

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

Verify the answer against the current `marcosgm/grubify` source or deployed configuration before relying on the Grubify architecture knowledge base document, which may describe an older lab variant. If an answer cannot be verified, ask a focused follow-up and do not mark the question answered.

**Post comment when verified:**
```
🤖 **Grubify SRE Agent Bot**

[Verified answer and any helpful next step]

📖 Status: **Question answered**
```

**If unverified:** Post the focused follow-up instead, ending with `⚠️ Status: **Waiting for info from user**`.

**Add labels:** `question` in either case; add `answered` only when verified.

---

## Labels Cheat Sheet

| Situation | Labels to Add |
|-----------|---------------|
| Bug, need more info | `bug` + sub-category + `needs-more-info` (+ supported severity) |
| Bug, ready to investigate | `bug` + sub-category (+ supported severity) |
| Performance issue | `performance` + relevant sub-category (+ supported severity) |
| Feature request | `enhancement`, `feature-request` |
| Question answered | `question`, `answered` |
| Question awaiting clarification | `question` |

**Severity labels:**
- `critical` — App completely down, all users affected
- `high` — Major feature broken, many users affected
- `medium` — Feature partially broken, workaround exists
- `low` — Minor issue, cosmetic, edge case

---

## Verification and Retry Safety

For a newly classified issue, apply the intended labels and re-read the issue to verify them **before** posting a bot comment. If labeling fails, stop and report the issue without commenting, so the next run can retry safely. Re-check all issue comments immediately before posting to avoid a duplicate during concurrent runs. After posting, re-read both comments and labels to confirm exactly one bot triage comment and the intended labels. Report customer issues found, already triaged, updated, and blocked; do not change non-customer issues.

---

## Comment Template

Always start with: `🤖 **Grubify SRE Agent Bot**`

Include the classification (and a bug sub-category when applicable), a brief analysis specific to the report, and concrete next steps or focused questions. Do not claim an investigation or a fix has occurred unless verified.

Always end with a status line:
- `⚠️ Status: **Waiting for info from user**`
- `✅ Status: **Ready for investigation**`
- `🔍 Status: **Acknowledged for follow-up**`
- `🔧 Status: **Performance investigation needed**`
- `💡 Status: **Feature request**`
- `📖 Status: **Question answered**`
