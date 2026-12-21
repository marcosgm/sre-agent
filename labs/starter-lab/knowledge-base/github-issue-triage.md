# Grubify App Issue Triage Runbook

Triage incoming customer issues for the Grubify food ordering application. Focus on issues with **[Customer Issue]** in the title — these are user-reported problems. Classify them, add labels, and post a triage comment.

---

## Step 1: Get Open Issues

Fetch all open issues from the repo (paginate if necessary). GitHub's REST issues list also includes pull requests: skip entries with a `pull_request` field. Of the remaining issues, only consider titles containing **[Customer Issue]**; skip all others, including internal agent-created reports. Do not filter by assignee or labels: an issue can have labels but still lack a triage comment.

---

## Step 2: Handle Each Issue Based on Current State

For each matching issue, read its comments (paginate if necessary) before changing labels or posting anything. Check for `🤖 **Grubify SRE Agent Bot**` in any comment body.

### Case A: Already has a Grubify SRE Agent Bot comment
→ **Skip it**, even if labels were changed or removed afterward. Do not post another triage comment or alter labels in this run; report label drift separately if it needs correction.

### Case B: No bot comment, but labels already exist
→ **Triage it** using Steps 3–7. Preserve existing labels; add only any missing labels required by the classification. Do not assume prior labels mean a bot triage comment exists.

### Case C: No bot comment or labels
→ **Triage it** using Steps 3–7.

If no issues need triage, make no issue changes. After posting a triage comment, read back its body and the final labels so the next run can safely skip it.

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
Analysis: [briefly describe the reported behavior without asserting an unverified cause].
To investigate, please provide:
- [list missing behavior, reproduction steps, or affected endpoint/page]

⚠️ Status: **Waiting for info from user**
```

**Add labels:** `bug` + sub-category label + `needs-more-info`; add a severity label only when the reported impact supports it.

### If info is complete:

**Post comment:**
```
🤖 **Grubify SRE Agent Bot**

Classification: **Bug** (sub-category: **[api-bug / frontend-bug / infrastructure / memory-leak]**).
Analysis: [brief summary of reported failure and affected component].
Severity: [Critical / High / Medium / Low, if supported by impact; otherwise ask for scope].
Next steps: [specific reproduction, endpoint/log check, or impact question].

✅ Status: **Ready for investigation**
```

**Add labels:** `bug` + sub-category label + severity label when supported by the reported impact.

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
Analysis: [reported slowdown/pressure and affected area; do not assume the cause].
Next steps: [check response times, resource metrics and logs; ask for timing, scope, and reproduction if missing].

🔧 Status: **Performance investigation needed**
```

**Add labels:** `performance`; add a relevant component label and a severity label only when the reported details support them.

---

## Step 6: Handle Feature Requests

**Post comment:**
```
🤖 **Grubify SRE Agent Bot**

Classification: **Feature Request**.
Analysis: [summarize the requested capability and customer benefit].
Next steps: [if the feature already exists, explain how to use it after verifying; otherwise note that the team can consider it for future development].

💡 Status: **Feature request**
```

**Add labels:** `enhancement`, `feature-request`

---

## Step 7: Handle Questions

**Post comment:**
```
🤖 **Grubify SRE Agent Bot**

Classification: **Question**.
Analysis: [summarize what the reporter is asking].
Answer and next steps: [verify against current Grubify source or architecture before explaining how to proceed].

📖 Status: **Question answered**
```

**Add labels:** `question`, `answered` only when the question has actually been answered; otherwise ask a focused follow-up and use a waiting-for-info status.

---

## Labels Cheat Sheet

| Situation | Labels to Add |
|-----------|---------------|
| Bug, need more info | `bug` + sub-category + `needs-more-info`; severity if supported |
| Bug, ready to investigate | `bug` + sub-category; severity if supported |
| Performance issue | `performance`; component and severity if supported |
| Feature request | `enhancement`, `feature-request` |
| Question answered | `question`, `answered` |
| Question awaiting clarification | `question` |

**Severity labels:**
- `critical` — App completely down, all users affected
- `high` — Major feature broken, many users affected
- `medium` — Feature partially broken, workaround exists
- `low` — Minor issue, cosmetic, edge case

---

## Comment Template

Always start with: `🤖 **Grubify SRE Agent Bot**`

Always end with a status line:
- `⚠️ Status: **Waiting for info from user**`
- `✅ Status: **Ready for investigation**`
- `🔧 Status: **Performance investigation needed**`
- `💡 Status: **Feature request**`
- `📖 Status: **Question answered**`
