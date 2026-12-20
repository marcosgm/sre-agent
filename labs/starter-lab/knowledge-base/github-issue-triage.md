# Grubify App Issue Triage Runbook

Triage incoming customer issues for the Grubify food ordering application. Focus on issues with **[Customer Issue]** in the title — these are user-reported problems. Classify them, add labels, and post a triage comment.

---

## Step 1: Get Open Issues

Fetch all open issues from the repo, excluding pull requests. Consider every issue with **[Customer Issue]** in its title, regardless of assignment or labels. Skip other titles (including internal agent-created reports). Paginate results so no open issue is missed.

---

## Step 2: Handle Each Issue Based on Current State

For each customer issue, read its title, description, labels, and all issue comments before changing anything:

- **Already has a comment starting with `🤖 **Grubify SRE Agent Bot**`:** Skip it even if labels were removed, changed, or the issue was updated later. Never post a duplicate triage comment; report missing labels separately rather than silently re-triaging.
- **No bot comment, but labels exist:** Classify it using Step 3; retain existing labels and add only missing appropriate labels. If a current category label conflicts with the report, flag it for human review rather than adding a contradictory label or removing the old one. Do not assume existing labels prove that the team is investigating.
- **No bot comment and no labels:** Classify and triage it using Step 3.

Immediately before posting a comment, check again for an existing bot comment so concurrent runs do not intentionally duplicate triage. Apply the labels, post one comment, then re-read the issue and its comments to verify both.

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

Analysis: [brief description of the reported symptom; cause not yet confirmed]
To investigate, please provide:
- [only the missing behavior, reproduction steps, or affected endpoint/page]

⚠️ Status: **Waiting for info from user**
```

**Add labels:** `bug` + sub-category label + `needs-more-info`; add a severity label only when reported impact supports it. Do not guess impact from an incomplete report.

### If info is complete:

**Post comment:**
```
🤖 **Grubify SRE Agent Bot**

Classification: **Bug** (sub-category: **[api-bug / frontend-bug / infrastructure / memory-leak]**).

Issue summary: [brief summary of reported behavior and affected component]
Next steps: [specific first investigation check; ask for optional context if useful]
[If impact is reported: Severity: **Critical / High / Medium / Low**]

✅ Status: **Ready for investigation**
```

**Add labels:** `bug` + sub-category label; add severity only when reported impact supports it. Completeness does not prove the scope of impact.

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

Analysis: [reported slowdown, latency, timeout, or resource symptom; affected area]
Next steps: [specific metric or log check and any useful reporter details]

🔧 Status: **Performance investigation needed**
```

**Add labels:** `performance` + relevant component label (if applicable); add severity only when impact supports it.

---

## Step 6: Handle Feature Requests

**Post comment:**
```
🤖 **Grubify SRE Agent Bot**

Classification: **Feature Request**.

Analysis: [summarize the requested behavior; if it exists, explain its use only after verifying current source or deployment]
Next steps: [ask for details if needed, or indicate team review without promising delivery]

💡 Status: **Feature request**
```

**Add labels:** `enhancement`, `feature-request`

---

## Step 7: Handle Questions

**Post comment:**
```
🤖 **Grubify SRE Agent Bot**

Classification: **Question**.

Analysis: [answer using currently verified architecture/source; distinguish source behavior from deployed behavior]
Next steps: [ask for page/endpoint and observed behavior if the answer does not match the reporter's app]

📖 Status: **Question answered**
```

**Add labels:** `question`, `answered`

---

## Labels Cheat Sheet

| Situation | Labels to Add |
|-----------|---------------|
| Bug, need more info | `bug` + sub-category + `needs-more-info` (+ severity only when supported) |
| Bug, ready to investigate | `bug` + sub-category (+ severity only when supported) |
| Performance issue | `performance` + relevant component label (+ severity when supported) |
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

Between the header and status, include the **Classification** (Bug, Performance, Feature Request, or Question), the bug **sub-category** where applicable, a brief analysis grounded in the reported behavior (not an unverified root cause), and specific next steps or questions for the reporter. For incomplete bug reports, list only the missing required details. Do not claim the issue is under investigation without evidence.

Always end with a status line:
- `⚠️ Status: **Waiting for info from user**`
- `✅ Status: **Ready for investigation**`
- `🔧 Status: **Performance investigation needed**`
- `💡 Status: **Feature request**`
- `📖 Status: **Question answered**`
