# DeltaTor

A patched build of **tor 0.4.9.16** with the DeltaTor conflux extensions: measured-throughput set selection, sliding-window probing, and speed tuning options that are all settable from `torrc`.

This repository is **patches-only**. The pristine tor source lives in `tor-src/`, and CI applies the 53 patches in `patches/` on top of it before building:

- **Windows build** (`windows-build.yml`) — MSYS2/UCRT64
- **Android build** (`android-build.yml`) — NDK cross-build
- **Linux build** (`linux-build.yml`) - Ubuntu x86_64 (static binary)

Ready-made configurations: [`torrc-windows`](torrc-windows), [`torrc-android`](torrc-android) and [`torrc-linux`](torrc-linux). Full change history and design notes for each patch are in `doc/DELTATOR-CHANGES.md` inside the patched tree; prose documentation for every option is in `doc/man/tor.1.txt`.

---

## New torrc parameters

Every parameter below is validated in `src/app/config/config.c`. Unless stated otherwise, **0 means "use the consensus/upstream default"**, so an unmodified `torrc` behaves exactly like vanilla tor.

### Conflux pool and set selection

| Parameter | Range | Default | Meaning |
|---|---|---|---|
| `ConfluxNumSets` | 0–32 | 0 (consensus) | Number of conflux sets kept alive; overrides consensus `cfx_max_prebuilt_set`/`cfx_max_linked_set` |
| `ConfluxNumLinkedSets` | 0–32 | 0 (consensus) | Ceiling on *linked* sets; only binds when below `ConfluxNumSets` |
| `ConfluxNumLegs` | 0–16 | 0 (consensus) | Legs built per set; overrides consensus `cfx_num_legs_set` |
| `ConfluxSetSelection` | 0–6 | 1 | Policy for placing new streams (see modes below) |
| `ConfluxSetRttMax` | ≥ 0 ms | 0 | Skip sets whose best-leg RTT is at/above this (never empties the candidate list) |
| `ConfluxSetRttPct` | 0–100 % | 0 | Restrict new streams to the best N% of sets by RTT (keeps at least one set) |
| `ConfluxDrainPct` | 0–255 | 0 (consensus) | Leg drain percent required before a leg switch; 100 lets a leg be swapped as soon as its in-flight data drains |
| `ConfluxLowExitThreshold` | 0–100 % | 0 (consensus) | Exit-support ratio below which only one prebuilt set is built; `1` keeps the full pool |
| `ConfluxMaxOooqBytes` | ≥ 0 bytes | 0 (consensus) | Max bytes buffered per conflux out-of-order queue before the set is closed. **Shipped: `33554432` (32 MiB)** |
| `ConfluxMaxUnlinkedLegRetry` | 0–255 | 0 (consensus) | Max retries for an unlinked leg before the set gives up |
| `ConfluxMaxLegsSet` | 0 or 3-255 | 0 (consensus) | Max legs a set may link with; `ConfluxNumLegs` is clamped to it |
| `ConfluxExitFile` | path | unset | File of 40-hex exit fingerprints (one per line, `#` comments allowed) used for new conflux sets; reloaded when mtime/size changes |
| `ConfluxExitFileStrict` | 0 or 1 | 0 | 1 = do not launch a new conflux set when no listed exit is usable; 0 = fall back to normal exit selection |

**`ConfluxSetSelection` modes:**

| Value | Behavior |
|---|---|
| 0 | First candidate |
| 1 | Round-robin (upstream default) |
| 2 | Least streams |
| 3 | Fastest by RTT |
| 4 | **Measured throughput** — while any set is unmeasured, 50% of new streams go to the least-used set; once all are measured, 15% exploration goes to the least-used set and the rest is spread in proportion to measured payload throughput (sent + received) |
| 5 | **Measured-throughput-fastest** — same measurement, but *every* new stream goes to the single fastest set (no exploration) |
| 6 | **Hybrid** — behaves exactly like 4 until every set's window is full, then exactly like 5 |

Modes 4/5/6 ignore the RTT filters (`ConfluxSetRttMax`/`ConfluxSetRttPct`); those still apply in modes 0–3 (keep-alive streams bypass them in every mode). The RTT max filter never empties the candidate list: if every set is at/above the threshold, all candidates are kept.

### Sliding-window probing (modes 4, 5, 6)

Throughput is measured as **payload bytes sent + received in a sliding window**: only RELAY_DATA payload is counted (not control cells), and a set's speed is the bytes it exchanged in the last `ConfluxProbeInterval` seconds divided by the effective window length (the elapsed time until the first full window, then the full window). All window time uses a monotonic clock. The window slides on a timer aligned to bucket boundaries at `ConfluxProbeWarmupInterval` granularity (even while the client is idle), and bytes counted between two refreshes are spread evenly over the buckets they belong to. The timer disarms itself when the measured policy is inactive or there are no client sets, and it skips a recovery unlinked set whose conflux object was already updated through its linked set in the same tick.

| Parameter | Range | Default | Meaning |
|---|---|---|---|
| `ConfluxProbeInterval` | 0–3600 s | 0 → **30** | Length of the sliding window. **Shipped value: `180`** |
| `ConfluxProbeWarmupInterval` | 0–3600 s | 0 → single bucket | Bucket/refresh granularity inside the window: the window is recomputed once per bucket on a timer, so ranking changes even while idle. **0 = one bucket covering the whole window** (no intermediate refresh). A value larger than the interval is treated as the whole window. If the interval is not a multiple of the bucket length, the effective window is rounded down to whole buckets so it never exceeds `ConfluxProbeInterval`. **Shipped value: `5`** |
| `ConfluxProbeMinBytes` | 0-100000000 | 0 → **32768** | Minimum payload bytes in the window before a set's estimate is used; **below this the set counts as 0 B/s**. **Shipped value: `8192`** |
| `ConfluxProbeLog` | 0–3 | 0 | Diagnostics for the `confluxmthr` domain: `0` off, `1` log the mechanism (candidate tables only when they change), `2` log *only* those lines (all other tor log lines suppressed, errors kept), `3` quiet — a summary line per minute. Lines can be routed with e.g. `Log [confluxmthr]notice file conflux-probe.log`. **Shipped value: `0`** |
| `ConfluxRttProbeInterval` | 0-3600 s | 0 (off) | Active RTT probe interval for every linked client conflux leg. Each leg gets enough zero-length DATA probe cells (dummy stream id 0xffff) to force a circuit-level SENDME and refresh its RTT even when idle. **Shipped value: `60`** |

Bucket geometry: `tick = warmup` if `0 < warmup ≤ interval`, else `tick = interval` (so `warmup = 0` ⇒ a single bucket); the slot count is `interval / tick` (rounded down), so the ring's actual span never exceeds `ConfluxProbeInterval`. The ring is capped at 1024 buckets — beyond that the buckets are widened instead of allocating more memory.

### Circuit and connection buffering

| Parameter | Range | Default | Meaning |
|---|---|---|---|
| `CircuitCellQueueHigh` | 0–1000 cells | 0 (consensus) | Circuit cell-queue high watermark. **Shipped: `1000`** |
| `CircuitCellQueueLow` | 0–1000 cells | 0 (consensus) | Circuit cell-queue low watermark; must be below `CircuitCellQueueHigh` when both are set. **Shipped: `256`** |
| `OrConnHighWater` | ≥ 0 bytes | 0 (consensus) | OR-connection outbuf high watermark. **Shipped: `262144`** |
| `OrConnLowWater` | ≥ 0 bytes | 0 (consensus) | OR-connection outbuf low watermark; must be below `OrConnHighWater` when both are set. **Shipped: `65536`** |
| `MaxPendingTasksPerCPU` | ≥ 0 | 0 (consensus) | Max CPU-worker crypto tasks queued per CPU. **Shipped: `128`** |

### Congestion control — congestion window

| Parameter | Range | Default | Meaning |
|---|---|---|---|
| `CongestionControlCwndInit` | 0–10000 | 0 (consensus) | Initial congestion window (cells). **Shipped: `300`** |
| `CongestionControlCwndInc` | 0–1000 | 0 (consensus) | Window increase per ACK (cells). **Shipped: `2`** |
| `CongestionControlCwndIncPctSs` | 0–500 % | 0 (consensus) | Window increase percent in slow start. **Shipped: `300`** |
| `CongestionControlCwndIncRate` | 0–250 | 0 (consensus) | ACKs per window increase. **Shipped: `62`** |
| `CongestionControlCwndMin` | 0–1000 cells | 0 (consensus) | Floor of the congestion window. **Shipped: `300`** |

### Congestion control — bandwidth (BDP) estimator

| Parameter | Range | Default | Meaning |
|---|---|---|---|
| `CongestionControlBweMin` | 0–20 SENDMEs | 0 (consensus) | Start bandwidth estimation sooner/later. **Shipped: `1`** |
| `CongestionControlEwmaCwndPct` | 0–255 % | 0 (consensus) | Smoothing across congestion windows of ACKs. **Shipped: `70`** |
| `CongestionControlEwmaMax` | 0–255 | 0 (consensus) | Max smoothing windows. **Shipped: `15`** |
| `CongestionControlEwmaSs` | 0–255 | 0 (consensus) | Smoothing in slow start |
| `CongestionControlRttResetPct` | 0–100 % | 0 (consensus) | RTT-reset threshold percent |

### Congestion control — edge flow control (XOFF/XON)

| Parameter | Range | Default | Meaning |
|---|---|---|---|
| `CongestionControlXoffClient` | 0–10000 | 0 (consensus) | Bytes buffered before the client stream pauses. **Shipped: `1000`** |
| `CongestionControlXoffExit` | 0–10000 | 0 (consensus) | Same, on the exit side |
| `CongestionControlXonChangePct` | 0–99 % | 0 (consensus) | Drain-rate improvement needed to re-open. **Shipped: `15`** |
| `CongestionControlXonRate` | 0–5000 | 0 (consensus) | Drain rate for re-opening |
| `CongestionControlXonEwmaCnt` | 0–100 | 0 (consensus) | XON rate smoothing count |

### Congestion control — Vegas (exit circuits)

| Parameter | Range | Default | Meaning |
|---|---|---|---|
| `CongestionControlVegasAlphaExit` | 0–1000 | 0 (consensus) | Vegas α: queue offset tolerated before backing off. **Shipped: `230`** |
| `CongestionControlVegasBetaExit` | 0–1000 | 0 (consensus) | Vegas β. **Shipped: `300`** |
| `CongestionControlVegasGammaExit` | 0–1000 | 0 (consensus) | Vegas γ (slow start). **Shipped: `230`** |
| `CongestionControlVegasDeltaExit` | 0–65535 | 0 (consensus) | Vegas δ. **Shipped: `380`** |
| `CongestionControlVegasSsCapExit` | 0–1000000 | 0 (consensus) | Slow-start cap on exit circuits. **Shipped: `1200`** |
| `CongestionControlVegasSsMax` | 0–1000000 | 0 (consensus) | Max slow-start window. **Shipped: `8192`** |
| `CongestionControlVegasCwndFullMinPct` | 0–100 % | 0 (consensus) | Minimum "cwnd full" percent. **Shipped: `20`** |
| `CongestionControlVegasCwndFullGap` | 0–1000 | 0 (consensus) | Gap tolerated before "cwnd full". **Shipped: `8`** |
| `CongestionControlVegasCwndFullPerCwnd` | 0–1 | 0 (consensus) | Count the full condition per congestion window |

### Directory, onion service and guard sampling

| Parameter | Range | Default | Meaning |
|---|---|---|---|
| `DirConsensusDiffMaxAge` | 0–8192 h | 0 (consensus) | Max age for which the client requests a consensus diff. **Shipped: `168`** |
| `HsDirSpreadFetch` | 0–128 | 0 (consensus) | HSDirs a client fetches a hidden-service descriptor from. **Shipped: `6`** |
| `HsIntroNumExtra` | 0–128 | 0 (consensus) | Extra introduction points a hidden service publishes. **Shipped: `2`** |
| `GuardMaxSampleSize` | ≥ 0 | 0 (consensus) | Guard sampling: max sample size. **Shipped: `1200`** |
| `GuardMinFilteredSampleSize` | ≥ 0 | 0 (consensus) | Guard sampling: min filtered sample size. **Shipped: `30`** |
| `GuardMaxSampleThresholdPercent` | 0–100 % | 0 (consensus) | Guard sampling: threshold percent |

---

## What the shipped torrc files set

Both `torrc-windows` and `torrc-android` ship the same DeltaTor values (only `SocksTimeout` differs: `120` on Windows, `30` on Android):

```
ConfluxNumSets 32                    ConfluxNumLinkedSets 32
ConfluxNumLegs 4                     ConfluxSetSelection 4
ConfluxProbeInterval 180             ConfluxProbeWarmupInterval 5
ConfluxProbeMinBytes 8192            ConfluxProbeLog 0
ConfluxMaxOooqBytes 33554432         ConfluxRttProbeInterval 5
ConfluxDrainPct 100                  ConfluxLowExitThreshold 1
ConfluxMaxUnlinkedLegRetry 5

CircuitCellQueueHigh 1000            CircuitCellQueueLow 256
OrConnHighWater 262144               OrConnLowWater 65536
MaxPendingTasksPerCPU 128            DirConsensusDiffMaxAge 168

CongestionControlCwndInit 300        CongestionControlCwndInc 2
CongestionControlCwndIncPctSs 300    CongestionControlCwndIncRate 62
CongestionControlCwndMin 300         CongestionControlBweMin 1
CongestionControlEwmaCwndPct 70      CongestionControlEwmaMax 15
CongestionControlXoffClient 1000     CongestionControlXonChangePct 15

CongestionControlVegasAlphaExit 230  CongestionControlVegasBetaExit 300
CongestionControlVegasGammaExit 230  CongestionControlVegasDeltaExit 380
CongestionControlVegasSsCapExit 1200 CongestionControlVegasSsMax 8192
CongestionControlVegasCwndFullMinPct 20 CongestionControlVegasCwndFullGap 8

HsDirSpreadFetch 6                   HsIntroNumExtra 2
GuardMaxSampleSize 1200              GuardMinFilteredSampleSize 30
```

In short: 32 sets × 4 legs, mode **4** (measured bidirectional payload throughput with adaptive exploration: 50% while unmeasured, 15% once measured), a **180-second** sliding window refreshed every **5 seconds**, sets below **8 KiB** of payload traffic counting as 0 B/s, active RTT probing every **5 seconds**, plus buffer/congestion/Vegas tuning biased for throughput on high-latency links.

---

## Other DeltaTor additions (not torrc parameters)

- **`CONFLUX` control command** — `CONFLUX QUERY` (per-leg state, RTT, streams, bytes), `CONFLUX ADD <set-id>` (launch a replacement leg), `CONFLUX SET <n>` (override legs-per-set at runtime).
- **Keep-alive spread** — SOCKS5 usernames equal to `deltator-keepalive` bypass the RTT filters and go to the set with the fewest cumulative streams, keeping every set exercised.
- **Per-set accounting** — `total_streams`, `bytes_sent`, `bytes_recv` on each conflux object.
- **Active RTT probing** — `ConfluxRttProbeInterval` periodically sends zero-length DATA probe cells on every linked client conflux leg so stock exits return a circuit-level SENDME and refresh `leg->circ_rtts_usec` even on idle legs (see `CONFLUX QUERY`).
- **Launch-budget refund** and **set rebuild after sole-leg close** — deliberate leg closes refund their launch slot and surviving sets relaunch/rebuild, so a long-lived client never exhausts its leg budget.
- **TLS ClientHello fragmentation** — client TLS handshakes split the ClientHello into several small TLS records (with TCP_NODELAY) so DPI cannot parse the whole handshake/SNI in one record; always on, no torrc option.
- **ClientHello SNI pool** — client TLS handshakes use a random SNI from a built-in pool of common whitelisted domains instead of a random `www.<random>.com` host; always on, no torrc option.
- **Chrome-like TLS fingerprint** — client TLS handshakes use Chrome-like cipher suites, groups, ALPN (`h2,http/1.1`), signature algorithms and OCSP request; always on, no torrc option.
- **GREASE extensions** — client ClientHello carries two random-sized GREASE custom extensions (padding and a small random one); always on, no torrc option.
- **ClientHello padding and randomized TLS record sizes** — a random 256–512 byte GREASE extension pads the ClientHello, and the fragmented records after the 6/32-byte prefix use random 16–32 byte lengths; always on, no torrc option.
- **Plumbing next to `tor.exe`** — paths (DataDirectory, transports, GeoIP) resolve relative to the executable.

## Building

CI does the building; locally you can reproduce it by applying the patches to `tor-src/` in order:

```sh
for p in patches/*.patch; do git apply --whitespace=nowarn "$p"; done
```

The patches apply cleanly to pristine tor 0.4.9.16 (verified for all 52).
