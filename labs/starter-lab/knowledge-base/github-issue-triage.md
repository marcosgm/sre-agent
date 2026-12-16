# Grubify App Issue Triage Runbook

Triage incoming customer issues for the Grubify food ordering application. Focus on issues with **[Customer Issue]** in the title — these are user-reported problems. Classify them, add labels, and post a triage comment.

---

## Step 1: Get Open Issues

Fetch all open issues from the repo. Consider every issue with **[Customer Issue]** in the title, whether labeled or unlabeled. Skip issues without that text (those are internal agent-created reports).

---

## Step 2: Handle Each Issue Based on Current State

Check the comments on each open customer issue before posting. A prior Grubify SRE Agent Bot comment is the triage marker; do not post a duplicate or change labels on that issue, even if its labels have since changed. Escalate suspected label drift separately rather than silently re-triaging.

### Case A: Has a bot comment (with or without labels)
→ **Skip it** — already handled.

### Case B: Has labels but NO bot comment
→ **Triage it** — continue to Step 3. Review the existing labels; preserve those that fit the issue and add any required classification, sub-category, severity, or `needs-more-info` labels that are missing. Do not remove unrelated labels without separate review. Post the category-specific comment with classification, brief analysis, next steps or reporter questions, and a final status line. An acknowledgment alone does not complete triage.

### Case C: No labels, no bot comment (new untriaged issue)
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
- Known impact (who or how many users are affected, whether the feature is entirely blocked, and whether a workaround exists); if unknown, ask rather than assuming severity

### If info is missing:

**Post comment:**
```
🤖 **Grubify SRE Agent Bot**

Classification: **Bug** (sub-category: **[api-bug / frontend-bug / infrastructure / memory-leak]**).

Analysis: [briefly summarize the reported behavior and what cannot yet be determined].

Next steps: To investigate, please provide:
- [list what's missing: behavior or error, reproduction steps, affected endpoint or page, impact or workaround]

⚠️ Status: **Waiting for info from user**
```

**Add labels:** `needs-more-info` + sub-category label

### If info is complete:

**Post comment:**
```
🤖 **Grubify SRE Agent Bot**

Classification: **Bug** (sub-category: **[api-bug / frontend-bug / infrastructure / memory-leak]**; severity: **[Critical / High / Medium / Low]**).

Analysis: [brief summary of the reported behavior, affected component, and impact; do not assert an unverified cause].

Next steps: [specific investigation and any follow-up questions for the reporter].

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

Classification: **Performance**.

Analysis: [summarize the reported slowdown and affected area: API response time / memory usage / CPU / scaling].

Next steps: [specific metric or log check and any reporter details needed to narrow the timing or scope].

🔧 Status: **Performance investigation needed**
```

**Add labels:** `performance` + relevant sub-category

---

## Step 6: Handle Feature Requests

**Post comment:**
```
🤖 **Grubify SRE Agent Bot**

Classification: **Feature Request**.

Analysis: [briefly describe the requested capability; if it exists, explain its current use based on verified source].

Next steps: [if new, request the intended workflow or pass the suggestion to the team for consideration; do not promise delivery].

💡 Status: **Feature request**
```

**Add labels:** `enhancement`, `feature-request`

---

## Step 7: Handle Questions

**Post comment:**
```
🤖 **Grubify SRE Agent Bot**

Classification: **Question**.

Analysis: [summarize what the reporter is trying to do].

Answer: [answer using verified Grubify architecture or source; do not assume deployed behavior from source alone].

Next steps: [where to find or use the feature, or what to share if these instructions do not match their app].

📖 Status: **Question answered**
```

**Add labels:** `question`, `answered`

---

## Labels Cheat Sheet

| Situation | Labels to Add |
|-----------|---------------|
| Bug, need more info | `needs-more-info` + sub-category |
| Bug, ready to investigate | `bug` + sub-category + severity |
| Performance issue | `performance` + sub-category |
| Feature request | `enhancement`, `feature-request` |
| Question | `question`, `answered` |

**Severity labels:**
- `critical` — App completely down, all users affected
- `high` — Major feature broken, many users affected
- `medium` — Feature partially broken, workaround exists
- `low` — Minor issue, cosmetic, edge case

---

## Comment Template

Always start with: `🤖 **Grubify SRE Agent Bot**`

Always include the classification, relevant bug sub-category (if any), a brief issue analysis, and next steps or questions for the reporter.

Always end with a status line:
- `⚠️ Status: **Waiting for info from user**`
- `✅ Status: **Ready for investigation**`
- `🔧 Status: **Performance investigation needed**`
- `💡 Status: **Feature request**`
- `📖 Status: **Question answered**`
