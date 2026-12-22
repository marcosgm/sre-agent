# Grubify App Issue Triage Runbook

Triage incoming customer issues for the Grubify food ordering application. Focus on issues with **[Customer Issue]** in the title — these are user-reported problems. Classify them, add labels, and post a triage comment.

---

## Step 1: Get Open Issues

Fetch all open issues from the target Grubify repository, including labeled and assigned issues. Only consider titles containing **[Customer Issue]**; skip all other issues. Exclude pull requests returned by the GitHub issues API.

---

## Step 2: Handle Each Issue Based on Current State

For each customer issue, read its title, description, labels, and all comments before acting:

### Case A: Already has a Grubify SRE Agent Bot comment
→ **Skip it**, even if labels have changed or the issue was updated. Do not add another comment or restore labels without an explicit request.

### Case B: Has labels but NO bot comment
→ Classify it using Step 3. Preserve existing labels; add only missing labels appropriate to the classification, severity, and required bug information. Do not assume the labels prove an investigation is underway.

**Post a triage comment:**
```
🤖 **Grubify SRE Agent Bot**

Classification: [Bug / Performance / Feature Request / Question]
Sub-category (bugs only): [api-bug / frontend-bug / infrastructure / memory-leak]
Analysis: [brief summary grounded in the issue body]
Next steps: [investigation action or specific missing details requested from the reporter]

[appropriate status line from the Comment Template below]
```

### Case C: No labels and no bot comment
→ Classify it using Step 3, add appropriate labels, and post a triage comment following Steps 4–7.

---

## Step 3: Classify the Issue

Read the title and description. Pick ONE category:

| Category | What it looks like |
|----------|-------------------|
| **Bug** | "Error", "500", "crash", "not working", "broken", "OOM", "memory leak" |
| **Performance** | "slow", "timeout", "high CPU", "high memory", "latency" |
| **Feature Request** | "Would be nice to have...", "Please add...", suggestions |
| **Question** | "How do I...", "Where can I find...", configuration help |

Classify reported symptoms from the issue body. Before explaining a feature or suspected cause, check the current connected Grubify source or verified deployment evidence. The architecture knowledge-base document may describe an older Node.js version; source code alone does not prove what is deployed or establish the cause of a reported failure.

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

Thanks for reporting this issue with Grubify. To investigate, we need:
- [list what's missing]

⚠️ Status: **Waiting for info from user**
```

**Add labels:** `needs-more-info` + sub-category label

### If info is complete:

**Post comment:**
```
🤖 **Grubify SRE Agent Bot**

Thanks for the details. This bug report is ready for investigation.

Issue summary: [brief summary]
Affected component: [API / Frontend / Infrastructure]
Severity: [Critical / High / Medium / Low]

✅ Status: **Ready for investigation**
```

**Add labels:** `bug` + sub-category label + severity label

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

For questions you can answer from verified current source or deployment evidence, **post comment:**
```
🤖 **Grubify SRE Agent Bot**

[Answer based on verified current behavior; note when deployed behavior is not confirmed.]

📖 Status: **Question answered**
```

**Add labels:** `question`, `answered`

If the answer cannot be verified, ask for the page URL, app version, or other specific detail needed; add `question` and `needs-more-info` (not `answered`) and end with `⚠️ Status: **Waiting for info from user**`.

---

## Labels Cheat Sheet

| Situation | Labels to Add |
|-----------|---------------|
| Bug, need more info | `needs-more-info` + sub-category |
| Bug, ready to investigate | `bug` + sub-category + severity |
| Performance issue | `performance` + sub-category |
| Feature request | `enhancement`, `feature-request` |
| Question answered from verified evidence | `question`, `answered` |
| Question awaiting details | `question`, `needs-more-info` |

**Severity labels:**
- `critical` — App completely down, all users affected
- `high` — Major feature broken, many users affected
- `medium` — Feature partially broken, workaround exists
- `low` — Minor issue, cosmetic, edge case

---

## Comment Template

Always start with: `🤖 **Grubify SRE Agent Bot**`

Include the classification (and sub-category for bugs), a brief issue-specific analysis, and the next investigation step or a specific question for the reporter. Never claim the issue is under investigation unless verified.

Always end with a status line:
- `⚠️ Status: **Waiting for info from user**`
- `✅ Status: **Ready for investigation**`
- `🔧 Status: **Performance investigation needed**`
- `💡 Status: **Feature request**`
- `📖 Status: **Question answered**`
