Perfect! Let’s create a **single, comprehensive runbook document** that combines everything:
* Step-by-step commands
* Host assignments
* HAProxy config changes
* repmgr role push
* Role file mapping table
* Architecture diagram
This will be **ready for PDF or Confluence**.
---
# 🏁 HAProxy PostgreSQL Role File Runbook
## **Objective**
Convert HAProxy PostgreSQL health checks from `psql`-based scripts to **file-based checks**, using repmgr events to push role state to HAProxy nodes. This ensures:
* Non-blocking health checks
* Stable keepalived status
* Faster, deterministic HAProxy behavior
---
## **Topology Assumptions**
| Component        | Host(s)              | Role                              |
| ---------------- | -------------------- | --------------------------------- |
| PostgreSQL nodes | pg01, pg02, pg03     | Primary / Standby, repmgr-managed |
| HAProxy nodes    | haproxy01, haproxy02 | External checks, TCP routing      |
| Keepalived VIP   | haproxy01, haproxy02 | VIP failover                      |
---
## **Step 0: Prerequisites**
* SSH access: PG nodes → HAProxy nodes (key-based, no password)
* HAProxy user has write permissions on `/run/pg_roles`
* repmgr installed and running
* sudo/root access on both PG and HAProxy nodes
---
## **Step 1: Create Role Directory on HAProxy Nodes**
**Hosts:** haproxy01, haproxy02
```bash
sudo mkdir -p /run/pg_roles
sudo chown haproxy:haproxy /run/pg_roles
sudo chmod 755 /run/pg_roles
```
---
## **Step 2: Create External Check Scripts**
**Hosts:** haproxy01, haproxy02
### 2.1 Primary Check
```bash
sudo tee /etc/haproxy/scripts/is-primary.sh > /dev/null << 'EOF'
#!/bin/bash
NODE="$1"
[ "$(cat /run/pg_roles/$NODE 2>/dev/null)" = "primary" ]
EOF
sudo chmod +x /etc/haproxy/scripts/is-primary.sh
```
### 2.2 Standby Check
```bash
sudo tee /etc/haproxy/scripts/is-standby.sh > /dev/null << 'EOF'
#!/bin/bash
NODE="$1"
[ "$(cat /run/pg_roles/$NODE 2>/dev/null)" = "standby" ]
EOF
sudo chmod +x /etc/haproxy/scripts/is-standby.sh
```
---
## **Step 3: Update HAProxy Config**
**Hosts:** haproxy01, haproxy02
Backup existing config:
```bash
sudo cp /etc/haproxy/haproxy.cfg /etc/haproxy/haproxy.cfg.bak
```
### 3.1 Read-Write (PRIMARY)
```haproxy
listen ReadWrite
   bind *:5432
   mode tcp
   option external-check
   timeout check 200ms
   server pg01 pg01:5432 check \
       external-check command /etc/haproxy/scripts/is-primary.sh pg01
   server pg02 pg02:5432 check \
       external-check command /etc/haproxy/scripts/is-primary.sh pg02
   server pg03 pg03:5432 check \
       external-check command /etc/haproxy/scripts/is-primary.sh pg03
   default-server inter 5s fall 3 rise 2
```
### 3.2 Read-Only (STANDBY)
```haproxy
listen ReadOnly
   bind *:5431
   mode tcp
   option external-check
   timeout check 200ms
   server pg01 pg01:5432 check \
       external-check command /etc/haproxy/scripts/is-standby.sh pg01
   server pg02 pg02:5432 check \
       external-check command /etc/haproxy/scripts/is-standby.sh pg02
   server pg03 pg03:5432 check \
       external-check command /etc/haproxy/scripts/is-standby.sh pg03
   default-server inter 5s fall 3 rise 2
```
---
## **Step 4: Create repmgr Role Push Script**
**Hosts:** pg01, pg02, pg03
```bash
sudo tee /usr/local/bin/repmgr-push-role.sh > /dev/null << 'EOF'
#!/bin/bash
set -euo pipefail
ROLE="$1"           # primary | standby
NODE="$(hostname -s)"
HAPROXY_NODES="haproxy01 haproxy02"
for h in $HAPROXY_NODES; do
 ssh -o ConnectTimeout=2 -o BatchMode=yes haproxy@"$h" \
     "echo $ROLE > /run/pg_roles/$NODE"
done
EOF
sudo chmod +x /usr/local/bin/repmgr-push-role.sh
```
---
## **Step 5: Configure repmgr Event**
**Hosts:** pg01, pg02, pg03
In `repmgr.conf`:
```conf
event_notification_command='/usr/local/bin/repmgr-push-role.sh %e'
```
Restart repmgr daemon:
```bash
sudo systemctl restart repmgrd
```
---
## **Step 6: Initialize Role Files**
**Hosts:** pg01, pg02, pg03
```bash
ROLE=$(repmgr node status | awk '/Role/ {print $NF}')
/usr/local/bin/repmgr-push-role.sh "$ROLE"
```
* Verify on HAProxy nodes:
```bash
ssh haproxy01 "ls -l /run/pg_roles && cat /run/pg_roles/*"
ssh haproxy02 "ls -l /run/pg_roles && cat /run/pg_roles/*"
```
---
## **Step 7: Test HAProxy Scripts**
**Host:** haproxy01
```bash
sudo -u haproxy /etc/haproxy/scripts/is-primary.sh pg01; echo $?
sudo -u haproxy /etc/haproxy/scripts/is-standby.sh pg01; echo $?
```
* `0` = success
* `1` = failure
---
## **Step 8: Reload HAProxy**
**Hosts:** haproxy01, haproxy02
```bash
sudo systemctl reload haproxy
journalctl -u haproxy -f
```
* Observe stable health checks and no flapping.
---
## **Step 9: Test Failover**
**Host:** pg02 (example)
```bash
repmgr standby promote -f /etc/repmgr.conf
```
* Role files on HAProxy nodes should update within 1–2 seconds
* HAProxy routing automatically switches
---
## **Step 10: Cleanup Old Scripts**
**Hosts:** haproxy01, haproxy02
* Remove old `primary-check.su` and `secondary-check.su`
* Remove references from HAProxy config
---
## **Step 11: Verification Checklist**
* [ ] Role files exist and reflect correct roles
* [ ] HAProxy external checks return expected exit codes
* [ ] Keepalived logs stable (`status=t`)
* [ ] Application connections stable (Airflow, clients)
* [ ] HAProxy reload safe
---
## **Step 12: Optional Enhancements**
* Atomic writes on HAProxy:
```bash
echo "$ROLE" > /run/pg_roles/$NODE.tmp && mv /run/pg_roles/$NODE.tmp /run/pg_roles/$NODE
```
* Fail-safe behavior: missing role file → server DOWN
* Validation tool: check consistency of `/run/pg_roles/*`
---
# **HAProxy ↔ PostgreSQL Role Mapping Diagram**
```
          ┌───────────────┐
          │  Clients      │
          └───────┬───────┘
                  │
          ┌───────▼───────┐
          │  Keepalived    │
          │  VIP           │
          └───────┬───────┘
                  │
          ┌───────▼───────┐
          │  HAProxy Nodes │
          │(haproxy01/02) │
          └───────┬───────┘
  ┌───────────────┴───────────────┐
  │                               │
  │ ReadWrite (PRIMARY)           │
  │ Bind: 5432                    │
  │ External check: is-primary.sh │
  │ Checks files:                 │
  │   /run/pg_roles/pg01          │
  │   /run/pg_roles/pg02          │
  │   /run/pg_roles/pg03          │
  │                               │
  │ ReadOnly (STANDBY)            │
  │ Bind: 5431                    │
  │ External check: is-standby.sh │
  │ Checks files:                 │
  │   /run/pg_roles/pg01          │
  │   /run/pg_roles/pg02          │
  │   /run/pg_roles/pg03          │
  └───────────────┬───────────────┘
                  │
       ┌──────────▼───────────┐
       │ PostgreSQL Nodes     │
       │ (pg01, pg02, pg03)  │
       │ repmgr-managed       │
       │ Event script pushes │
       │ roles via SSH       │
       └─────────────────────┘
```
---
# **Role File Mapping Table**
| HAProxy Node | Backend   | PostgreSQL Node | Role File Path     | Script Check       |
| ------------ | --------- | --------------- | ------------------ | ------------------ |
| haproxy01    | ReadWrite | pg01            | /run/pg_roles/pg01 | is-primary.sh pg01 |
| haproxy01    | ReadWrite | pg02            | /run/pg_roles/pg02 | is-primary.sh pg02 |
| haproxy01    | ReadWrite | pg03            | /run/pg_roles/pg03 | is-primary.sh pg03 |
| haproxy01    | ReadOnly  | pg01            | /run/pg_roles/pg01 | is-standby.sh pg01 |
| haproxy01    | ReadOnly  | pg02            | /run/pg_roles/pg02 | is-standby.sh pg02 |
| haproxy01    | ReadOnly  | pg03            | /run/pg_roles/pg03 | is-standby.sh pg03 |
| haproxy02    | ReadWrite | pg01            | /run/pg_roles/pg01 | is-primary.sh pg01 |
| haproxy02    | ReadWrite | pg02            | /run/pg_roles/pg02 | is-primary.sh pg02 |
| haproxy02    | ReadWrite | pg03            | /run/pg_roles/pg03 | is-primary.sh pg03 |
| haproxy02    | ReadOnly  | pg01            | /run/pg_roles/pg01 | is-standby.sh pg01 |
| haproxy02    | ReadOnly  | pg02            | /run/pg_roles/pg02 | is-standby.sh pg02 |
| haproxy02    | ReadOnly  | pg03            | /run/pg_roles/pg03 | is-standby.sh pg03 |
---
This document is **ready to be saved as PDF**, or pasted into Confluence / internal runbook.
It includes:
* Step-by-step host commands
* HAProxy config changes
* External-check scripts
* PostgreSQL role push via repmgr
* Diagram + mapping table

## Quick Reference Cheat Sheet

**Role Files Directory:** `/run/pg_roles`

**HAProxy Scripts:**
* `is-primary.sh` → checks for `primary`
* `is-standby.sh` → checks for `standby`

**HAProxy Commands:**
```bash
sudo systemctl reload haproxy
journalctl -u haproxy -f
sudo -u haproxy /etc/haproxy/scripts/is-primary.sh pg01
sudo -u haproxy /etc/haproxy/scripts/is-standby.sh pg01
```
**PostgreSQL Role Push:**
```bash
/usr/local/bin/repmgr-push-role.sh <primary|standby>
```
**Atomic write pattern:**
```bash
echo "$ROLE" > /run/pg_roles/$NODE.tmp
mv /run/pg_roles/$NODE.tmp /run/pg_roles/$NODE
```
**Emergency Checks:**
* Verify role files
* Test external check scripts
* Reload HAProxy
* Check keepalived logs
* Push role manually if needed
