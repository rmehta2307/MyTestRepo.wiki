Excellent — below is a **practical, copy-paste–ready First Responder script set** with **exact execution locations**, written the way a real on-call DB Platform Engineer would use them.
I’ll give you:
1. **Shell scripts** (fast, everywhere)
2. **One Python aggregator** (single-pane-of-glass)
3. **Where to run each script**
4. **What “bad” looks like vs “good”**
You can drop these into `/opt/pg-platform/bin` on all nodes.
---
# 0️⃣ Directory Layout (Standardize This First)
On **every PostgreSQL node** (DB + PgBouncer):
```bash
/opt/pg-platform/
├── bin/
│   ├── pg-primary-check.sh
│   ├── pg-replication-health.sh
│   ├── pgbouncer-health.sh
│   ├── haproxy-backend-status.sh
│   ├── vip-owner-check.sh
│   └── pg-platform-status.py
├── conf/
│   └── platform.conf
└── logs/
```
---
# 1️⃣ PostgreSQL – Primary Identity Check
## Script: `pg-primary-check.sh`
### Where to run
✅ **ANY PostgreSQL node**
### Purpose
* Identify if the node is primary or standby
* Detect split-brain quickly
```bash
#!/bin/bash
set -e
ROLE=$(psql -Atqc "select pg_is_in_recovery();" 2>/dev/null)
if [[ "$ROLE" == "f" ]]; then
 echo "ROLE=PRIMARY"
elif [[ "$ROLE" == "t" ]]; then
 echo "ROLE=STANDBY"
else
 echo "ROLE=UNKNOWN"
 exit 2
fi
```
### Expected Output
```text
ROLE=PRIMARY
```
---
# 2️⃣ PostgreSQL – Replication Health
## Script: `pg-replication-health.sh`
### Where to run
✅ **ONLY on PRIMARY**
### Purpose
* Check streaming status and lag
* Identify stalled standbys
```bash
#!/bin/bash
set -e
psql -c "
select application_name as standby,
      state,
      sync_state,
      coalesce(write_lag::text,'0') as write_lag,
      coalesce(replay_lag::text,'0') as replay_lag
from pg_stat_replication;
"
```
### Red Flags
* `state != streaming`
* Lag growing continuously
* Missing standbys
---
# 3️⃣ PgBouncer – Pool Health
## Script: `pgbouncer-health.sh`
### Where to run
✅ **ANY node running PgBouncer**
```bash
#!/bin/bash
set -e
PGBOUNCER_PORT=6432
psql -p $PGBOUNCER_PORT -U pgbouncer pgbouncer -c "show pools;"
echo "----"
psql -p $PGBOUNCER_PORT -U pgbouncer pgbouncer -c "show stats;"
```
### Red Flags
* `cl_waiting` > 0 and increasing
* `sv_active` == max
---
# 4️⃣ HAProxy – Backend State
## Script: `haproxy-backend-status.sh`
### Where to run
✅ **HAProxy nodes ONLY**
```bash
#!/bin/bash
set -e
SOCK="/run/haproxy/admin.sock"
if [[ ! -S "$SOCK" ]]; then
 echo "ERROR: HAProxy admin socket not found"
 exit 1
fi
echo "show stat" | socat stdio $SOCK | \
awk -F',' 'NR>1 {print $1,$2,$18}'
```
### Output (Example)
```text
pg_write pg01 UP
pg_read  pg02 UP
pg_read  pg03 DOWN
```
---
# 5️⃣ Keepalived – VIP Owner Check
## Script: `vip-owner-check.sh`
### Where to run
✅ **ANY HAProxy / Keepalived node**
```bash
#!/bin/bash
VIP="10.10.10.50"
ip addr show | grep -q "$VIP" && \
 echo "VIP_PRESENT=yes" || echo "VIP_PRESENT=no"
```
---
# 6️⃣ Python – Single Pane of Glass
## Script: `pg-platform-status.py`
### Where to run
✅ **ANY PostgreSQL node**
(best from Primary or jump host with SSH access)
### Purpose
* Aggregates all checks
* Outputs human-readable status
* Ideal for on-call entry point
```python
#!/usr/bin/env python3
import subprocess
def run(cmd):
   try:
       return subprocess.check_output(cmd, shell=True, text=True).strip()
   except Exception as e:
       return f"ERROR: {e}"
print("\n=== PostgreSQL Platform Status ===\n")
print("[Primary Check]")
print(run("/opt/pg-platform/bin/pg-primary-check.sh"))
print("\n[Replication]")
print(run("/opt/pg-platform/bin/pg-replication-health.sh"))
print("\n[PgBouncer]")
print(run("/opt/pg-platform/bin/pgbouncer-health.sh"))
print("\n[HAProxy]")
print(run("/opt/pg-platform/bin/haproxy-backend-status.sh"))
print("\n[VIP]")
print(run("/opt/pg-platform/bin/vip-owner-check.sh"))
```
---
# 7️⃣ Execution Matrix (VERY IMPORTANT)
| Script                    | Run From             | Why                                   |
| ------------------------- | -------------------- | ------------------------------------- |
| pg-primary-check.sh       | Any DB node          | Detect primary / split-brain          |
| pg-replication-health.sh  | Primary only         | pg_stat_replication exists only there |
| pgbouncer-health.sh       | PgBouncer nodes      | Pool pressure                         |
| haproxy-backend-status.sh | HAProxy nodes        | Traffic routing                       |
| vip-owner-check.sh        | HAProxy nodes        | VIP ownership                         |
| pg-platform-status.py     | Primary or jump host | Aggregated view                       |
---
# 8️⃣ “Bad vs Good” Cheat Sheet
### Split Brain
```text
pg01 → ROLE=PRIMARY
pg02 → ROLE=PRIMARY   ❌
```
➡️ **STOP PostgreSQL on pg02 immediately**
---
### PgBouncer Saturation
```text
cl_waiting = 250 ❌
sv_active  = 100 (max)
```
➡️ `PAUSE;` then scale or kill bad clients
---
### HAProxy Misrouting
```text
pg_write pg02 UP ❌
```
➡️ Disable backend immediately
---
# 9️⃣ Make It On-Call Friendly
### Permissions
```bash
chmod +x /opt/pg-platform/bin/*
```
### Alias (Highly Recommended)
```bash
alias pg-status='/opt/pg-platform/bin/pg-platform-status.py'
```
---
# 🔟 What I’d Add Next (Optional but Strongly Recommended)
* SSH fan-out (run checks on all nodes)
* JSON output for alerting systems
* Split-brain auto-detection
* DC-aware logic
* Read-only vs write traffic validation
---
## Final Reality Check (Experience-Based)
> **If an on-call engineer can’t run `pg-status` and understand the state in under 60 seconds, the platform is under-tooled.**