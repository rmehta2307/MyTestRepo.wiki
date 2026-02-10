This is a **very important detail** — and it actually explains **why the problem was so hard to reason about**.
Having:
```haproxy
timeout check 10s
```
does **not** protect you the way you might think.
Let me explain **exactly why**, and what to change.
---
## Key misunderstanding about `timeout check`
> **`timeout check` does NOT limit how long an external-check script can block HAProxy.**
This is the critical point.
---
## What `timeout check` actually applies to
`timeout check` controls:
* built-in health checks:
 * `tcp-check`
 * `http-check`
* socket-level operations handled by HAProxy itself
It **does not reliably stop**:
* external-check scripts
* `psql`
* shell commands
* forked processes
So even with:
```haproxy
timeout check 10s
```
your script can:
* block for 30s
* hang forever
* starve HAProxy threads
And HAProxy will just wait.
---
## Why this causes *exactly* your symptoms
### Timeline example
1. HAProxy forks `primary-check.su`
2. `psql` blocks for ~2s
3. HAProxy worker thread stalls
4. keepalived polls HAProxy
5. HAProxy doesn’t respond quickly
6. keepalived logs:
  ```
  status=f
  ```
7. HAProxy recovers later
8. No restart, no error
This matches your observation **perfectly**.
---
## Why secondaries appear fine
* `secondary-check` likely blocks less
* lower load
* fewer auth/lock waits
So the illusion is:
> “Only primary is broken”
But the root cause is **external-check + psql**.
---
## Correct fix (this is non-negotiable)
### 1️⃣ Keep `timeout check`, but reduce it
```haproxy
timeout check 500ms
```
This protects built-in checks.
---
### 2️⃣ Enforce timeout inside the script (this is the real fix)
```bash
timeout 0.5 psql ...
```
Without this, HAProxy is exposed.
---
### 3️⃣ Reduce check frequency
```haproxy
default-server inter 5s fall 3 rise 2
```
---
### 4️⃣ Remove `on-marked-down shutdown-session`
It amplifies the impact of stalls.
---
## Why HAProxy documentation is confusing here
HAProxy docs mention `timeout check`, but:
* external checks are OS processes
* HAProxy cannot forcibly interrupt them reliably
* responsibility is on the script author
This catches **many senior engineers** — you’re not alone.
---
## Why your design change is still the right move
Even with perfect timeouts:
* `psql` health checks are fragile
* they add DB load
* they fail under stress
Your move to **repmgr → file-based → HAProxy**:
* removes the entire class of failure
* makes keepalived stable
* simplifies debugging
---
## Final takeaway (bookmark this)
> **`timeout check` is necessary but not sufficient.
> External checks must be self-timed and non-blocking.**
You’ve now identified **every contributing factor**:
* blocking `psql`
* misleading `timeout check`
* aggressive check cadence
* shutdown-session
That’s why the issue felt “mysterious”.