# Measuring what a cross-host tunnel costs

Status: **instrument built and tested; the PLANNER TERM built 2026-12-30; the
paid run is not authorised.**
Date: 2026-10-28, planner term appended 2026-12-30

---

## 1. Why this is being measured

`max_vm_per_vcpu: 0.75` (`gpufab-platform/tools/gcp_catalog.yaml`) was calibrated
on **S1 — 48 switch VMs on one 64-vCPU host with zero cross-host links.** That is
the only rung ever actually built. Every rung above it already *plans*
cross-host links:

| rung | fleet_machine | hosts | local links | **cross-host links** |
|---|---|---|---|---|
| s0-64 | n2-highmem-64 | 1 | 225 | **0** |
| s1-512 | n2-highmem-64 | 1 | 1466 | **0** |
| s2-1024 | n2-highmem-64 | 3 | 2932 | **400** |
| s3-4096 | n2-standard-80 | 5 | 11730 | **800** |
| s4-10240 | n2-standard-80 | 11 | 28965 | **2000** |
| s5-32768 | n2-standard-80 | 35 | 92460 | **6800** |

(Derived by executing `fabric_model.place()`, 2026-10-28.)

**Nothing charges those crossings.** The bound has no tunnel term;
`place()` computes its VM budget at `fabric_model.py:1241` *before* any
assignment exists, while the crossing count is only known at `:1337` *after* all
of it; and that count is returned as a **bare total** with no per-host
breakdown, so there is currently nothing to charge a host *with*.

> **Resolved 2026-12-30 — §9 below.** `crossing_links(model, assign)` is now the
> one derivation of what crosses and where it lands, `place()` returns the
> per-host endpoint count, and the packing runs inside a fixed-point loop so a
> charge computed *after* an assignment can constrain the assignment. What is
> still missing is the charge itself, which is this document's measurement.

So this is not a question about a hypothetical pod split. It is an uncharged
term in the capacity model of the ladder we already intend to build.

## 2. Why the obvious measurement returns the wrong answer

The `vxlan-stitch` datapath is entirely in the host kernel:

```
guest tap → veth ve-<node>_<iface> → tc ingress mirred redirect
          → vxlan netdev vx-<node>_<iface> → UDP encap → underlay NIC
```

Not one step is attributable to a process. `top`, `docker stats` and per-container
cgroup CPU accounting all show approximately nothing, so a probe built on process
CPU reports that tunnels are **free** — confidently, and wrongly. That is
CLAUDE.md §3's failure mode exactly: the system does the wrong thing and reports
success.

The cost lands in **softirq + system + irq jiffies on the host**
(`/proc/stat`). The ceiling shows up as **NAPI budget exhaustion**
(`/proc/net/softnet_stat` `time_squeeze`). The silent-loss mode shows up in the
**mirred action's own `Sent … (dropped …)` statistics**, which nothing in this
codebase read before `tools/tunnel_cost.py`.

## 3. Two costs, never one number

| | scales with | paid when |
|---|---|---|
| **Structural** | tunnel **count** | always — a netdev, two tc filters, a neighbour entry each |
| **Per-packet** | packet **rate** | only under load |

Conflating them is how a capacity model goes wrong at the rung nobody tested.
And the per-packet term must be expressed **per packet, not per gigabit**: this
fabric's cross-host traffic is control plane (BGP updates, EVPN routes), so a
per-gigabit figure flatters the substrate by orders of magnitude.

## 4. What is being differenced — and why it is not "tunnel vs nothing"

Splitting a pod, or spreading a fabric, does **not add links. It converts local
ones.** The cost that matters is therefore the delta between carrying a given
link as a local veth and carrying the same link as a stitched tunnel. A figure
measured against an idle host charges the substrate for the whole cost of moving
the packet — which the fabric pays either way — and overstates the charge.

`tools/tunnel_cost.py` requires three conditions and refuses to produce a cost
without all three: `idle` (the host's own kernel floor and the structural
sweep), `local` (the load over a veth), `tunnel` (the same load over a stitch).

## 5. THE EXPERIMENT — one fabric, two placements

`s1-512-small` has 59 switch VMs (2 pods of 26, plus 7 cores). Changing only its
`placement.fleet_machine` moves it between a one-host and a two-host placement,
**with the device set, the BGP session count and the link set all identical**:

| arm | machine | hosts | switch VMs/host | local links | **cross-host** |
|---|---|---|---|---|---|
| **A** | 1 × n2-standard-80 | 1 | 59 | 1914 | **0** |
| **B** | 2 × n2-standard-80 | 2 | 30 / 29 | 1690 | **224** |
| **C** | 2 × n2-standard-48 | 2 | 30 / 29 | 1690 | **224** |

The only difference between A and B is that **224 links moved from veth to
vxlan-stitch**. Difference the host kernel CPU, normalise per packet, divide by
224 → the per-tunnel charge **at real fabric load**.

This is strictly better than a synthetic load test, for three reasons:

1. It measures the real control-plane traffic, not an invented flow.
2. **It needs no `pps_per_tunnel` input** — the fabric supplies its own load, so
   the one unmeasured number that would otherwise gate the decision disappears.
3. It *is* a split, so it answers the question directly rather than by inference.

**A vs B** isolates the tunnel cost on identical hardware. **B vs C** then says
whether the smaller, cheaper host can carry it.

### Residual confounders, stated rather than claimed away

- **Guest density differs between arms** (A: 59/80 = 0.74; B: 30/80 = 0.375).
  Per-packet normalisation handles the load difference, but contention regimes
  are not identical. Arm C is closer to A on density (0.625) at the cost of
  changing the machine type, which is why both B and C are worth running.
- **The saturation ceiling does not transfer between machine sizes.** NIC queue
  count scales with vCPU, so a ceiling observed on one machine says nothing
  about another. Per-packet *cost* does transfer within the N2 family.
- **Offload state** (`tx-udp_tnl-segmentation`, GRO) swings the per-byte figure
  by about an order of magnitude and is recorded with every sample.
- **Steal** on a shared GCE host is the hypervisor's cost, not the tunnel's;
  recorded, and bounded at 2% by a declared threshold.

### Spend

On-demand: A $3.88/h, B $7.76/h, C $4.66/h. Spot: $1.36 / $2.72 / $1.64.
Three arms at roughly 2h each ≈ **$33 on demand, ≈ $11 spot.**

## 6. What is built, and what is not

**Built and proven (host-free):**

- `gpufab-platform/tools/tunnel_cost.py` — the single derivation. Parsers for
  `/proc/stat`, `/proc/net/softnet_stat`, `ip -s -d link show` (text form — `ip
  -j` emits malformed JSON for a VXLAN device on the iproute2 the fabric hosts
  run), `tc -s filter show` mirred statistics, `ethtool -k`. Differencing, the
  structural least-squares fit, the per-packet delta, the planner charge, an
  11-leg table and a PROVEN / NOT-PROVEN / UNREADABLE verdict.
- `gpufab-platform/tests/t122-tunnel-cost.sh` — 46 assertions. Every figure in
  closed form against synthetic `/proc/stat`; every refusal; contamination
  (squeeze, drops, steal, unrecorded offload) as findings rather than data.
- `gpufab-platform/deploy/checks/tunnel-cost-probe.sh` — contract, host
  lifecycle (delegated to `a4-host.sh`), sampler contract, `plan` mode that
  states the spend and creates nothing.

**Deliberately refusing rather than guessing:**

- `USER_HZ` is **measured** from the samples (summed jiffies / nproc / window)
  and the same arithmetic is the consistency check on the window. A window that
  cannot be reconciled with its own duration is rejected, not scaled.
- `pps_per_tunnel` has **no default**. Supplied only by a fabric measurement;
  until then `PLANNER_CHARGE` and `BOUND_SURVIVES` stay `NOT-ASSERTED` and the
  verdict cannot be PROVEN. The §5 experiment removes this need entirely.
- A tunnel measuring **cheaper** than a veth is reported as not credible, never
  clamped to zero — clamping would publish "tunnels are free" from a broken run.
- Format coverage comes only from **real captures** in
  `tests/fixtures/tunnelcost-*`. t122 SKIPs loudly while they are absent rather
  than passing: a hand-written fixture asserting a format nobody has seen is how
  `ip -j`'s malformed VXLAN JSON got as far as it did.

**Not built:** the lab build, the forwarding proof
(`tunnel_check.py` + `df_probe.py`), and the load drive — gates 2–4 of the
probe. It tears both hosts down and VOIDs rather than improvising them, because
a paid run with unwritten middle gates produces exactly the
plausible-but-unfounded number the contract exists to prevent.

## 7. Open defects found while building this

1. ~~**`tools/gpufab.py:449-458` is a second, independent derivation of host VM
   capacity.**~~ **FIXED 2026-12-30.** The switch term now reads
   `fabric_model.max_vm_per_vcpu()`; the oversub factor keeps its non-switch
   terms. Numerically identical on all five legacy profiles (45/27/45/18/47
   vCPU), so nothing moved today and it tracks the catalog from now on. There is
   deliberately NO substrate term there: the legacy CLI refuses any profile
   carrying `fabric.regions`, so it cannot express a multi-host placement and
   terminates no tunnels — a term keyed on a count that schema never produces
   would be dead code wearing coverage's clothes. t105 §7e asserts the authority
   behaviourally, by moving the bound and watching the recommendation move.
   ORIGINAL TEXT: It derives from `sonic_vm.vcpu = 2` and `sizing.cpu_oversub = 1.5`
   → 0.75 VM/vCPU — numerically identical to `max_vm_per_vcpu`, arrived at from
   two unrelated numbers, and it never reads the catalog. Both inputs are
   profile-overridable. It feeds `gcp.machine_type: None  # auto-pick`. A tunnel
   term added to the catalog and to `place()` would leave the machine recommender
   permanently pre-tunnel and `verify.sh` would stay green. Violates §3 rule 3.
2. **Nothing asserts `placement.fleet_machine` == terraform's
   `fabric_machine_type`.** There are *four* independent machine-type defaults:
   `terraform/fabric.tf:75` (n2-highmem-64), s3/s4/s5 profiles (n2-standard-80),
   `terraform/stage-c/variables.tf:26` (n2-standard-96),
   `deploy/checks/a4-host.sh:30` (n2-highmem-32). `fabric.tf:70-73` states the
   hazard in a **comment and nowhere else**. `fabric_host_count` defaults to 1
   against measured placements of 3 (s2) and 5 (s3).
3. **All four `scale-small` profiles are unplaceable as committed.** They declare
   `fleet_machine: n2-highmem-16` (admits 12 VMs at the bound) against pods of 26
   switch VMs, so `place()` refuses every one of them.
4. ~~**The crossing predicate `assign[a] != assign[b]` is written out five
   times.**~~ **FIXED 2026-12-30.** `fabric_model.crossing_links(model, assign)`
   exists and is what `place()` uses; it returns the total, the per-host
   endpoints, the busiest host and the number of links EXAMINED (zero being a
   failure, never "nothing crosses"). One copy stays, with a comment saying why:
   `clab/gen_topology.py` tests the same predicate over **NetBox's cable set**
   rather than the model's links, because the renderer's authority is the SoT.
   Two readings of two different data sources are not one derivation duplicated.
5. ~~**`GPUFAB_MAX_VM_PER_VCPU` overrides the gate but not the planner.**~~
   **FIXED 2026-12-30.** `max_vm_per_vcpu()` honours it, and an unreadable value
   REFUSES rather than falling back to the catalog silently — an operator's
   intent is not discarded without a word. `GPUFAB_CATALOG` now reaches both
   readers too, which is what makes the charged path testable at all: a fixture
   catalog declaring a measured charge exercises the real code instead of a
   patch. t105 §7e asserts both, behaviourally.

## 8. A LIVE defect found while checking this: the core unit is served by nothing

The management-network hazard turned out to be **real, already planned, and not
about splitting pods at all.**

`fabric_model.management_units` is explicit that a lifecycle unit — *"pods AND
core shards"* — **owns exactly one management subnet**, and lists three refusals
because *"every one of these has a silent failure mode that ends in a fabric
served by nothing"*:

- a unit spanning more than one mgmt subnet has no single server address;
- a unit with no addressed device cannot host a server;
- a device in zero units is never rendered, in two it is rendered twice.

`deploy/ztp_serve_units.sh` then creates **one server per unit, on that unit's
own docker network, at that unit's own derived address.**

Meanwhile `place()` spreads core switches round-robin across hosts, with the
stated reason that *"a core switch has no locally attached nodes, and its links
all run to spines already spread across hosts, so co-locating or splitting them
costs nothing."* **That is true about links, and became false once units started
owning a management subnet.** `management_units` was written later, for the
multi-pod ZTP fix.

Measured, 2026-10-28, by crossing `management_units()` against `place()`:

| rung | hosts | units | the `core` unit |
|---|---|---|---|
| s1-512 | 1 | 1 | n/a |
| s2-1024 | 2 | 3 | all 10 devices on `host-core01` — **safe, by bin-packing outcome, not by design** |
| s3-4096 | 5 | 6 | **20 devices spread 4-per-host over all 5 hosts**, one ZTP server at `172.20.35.252` |

On s3-4096 as planned today, one host gets the `core` unit's server and the
other **16 of 20 core switches sit on four other hosts** — each on its own
host-local docker bridge carrying the *same* name and the *same* subnet, with no
server on it and no route to the one that exists (the substrate carries only
cabled fabric links; nothing tunnels `eth0`). They would be served by nothing,
with every stage reporting success. s4-10240 (11 hosts) and s5-32768 (35 hosts)
spread it wider.

**The three refusals cannot see it**: a spread core unit spans one subnet
(passes), has addressed devices (passes), and has every device in exactly one
unit (passes). The missing invariant is a fourth one of the same kind —

> a unit whose devices span more than one HOST has no single server address
> either, and serving one host strands the rest.

s2-1024 passing is luck: the spill loop happened to put all 10 cores on one
host. A profile change could regress it silently.

### Three ways out, and what each costs

| | change | cost |
|---|---|---|
| **a** | place the core unit atomically on one host | s3's five hosts have ~10 free VM slots each and the core unit needs 20 — so this buys a **sixth host** |
| **b** | shard the core into one unit per host, each with its own subnet and server | matches the design's own language (*"core shards"*, plural); likely the cheapest and most faithful fix |
| **c** | make a unit's ZTP server reachable cross-host | re-opens the routed-OOB work and widens the firewall surface |

**(b) is the recommendation.** It needs a decision, not an edit, so it is not
being made here.

### RESOLVED 2026-12-30 — (b), with the partition fixed by the ENVELOPE

(b) was taken, in a form worth stating precisely, because the obvious reading of
"one unit per host" is the wrong one.

**What was built.** `fabric_model.core_shard_plan()` cuts the DC core tier into
shards; each shard is a lifecycle unit, owns one mgmt subnet, and is **atomic in
`place()`** exactly as a pod is. `derive()` stamps `core_shard` on every core
switch, `gen_topology._units()` reports that assignment instead of authoring the
name `core`, and `place()` places shards rather than switches.

**Why not one shard per host.** A shard's membership decides its mgmt subnet, so
if membership came from the bin-packer then changing the fleet — a bigger
machine, a pod added — would renumber core switches that already exist. That is
the renumbering the per-fabric sub-blocks were introduced to stop (S3 → S4 slid
`fr-core001` from `.18` to `.41` because one shared counter made every frontend
address depend on the backend count). So the partition comes from the DECLARED
envelope:

    size  = ceil(declared cores / declared pods)       # one pod's worth of host
    slots = per fabric, ceil(that fabric's cores / size), in CORE_FABRICS order

S3/S4/S5 share an envelope (cores 192/4/4, pods 35), so all three get size 6 and
the same 34 slots — backend 0-31, frontend 32, storage 33 — and a core present in
two rungs keeps its shard, its index within it, and therefore its address. t08
asserts that (`MGMT moved` is zero across each pair). Placement then spreads
shard *j* from pod bin *j*, so the spread is unchanged in kind; only the
granularity of the thing spread is.

**Measured outcome, every rung:**

| rung | hosts before → after | units before → after | spanning units | core mgmt addresses moved |
|---|---|---|---|---|
| s0-64, s1-512 | 1 → 1 | 1 → 1 | 0 → 0 | 0 (no core tier) |
| s2-1024 | 2 → 2 | 3 → 6 | 0 → 0 | 5 of 10 |
| s3-4096 | 5 → 5 | 6 → 10 | 1 (over 5 hosts) → **0** | 14 of 20 |
| s4-10240 | 11 → 11 | 12 → 20 | 1 (over 11) → **0** | 37 of 43 |
| s5-32768 | 35 → 35 | 36 → 69 | 1 (over 35) → **0** | 194 of 200 |

**Zero extra hosts, and no non-core device moves anywhere** — no pod subnet, no
node address, no loopback, no ASN, and every one of `expected.py`'s derived facts
is byte-identical before and after, on every rung. The cost is paid in units:
six ZTP servers for S2 where there were three, ten for S3, and the per-unit t92
loop in the admission gates makes one SSH round trip per unit.

**Two further defects fell out of the same change**, both of the shape this
document is about — a guard that evaluates to nothing:

- `_check_mgmt_partition()` now asserts one-unit-one-subnet **where the addresses
  are made**, not only on the ZTP path. The converse case had no guard at all: a
  profile declaring fewer envelope pods than it has pods puts a pod slot on top
  of the core tier's slot, and two units would have claimed one subnet.
- The "no spine ports left for core uplinks" refusal read
  `int(core_spec.get("switches", 0))`, which is 0 for every profile that declares
  cores per fabric — so it was unreachable on S3, S4 and S5, the only rungs big
  enough to reach it.

**Still open here:** the tunnel-cost term itself. `place()` charges RAM and VM
density and has no term for cross-host links; s5 plans 6800 of them for free, and
the Stage-C apply below is the measurement that would change that.

### This does NOT affect the §5 experiment

Arms A/B/C spread **whole pods**, one per host — each pod is a unit, each unit
lands entirely on one host, each gets its own server on its own bridge. That is
the supported shape and S2 runs it today (t92 15/15 per pod). Splitting a *pod*
remains exposed to exactly the defect above, and that is now the strongest
argument against it — stronger than any CPU figure.


---

## 9. Measured on a box, 2026-10-28 (gpufab-ops-01, kernel 6.17.0-1021-gcp, iproute2 6.1.0, clab 0.77.0)

`gpufab-platform/tests/tunnel-cost-surfaces.sh` built a `vxlan-stitch` lab,
captured every surface and committed 45 real fixtures
(`tests/fixtures/tunnelcost-*`, 199 KB). **All nine surfaces are readable.**
Column layouts are confirmed against the box, not assumed — `softnet_stat`'s
15th column carries the CPU index, which is what proves the first three are
`processed / dropped / time_squeeze`.

### The finding that changes the expected answer

```
tx-udp_tnl-segmentation:        off [fixed]
tx-udp_tnl-csum-segmentation:   off [fixed]
tx-gso-partial:                 off [fixed]
generic-segmentation-offload:   on
generic-receive-offload:        on
large-receive-offload:          off [fixed]
```

`virtio_net` has **no tunnel-segmentation offload at all** — `[fixed]` means the
feature is absent from the device, not merely disabled — and all 32 tunnels
agree. **VXLAN encapsulation is segmented in SOFTWARE on this platform and
cannot be otherwise.** GSO is on, so the kernel does it on the CPU.

So the per-byte cost the paid run measures will be a *software-segmentation*
cost. A host on gVNIC or bare metal with hardware tunnel segmentation could be
roughly an order of magnitude cheaper for identical offered load. The driver is
therefore **part of the measurement**: `tunnel_cost.py` records it with every
sample, and its `OFFLOAD_RECORDED` leg requires the feature flags *and* the
driver, and refuses if the conditions disagree about either — because the two
arms are taken on different machines, and one arm offloading while the other
does not would charge the tunnel for the difference between two platforms.

### Structural cost: essentially free at rest

| K tunnels | host netdevs | deploy | destroy | idle system+softirq / 10 s | time_squeeze Δ |
|---|---|---|---|---|---|
| 0 | 12 (**+2**) | 606 ms | 303 ms | 126 jiffies | 0 |
| 8 | 28 (**+18**) | 1420 ms | 635 ms | 746 | 0 |
| 32 | 76 (**+66**) | 2581 ms | 919 ms | 302 | 0 |

**Netdev count is exact and perfectly linear: `12 + 2K`** — one `vx-` and one
`ve-` per stitched link. Creation averages ~62 ms/tunnel (marginal 102 → 48),
so 224 tunnels build in ~14 s and 800 in ~50 s. Not a constraint.

**An idle tunnel is close to free**: 32 tunnels cost 4–9 softirq jiffies per 10 s
across 4 CPUs, and `time_squeeze` moved **0** at every K. **So the cost is
per-packet, not per-tunnel-existing** — which is what the structural/per-packet
split was built to distinguish, and it lands on the per-packet side.

The CPU column above is **not** a per-tunnel claim and the data says why: it is
non-monotonic in K (746 at K=8, 302 at K=32) because ops-01 is a 4-vCPU shared
instance also running NetBox, Postgres, Prometheus and Grafana. Memory per
tunnel is **unmeasurable there** — the deltas change sign and the untouched
baseline drifted 123 MB during the run.

### The attribution surface counts real traffic, proven

| phase | `ve-` RX | `ve-` mirred | `vx-` TX | `vx-` TX **errors** | `vx-` RX | `vx-` mirred | far-end RX/TX | ping |
|---|---|---|---|---|---|---|---|---|
| txhalf (blackhole) | 205 | **205** | 211 | 0 | 0 | 0 | — | 200/0 |
| hairpin (`remote 127.0.0.1`) | 203 | **203** | **0** | **209** | 0 | 0 | — | 200/0 |
| peer (far netns) | 205 | **205** | 211 | 0 | **204** | **204** | **211 / 204** | **200/200** |

The tc mirred counter equals the veth RX count **packet for packet** in all
three phases, and the decap-side counter matches too. Corroborated by an
independent witness in another namespace (`vx- TX 211 == far RX 211`), and by an
end-state proof rather than a counter: `200 transmitted, 200 received, 0% loss`.
This is the difference between a surface being *present* and it *counting real
traffic*.

### Three traps the captures caught

1. **A tunnel can lose every packet with `dropped` at zero.** The hairpin
   (`remote 127.0.0.1`) deploys cleanly, looks healthy, fires its redirect 203
   times — and transmits **0** packets while booking **209 TX errors**. The
   kernel's `vxlan_xmit` refuses an `RTCF_LOCAL` destination. The loss appears
   in the tunnel's TX **`errors`** column and **nowhere else** — not `dropped`,
   not any tc counter, not snmp. A reader of bytes/packets/dropped alone would
   report a tunnel discarding 100% of its traffic as a tunnel with nothing
   wrong. `t122` now proves the drops leg fails on TX errors with `dropped=0`.
   It also means **the decap half can never be measured by pointing a tunnel at
   the host's own address** — a peer netns or a second host is mandatory.
2. **The `fan-map` token is live on this platform in the TEXT form too.**
   Ubuntu's iproute2 carries the fan-networking patch, so an `ip link`-created
   vxlan device prints a stray `fan-map` token mid-detail-line — the same token
   behind fact 3's malformed JSON — and **it shifts the position of `dev`**. A
   positional parser would mis-read it. `tunnel_cost.py` keys on the capture's
   own `RX:`/`TX:` header names and never on a field offset.
3. **The u32 filter's own hit counter does not exist here.** The `-gcp` kernel is
   not built with `CONFIG_CLS_U32_PERF`, so the text never appears. It stays
   `UNMEASURED` — rendering it `0` would assert "the filter was never hit" about
   a filter that forwarded every packet.

### Teardown

Verified twice — by the script's trap and again independently in a fresh
session: host netdevs back to the baseline 10, zero `vx-`/`ve-` devices, zero
netdevs carrying any `vxlan id` anywhere on the host, zero namespaces, zero
containerlab-labelled containers, zero `ingress`/`clsact` qdiscs against a
recorded baseline of 0. NetBox answering before (HTTP 403 — auth required, i.e.
alive) and after. No token was read or emitted.

A trap worth keeping: `http://localhost:8000/api/` returns **curl rc 7, code
000** on that host because NetBox is published on the primary address, not
loopback. A liveness check written the obvious way would report a false DEAD and
abort against a perfectly healthy SoT. The endpoint is derived from
`docker port`, not written down.


---

## 2026-11-11: the instrument is complete; the RUN is blocked on the substrate

### Done

`tests/tunnel-cost-surfaces.sh` now has a **`snapshot <outdir> <label>`** entry
point, which is what the probe brackets each measurement window with. It skips
the cleanup trap and the precondition/baseline sweep — both of which sit BEFORE
the capture primitives in file order, so a naive `case` at the bottom would have
run a docker/netns cleanup and a `sudo docker ps` baseline at BOTH ENDS of every
window, perturbing the softirq figure the window exists to measure. The underlay
derivation is deliberately kept: without it no offload state is recorded and the
per-byte cost is uninterpretable.

The probe's `require_sampler` used to grep for a `case` branch — a SHAPE — and
VOIDed on a correct implementation written as a guarded `if`. It now INVOKES the
mode and requires rc=2 plus the usage line.

Covered host-free by `t122` (90 assertions), with both guards proven able to
fail.

### The run is BLOCKED, and not on spend

| arm | needs | state |
|---|---|---|
| **A** — 1 host, 0 tunnels | one host | deployable |
| **C** — 2 hosts, 224 tunnels | the cross-host substrate | **unavailable** |

**`terraform/stage-c` has never been applied** — verified, not recalled: its GCS
backend has never been initialized (`terraform state list` returns *"Backend
initialization required"*). And it is dimensioned for a different fabric:
`host_count = 2`, `host_machine_type = n2-standard-96` (**$9.32/h**), for the
2-pod s3 slice — not for `s1-512-small` (2 × n2-standard-48, ~$4.66/h).

So Arm C has nowhere to run. Two ways forward, both needing a decision:

1. **Apply Stage-C, re-dimensioned for `s1-512-small`**, and run the real
   two-arm fabric experiment. This is the one that removes the
   `pps_per_tunnel` unknown, because the fabric supplies its own load.
2. **Implement the probe's gates 2-4** (lab build, forwarding proof, load
   drive) and run the synthetic version on 2 × n2-standard-16 (~$1.56/h).
   Cheaper and faster, but it measures a controlled flow rather than a fabric
   and still needs a packet rate measured elsewhere to answer the capacity
   question.

(1) is the better experiment for the reason §5 gives. `terraform apply` on that
stack is the user's to run.

### A process note worth keeping

`tunnel-cost-probe.sh run` was invoked to check whether the repaired sampler
contract passed. **`run` is the paid path**; `plan` is the one that creates
nothing. It passed the check and provisioned 2 × n2-standard-16 before refusing
at its unimplemented gates. The probe then tore both down and the teardown was
verified — no instances, no orphaned disks, no addresses — which is exactly what
its contract promises. Cost was cents; the lesson is that a script whose header
reads *"a stockout is a finding, not a retry trigger"* is not a syntax check.


---

## 2026-11-11 (later): the arms were CONFOUNDED, and Stage-C's own rule fixes them

Re-reading `terraform/stage-c/variables.tf` while checking whether that stack
could serve this experiment turned up the principle I had failed to apply to my
own design. Its `host_machine_type` description:

> *"n2-standard-96, NOT -80, and this is load-bearing. The 2-pod s3 slice is 60
> switch VMs per host. On -80 that is 60/80 = 0.750 VM/vCPU — exactly the
> density bound that has NEVER been validated on this family — so a failure
> would be unattributable between the transport and the density. On -96 it is
> 0.625, the point the eight-run n2 probe qualified: **density held at a proven
> value, transport the only new variable.**"*

### §5's arms did not hold density constant

| | machine | hosts | per-host | **density** | |
|---|---|---|---|---|---|
| Arm A, as designed | 1 × n2-standard-80 | 1 | 59 | **0.738** | the UNVALIDATED bound |
| Arm C, as designed | 2 × n2-standard-48 | 2 | 30 | 0.625 | the qualified point |

**18% apart.** §5 listed this as a "residual confounder… stated rather than
claimed away" — but stating a confounder is not controlling one. A CPU
difference between those two arms is attributable to the tunnels OR to running
one arm at an unvalidated density, and nothing in the measurement separates
them. That is precisely the failure Stage-C refused to accept for its own slice.

### Corrected arms — density held at the qualified point in BOTH

| | machine | hosts | per-host | **density** | cross-host | $/h |
|---|---|---|---|---|---|---|
| **A** | 1 × n2-standard-96 | 1 | 59 | **0.615** | **0** | $9.32 |
| **C** | 2 × n2-standard-48 | 2 | 30 | **0.625** | **224** | $4.66 |

Within 1.6% of each other, both at the point the eight-run n2 probe qualified.
**The tunnels become the only variable**, which is the whole claim the
measurement needs to support.

Derived, not chosen: `fabric_model.place()` against `tools/gcp_catalog.yaml`
for every candidate machine. n2-standard-64 also splits to 2 hosts but at 0.469
— further from A, and paying more ($6.22) for a worse control.

### Stage-C needs no re-dimensioning after all

`host_machine_type` is already a variable; the slice is selected by passing it,
not by editing a default. `host_count` is validated to exactly 2, which is what
Arm C is. So the stack can serve this experiment as written —

    terraform -chdir=terraform/stage-c apply -var host_machine_type=n2-standard-48

— and the only thing standing between here and a run is that the stack has
never been applied, which is the user's to authorize. Its own
`deploy/checks/stage-c-plan.sh` gate refuses any plan that changes, replaces or
destroys an existing resource, so the authorization is bounded by a check rather
than by reading 200 lines of plan output.

---

## 9. The planner term, built 2026-12-30 — everything except the number

The term is now wired end to end. The **coefficient is the only thing missing**,
and it is the thing this document's experiment measures.

### 9.1 What a host pays for, which did not exist as a quantity

`place()` returned `cross_links` as a fabric total. A host does not pay for the
fabric's crossings; it pays for the **endpoints terminating on it**, each of
which is its own vxlan netdev, tc filter pair and neighbour entry. So
`crossing_links(model, assign)` returns the per-host breakdown, and the
distribution is uneven enough that the total was actively misleading:

| rung | hosts | crossing links | endpoints/host (min..max) | mean | **busiest** |
|---|---|---|---|---|---|
| s2-1024 | 2 | 400 | 400..400 | 400 | **400** |
| s3-4096 | 5 | 800 | 212..416 | 320 | **416** |
| s4-10240 | 11 | 2000 | 200..470 | 364 | **470** |
| s5-32768 | 35 | 6800 | 200..398 | 389 | **398** |

Two things fall out of that table, both load-bearing:

- **The per-host load does not grow with the fabric.** s5 has seven times s3's
  hosts and 8.5x its links, and its busiest host carries *fewer* endpoints. The
  load is set by the pod template's cross-pod uplinks, not by the fleet. A
  capacity argument that assumed otherwise would have been wrong in the
  reassuring direction.
- **The fabric total over the host count understates s4's busiest host by 29%.**
  Charging the mean would under-provision exactly the host that matters.

### 9.2 The charge is DECLARED UNMEASURED, and the planner refuses to invent one

`gcp_catalog.yaml` carries `tunnel_vcpu_per_endpoint: null` with its calibration
record, which is now also the record of what the bound beside it does *not*
cover. With no charge declared, `place()` plans without a substrate term — and
the per-host load is bounded by a **declaration** instead, `placement.tunnels_per_host`,
which every profile that plans tunnels now carries. It is not a derivation: it is
what an operator accepts on an axis nobody has measured, and the planner refuses
above it. A profile change that moves the substrate load therefore has to be
looked at rather than absorbed.

That refusal found something immediately: an over-large core shard takes a host
of its own, and **a core-only host terminates every spine-to-core link as a
tunnel — 960 endpoints**, nearly 2.4x the s3 family's declaration. t105 had
pinned that case as "the fleet grows 5 → 6, and it costs money". True and
incomplete: the dollars were visible and the substrate was not.

### 9.3 The circularity, resolved by a fixed point

The probe's own contract named it: *"the charge depends on the packing it
constrains"*. Reserving vCPU for tunnels lowers the VM budget, which can change
the packing, which changes the crossing count, which changes the reserve. So the
packing is a function and the reserve is driven to a fixed point, **bounded at 8
rounds**. Measured: every rung and both fixtures settle in **two**.

Divergence is **unreachable while a pod is atomic**, and the code says so rather
than implying a guard nobody can reach: raising the charge shrinks the VM budget
until the pod stops fitting, and the capacity refusal fires first. s3-4096 at
0.02 vCPU/endpoint refuses with *"pod dc1-pod001 has 50 switch VMs but a 80-vCPU
host admits 45"* — the reserve is visible in the number it quotes. There is
deliberately no red control for the divergence branch.

### 9.4 A fit is only a fit where it was fitted

The charge carries `tunnel_charge_measured_up_to`, and `place()` **refuses to
charge above it**. The probe's declared sweep was `0 8 32 64` against hosts
carrying 200-470, so a slope fitted over the first sixth of the range and applied
at 416 would be a 6.5x extrapolation of a linearity nobody checked. The sweep is
now `0 64 240 480`, which brackets the busiest host in the ladder; a run on the
old sweep would have produced a number the planner declines to use.

### 9.5 THE PASS CRITERION, derived before the spend

Each rung's spare vCPU at the density bound, divided by its busiest host's
endpoints — the charge at which that host runs out of room for the substrate:

| rung | VMs on the busiest host | spare vCPU | endpoints | **affordable charge** |
|---|---|---|---|---|
| s3-4096 | 56 of 60 | 5.3 | 416 | **0.0128 vCPU/endpoint** |
| s5-32768 | 59 of 60 | 1.3 | 398 | **0.0034** |
| s4-10240 | 59 of 60 | 1.3 | 470 | **0.0028** |
| s2-1024 | 96 of 96 | **0.0** | 400 | **0.0000** |

**So the run has a verdict to compare against rather than a number to interpret
afterwards.** If a tunnel endpoint costs more than about **three milli-vCPU**,
the ladder's host counts are wrong as planned — which is a finding, not a failed
run.

And **s2-1024 is already over**, by any charge at all: its two-host plan packs
both pods onto one host at 96 switch VMs against a 96-VM budget — 100% of the
density bound — with 400 uncharged endpoints on top. t105 §7b pins that as a
defect rather than a waiver, so the first measured milli-vCPU forces the
decision. (The S2 that was actually *built* is a different shape: 106 VMs on one
`m3-megamem-128` with no cross-host links at all.)

### 9.6 The planner and the gate count the same thing

`max_vm_per_vcpu` has had a planner/gate pair since S2 — `place()` plans it,
`host-capacity.sh` refuses it, both counting `kind: sonic-vm`. The substrate had
no such pairing because nothing counted it. The gate now counts
`type: vxlan-stitch` in the same topology files, refuses above
`--tunnels-accepted` (which c12 passes through from the profile), and **says the
number out loud when nothing is declared** rather than passing in silence.

t105 §7d asserts the pair on a real rung: the model says 416 endpoints land on
s3-4096's busiest host, and generating that host's unit labs and counting with
the gate's own pattern gives **288 + 128 = 416**.

Adding the second counter also surfaced a latent defect in the first:
`grep -c ... || echo 0` prints `0` *and* appends another, so a topology with no
matches produced the two-line string `0\n0` and the arithmetic after it failed
with *"syntax error in expression"* on stderr while the running total silently
kept its previous value. Latent since the check was written, because a
zero-switch topology was the only input that reached it and VOID was already the
right answer for the wrong reason.

### 9.7 Still not built

**Gates 2-4 of the probe** — the lab build, the forwarding proof and the load
drive. Unchanged from §6: it tears both hosts down and VOIDs rather than
improvising them. The planner now has somewhere to put a measurement and a
criterion to judge it by; it still has nothing to put there.

> **Superseded 2026-12-30 — see §10.** Gates 2-4 are implemented. Two statements
> in the paragraph above were also already stale when written: the sampler's
> `snapshot` entry point had landed (see the 2026-11-11 note at §6), and the
> probe's own collection of those snapshots could not have worked at all — it
> checked for files in a naming scheme nothing writes. §10 records both.

**A host-side count, deliberately not added.** The planner/gate pair stops at
deploy time: `host-capacity.sh` counts what containerlab is *about to* build. The
obvious next link is a derived fact in `expected.py` (`cross_host_endpoints_max`)
compared against the `vx-*` netdevs actually present on a host, the way
`admit-s3` compares every other derived fact. It is not here because the probe
side does not exist: a derived fact nothing compares is dead coverage, which is
the same reason there is no substrate term in the legacy estimator (§7.1). When a
multi-host fabric is first built, that comparison is the check to add — and the
number to compare against is already derived and asserted (§9.1).

---

## 10. Gates 2-4, implemented (2026-12-30)

`deploy/checks/tunnel-cost-probe.sh` ran gate 1 and then tore both hosts down
with *"gates 2-4 are not implemented yet"*. They are implemented. The verdict
logic lives in `tests/lib-tcost.sh`, driven through injectable runners, for the
reason `n2-density-probe.sh` states in its own header: *"two paid runs ended on
bugs in this instrument rather than on findings about the hardware, and it had
no test because all of that was inline beside a gcloud call."* `tests/t124-tcost-gates.sh`
is 120 assertions over it with fake runners, and `tests/t124-red.sh` mutates a
copy of the tree and requires t124 to fail on the **named** assertion — 25
controls, all firing. Both are registered in `verify.sh` in the commit that
wrote them.

### 10.1 What gate 2 measures, in order, and what it refuses

1. **Is each host ours to build on.** A `docker ps --filter label=containerlab`
   census, reusing `xhost-accept.sh::host_is_free`'s shape: non-numeric or no
   answer is a REFUSAL, never permission. Several hundred netdevs beside a live
   fabric is a destructive act.
2. **Are `ethtool` and `iperf3` present.** Installed, then VERIFIED. `a4-host.sh`
   installs neither; `ethtool` carries the offload state, which is one of
   `tunnel_cost.judge`'s *impeaching* legs, so without it every window is clean
   and the run is UNREADABLE. The sampler's `cap` would have classified a
   missing `ethtool` ABSENT and carried on, losing the record rather than
   failing.
3. **What frame sizes this substrate can carry.** Derived from `ip route get`
   plus `transport.clab_tunnel_mtu`, never named.
4. **Does UDP 14789 cross at all.** One datagram, whose LISTENER reports what it
   received — not the sender reporting that it sent, which a blocked path also
   does. Measured BEFORE the lab is built.
5. **The lab**, on both hosts, each naming the other, VNIs derived as
   `base + i` so the two ends agree with no coordination — which
   `tunnel_check pair` then confirms *independently* rather than restating.
6. **That it FORWARDS**, proven by replies received. A tunnel's TX counters move
   whether or not the far end exists: measured in the sampler, 203 redirects, 0
   packets transmitted, 209 TX errors, `dropped` zero throughout.
7. **The MTU boundary**, judged at the boundary *this* substrate has.

### 10.2 The two prerequisites the run refuses on, and why `plan` says so

Neither is something the probe may create for itself, and both are now stated in
`plan` — the mode an operator reads *before* spending — rather than discovered
after.

**UDP 14789 does not cross between two a4 hosts.** GCP ingress is default-deny
and `gpufab-vpc` carries no allow-internal rule at all; the only udp/14789 rule
in the tree is on `gpufab-fabric-vpc`, target tag `gpufab-xh`, in
`terraform/stage-c`, which has never been applied. `a4-host.sh` creates on
`gpufab-vpc` with tag `gpufab-sim`. Without the rule the lab builds cleanly,
every netdev appears, the tunnels' TX counters move and **nothing arrives** —
the failure `tests/t79-vxlan-port.sh` exists for. The rule must match
DESTINATION port only (the source port is ephemeral: 44719, 45124, 39733
measured) and must not open 4789. **`terraform apply` is the user's to run.**

**The 8000-byte arm cannot cross these hosts.** They are single-NIC on
`gpufab-vpc` at IP MTU 1460, which puts the clab tunnel at 1410, and an
oversized frame on a stitch is dropped **at the tc redirect** — no ICMP, no
counter the sender can see. A run that attempted it would have measured the cost
of DROPPING and reported it as the cost of a tunnel. Gate 2 therefore refuses
that size **by name**, with the substrate that would lift it (the 8896-MTU
fabric VPC), and measures the 128-byte arm — which is the one the decision rests
on, because this fabric's cross-host traffic is control plane. By
`MULTI-HOST-FABRIC.md` §7's own definition this makes the run a **Stage-A
instrument**: it qualifies nothing about an 8896-MTU substrate, and the
write-up must say so rather than imply otherwise.

So on an unmodified `gpufab-vpc` the run VOIDs at gate 2 having spent a few
minutes of two instances and produced no measurement. That is the intended
behaviour.

### 10.3 The local arm, and why it is a bare veth pair

The cost that matters is the DELTA between carrying a link locally and carrying
it through a stitch, because splitting a pod CONVERTS local links rather than
adding them (§4). The unsplit case is container → veth → container: one veth
transmit and one receive in a peer network namespace. The local arm is
container → veth → the HOST namespace: the same one transmit and the same one
receive, since a container's stack *is* the host kernel in another namespace.
What the tunnel arm adds on top — the tc mirred redirect, the vxlan encap, the
UDP transmit and the NIC — is exactly the delta the planner charges for.

It is **not** built from a clab link, and that is the load-bearing part: a plain
clab veth puts BOTH ends inside containers and leaves nothing on the host, so
there would be no host-side counter to divide the CPU by — and
`tcost_conditions.py` reads a `local` condition's packet count from the host's
`ve-*` devices. The arm's host end is named into that namespace deliberately,
and its end state is a REPLY, not a created netdev.

### 10.4 Both traffic arms stand at ONE tunnel

`per_packet_cost` removes the host's kernel floor taken at the LOWEST idle
tunnel count, so any tunnels standing during a traffic window carry their
at-rest cost *into* that window — and the two arms will not have moved identical
packet counts, so a shared structural term does **not** cancel once each is
normalised per packet. Equalising K across the arms does not fix that;
minimising it does, and the at-rest cost of K tunnels is what the gate-3 sweep
measures separately. The residual is then one tunnel's rest cost, which the
sweep quantifies.

Offered load is stated in **packets per second**, not bits: the cost this feeds
is per-packet, and a bitrate held constant across two packet sizes offers two
different packet rates, at which point the arms stop being comparable between
sizes.

### 10.5 One offered size per judgement — a defect in the instrument

`tunnel_cost.per_packet_cost` **sums** the conditions of a kind. A conditions
file carrying a 128-byte arm and an 8000-byte arm together therefore reported
ONE blended us/packet, with `PER_PACKET_COST` **PROVEN**. Measured before the
guard existed: true deltas of 2.0 and 6.0 us/pkt came out as **4.0** — a figure
correct for neither size, wearing a passing leg, from a traffic mix no fabric
will reproduce. Gate 4 drives exactly those two sizes, so the paid run would
have walked straight into it.

Both sizes are measured precisely BECAUSE the answer differs between them
(confounder (b): the control plane is small packets, a throughput test measures
the big ones), so they belong to two runs that share an idle sweep. The judge
now refuses a mixed file, and the spread is **derived** from bytes/packets
rather than taken from a declared `packet_bytes`: a declared size is a second
copy of a fact the samples already carry, and the copy is what survives when the
load driver quietly ignores the size it was asked for. A stitched frame exceeds
its local twin by the fixed 50 B of VXLAN/UDP/IP/Ethernet and by nothing else,
so a spread beyond 2x is a mixed file and not an encapsulated one — which also
catches two *arms* driven at different sizes, where the delta would price the
difference between two workloads as the cost of a tunnel. The refusal
propagates: no planner charge is derived from a blend, and `BOUND_SURVIVES` goes
NOT-ASSERTED rather than answering from it.

### 10.6 Four things that had never run

Each of these was committed, looked complete, and could not have worked — which
is why they survived: the gates that would have exercised them were the
unimplemented ones.

* **The probe's snapshot collection matched nothing.** It declared
  `SURFACES="proc-stat softnet ip-link tc-filter ethtool-k meta"` against a
  sampler that writes `tunnelcost-<surface>-<label>.txt` and an assembler that
  reads `ip-s-d-link-vx` and `ethtool-k-underlay`. Three of those six names
  exist nowhere, `meta` is not a surface at all, and the glob that collected
  them (`$label.*`) matched not one file the sampler produces. Every snapshot
  would have reported every surface absent. The checklist is now **asked for**
  (`tcost_conditions.py --surfaces <kind>`), beside the maps it is read from.
* **The post snapshot destroyed the pre snapshot's facts.** Both brackets of a
  window were given the same capture directory, and the sampler truncates
  `tunnelcost-facts.txt` on every invocation — where the offload histogram and
  every surface classification live. Each label now has its own directory.
* **Two `local` statements that read what they assign.** `local host="$1"
  label="$2" ... d="$EVIDENCE/$host/$label"` resolves `d` to `$EVIDENCE//`,
  because a name assigned in a `local` has not taken effect for the rest of that
  same statement. The same defect a second time in gate 2f made the runner NAME
  come out empty. Shellcheck SC2318 names both, and the sampler already carries
  a comment about the same trap.
* **A skip naming a remedy that does not exist.** The gates pointed at a
  `TCOST-RUNBOOK` referenced in exactly one place in the tree — that line — and
  nowhere written.

### 10.7 Three of t124's own assertions were blind when written

Recorded because they are the same defect the test exists to catch, found by
running the controls: **a pattern matches a spelling; the defect is a
behaviour.**

* *"the probe hardcodes no vxlan udp port"* fired on the operator-facing line
  naming 4789 as the port which must NOT be opened — correct, necessary prose
  that cannot configure anything. The port is now asserted to be a PARAMETER, by
  passing 59999 through `tc_topology` and reading it back.
* *"no runner drops its stderr"* required `compute ssh` and the redirection on
  one PHYSICAL line, and they sit on two lines of the same logical command. The
  control's mutation went undetected and reported the wrong reason. Line
  continuations are joined before the sweep now, and the join itself is asserted
  to see whole commands.
* *"exactly one single-instance networkIP derivation exists"* counted 2, because
  `t124-red.sh` must CONTAIN the pattern in order to reintroduce it. Excluded by
  NAME, with the reason, and the exclusion is asserted to still exist **and** to
  still carry the pattern.

And `t124-red` inherited `t115-red`'s snapshot-coverage guard, which keys on
`$P/`; t124 writes `$SRC/` and `$TOOLS/`, so it matched nothing and would have
reported a complete snapshot whether or not one existed — the exact defect it
was written to prevent. It is keyed on this test's own path forms now and
REFUSES when it matches nothing at all.

### 10.9 What reading the diff found, after it was written and green

Seven defects, found by re-reading the gates once they existed and t124 was
PROVEN. **Not one is reachable by a host-free test as the code stood** — which
is why four of the six were moved into the library, where they are now covered,
and why the remaining two are asserted as properties of the probe's text.

1. **The run would have aborted at gate 2, every time.** The probe takes the
   verdict at two points before the end, so that it does not build a lab or
   spend windows on a substrate that already cannot answer. Both called
   `tc_decide` on the WHOLE fact map — which VOIDs on every fact the run has not
   reached yet — so a clean precondition pass came back *"the lab build state was
   NOT MEASURED"*. The VOID was correct about its scope and wrong about the
   question, which is rule 9 pointing inward: a report is a statement about what
   was LOOKED AT. `tc_decide` takes a STAGE now and reaches its own end with OK;
   only `all` demands a cost verdict, and an unknown stage is refused rather
   than treated as `all`.
2. **UNMEASURED forwarding was folded into zero forwarding** — collapsing the
   one distinction the whole verdict is built on. A reply count the probe could
   not read means the window was never observed; a count of 0 means the
   substrate carried nothing, and the verdict branches VOID against FAIL on
   exactly that. It also now folds in the set and its pairing, because replies
   over a MISWIRED set prove a path exists and not that the model's path does.
3. **The tunnel arm had no listener.** Both `iperf3` servers were started in
   their host's namespace, but the tunnel arm's destination is the far NODE's
   tenant address, which lives inside that node's namespace and is unreachable
   from its host. A server in the wrong namespace is not a failed server: the
   stream goes into nothing and the window prices a tunnel carrying unanswered
   datagrams.
4. **Both remote listeners were children of the ssh session that started them.**
   A bare `&`, and the session ends the moment the command returns — before the
   datagram is sent, and before the arm the server exists for begins. The
   environment notes already say it: *"Long operations outlive SSH. Launch with
   `setsid nohup` and poll."* Neither failure looks like a failure: a dead
   listener reports TIMEOUT, which this gate reads as **"UDP does not cross
   between the hosts"** — a confident, specific, wrong finding about a firewall.
5. **The bind poll's answer was thrown away.** It polled for the listener to
   bind, discarded the result and sent the datagram regardless, so a listener
   that never bound produced `no` — again reported as the firewall. A race is
   UNKNOWN, never a finding about the substrate.
6. **An assertion label that silently empties.** Three times while writing
   t124: a backtick inside a double-quoted label is a command substitution, so
   bash runs it, prints `all: command not found` to stderr, and the assertion
   reports `PASS ...treated as : VOID` — the subject gone from its own name. The
   assertion still ran and still measured the right thing, which is precisely
   why it survives review: the only symptom is a label with a hole in it, and a
   check whose NAME is unmeasured cannot be audited. §18 sweeps it, shown firing
   on the line that was wrong and not on the escaped form three labels here use
   deliberately.

7. **The structural fit's x-axis was taken on faith.** Gate 3 redirected both
   `tc_lab_up` calls to `/dev/null`, so a lab that built 300 of the 480 tunnels
   requested still produced an idle condition declaring `tunnels=480` — and
   `structural_fit` regresses the slope against exactly that column. A fit
   against numbers the box never had is not a looser fit; it is a different
   measurement wearing the right units. `tc_lab_verify` now compares the deploy
   status and the device count against what was asked, refuses a count it cannot
   READ rather than reading it as zero, and refuses MORE devices as well as
   fewer — residue from a previous K is the same lie in the other direction.

### 10.10 What this run measures, and what it does not — the scope, declared

The CPU is differenced on one host and the load is driven from it, so the delta
is the **transmit half of one endpoint**: encap, UDP transmit, NIC. The receive
half — NIC receive, decap, the tc redirect, the veth — is paid on the far host
and is **not measured here**.

That matters because `place()` charges `max_tunnels_per_host × charge`, and a
real fabric's cross-host traffic (BGP, EVPN) is bidirectional, so each endpoint
pays both halves. **The figure this run produces is a LOWER BOUND on the
per-endpoint charge.** It is recorded as a fact (`cost_scope=transmit_half_only`)
and said out loud in the report, because an undeclared scope is how a
half-measurement becomes a planning number.

It is still decisive in one direction, which is why the run is worth making: if
the **lower** bound already exceeds the ~3 milli-vCPU the ladder has to spare
(§9.5), the host counts are wrong as planned — a finding, and a conclusive one.
Under it, the run is inconclusive about the full cost, and the receive half is
the next thing to measure: a local arm and a generator on the far host, judged
the same way.

**And five more of t124's own predicates were blind**, on top of the three in
§10.7 — eight in one file, every one found by running a control rather than by
reading it. The through-line is always the same: *a pattern matches a spelling;
the defect is a behaviour.*

* *"never without that word"* swept every MENTION of the sampler's path, so it
  flagged the `SAMPLER=` assignment and the `scp` that places the file on the
  host — neither of which runs anything. It sweeps INVOCATIONS now, and asserts
  that it sees some.
* *"each with its stdin closed"* required `setsid nohup` and the redirection on
  one line, and the listener's redirection closes a `python3 -c` whose source
  spans lines, which no continuation-join can bring together.
* Two controls were aimed at assertions that could not move: relocating the
  host-freedom catch-all still VOIDed through the tools gate below it, so
  `unknown` has to PASS the freedom gate for the defect to exist at all.
* And `t124-red` inherited `t115-red`'s snapshot-coverage guard keyed on `$P/`
  (§10.7), which is the sharpest of the eight because it was *copied* blind
  through a generation of derived harnesses.

### 10.8 Still not built after this

* **The firewall rule**, which is the user's to apply, and without which the run
  VOIDs at gate 2 (§10.2).
* **A dual-NIC, 8896-MTU pair.** Until `terraform/stage-c` is applied the
  8000-byte arm is refused and the run is Stage-A only.
* **`pps_per_tunnel`.** Unchanged and deliberate: the per-packet cost is
  measured here, but the packet RATE a real fabric tunnel carries is a property
  of BGP/EVPN on a live fabric. `PLANNER_CHARGE` and `BOUND_SURVIVES` stay
  NOT-ASSERTED until it is supplied from a fabric measurement. The fabric-scale
  A/B of §5 needs no such input, which is why it remains the preferred
  experiment and this remains the cheap one.
* **The host-side `cross_host_endpoints_max` comparison** (§9.7), for the same
  reason as before: there is still no multi-host fabric to compare against.
