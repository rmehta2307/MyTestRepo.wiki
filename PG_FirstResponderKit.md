# PostgreSQL HA Platform – First Responder Runbook
## Audience
* DB Platform Engineers
* SRE / On-call Engineers
* Incident Commanders
## Goal
Enable **fast triage, correct mitigation, and data safety** during PostgreSQL platform incidents involving:
* PostgreSQL (1 Primary, 4 Standbys, multi-DC)
* PgBouncer (per-node)
* repmgr
* HAProxy + Keepalived (VIP)
---
## 1. Architecture Overview
```
                ┌──────────┐
                │  Clients │
                └────┬─────┘
                     │
                ┌────▼─────┐
                │   VIP    │  (Keepalived)
                └────┬─────┘
                     │
              ┌──────▼──────┐
              │  HAProxy    │
              └──────┬──────┘
       ┌─────────────┼─────────────┐
       │             │             │
  ┌────▼────┐   ┌────▼────┐   ┌────▼────┐
  │ PgBouncer│   │ PgBouncer│   │ PgBouncer│
  │ Postgres │   │ Postgres │   │ Postgres │
  │ Primary  │   │ Standby  │   │ Standby  │
  └──────────┘   └──────────┘   └──────────┘
```
* DC1: Primary + 2 Standbys
* DC2: 2 Standbys
* repmgr manages replication & promotion
* HAProxy routes read/write
* Keepalived manages VIP
---
## 2. First Responder Golden Rules
1. **Never guess the primary**
2. **Split-brain > downtime**
3. **Stopping PostgreSQL is safer than letting it write**
4. **Do not promote under uncertainty**
5. **Logs before restarts**
---
## 3. One Command Health Check (Entry Point)
> This command should exist on all DB nodes
```bash
pg-platform-status
```
### Expected Output
```text
VIP Owner:        haproxy01 (DC1)
Primary DB:       pg01 (DC1)
Standbys:
 pg02 (DC1)   streaming  lag=0s
 pg03 (DC1)   streaming  lag=1s
 pg04 (DC2)   streaming  lag=2s
 pg05 (DC2)   streaming  lag=3s
HAProxy:          OK
PgBouncer:        OK
Replication:      HEALTHY
```
If this command is unavailable → **manual triage below**
---
## 4. Incident Triage Flow (Follow in Order)
### Step 1: Is the Application Reachable?
```bash
ping <VIP>
nc -vz <VIP> 5432
psql "host=<VIP> user=health dbname=postgres"
```
❌ If failing → go to **HAProxy / Keepalived**
---
### Step 2: HAProxy & Keepalived
#### Check VIP Owner
```bash
ip addr show | grep <VIP>
```
#### Service Status
```bash
systemctl status haproxy
systemctl status keepalived
```
#### HAProxy Backend State
```bash
echo "show stat" | socat stdio /run/haproxy/admin.sock
```
##### Red Flags
* Write backend DOWN
* Read backend receiving writes
* VIP on wrong node
##### Safe Actions
```bash
# Disable bad backend
echo "disable server pg_write/pg03" | socat stdio /run/haproxy/admin.sock
# Force VIP move
systemctl stop keepalived
```
---
### Step 3: PgBouncer Saturation
```bash
psql -p 6432 -U pgbouncer pgbouncer -c "show pools;"
psql -p 6432 -U pgbouncer pgbouncer -c "show stats;"
```
##### Red Flags
* `cl_waiting` increasing
* `sv_active` at max
* High error counts
##### Safe Actions
```bash
PAUSE;
RELOAD;
```
---
### Step 4: Identify the Primary (Authoritative)
#### repmgr View
```bash
repmgr cluster show
```
#### Verify Node Role
```bash
psql -c "select pg_is_in_recovery();"
```
* `false` → Primary
* `true`  → Standby
⚠️ If more than one node says `false` → **Split-brain**
---
## 5. Split-Brain Emergency Procedure (CRITICAL)
### Detection
* Two primaries
* HAProxy flapping
* Inconsistent data
### Immediate Action (No Debate)
```bash
# On suspected wrong primary
systemctl stop postgresql
```
Then:
1. Identify correct primary
2. Re-clone incorrect node
3. Rejoin via repmgr
📌 **Stopping Postgres is always safer than letting it write**
---
## 6. DC Failure Playbooks
### DC1 (Primary DC) Down
1. Confirm DC failure (not network)
2. Identify best standby in DC2
3. Promote
```bash
repmgr standby promote -f
```
4. Move VIP to DC2 HAProxy
5. Disable DC1 backends
6. Validate writes
---
### Partial DC Failure
* Disable affected nodes in HAProxy
* Do NOT promote unless primary is confirmed dead
---
## 7. Log Collection (Before Restart)
| Component  | Path                               |
| ---------- | ---------------------------------- |
| PostgreSQL | `$PGDATA/log/postgresql*.log`      |
| repmgr     | `/var/log/repmgr/repmgr.log`       |
| PgBouncer  | `/var/log/pgbouncer/pgbouncer.log` |
| HAProxy    | `/var/log/haproxy.log`             |
| Keepalived | `/var/log/messages`                |
---
## 8. Safe vs Dangerous Actions
### Safe (On-call can do)
* Restart PgBouncer
* Reload HAProxy
* Stop Keepalived
* Disable HAProxy backend
### Dangerous (Escalate)
* Promote standby
* Rewind primary
* Force re-clone
* repmgr metadata changes
---
## 9. Required Monitoring & Alerts
### Dashboards
* Primary identity
* Replication lag per node
* VIP ownership
* PgBouncer connections
* HAProxy backend state
### Alerts (Minimal & Actionable)
* Primary unreachable
* Replication stopped
* VIP moved
* Multiple primaries
* PgBouncer saturation
---
## 10. 2am On-Call Checklist
```text
[ ] Can app connect to VIP?
[ ] Who owns VIP?
[ ] Who is primary?
[ ] Any split-brain?
[ ] Replication healthy?
[ ] PgBouncer overloaded?
```
---
## 11. Follow-Up After Incident
* Timeline reconstruction
* Root cause
* Prevention item
* Runbook update
* Game day scenario created
---
## Final Note (Experience-Based)
> **A good first responder kit removes ambiguity.
> A great one prevents panic.**