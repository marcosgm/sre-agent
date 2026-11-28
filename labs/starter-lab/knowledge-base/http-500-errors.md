# HTTP 500 Error Investigation Runbook

## Trigger Keywords
`500 error`, `internal server error`, `HTTP 500`, `server error`, `application error`, `unresponsive`

## Scope
Azure Container Apps endpoints returning HTTP 500 errors. Logs stored in Log Analytics Workspace.

## Valid Azure Monitor Metric Names for Container Apps
**IMPORTANT: Use ONLY these metric names with `az monitor metrics list`:**
- `UsageNanoCores` — CPU usage (NOT CpuUsage, NOT CPUUsage)
- `WorkingSetBytes` — Memory usage (NOT MemoryUsage, NOT MemoryWorkingSet)
- `Requests` — HTTP request count
- `RestartCount` — Container restarts (OOM indicator)
- `Replicas` — Active replica count
- `CpuPercentage` — CPU percentage
- `MemoryPercentage` — Memory percentage

## Container App Logs CLI
**Use `az containerapp logs show` with `--tail` (NOT `--since`):**
```bash
az containerapp logs show -g <resourceGroup> -n <appName> --tail 300
az containerapp logs show -g <resourceGroup> -n <appName> --tail 300 --format text
```

---

## Phase 1: CPU and Memory Metrics (Check First)

### 1.1 CPU Metrics (App Insights / Azure Monitor)
```kql
performanceCounters
| where timestamp > ago(1h)
| where name == "% Processor Time" or name contains "CPU"
| summarize AvgCPU = avg(value), MaxCPU = max(value) by bin(timestamp, 5m)
| order by timestamp desc
```

### 1.2 Memory Usage Over Time
```kql
performanceCounters
| where timestamp > ago(1h)
| where name contains "Memory" or name == "Available Bytes" or name == "Private Bytes"
| summarize AvgMemory = avg(value), MaxMemory = max(value) by bin(timestamp, 5m), name
| order by timestamp desc
```

### 1.3 Container App Metrics via Azure Monitor
```kql
AzureMetrics
| where TimeGenerated > ago(1h)
| where ResourceProvider == "MICROSOFT.APP"
| where MetricName in ("UsageNanoCores", "WorkingSetBytes", "Requests", "RestartCount")
| summarize AvgValue = avg(Average), MaxValue = max(Maximum) by bin(TimeGenerated, 5m), MetricName
| order by TimeGenerated desc
```

### 1.4 Get Metrics via Azure CLI
```bash
# List available metrics for container app
az monitor metrics list-definitions --resource <resourceId>

# Get CPU usage metrics (last 1 hour)
az monitor metrics list --resource <resourceId> --metric "UsageNanoCores" --interval PT5M --start-time $(date -u -d '1 hour ago' +"%Y-%m-%dT%H:%M:%SZ" 2>/dev/null || date -u -v-1H +"%Y-%m-%dT%H:%M:%SZ") --end-time $(date -u +"%Y-%m-%dT%H:%M:%SZ")

# Get Memory usage metrics (last 1 hour)
az monitor metrics list --resource <resourceId> --metric "WorkingSetBytes" --interval PT5M --start-time $(date -u -d '1 hour ago' +"%Y-%m-%dT%H:%M:%SZ" 2>/dev/null || date -u -v-1H +"%Y-%m-%dT%H:%M:%SZ") --end-time $(date -u +"%Y-%m-%dT%H:%M:%SZ")

# Example with full resource ID:
az monitor metrics list --resource "/subscriptions/cbf44432-7f45-4906-a85d-d2b14a1e8328/resourceGroups/rg-grubify-app/providers/Microsoft.App/containerApps/ca-grubify-api" --metric "UsageNanoCores" --interval PT5M
```

### 1.5 Memory Pressure Indicators
```kql
ContainerAppConsoleLogs_CL
| where TimeGenerated > ago(1h)
| where Log_s contains "OutOfMemory" 
    or Log_s contains "OOM" 
    or Log_s contains "memory pressure"
    or Log_s contains "GC"
    or Log_s contains "heap"
| project TimeGenerated, Log_s, ContainerName_s
| order by TimeGenerated desc
```

#### If an OOM exception occurs while memory remains low
An application `OutOfMemoryException` does not, by itself, prove a container OOM kill or a leak. First confirm the active revision and memory limit (Phase 2), then compare one-minute `WorkingSetBytes`, `MemoryPercentage`, and `RestartCount` for the same app and failure window. Use `Maximum` for memory and restarts; do not sum working-set samples. Check for distinct failing request IDs and the first application frame:

```kql
ContainerAppConsoleLogs_CL
| where TimeGenerated between (datetime(2026-11-28T16:15:00Z) .. datetime(2026-11-28T16:30:00Z)) // Replace both bounds with the incident window
| where ContainerAppName_s == "ca-grubify-x4in6fsoolhsu" // Replace with the affected app
| where Log_s contains "OutOfMemoryException" or Log_s contains "Request id" or Log_s contains "CartController"
| project TimeGenerated, RevisionName_s, Log_s
| order by TimeGenerated asc
```

```bash
az monitor metrics list --resource <resourceId> --subscription <subId> --metric WorkingSetBytes MemoryPercentage RestartCount --start-time <startUtc> --end-time <endUtc> --interval PT1M --aggregation Maximum
az monitor metrics list --resource <resourceId> --subscription <subId> --metric Requests --start-time <startUtc> --end-time <endUtc> --interval PT1M --aggregation Total --filter "statusCodeCategory eq '*'"
```

`Requests` is an API-wide status metric, not a cart-route count. Correlate distinct cart request IDs in scoped console logs or instrumented route-level requests; do not attribute every 5xx to cart. If the stack points to an application method but working set is far below the configured limit and restarts stay at zero, inspect the deployed code, image digest, request sizes, and allocation/explicit-throw behavior. Do not prescribe more memory, replica scaling, or a restart merely from the exception name. A restart may erase in-memory cart state; rollback only to a verified known-good image/revision after checking state and behavior. Confirm recovery with successful cart writes and resumed traffic, not zero errors during zero traffic.

If a sandbox health probe returns HTTP 403 with `x-deny-reason`, treat it as an access-boundary denial rather than proof of application failure or recovery. Validate through an authorized client before testing the cart path; avoid mutating production cart data merely to probe health. In a shared workspace, scope application telemetry by the affected app's resource ID or role before counting requests or exceptions; SRE Agent traces may also be present.

### 1.6 Detect High CPU Correlation with Errors
```kql
let highCpuTimes = performanceCounters
| where timestamp > ago(1h)
| where name contains "CPU"
| where value > 80
| summarize by bin(timestamp, 5m);
requests
| where timestamp > ago(1h)
| where resultCode startswith "5"
| summarize ErrorCount = count() by bin(timestamp, 5m)
| join kind=inner highCpuTimes on timestamp
| order by timestamp desc
```

### Resource Thresholds Reference
| Metric | Warning | Critical | Action |
|--------|---------|----------|--------|
| CPU % | > 70% sustained | > 90% sustained | Scale out replicas |
| Memory % | > 75% sustained | > 90% sustained | Scale up memory or fix leak |
| Memory Working Set | Steadily increasing | Near limit | Investigate memory leak |

---

## Phase 2: Initial Triage

### 2.1 Get Container App Details
```bash
# Show container app configuration
az containerapp show -g <resourceGroup> -n <appName> --subscription <subId> --output json

# Example:
az containerapp show -g rg-grubify-app -n ca-grubify-api --subscription cbf44432-7f45-4906-a85d-d2b14a1e8328 --output json
```

Verify the running revision, image digest and application stack before using a lab architecture document as a source map. A document describing a Node.js/GHCR sample does not establish what an ACR-hosted .NET revision runs. Record which source revision built the image; a mutable `:latest` tag is not sufficient for a reproducible rollback.

### 2.2 Get Current Revision Logs
```bash
# Get recent logs from active revision (last 300 lines)
az containerapp logs show -g <resourceGroup> -n <appName> --subscription <subId> --revision <revisionId> --tail 300

# Example:
az containerapp logs show -g rg-octopets-nov9 -n octopetsapi --subscription cbf44432-7f45-4906-a85d-d2b14a1e8328 --revision octopetsapi--0000003 --tail 300

# If command fails, retry with --format text:
az containerapp logs show -g rg-octopets-nov9 -n octopetsapi --subscription cbf44432-7f45-4906-a85d-d2b14a1e8328 --revision octopetsapi--0000003 --tail 300 --format text
```

### 2.3 Quick Error Count (KQL)
```kql
ContainerAppConsoleLogs_CL
| where TimeGenerated > ago(1h)
| where Log_s contains "error" or Log_s contains "exception" or Log_s contains "500"
| summarize ErrorCount = count() by bin(TimeGenerated, 5m)
| order by TimeGenerated desc
```

---

## Phase 3: Identify Error Patterns

### 3.1 Top Errors by Message
```kql
ContainerAppConsoleLogs_CL
| where TimeGenerated > ago(1h)
| where Log_s contains "error" or Log_s contains "exception"
| extend ErrorMessage = extract("(Exception|Error|Failed|Fault).*", 0, Log_s)
| summarize Count = count(), 
    FirstSeen = min(TimeGenerated), 
    LastSeen = max(TimeGenerated)
by ErrorMessage
| order by Count desc
| take 10
```

Before using the App Insights queries below, sample `requests | take 5` and confirm the app is instrumented and its resource ID matches the affected app. Zero rows in an empty or unrelated table do not establish zero errors. When using the Container Apps `Requests` metric, split by `statusCodeCategory` and compare 2xx/4xx/5xx against total traffic; allow for ingestion and bucket timing differences from console logs. Neither a platform Healthy revision nor an empty 5xx bucket proves cart writes succeed.

### 3.2 Failed HTTP Requests (App Insights)
```kql
requests
| where timestamp > ago(1h)
| where resultCode startswith "5"
| summarize FailedCount = count(), 
    AvgDuration = avg(duration),
    P95Duration = percentile(duration, 95)
by name, resultCode, url
| order by FailedCount desc
| take 20
```

### 3.3 Error Rate Over Time
```kql
requests
| where timestamp > ago(1h)
| summarize 
    Total = count(),
    Failed = countif(resultCode startswith "5"),
    ErrorRate = round(100.0 * countif(resultCode startswith "5") / count(), 2)
by bin(timestamp, 5m)
| order by timestamp desc
```

---

## Phase 4: Exception Details

### 4.1 Top Exceptions with Stack Traces
```kql
exceptions
| where timestamp > ago(1h)
| summarize Count = count(), 
    FirstSeen = min(timestamp),
    LastSeen = max(timestamp)
by type, problemId, outerMessage
| order by Count desc
| take 10
```

### 4.2 Full Exception Details (Sample)
```kql
exceptions
| where timestamp > ago(1h)
| project timestamp, type, outerMessage, innermostMessage, details, operation_Id
| order by timestamp desc
| take 5
```

### 4.3 Trace Correlation for Specific Error
```kql
// Replace <operation_Id> with value from exceptions query
let targetOpId = "<operation_Id>";
union requests, dependencies, traces, exceptions
| where operation_Id == targetOpId
| project timestamp, itemType, name, resultCode, duration, message, outerMessage
| order by timestamp asc
```

---

## Phase 5: Dependency Health Check

### 5.1 Failing Dependencies
```kql
dependencies
| where timestamp > ago(1h)
| where success == false
| summarize FailureCount = count(), 
    AvgDuration = avg(duration)
by type, target, resultCode, name
| order by FailureCount desc
| take 10
```

### 5.2 Dependency Latency Spikes
```kql
dependencies
| where timestamp > ago(1h)
| summarize 
    AvgDuration = avg(duration),
    P95Duration = percentile(duration, 95),
    P99Duration = percentile(duration, 99),
    CallCount = count()
by bin(timestamp, 5m), type, target
| where P95Duration > 1000  // Flag slow dependencies (>1s)
| order by timestamp desc
```

### 5.3 Database Connection Issues
```kql
dependencies
| where timestamp > ago(1h)
| where type == "SQL" or type contains "database" or type contains "cosmos"
| summarize 
    Total = count(),
    Failed = countif(success == false),
    AvgDuration = avg(duration)
by target, name
| extend FailRate = round(100.0 * Failed / Total, 2)
| order by FailRate desc
```

---

## Phase 6: Container Health

### 6.1 Container Restarts/Crashes
```kql
ContainerAppSystemLogs_CL
| where TimeGenerated > ago(1h)
| where Log_s contains "restart" or Log_s contains "crash" or Log_s contains "OOMKilled"
| project TimeGenerated, Log_s, ContainerName_s, RevisionName_s
| order by TimeGenerated desc
```

### 6.2 Resource Exhaustion (OOM)
```kql
ContainerAppConsoleLogs_CL
| where TimeGenerated > ago(1h)
| where Log_s contains "OutOfMemory" or Log_s contains "OOM" or Log_s contains "memory"
| project TimeGenerated, Log_s, ContainerName_s
| order by TimeGenerated desc
```

### 6.3 Check Managed Environment Health
```bash
az containerapp env show --ids <resourceId> --subscription <subId>
```

---

## Phase 7: Deployment Correlation

### 7.1 Recent Deployments
```kql
ContainerAppSystemLogs_CL
| where TimeGenerated > ago(24h)
| where Log_s contains "revision" or Log_s contains "deploy"
| project TimeGenerated, Log_s, RevisionName_s
| order by TimeGenerated desc
```

### 7.2 Errors After Deployment (Timeline)
```kql
let deployTime = datetime(2025-12-19T10:00:00Z);  // Replace with actual deploy time
ContainerAppConsoleLogs_CL
| where TimeGenerated between (deployTime .. (deployTime + 2h))
| where Log_s contains "error" or Log_s contains "exception"
| summarize ErrorCount = count() by bin(TimeGenerated, 5m)
| order by TimeGenerated asc
```

---

## Phase 8: User Impact Assessment

### 8.1 Affected Users Count
```kql
requests
| where timestamp > ago(1h)
| where resultCode startswith "5"
| summarize 
    AffectedUsers = dcount(user_Id),
    AffectedSessions = dcount(session_Id),
    FailedRequests = count()
```

### 8.2 Geographic Distribution of Errors
```kql
requests
| where timestamp > ago(1h)
| where resultCode startswith "5"
| summarize ErrorCount = count() by client_CountryOrRegion
| order by ErrorCount desc
| take 10
```

---

## Quick Diagnosis Checklist

| Check | Phase | What to Look For |
|-------|-------|------------------|
| CPU/Memory spikes | Phase 1 | Sustained utilization near the configured limit supports saturation; check absolute usage |
| Error spike timing | Phase 3.3 | Correlate spike with a change or traffic trigger before attributing cause |
| Exception type | Phase 4.1 | Read the first application frame and match it to the deployed source |
| Dependency failures | Phase 5.1 | DB/API connection issues |
| Container restarts | Phase 6.1 | Confirm OOM kill/restart before treating an application OOM exception as capacity failure |
| Recent deploy | Phase 7.1 | Compare before/after behavior and verify a known-good rollback target |

---

## Common Root Causes

| Symptom | Possible Cause | Next Step |
|---------|----------------|-----------|
| Sustained high CPU + errors | Capacity pressure or hot code path | Confirm saturation and consider scale-out while fixing the hot path |
| Sustained memory near limit + OOM kill/restarts | Leak, oversized workload or undersized limit | Investigate heap/input; consider temporary memory increase only if measured pressure supports it |
| Application OOM exception with low memory and no restarts | Failed allocation or explicit application throw | Read the deployed code path and request evidence; do not blindly restart or scale |
| Errors after a deployment | Code or configuration regression | Correlate onset; roll back only to a verified known-good revision/digest |
| Dependency timeouts | Database/API overload | Check dependency health |
| Connection refused | Service down or network issue | Check target service status |
| NullReferenceException | Code bug | Trace specific request, review code |

---

## Escalation Criteria

Escalate immediately if:
- Error rate > 50% for 5+ minutes
- All requests failing (100% error rate)
- OOM kills happening repeatedly
- Database connection pool exhausted
- Multiple services affected simultaneously

---

## Phase 9: Deliver the incident update

Before optional reporting, locate the actual incident ID and the response plan's update destination; an Azure alert ID is not automatically a ServiceNow/PagerDuty incident ID. Check existing discussion entries to avoid duplicate posts. Deliver the findings through the approved incident channel and verify that the entry appears there. If no incident or verified recipient exists, record that delivery is blocked and report it; do not send to a guessed address.

If the response plan specifies email, send the summary only to its verified incident stakeholders. The following is a **template**, not a real incident or recipient:

### Email Structure

**Subject:** `[Incident {incidentID}] HTTP 500 Error Analysis - {appName}`

**Body should include:**

1. **Incident Summary**
   - App name, environment, incident start time (UTC)
   - Current error rate and affected user count

2. **Key Findings**
   - CPU/Memory status at time of incident
   - Top error messages with counts
   - Suspected root cause
   - Timeline of when errors started

3. **Evidence**
   - Resource metrics (CPU/Memory charts or values)
   - Top 3 exception types with sample stack traces
   - Failing endpoints with request counts
   - Dependency failures if applicable
   - Include KQL queries used (for reproducibility)

4. **Recommended Actions**
   - Immediate: only a mitigation supported by measured pressure, a verified known-good release, or a proven code/config correction; include state-loss and rollback risks
   - Follow-up: code fix, config change, monitoring

5. **Links**
   - Verified incident link (PagerDuty/ServiceNow)
   - Log Analytics workspace query link
   - GitHub issue (if created)

### Fictional Sample Email Template (never send as-is)

```
Subject: [Incident INC0012345] HTTP 500 Error Analysis - ca-grubify-api

## Summary
- **App:** ca-grubify-api (Production)
- **Incident Start:** 2025-12-19T14:30:00Z
- **Error Rate:** 45% (was 0.1% before incident)
- **Affected Users:** 1,247

## Resource Status
- **CPU:** 92% avg (Critical - exceeded 90% threshold)
- **Memory:** 78% avg (Warning - approaching limit)

## Key Findings
- **Root Cause:** CPU saturation causing request timeouts
- **Timeline:** CPU spike at 14:25 UTC, errors started at 14:28 UTC
- **Top Exception:** TimeoutException (1,832 occurrences)

## Evidence
### Resource Metrics
| Time (UTC) | CPU % | Memory % |
|------------|-------|----------|
| 14:25 | 45% | 72% |
| 14:30 | 92% | 78% |
| 14:35 | 95% | 81% |

### Top Errors (Last Hour)
| Error | Count | First Seen |
|-------|-------|------------|
| TimeoutException | 1,832 | 14:28 UTC |
| SqlException | 445 | 14:30 UTC |

## Recommended Actions
1. **Immediate:** Confirm CPU saturation and a safely reversible scale-out before changing replicas; preserve the current configuration for rollback.
2. **Follow-up:** Investigate the actual hot code path and validate success/error rates under resumed traffic.

## Links
- [PagerDuty Incident](https://pagerduty.com/incidents/INC0012345)
- [Log Analytics Query](https://portal.azure.com/...)
- [GitHub Issue #456](https://github.com/org/repo/issues/456)
```
