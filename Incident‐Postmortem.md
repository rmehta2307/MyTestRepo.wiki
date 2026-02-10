Absolutely — this is a **great idea**, and you actually have a *textbook-quality incident* to document.
Below is a **clear, production-grade postmortem** tailored exactly to what happened in your HAProxy + keepalived + PostgreSQL + repmgr setup.
You can paste this directly into Confluence / Wiki / Google Docs and adjust names & dates.
---
# 📌 Postmortem: Intermittent PostgreSQL Connectivity Issues via HAProxy
## Summary
Between **<date/time range>**, applications experienced **intermittent PostgreSQL connection failures** when connecting through HAProxy.
Errors included:
* `server closed the connection unexpectedly`
* TCP connection resets
* Sporadic failures from Airflow workers and other clients
The issue primarily impacted **write traffic to the PostgreSQL primary** and appeared **intermittent and non-deterministic**, making initial diagnosis difficult.
---
## Impact
* ❌ Intermittent database connection failures
* ❌ Application retries and job delays (Airflow)
* ❌ Increased operational noise and investigation time
* ❌ No permanent data loss
Severity: **SEV-2** (Degraded service, no data corruption)
---
## Architecture Overview (at time of incident)
```
Clients
 ↓
Keepalived VIP
 ↓
HAProxy (TCP mode)
 ↓
PgBouncer
 ↓
PostgreSQL cluster (repmgr-managed)
```
Key components:
* HAProxy with **external-check scripts**
* keepalived tracking HAProxy process
* PostgreSQL primary/standby managed by **repmgr**
* Role detection implemented via **psql-based health checks**
---
## Timeline (example – adjust as needed)
* **T0** – First intermittent connection failures reported
* **T+15m** – HAProxy and PostgreSQL services verified as running
* **T+45m** – keepalived logs show repeated `status=f` entries
* **T+90m** – Correlation observed: failures occur when node is PostgreSQL primary
* **T+2h** – Root cause identified in HAProxy external-check scripts
* **T+3h** – Mitigation applied (timeouts added)
* **T+X** – Long-term design change planned
---
## Root Cause
### Primary root cause
**HAProxy external health-check scripts used `psql` without strict timeouts**, causing HAProxy worker threads to block intermittently.
Specifically:
* `psql` was executed inside HAProxy external checks
* On PostgreSQL primary, `psql` occasionally blocked due to:
 * authentication delays
 * SSL handshake
 * load/lock contention
* These blocks caused HAProxy to become **temporarily unresponsive**
* keepalived interpreted this as HAProxy failure and logged `status=f`
* Client connections were dropped mid-stream
---
## Contributing Factors
1. **Misunderstanding of `timeout check`**
  * `timeout check 10s` does **not** limit external-check execution time
  * External scripts must self-enforce timeouts
2. **Aggressive health-check frequency**
  * Checks every 3 seconds amplified the issue
3. **`on-marked-down shutdown-session` enabled**
  * Minor transient failures caused active client sessions to be terminated
4. **Role detection coupled to data-plane**
  * HAProxy queried PostgreSQL directly for role detection
  * Network/database latency directly impacted traffic routing
5. **Symptoms masked**
  * No HAProxy restarts
  * No explicit errors in HAProxy logs
  * Issue appeared only under certain load conditions
---
## What Worked Well
* keepalived correctly detected HAProxy responsiveness issues
* PostgreSQL replication and data integrity were unaffected
* Issue was reproducible under controlled testing
* Team collaboration led to accurate root cause identification
---
## What Didn’t Work Well
* Initial assumption that `timeout check` protected external checks
* Difficulty correlating keepalived `status=f` with HAProxy behavior
* Role detection logic placed in a latency-sensitive path
---
## Immediate Mitigation
* Added strict timeouts to external-check scripts:
 ```bash
 timeout 0.5 psql ...
 ```
* Reduced HAProxy health-check frequency
* Removed:
 ```haproxy
 on-marked-down shutdown-session
 ```
This stabilized the environment immediately.
---
## Long-Term Corrective Action (Permanent Fix)
### Design change implemented / planned
**Moved PostgreSQL role detection out of HAProxy data-plane**.
New model:
```
PostgreSQL (repmgr)
  ↓ (on role change)
Push role state to HAProxy
  ↓
HAProxy reads local role file
```
Key benefits:
* No database calls from HAProxy
* No blocking health checks
* Event-driven role updates
* keepalived stability restored
---
## Preventive Actions
### Configuration & Design
* ❌ Avoid `psql` in HAProxy health checks
* ✅ Use file-based or API-based role detection
* ✅ Keep HAProxy health checks lightweight and deterministic
### Operational
* Document external-check timeout requirements
* Add health-check execution time monitoring
* Include HAProxy responsiveness in runbooks
### Validation Tooling
* Extend validation tool to check:

 * external-check execution time
 * presence of blocking commands
 * HAProxy check configuration sanity
---
## Lessons Learned
> **Health checks must be cheaper than the service they protect.**
* Data-plane components should not depend on database queries
* External scripts must always enforce their own timeouts
* Control-plane orchestration belongs outside HAProxy
---
## Action Items
| Item                      | Owner          | Status    |
| ------------------------- | -------------- | --------- |
| Replace psql-based checks | DBA / Platform | ✅ Planned |
| Deploy repmgr role push   | DBA            | ⬜         |
| Update HAProxy runbook    | SRE            | ⬜         |
| Enhance validation tool   | Platform       | ⬜         |
---
## Final Note
This incident highlighted a subtle but critical interaction between HAProxy external checks, keepalived process tracking, and PostgreSQL role detection.
The corrective design significantly improves reliability and aligns the system with proven HA best practices.