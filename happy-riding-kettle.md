# Commit & Push: Network Overview & Log Overview Rewrite

## Task
Commit the NetworkOverview.tsx and LogOverview.tsx rewrites locally with a detailed commit message, then push to GitHub on `ui-rewrite-v1`.

## Files
- `src/renderer/src/components/ssh/diagnostics/NetworkOverview.tsx` (modified, +677/-137)
- `src/renderer/src/components/ssh/diagnostics/LogOverview.tsx` (modified, +676/-200)

## Context

The Network Overview and Log Overview composite panels are currently passive — they only read from `useDiagnosticsVizStore.history`, which is empty unless the user manually executes each individual command elsewhere. Result: every section shows "NO DATA — RUN [command]" and the section headers are plain `<div>` elements that cannot be clicked. The user wants these panels to be the most powerful, data-rich engineering interfaces in the app, with auto-fetching, clickable sections, deep Linux metrics, and minimal animations.

## Critical Bug: `setDiagnostic()` resets `activeComposite`

In `diagnostics-viz-store.ts:63`, `setDiagnostic()` sets `activeComposite: null`. If the composites call `setDiagnostic()` during auto-fetch, the composite view would close itself. **Solution**: composites store ALL fetched data in local React state only. They read from the viz store history for initial pre-population, but never write back during auto-fetch.

---

## Files Modified (2 files only)

| File | Action | Size |
|------|--------|------|
| `src/renderer/src/components/ssh/diagnostics/NetworkOverview.tsx` | Complete rewrite | 137 → ~450 lines |
| `src/renderer/src/components/ssh/diagnostics/LogOverview.tsx` | Complete rewrite | 200 → ~400 lines |

No store changes. No new files. No new parser registry entries.

---

## Shared Patterns (implemented inline in both files)

### SectionState type
```typescript
interface SectionState<T> {
  loading: boolean
  error: string | null
  data: T | null
  fetchedAt: number | null
}
```

### SectionHeader (clickable, with refresh button)
```
[SECTION LABEL (clickable)]           [12:34:56] [↻]
```
- Label text: shows "FETCHING..." in amber when loading, section name otherwise
- Timestamp: shows when data was last fetched
- ↻ button: triggers per-section re-fetch
- Entire label is clickable to refresh

### Auto-fetch on mount
- `useEffect([], ...)` calls `fetchAllSections()`
- Guards against disconnected server: shows "SERVER NOT CONNECTED" if server is down
- Uses `mountedRef` pattern to prevent state updates after unmount
- Each section fetches independently via `Promise.allSettled` — one failing section doesn't block others
- Server resolved from `useSSHStore.getState().selectedServerId` (for 'both', uses first server)

### Animations: MINIMAL
- Remove ALL `<AnimationWrapper>` wrappers — sections render instantly
- Only visual effect: `opacity: 0.4 → 1` with `transition: opacity 150ms linear` when data arrives
- No staggered delays, no slide-up, no fade sequences

---

## PART 1: NetworkOverview.tsx — 8 Sections

### Section 1: INTERFACES
**Commands**: `ip addr`, `ip -s link`
- **ip addr** → existing parser (`parseCommandOutput`) → `IpAddrData`
- **ip -s link** → new inline parser `parseIpLinkStats()` → per-interface RX/TX bytes, packets, errors, drops

**Display**:
- Summary: TOTAL / UP / DOWN (MetricRow, UP=green, DOWN=red)
- Per-interface block (dashed separator between):
  - Name, state badge (UP/DOWN), MTU, MAC
  - IPv4 and IPv6 addresses
  - RX: bytes, packets, errors, drops
  - TX: bytes, packets, errors, drops
  - Errors/drops > 0 highlighted red

### Section 2: TCP STATE MACHINE
**Command**: `ss -s`
- New inline parser `parseSsStats()` — NOT the existing netstat parser (different format)

**Display**:
- Summary: Total / TCP / UDP / RAW / FRAG socket counts
- TCP state breakdown: each state with count and color from `SOCKET_STATE_COLORS`
  - ESTABLISHED (cyan), LISTEN (green), TIME_WAIT (amber), CLOSE_WAIT (red)
  - SYN_SENT, SYN_RECV, FIN_WAIT_1, FIN_WAIT_2, CLOSING, LAST_ACK, CLOSED (tertiary)
- CLOSE_WAIT > 3: amber alert. > 10: red alert ("POSSIBLE SOCKET LEAK")

### Section 3: CONNECTIONS
**Command**: `ss -tlnp`
- Existing parser → `NetstatData`

**Display**:
- Total socket count
- Top 5 listeners: local address, PID/program
- State distribution: colored counts inline
- TIME_WAIT and CLOSE_WAIT counts as separate MetricRows if > 0

### Section 4: OPEN FILE DESCRIPTORS
**Command**: `lsof -i -P -n`
- Existing parser → `LsofData`

**Display**:
- Totals: TOTAL / LISTEN / ESTAB / OTHER
- Top 5 processes by FD count (from `byProcess[]`)
- Listening ports table (from `byPort[]`, top 8)

### Section 5: TCP RETRANSMITS
**Command**: `cat /proc/net/snmp | grep -A1 Tcp:`
- New inline parser `parseTcpSnmp()` → `TcpSnmpStats`

**Display**:
- ActiveOpens, PassiveOpens, RetransSegs, InErrs, OutRsts as MetricRow
- Retransmit ratio: `retransSegs / outSegs * 100` as GaugeBar
  - green: < 1%, amber: 1-5%, red: > 5%

### Section 6: CONNTRACK
**Command**: `cat /proc/sys/net/netfilter/nf_conntrack_count 2>/dev/null; cat /proc/sys/net/netfilter/nf_conntrack_max 2>/dev/null`
- New inline parser `parseConntrack()` → `ConntrackStats`

**Display**:
- COUNT / MAX as MetricRow
- Usage gauge: GaugeBar with `count/max * 100`
- > 80%: AlertBox "CONNTRACK TABLE >80% FULL"
- If command fails (no conntrack module): show "N/A — CONNTRACK NOT AVAILABLE"

### Section 7: DNS
**Commands**: `dig google.com`, `cat /etc/resolv.conf 2>/dev/null | grep nameserver`
- **dig** → existing parser → `DigData`
- **resolv.conf** → new inline parser `parseResolverConf()` → nameserver list

**Display**:
- STATUS: NOERROR (green) / NXDOMAIN (red) / SERVFAIL (red)
- QUERY TIME: ms (green <50, amber <200, red ≥200)
- SERVER: the DNS server used
- NAMESERVERS: from resolv.conf
- Answer records: name, type, TTL, value

### Section 8: ROUTING TABLE
**Command**: `ip route show`
- New inline parser `parseIpRoute()` → `RouteInfo`

**Display**:
- DEFAULT GW: gateway IP
- INTERFACE: device name
- METRIC: route metric
- ROUTES: total route count

### Health Verdict
Aggregate score computed from all available data:
- Interface down: +2
- CLOSE_WAIT > 10: +3, > 3: +1
- FDs > 500: +1
- DNS != NOERROR: +2
- Retransmit ratio > 5%: +2, > 1%: +1
- Conntrack > 80%: +2
- Section errors: +1 each

StateBadge: healthy / warning / critical

---

## PART 2: LogOverview.tsx — 6 Sections

### Section 1: JOURNAL
**Commands**: `journalctl -n 50 --no-pager`, `journalctl --disk-usage`
- **journalctl** → existing parser → `JournalData`
- **disk-usage** → new inline parser `parseJournalDiskUsage()`

**Display**:
- ENTRIES: total count
- DISK USAGE: journal disk space
- Severity distribution: interactive filter badges (preserved from current code)
  - Each severity as a clickable button, toggling the `journalFilter` in the viz store
- Unit badges: top 8 units as clickable toggle buttons
- ERROR RATE: count of err/crit/alert/emerg in 50 entries
- Last 10 entries inline:
  ```
  [sev-color dot] [timestamp] [unit] message (truncated ~60 chars)
  ```
- AlertBox if errors > 0

### Section 2: FAILED UNITS
**Command**: `systemctl --failed --no-pager --no-legend`
- New inline parser `parseFailedUnits()` → `FailedUnit[]`

**Display**:
- If none: StateBadge "NO FAILED UNITS" (green)
- If failed: AlertBox severity=critical listing each unit:
  - UNIT name, ACTIVE state, SUB state
- Failed count as MetricRow in red

### Section 3: RECENT AUTH
**Command**: `journalctl _SYSTEMD_UNIT=sshd.service -n 20 --no-pager`
- New inline parser `parseAuthEvents()` → `AuthEvent[]`

**Display**:
- Summary: ACCEPTED count (green), FAILED count (red)
- Last 15 events as compact list:
  - Accepted: green text
  - Failed: red text
  - Other: ghost text
  - Each line: [type] [user]@[from] [timestamp]
- FAILED > 5: AlertBox "MULTIPLE FAILED AUTH ATTEMPTS"

### Section 4: KERNEL MESSAGES
**Command**: `dmesg --level=err,warn -T | tail -50`
- Existing parser → `DmesgData`

**Display**:
- ENTRIES count
- Severity breakdown: colored counts inline
- Category breakdown: storage / network / memory / hardware / security / general
- Last 8 entries inline:
  ```
  [sev-color dot] [timestamp] [category] message (truncated ~50 chars)
  ```
- AlertBox for OOM kill, hardware error, storage error

### Section 5: BOOT HISTORY
**Command**: `last reboot --time-format iso 2>/dev/null | head -5`
- New inline parser `parseBootHistory()` → `BootEntry[]`

**Display**:
- Up to 5 recent boot timestamps as MetricRow entries
- If empty/failed: "N/A"

### Section 6: SYSTEMD OVERVIEW
**Commands**: `systemctl list-units --type=service --state=running --no-pager --no-legend | wc -l`, `systemctl list-units --type=service --state=failed --no-pager --no-legend | wc -l`
- New inline parser `parseSystemdOverview()` → `SystemdOverview`

**Display**:
- RUNNING: count (green)
- FAILED: count (red if > 0)
- If failed > 0: AlertBox severity=warning

### Health Verdict
Aggregate score:
- Journal errors > 10: +3, > 0: +1
- Dmesg errors: +2
- OOM kill: +3
- Hardware error: +3
- Failed units > 0: +3
- Failed auth > 5: +2, > 0: +1
- Failed systemd services > 0: +2
- Section errors: +1 each

StateBadge: healthy / warning / critical

---

## Implementation Sequence

1. **NetworkOverview.tsx**: Clear and rewrite with 8 sections, 6 inline parsers, auto-fetch, clickable headers
2. **LogOverview.tsx**: Clear and rewrite with 6 sections, 5 inline parsers, auto-fetch, clickable headers, journal filter integration
3. **TypeScript check**: `npx tsc --noEmit -p tsconfig.web.json 2>&1 | grep "diagnostics/"`
4. **Build**: `npm run build`
5. **Visual verification**: Run app, navigate to SSH panel, open Network Overview and Log Overview

## Verification

1. Open app → SSH panel → click NET or LOG overview button in CommandBar
2. Verify: all sections auto-populate when server is connected (no "NO DATA" messages)
3. Click any section header → verify it re-fetches that section independently
4. Click ↻ button → verify independent section refresh with timestamp update
5. Disconnect server → verify "SERVER NOT CONNECTED" state renders
6. Verify: no staggered animations, sections render instantly
7. Verify: health verdict updates based on aggregate data
8. Verify: TypeScript compiles clean, build succeeds
