# Stability Retrospective — why silent failure dominated, and the rules it makes binding

This is a retrospective on the stabilization of the gpufab simulator, and — more
importantly — the **binding rules** it establishes for all future work. The
evidence is the project's own record: `ISSUE-REGISTER.md`, `ISSUE-CONVERGENCE.md`,
`WHY-ZTP-IAC-GITOPS-FELL-SHORT.md`, ~50 dated in-code measurements, and the full
commit history across `gpufab-platform`, `gpufab-network`, and `gpufab-docs`.

The rules in §7 are not advice. They are the working agreement (see the project
`CLAUDE.md` §3, which points here), and every change and every check must obey them.

---

## 1. The one-sentence answer

**Almost nothing here failed loudly.** 84% of the ~88 tracked issues were
correctness or verification-gap defects — the system did the wrong thing *and
reported success*. So the cost was never fixing bugs; it was **detecting** them,
and detection required a fresh box, a cold run, or a human reading the actual
device. Stabilization was slow because the failures were silent, not because they
were hard to repair once seen.

## 2. The evidence

- **84% correctness + verification-gap** (51 + 23 of 88). Capability gaps that
  running the system could have exposed: **0** — *running the system can only find
  defects in paths the system already has.*
- **How the defects were actually caught:** ~22 by a human reading a real box,
  ~11 only by a cold/scale build, ~9 in review — and only ~8 by a committed test
  *at the moment it mattered*, because the tests kept being blind too (`t39`
  structurally always-false; `t03` laundered "unmeasured" to 0; `t41` counted
  sessions, not routes).
- **The net is 3.4× the code it verifies** — 14,132 test lines vs 4,162 tool
  lines. Most of the effort went into building the *instrument that can see the
  failure*, not the fabric itself.
- **Fixes spawned regressions** — 0.62 regressions per closure overall (1.5 for
  the one EVPN feature build). Whole review rounds were regressions of the prior
  round's fixes.

## 3. Three defect shapes, each paid for repeatedly

1. **Self-comparison (X == X)** — a check comparing a value to itself,
   structurally unable to fail. `config_landed` built the "expected" config *from
   the box it was checking* (#97); the BGP census divided by the switches that
   answered → **1428/1430 "healthy" with 36 sessions dead** (#81); the run-id gate
   compared two independently-minted ids that could never match (E1). Recurred
   **≥5 times, and once inside the fix for itself** (the MGMT_* tables, one level up).

2. **Presence ≠ function (wrong signal)** — asserting the mechanism, not the
   outcome. BGP `Established` while zero prefixes moved (**a ~15 h overlay outage
   that read healthy**, #118); `/login/` returns 200 without touching the DB (the
   NetBox 500, #61); `config reload` exits 0 with **44 of 48 switches at factory**
   (#8). Paid for **at least three times in EVPN alone** (#118 → #141 → #139).

3. **Silent success** — a real failure that exits 0. A *successful* role never
   wrote the result the launcher waited on because `exec` made the write
   unreachable (#19); `ls <glob>` exits 2 on no-match and skipped teardown
   verification (#22); `--from` ran zero stages and printed "complete" (#14).

## 4. Why they recurred — the real answer to "why so long"

- **The same seam, in every subsystem.** SoT → render → apply → verify has a seam
  at each arrow, and each seam had the same shape. Fixing it in the config-push
  did not inoculate the exporter, the tests, or the sync path — the class simply
  reappeared in the next subsystem, needing its own box-measured diagnosis.
- **Review converges on the diff.** *A review whose input is the last review's
  diff converges on the diff; it cannot diverge toward a requirement it was never
  handed.* Independent, requirement-driven checks are the only way out.
- **The net was reactive.** Nearly every test was born in the commit that fixed
  the defect it now catches — so each class was caught only *after* it had already
  cost a fabric, and every new subsystem started blind again.
- **The onion.** You cannot reach layer N+1's bug until layer N passes. A single
  clean-build attempt on a fresh host pair is illustrative: fixing the NetBox
  token race made a management-plane delivery gap reachable; fixing that made a
  TACACS re-assert flake and a management-host config bug reachable. Each layer was
  invisible until the one beneath it closed.

## 5. Why this project specifically, not "software is hard"

It is a **high-fidelity emulation** — real SONiC-VS, real ZTP, real `config
reload`, real BGP/EVPN — so it inherits real-hardware failure modes that appear
only on a real box at scale: a 32-port table applied to 64-port switches (**178
sessions lost across three fabrics**, #7), identical base MACs colliding
link-locals (**82 sessions**, #6), an FRR line valid on 10.2 and rejected by the
10.3 image the switch ships (#35), a Redis Lua stall at 48 VMs on 64 vCPU (#83).
And the entire *value* of the sim is that intent and reality do not silently
diverge — so building the machinery that keeps them in sync (the ownership
manifest, artifact-vs-box comparison, `expected.py`) **is** the product, not
overhead.

## 6. Is it converging? Yes.

The defect *shapes* are now mostly caught by the net built for them: the manifest
check is what *surfaced* the management-plane delivery gap; the token verify is
what caught the 500. Defects found now are subtler and caught faster (a scale run,
not much later). But the same shapes still appear — a TACACS re-assert that checks
its own exit code instead of whether the server answers is "presence ≠ function"
again — so the net is not finished. It is converging, and the rules below are how
it keeps converging instead of relapsing.

---

## 7. Rules — binding going forward

These are mandatory. They are the distilled cause of every incident above, stated
as prohibitions and obligations. `CLAUDE.md` §3 references this section.

1. **Assert the END STATE, measured on the real system — never the mechanism.**
   `rc=0`, `Established`, HTTP `200`, "container started", "reload returned" are
   *mechanisms*. Check the outcome you actually want to be true — prefixes moving,
   the config present on the box, the token authenticating, the server answering —
   observed on the box, not through a proxy for it.

2. **A check that observed nothing is a FAILURE, not a pass.** Zero, empty, and
   unmeasured are never success. An assertion takes an observed count and fails on
   zero. `${x:-0}` and its kin, which launder "not measured" into "0", are the
   defect — not the guard.

3. **One derivation per fact.** Any value that exists in two places — a run-id, an
   address, an expected count, a secret — will diverge silently and become an
   outage. Derive it once, from the model; a second independent copy is prohibited.

4. **Presence ≠ function.** A session, table, file, container, or route being
   *present* is not proof it *works*. Assert the function (routes installed,
   prefixes exchanged, the port answering the protocol), not existence.

5. **Cold and scale runs are verification instruments.** They find what reading
   and warm re-runs structurally cannot. Run them; treat the *first observed
   failure* as the signal and follow it; never paper over a degraded stage to reach
   a green result.

6. **Verify against the model, not against the diff.** A check whose expectation
   comes from the change under test can only confirm the change. Expected values
   come from the single model derivation (`expected.py` / `fabric_model`), so a
   check can disagree with what was just done.

7. **Never swallow the evidence.** `>/dev/null 2>&1`, `|| true`, and `curl -f` on
   an auth-required endpoint have each hidden the exact error that would have ended
   a diagnosis in minutes. If a step can fail, its failure must be observable.

**The through-line:** distrust every green result until you can name the thing it
measured and confirm that thing is the outcome, on the real system. Most of this
project's cost was paid to results that were green and wrong.

---

## 8. A second family: when the CHECK reports benign and measured nothing

Added 2026-11-16. §7's rules are about the SYSTEM under test. This family is one
level up — the verification apparatus itself reporting something reassuring
while examining nothing, or the wrong thing. Eight instances in a single stretch
of work, every one of which looked green.

| # | the reassuring report | what was actually true |
|---|---|---|
| 1 | `terraform plan: 0 to destroy` | `boot_disk.auto_delete` flipping `false -> true` on a live 200 GB disk holding a sim's data. Arming a future deletion is an ATTRIBUTE change, so the summary line is structurally blind to it. |
| 2 | `terraform plan: ... will be updated in-place` | a resize of `gpufab-s11-fabric` from m3-megamem-128 back to n2-highmem-64 — 106 VMs at 1.66 VM/vCPU, the configuration recorded PROVEN FATAL and the reason `host-capacity.sh` exists. |
| 3 | `SKIP full PromQL parse (promtool absent)` | 56 Grafana panel expressions bracket-counted rather than parsed. The skip named what was missing and not what to do, so nobody closed it. They all parse — the skip was hiding a clean result nobody could confirm. |
| 4 | `SKIP live exposition not checked (pass --metrics URL)` | `verify.sh` accepted no `--metrics` flag. **The remedy the skip named did not exist**, so the check was unreachable from the suite no matter what an operator did. |
| 5 | `SKIP gpufab-ops-01 is unreachable` | a live publish check that had silently stopped measuring after a host rename, and would have reported that skip forever. Visible only because its author appended "(this is not a pass)". |
| 6 | `t121-red VERDICT: PROVEN`, `t123 62 passed` | neither was registered in `verify.sh`. Both ran by hand and **never once appeared in a suite total** — every "3622 PASS, 0 FAIL" excluded them. |
| 7 | a `t_zero` grep passing | satisfied by the explanatory COMMENT beside the code it checked. Four separate times, including one where the module's own docstring named the literal it was forbidding. |
| 8 | `t121-red` control passing | the mutation it applied could not change the verdict: `judge()` derived UNREADABLE from `observed == 0`, so stripping the REASON left the verdict untouched. The control had been blind since it was written. |

### What they have in common

**A report about what was EXAMINED was read as a report about what is TRUE.**
"0 to destroy" is a statement about resources, not attributes. A skip is a
statement about what did not run. A green from a hand-run test is a statement
about one invocation. None of them is evidence about the system.

### Rules — additions to §7, equally binding

8. **A check must be able to FAIL, and you must have watched it do so.** Not
   "the controls exist" — run them. A control that cannot change the verdict is
   worse than no control, because it is counted. When a control passes,
   confirm it failed for the REASON it names: this project has had a control
   report success while the defect it reintroduced went undetected, and another
   whose mutation targeted a branch no test case could reach.

   **8a. A mutation must change behaviour BY CONSTRUCTION, not by chance** —
   and watching a control fail ONCE does not establish this. Added 2026-11-20,
   because rule 8 as first written was not sufficient. `t108-red` stripped
   `sorted(keys)` from a 25-key SET and expected the contested VNI to move;
   Python randomises string hashes per process, so the first key kept it about
   1 run in 25, and in exactly those runs the control declared itself blind. It
   had passed six consecutive suites. A sibling control replaced interface
   names with `eth{hash(a_if)%64+1}` — the same randomised hash — which became
   a NO-OP whenever it landed on an interface's own number, roughly 1 run in
   4096: worse to diagnose, not better, because a control that goes blind
   annually is one nobody believes.

   The fixes are the shape to copy. `sorted(keys, reverse=True)` keeps the walk
   ORDERED, so the mutation is a change of POLICY rather than a dice roll, and
   the contested value provably moves. `eth99` against a 64-port maximum is
   provably a name no link has. In both cases the new mutation was verified
   across ten `PYTHONHASHSEED` values before being believed.

   So: if a control's effect depends on iteration order, a hash, a timestamp, a
   race or anything else the run does not fix, it is not a control — it is a
   lottery ticket that usually wins. Make the difference structural, then prove
   it over the varying input, not over one run.

   **8b. The same hazard applies to the OBSERVATION, and there it is worse.**
   Added 2026-12-29. Rule 8a governs the mutation; `t102` lost six weeks to the
   other half. Its SIGKILL section probed for the child with
   `pgrep -f "slowmake $NAME"`, and the OWNER's own argv ends with
   `.../bin/slowmake <NAME>` — measured, three matching pids while no slowmake
   process existed at all. So the wait loop exited before the child was forked,
   `t_ok "the create child is running"` observed nothing, and the `kill -9`
   landed at an arbitrary point in the owner's startup, sometimes inside the
   fork→`prctl` window where `PR_SET_PDEATHSIG` is not yet armed and the child
   genuinely IS orphaned. One failure in about 45 suites.

   A probabilistic MUTATION costs you one control. A probabilistic OBSERVATION
   costs you the assertion in both directions: none of that check's 43 green
   runs can be credited with having seen a child, because the probe could not
   tell a child from the owner. And its failures look exactly like flake, which
   is the most expensive disguise a real defect can wear.

   Two things generalise. **Have the subject announce itself** rather than
   probing for it: the child now writes its own pid as its first statement,
   which is strictly after `preexec_fn` has run, so the window is closed by
   construction instead of by a wider timeout — and the probe then reads
   `/proc/<pid>/cmdline`, which cannot match the owner and cannot read a
   recycled pid as the child surviving. **And an intermittent failure in a
   check whose system under test has not changed is evidence about the CHECK.**
   `t102` passed 128/0 in four consecutive suites and the ownership tool was
   untouched for six weeks; re-running until green would have buried that.

   **8c. A bound that covers one REPRESENTATION covers nothing elsewhere, and
   the planner answers anyway.** `max_vm_per_vcpu` is calibrated on QEMU guests
   and enforced on `kind: sonic-vm` alone — by `place()` through `_is_vm`, and
   by `host-capacity.sh` through `grep -c 'kind: *sonic-vm'`. At container or
   frr fidelity BOTH evaluate to "nothing to bound", which is not a looser
   bound but no bound: RAM is the only term left, and `place()` planned
   s5-32768 — 2055 switch nodes, 99260 links — onto ONE n2-standard-80, at
   $3.88/h with its 6800 cross-host links collapsed to zero. The deploy gate is
   fail-closed and VOIDs, so the number never reaches a deploy; it reaches a
   human, and `gcp_catalog.yaml`'s own header already says what that costs:
   *"latent only because nobody provisioned from its host count"*. A bound
   whose guard clause evaluates to false must refuse, not pass — and the
   refusal must name the measurement that would lift it.

   **8d. A LITERAL COPY OF A DERIVED PARTITION, and the one guard that watched
   it.** Added 2026-12-30. The fabric's lifecycle units are derived
   (`management_units()`), and seven scripts wrote the answer down instead:
   `UNITS=(dc1-pod001 dc1-pod002 core)` in c11, in both admit-s2 scripts and in
   three experiment probes, plus the clab labs, labels and topology filenames
   built from that third name across five a-series checks. c12 had carried the
   same literal, it VOIDed a paid instance, and `t106-red` reintroduces exactly
   that mutation — **in c12**. So the defect was guarded in one file while the
   property lived in seven, and when the core tier was cut into shards every one
   of the others would have iterated two of six units and called it a complete
   sweep. That is rule 10's failure mode with a guard standing next to it,
   looking at the wrong thing.

   The sweep that found them keys on the PROPERTY: an assignment whose VALUE
   spells unit names — two or more of them, or any core shard, since a shard's
   number is the model's to assign while one pod named as an experiment's
   subject is legitimate. And **its own control caught that it was still a
   spelling sweep**: the first predicate required the variable to be called
   `*UNIT*`, so `CORE_U=dc1-core01` walked straight past it. The control was
   three lines pushed through the same filter — two that must match, one that
   must not — and it failed on the first run. A new sweep reports "none" whether
   the tree is clean or the predicate is blind; the control is the only thing
   that tells those apart.

   **8e. A CALIBRATION IS A CLAIM ABOUT THE CONDITIONS IT WAS TAKEN IN, and
   about the range it was taken over.** Added 2026-12-30. `max_vm_per_vcpu: 0.75`
   rests on S1 — 48 guests on 64 vCPU — and S2's 106/128, and **both were
   single-host fabrics with zero cross-host tunnels.** Every rung above s1-512
   plans them: 400 endpoints per host at s2-1024, up to 470 at s4-10240, each one
   a vxlan netdev whose whole datapath is in the host kernel and is therefore
   paid in softirq jiffies on the same vCPUs that bound is dividing up, where no
   process accounting shows it. The bound was not wrong; it was being applied
   outside the regime it was measured in, which is the same defect as 8c with the
   axis rotated — 8c is a bound covering one REPRESENTATION, this is a bound
   covering one OPERATING REGIME.
   And it could not have been charged even if the number existed: the crossing
   count was returned as a bare fabric total, so **there was nothing to charge a
   host with**. A cost term needs a denominator before it needs a coefficient.
   The same rule caught the instrument that would supply the coefficient: its
   idle sweep ran 0, 8, 32, 64 tunnels, and applying that slope to a host
   carrying 416 is a 6.5x extrapolation of a linearity checked over the first
   sixth of the range. So a measured charge carries the range it was measured
   over and the planner REFUSES above it — a fit is only a fit where it was
   fitted — and the sweep now brackets the operating point.
   The corollary is the useful part: **derive the pass criterion before paying
   for the measurement.** Each rung's spare vCPU over its busiest host's endpoint
   count says what the answer must come in under — 0.0128, 0.0034, 0.0028, and
   **zero** at s2-1024, whose plan is already at 100% of the density bound with
   400 uncharged endpoints on top. A run that comes back above those is a
   finding, not a failure, and nobody has to decide afterwards what the number
   meant.

   **8f. AN INSTRUMENT THAT AGGREGATES ACROSS A DIMENSION THE CALLER VARIED
   reports one number correct for none of it — and reports it PROVEN.** Added
   2026-12-30. `tunnel_cost.per_packet_cost` sums the conditions of a kind,
   which is right for replicates and wrong the moment the caller varies
   something. The probe's own contract drives TWO packet sizes, 128 B and 8000 B,
   precisely because the answer differs between them; fed both in one conditions
   file the judge reported a single blended figure with `PER_PACKET_COST`
   **PROVEN**. Measured: true deltas of 2.0 and 6.0 us/pkt came out as **4.0**, a
   figure no fabric will ever reproduce. Nothing in the module knew the dimension
   existed, so nothing could refuse it. This is 8c and 8e again from a third
   angle — those are a bound applied outside its representation and outside its
   regime; this is an aggregate taken across a dimension nobody declared.
   Two things make the fix hold. The spread is **derived** from bytes/packets
   and not taken from a declared field: a declared size is a second copy of a
   fact the samples already carry, and the copy is what survives when the load
   driver quietly ignores the size it was asked for. And the PASSING leg now
   states the span it observed, so the pass is a positive observation rather
   than the absence of a complaint — which is the difference between "the arms
   matched" and "nobody checked whether they matched".
   **And the guard needs the no-false-positive case asserted beside it.** A
   stitched frame exceeds its local twin by exactly 50 B of VXLAN/UDP/IP/Ethernet,
   so a correct 128-byte run's two arms differ by 1.29x. A refusal keyed on "the
   arms differ at all" would refuse every real run, so the test asserts the 1.29x
   case PASSES in the same breath as asserting the 47x case fails.

   **8g. A PROPERTY SWEEP KEYED ON LAYOUT, ON PROSE, OR ON ITS OWN CONTROL FILE.**
   Added 2026-12-30, and all three were found by running controls rather than by
   reading. §10's rule says to sweep the property and not the shape; these are
   the three ways a sweep still ends up matching a spelling.
   *Layout:* `grep -cE 'compute ssh.*2>/dev/null'` requires both halves on one
   PHYSICAL line, and they sit on two lines of the same logical command — so the
   control that reintroduced a stderr-dropping runner went undetected and
   reported the wrong reason. Join the continuations first, and assert the join
   sees whole commands.
   *Prose:* a sweep for a port literal fired on the operator-facing line that
   names the port which must NOT be opened. That line is correct and necessary
   and cannot configure anything. The property is that the port is a PARAMETER,
   which is provable by passing one through and reading it back — a behaviour,
   not a spelling.
   *Its own control file:* a red file must CONTAIN the defect text in order to
   reintroduce it, so it is a second copy of every pattern it mutates, by
   construction. Exclude it BY NAME with the reason, and assert the exclusion
   still exists AND still carries the pattern.
   The fourth instance is the sharpest and belongs with 10a: a derived harness
   inherited a snapshot-coverage guard keyed on `$P/`, while the test it guards
   writes `$SRC/`. It matched nothing and would have reported a complete
   snapshot whether or not one existed — the exact defect it was written to
   prevent, carried through a generation of copying. **A sweep that matches
   NOTHING AT ALL must refuse**, because "none found" and "the predicate is
   blind" are the same output.

9. **A benign report is not a measurement.** A skip, a `0 to destroy`, a
   `No changes`, a `not applicable` — each describes the scope of what was
   looked at. Before trusting one, name what it would have had to examine to be
   meaningful, and confirm it examined that. **Every skip must state how to
   close it**, and that remedy must exist: a skip whose remedy is absent is a
   permanent hole wearing the costume of a temporary one.

10. **Sweep the PROPERTY, not the shape.** A pattern matches a spelling; the
    defect is a behaviour. A sweep for `hostname -s | sed` missed three live
    derivations that used `|| hostname` and reported "one derivation" while ten
    remained. Key on what every variant shares — the fallback, the laundering,
    the missing registration — and name exemptions individually, asserting each
    one still EXISTS so the sweep cannot quietly become a scan of nothing.

11. **A derived input is part of the measurement.** A denominator supplied by
    the caller is a guess with a number's authority. The tunnel-cost window was
    taken from a `sleep 3` while the counters were 3.2 s apart, because the read
    happens inside a snapshot — 6.5% off, past the USER_HZ cross-check, which
    would have made EVERY window of the paid run UNREADABLE. Measure the
    denominator at the same instant as the numerator.

12. **An experimental control stated is not a control imposed.** Two arms of a
    measurement differed 18% in guest density while claiming to isolate
    transport; the confound was documented as "a residual confounder stated
    rather than claimed away" and left in place. Stating a confounder does not
    control one. Hold it constant, assert that you did, and prove the assertion
    fails when it is not.
