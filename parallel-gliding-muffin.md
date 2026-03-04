# SSH Connection Termination: Root Cause Analysis & Fix

## Context

SSH connections to remote Linode servers (linode-sydney, linode-southeast) are terminating despite a three-layer persistence architecture: SSH keepalive settings, iTerm2 idle keepalive, and tmux session isolation. The SSH config includes `ServerAliveInterval 60` and `ServerAliveCountMax 1440`, intended to create a 24-hour tolerance window. Despite this, the SSH transport itself is dying.

---

## Root Cause: Three Compounding Errors

### Error 1 (CRITICAL): `networkoversleep 0` — Never Applied

**File:** `ssh-session-persistence-engineering-doc.md`, Section 3.3

The engineering doc explicitly documents this as a **pending manual action that was never executed**:

```bash
sudo pmset -a networkoversleep 1   # <-- NEVER RUN
```

Current state: `networkoversleep 0` — macOS is **allowed to power down the NIC during display sleep**. When the display sleeps after 60 minutes of idle:

1. NIC powers down (WiFi disassociates)
2. All TCP connections become orphaned — no packets can be sent or received
3. On wake, NIC re-initializes (potentially new DHCP lease/IP)
4. Old TCP connections are dead — `RST` or `ECONNRESET` on next I/O
5. SSH detects broken socket and terminates immediately

The entire keepalive architecture (`ServerAliveInterval`, `TCPKeepAlive`, iTerm2 NUL bytes) **requires an active NIC to function**. With the NIC powered off, none of these mitigations can send packets.

---

### Error 2 (SIGNIFICANT): `TCPKeepAlive yes` — Actively Harmful

**File:** `~/.ssh/config`, lines 10, 21, 30

`TCPKeepAlive yes` sets `SO_KEEPALIVE` on the SSH socket, enabling OS-level TCP keepalive. This **undermines** the SSH-level `ServerAliveCountMax` tolerance:

**How `ServerAliveCountMax 1440` is supposed to work:**
- SSH sends a probe every 60 seconds
- If no response, increment a counter
- After 1440 consecutive failures (24 hours), terminate
- Between failures, the connection stays open — allowing recovery if the network comes back

**How `TCPKeepAlive yes` breaks this:**
- The OS TCP stack independently monitors the socket
- macOS TCP keepalive defaults: `keepidle=7200s`, `keepintvl=75s`, `keepcnt=8`
- If the TCP stack detects a dead peer (RST received, or 8 failed probes after idle), it **closes the socket at the OS level**
- SSH gets `ECONNRESET` or `EPIPE` — the connection dies **immediately**
- `ServerAliveCountMax 1440` never gets to count because the socket was yanked out from under it

**The OpenSSH man page explicitly warns about this:**
> "If TCP keepalives are enabled, connections will die if the route is down temporarily"

With `TCPKeepAlive no`, the SSH-level keepalive is the sole arbiter of connection liveness, giving the full tolerance window.

---

### Error 3 (CONCEPTUAL): The "24-Hour Timer" Is a Misconception

`ServerAliveInterval 60 * ServerAliveCountMax 1440 = 86400 seconds = 24 hours`

This 24-hour window **only applies in one specific scenario**: the network is up, packets can be sent, but the remote SSH server is not responding (e.g., server is overloaded, sshd is hung).

It does **NOT** apply when:
- The TCP connection is broken (sleep/wake, network change) — SSH gets an immediate error, no counting happens
- The NIC is off (display sleep with `networkoversleep 0`) — no packets can be sent at all
- TCP keepalive closes the socket first — SSH never gets to count

The actual tolerance during sleep/wake is: **zero seconds**. The connection dies the instant SSH attempts I/O on the broken socket after wake.

---

## Fix Plan

### Fix 1: Apply `networkoversleep 1` (requires sudo)

```bash
sudo pmset -a networkoversleep 1
```

Verify:
```bash
pmset -g | grep networkoversleep
# Expected: networkoversleep     1
```

This keeps the NIC powered during display sleep, allowing keepalive packets to flow.

### Fix 2: Change `TCPKeepAlive yes` to `TCPKeepAlive no`

**File:** `~/.ssh/config`

Change all three occurrences (lines 10, 21, 30) from:
```
TCPKeepAlive yes
```
to:
```
TCPKeepAlive no
```

This ensures the SSH-level `ServerAliveInterval`/`ServerAliveCountMax` is the sole mechanism controlling connection lifetime, giving the full 24-hour tolerance for transient network issues.

### Fix 3: Update the engineering doc

**File:** `~/.ssh/ssh-session-persistence-engineering-doc.md`

- Document the `TCPKeepAlive` change and reasoning
- Mark `networkoversleep 1` as applied (after execution)
- Add a note clarifying when `ServerAliveCountMax` actually provides tolerance vs when it doesn't

---

## Verification

1. **After Fix 1:** `pmset -g | grep networkoversleep` should show `1`
2. **After Fix 2:** `ssh -G linode-sydney | grep tcpkeepalive` should show `no`
3. **End-to-end test:** Connect via SSH, let display sleep for > 10 minutes, wake — connection should survive
4. **Transient network test:** Connect, briefly disable WiFi for 30 seconds, re-enable — SSH should recover (ServerAliveCountMax provides the grace period now that TCPKeepAlive isn't killing the socket)

## Files to Modify

- `~/.ssh/config` — change `TCPKeepAlive yes` to `TCPKeepAlive no` (3 occurrences)
- `~/.ssh/ssh-session-persistence-engineering-doc.md` — document the fix
- System setting: `sudo pmset -a networkoversleep 1`
