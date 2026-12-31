# Grubify App Issue Triage Runbook

Triage incoming customer issues for the Grubify food ordering application. Focus on open issues with **[Customer Issue]** anywhere in the title. Classify untriaged issues, add appropriate labels, and post one triage comment per issue.

---

## Step 1: Get Open Issues

Fetch **all pages** of open issues from the configured Grubify repository. Exclude pull requests returned by GitHub's issues API. Only consider titles containing the exact text **[Customer Issue]**; skip every other issue. Do not filter by assignee or labels: a labeled issue might still lack a bot comment.

---

## Step 2: Handle Each Issue Based on Current State

Read the full issue title and body, its current labels, and **all pages** of comments. Immediately before any write, recheck comments for a body starting with `🤖 **Grubify SRE Agent Bot**` so concurrent runs do not post a second comment.

### Case A: Has a bot comment (regardless of labels or later edits)
→ **Skip it**. The active triager instructions prohibit duplicate bot comments; do not silently re-triage or repair labels in this scheduled workflow. Escalate label drift separately if needed.

### Case B: Has labels but NO bot comment
An issue may have been labeled by another agent or a human. Read the body and classify it using Step 3; preserve its existing labels. If the labels conflict with the issue, report the mismatch separately rather than silently replacing another actor's labels.

**Post an acknowledgment comment:**
```
🤖 **Grubify SRE Agent Bot**

Classification: [Bug / Performance / Feature Request / Question; bug sub-category if applicable].
Issue summary: [brief, evidence-based summary from the issue body]
Current labels: [list existing labels]
Next steps: [specific investigation step or question for the reporter]

🔍 Status: **Categorized; awaiting investigation**
```

→ Do NOT change existing labels in this case; their ownership is not established.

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

### If info is missing:

**Post comment:**
```
🤖 **Grubify SRE Agent Bot**

Thanks for reporting this issue with Grubify. To investigate, we need:
- [list what's missing]

⚠️ Status: **Waiting for info from user**
```

**Add labels:** `bug` + sub-category label + `needs-more-info`; add a severity label only if the reported impact supports it. Name the missing behavior/error, reproduction steps, or endpoint/page explicitly instead of asking for already provided details.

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

**Add labels:** `performance` + relevant sub-category if the affected component is clear; add a severity label only when the reported impact supports it. Do not call latency a bug or claim a root cause without evidence.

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

Before answering, verify the claim against the **current Grubify repository**. The lab architecture knowledge document describes a different Node.js example and must not be treated as proof about this repository's React and .NET application. If the current source cannot answer, ask a specific follow-up rather than claiming the question is answered.

**Post comment when the answer is verified:**
```
🤖 **Grubify SRE Agent Bot**

Classification: **Question**.
[Answer supported by the current repository, with any deployment uncertainty noted]
Next steps: [how the reporter can verify the behavior or a specific follow-up]

📖 Status: **Question answered**
```

**Add labels:** `question`, `answered` only when answered; otherwise use `question` and end the comment with `⚠️ Status: **Waiting for info from user**`.

---

## Labels Cheat Sheet

| Situation | Labels to Add |
|-----------|---------------|
| Bug, need more info | `bug` + sub-category + `needs-more-info`; severity only if supported |
| Bug, ready to investigate | `bug` + sub-category + supported severity |
| Performance issue | `performance` + relevant sub-category if known; severity if supported |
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
- `🔍 Status: **Categorized; awaiting investigation**`

Each comment must explicitly state its classification (and sub-category for bugs), a brief analysis, and specific next steps or questions. Never claim that the team is investigating unless independently verified.

---

## Step 8: Apply and Verify

1. List all open issues (not just the first page), and fetch all comment pages for each eligible issue. The GitHub issues API also returns pull requests; exclude them. Check the repository's available labels before adding any. When nothing qualifies, make **no writes** and report the count skipped.
2. For a new unlabeled issue, apply only the supported classification/sub-category/severity labels, then create one comment using the template above. Use a JSON request file for the comment body rather than interpolating customer text into a command. Recheck comments directly before posting to reduce duplicate replies from concurrent scheduled runs.
3. Read the issue again and verify its exact labels and the new bot comment, including the ending status line. If a comment post fails after labels succeed, leave the issue as labeled-without-comment so the next run can finish the acknowledgment; report the partial result. If a label is wrong, correct that exact label after verifying current state; correct an incorrect comment with a clarifying reply rather than deleting discussion history.

For GitHub CLI access, replace `OWNER` and `ISSUE_NUMBER` with the configured repository and exact issue number. Use the connector's equivalent operations when GitHub CLI is unavailable:

```bash
gh api --paginate 'repos/OWNER/grubify/issues?state=open&per_page=100' --jq '.[] | select(.pull_request == null) | [.number, .title] | @tsv'
gh api --paginate 'repos/OWNER/grubify/labels?per_page=100' --jq '.[].name'
gh api --paginate 'repos/OWNER/grubify/issues/ISSUE_NUMBER/comments?per_page=100' --jq '.[].body'
gh api -X POST repos/OWNER/grubify/issues/ISSUE_NUMBER/labels --input labels.json
gh api -X POST repos/OWNER/grubify/issues/ISSUE_NUMBER/comments --input comment.json
gh api repos/OWNER/grubify/issues/ISSUE_NUMBER
```

Prepare `labels.json` as `{"labels":["bug","api-bug","medium"]}` with only verified existing labels; prepare `comment.json` as `{"body":"🤖 **Grubify SRE Agent Bot**\n\nClassification: ...\n\n✅ Status: **Ready for investigation**"}`. These are examples, not a reason to add labels or post a comment to an already-triaged issue.
