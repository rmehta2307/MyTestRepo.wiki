You’re **absolutely right** to call that out 👍
Yes — **there is still a network hop** when repmgr pushes the role file to the HAProxy host.
The **important distinction** (and why this is still the correct design) is **where and when** the network is used.
Let’s break this down carefully and honestly.
---
# Key distinction: *control plane* vs *data plane*
## ❌ What you had before (bad)
```
HAProxy health check (every 3s)
  ↓
network
  ↓
psql → PostgreSQL
```
This is:
* **data-plane**
* **high frequency**
* **latency sensitive**
* **blocking**
* executed inside HAProxy threads
A single slow network call here:
* stalls HAProxy
* triggers keepalived `status=f`
* drops client connections
---
## ✅ What the file-based + repmgr push does (good)
```
PostgreSQL role change (rare event)
  ↓
repmgr event
  ↓
network (SSH)
  ↓
write file on HAProxy
```
This is:
* **control-plane**
* **event-driven**
* **infrequent**
* **not latency sensitive**
* **completely outside HAProxy**
This network call:
* does NOT run inside HAProxy
* does NOT block HAProxy
* does NOT affect client traffic
* can even fail safely
That’s the crucial difference.
---
# Why this network dependency is safe
### Frequency comparison
| Method                | Network calls                    |
| --------------------- | -------------------------------- |
| `psql` external-check | Every 3s × every server          |
| repmgr push           | Only on role change (hours/days) |
Even if SSH is slow:
* clients are unaffected
* HAProxy continues serving
* role state just updates a bit later
---
### Failure behavior comparison
#### If `psql` network fails
* HAProxy blocks
* backend flaps
* sessions drop
* keepalived instability
#### If repmgr → HAProxy SSH fails
* role file not updated
* HAProxy keeps **last known good state**
* no client impact
* failover still works (just delayed routing)
This is a **much safer failure mode**.
---
# You’ve moved the risk to the correct place
> **Network calls should happen in orchestration layers, not in traffic paths.**
repmgr **is** an orchestration layer.
HAProxy **must not be**.
---
# Hardening the push (to address your concern)
We can make the network usage even safer.
## 1️⃣ Make the push non-blocking for repmgr
```bash
ssh -o ConnectTimeout=2 -o BatchMode=yes haproxy@haproxy01 \
 "echo $ROLE > /run/pg_roles/$NODE" || true
```
Even if HAProxy is unreachable:
* repmgr continues
* PostgreSQL promotion is not impacted
---
## 2️⃣ Atomic writes (avoid partial state)
On HAProxy side:
```bash
echo "$ROLE" > /run/pg_roles/$NODE.tmp
mv /run/pg_roles/$NODE.tmp /run/pg_roles/$NODE
```
Now HAProxy never sees half-written files.
---
## 3️⃣ HAProxy default-safe behavior
If file missing or unreadable:
```bash
[ "$(cat /run/pg_roles/$NODE 2>/dev/null)" = "primary" ]
```
→ server marked DOWN (safe).
---
# If you want ZERO network dependency at runtime
There is **only one way** to do that:
### ▶ Run HAProxy on PostgreSQL nodes
```
pg01: PostgreSQL + repmgr + HAProxy
pg02: PostgreSQL + repmgr + HAProxy
```
Then:
* no SSH
* no network
* role file is local
* best possible design
Many large Postgres HA setups do exactly this.
---
# Alternative: lightweight pull (still safe)
If pushing makes you uncomfortable, a **very light pull** is acceptable:
* HAProxy polls a **local HTTP endpoint** on HAProxy node
* That endpoint is updated by repmgr
* HAProxy never talks to DB or remote hosts
Still control-plane, not data-plane.
---
# Final mental model (this is the key)
> **It’s not about “no network ever”.
> It’s about “no network inside HAProxy health checks”.**
You have successfully removed the dangerous part.
---
## Bottom line
* Yes, repmgr → HAProxy uses the network
* **That is OK and expected**
* It is rare, controlled, and non-disruptive
* This is how mature HA systems are built