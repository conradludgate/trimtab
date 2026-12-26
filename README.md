# Trimtab

A Rust runtime for durable control planes.

**Project brief · 26 December 2026 · Proposed design**

Build a framework that lets a developer or coding agent write a small, synchronous Rust controller and get a crash-recoverable distributed service with a reproducible failure test. The first application will provision, resize and delete a database backed by simulated storage and compute providers.

**The first release succeeds if a developer can explain why a database is stuck, reproduce the failure locally and deploy a fix without dropping pending work.** Throughput matters once that path works.

## 1. The product boundary

The framework has three primitives. A **state machine** decides what to do. An **effect** describes an operation that a trusted executor may perform. A **durable queue** carries work and results across crashes. Reconciliation and finite jobs share this machinery but have different delivery semantics.

| Request | What the runtime must preserve |
| --- | --- |
| Resize from 2 to 4 to 8 cores | The latest desired size. Intermediate wakeups may coalesce. |
| Take two backups | Two distinct operation IDs, each with its own outcome. Retries reuse the original ID. |
| Delete and recreate a database with the same name | Separate resource identities. Late results from the old instance must never mutate its replacement. |

The primary users are infrastructure teams building their own control planes. The framework owns concurrency, recovery, deployment and diagnostics. Application authors own business policy, provider semantics and domain invariants. A general workflow language, transparent async stack replay and a new distributed database are outside the first release.

## 2. The programming model

One transition consumes one input and the current state of one object. It returns the replacement state, proposed effects or messages, and a description of what would allow progress. The SDK should make ordinary reconciliation concise.

~~~rust
// Illustrative SDK. Inputs are immutable snapshots. No calls perform I/O.
fn reconcile(db: &Database, cx: &Context) -> Plan {
    if db.deleting() {
        return db.plan_cleanup(cx);
    }

    let storage = cx.child::<Volume>("data");
    let Some(volume) = storage.ready() else {
        return storage.ensure(db.volume_spec());
    };

    cx.child::<Compute>("primary")
        .ensure(db.compute_spec(volume.id()))
}
~~~

Here, `ensure` compares the snapshot with the target and returns a plan. It records a dependency when waiting, emits a change when required and reports readiness when converged. Unknown observations must never imply absence. The SDK derives child identity from the parent UID and child key. A new operation gets a separate durable ID that survives retries.

No controller awaits another controller, takes a distributed lock or opens a transaction. Every nonterminal outcome declares a wakeup source, a retry deadline or a reason for operator intervention. The runtime records dependency edges and detects closed cycles with no outstanding source of progress. A cycle alone is insufficient evidence of deadlock.

## 3. The correctness contract

**A transition may run many times. Only a valid commit makes its decisions durable.** Validate the shard epoch, object UID, revision, module version and input identity in the same atomic operation that consumes the input, writes state and records effects, messages and timers. A lost commit acknowledgement must be resolvable by durable identity.

| Failure | Required behaviour |
| --- | --- |
| Desired state changes during reconciliation | Capture a wakeup sequence and acknowledge only through that sequence. Preserve a later wakeup even when the spec generation is unchanged. |
| A child becomes ready while its parent subscribes | Register the dependency and recheck its observed revision, or provide equivalent replay. A missed notification cannot strand the parent. |
| A worker pauses through reassignment | Once the successor acquires the shard, storage rejects every older commit. A cached routing decision conveys no write authority. |
| A volume is created but its response disappears | Look up the stable operation ID or retry with a provider-enforced idempotency key. If neither is safe, record an indeterminate outcome and stop automatic creation. |
| An earlier resize arrives after a newer one | Require conditional application at the destination for order-sensitive changes. Deduplication alone cannot prevent stale writes. |
| Controller code traps repeatedly | Bound retries, quarantine the affected input and expose the diagnostic. Unrelated objects keep progressing. |

Provider adapters must declare whether an operation is idempotent, discoverable and fenceable. Reject unsupported safety requirements at registration. An external system that cannot reject stale writer promotions cannot support a single-writer guarantee through this runtime alone.

## 4. WASM execution and live upgrades

Run the compiled controller in Wasmtime with no ambient I/O, fresh logical memory per call, deterministic engine settings, fixed resource limits and fuel metering. Cache compiled modules by digest. Pass time and randomness explicitly when required. Pin the ABI, codec and engine profile for replay. Native Rust executors hold credentials and validate every proposed effect against tenant, resource and capability boundaries.

Upgrade between committed transitions. A pure migration converts persisted state. Commit the new module digest and schema version atomically with the migrated state. Require compatibility with pending timers, old messages and effect results, or drain them first. Keep prior artifacts for replay. Rollback after an incompatible migration needs an explicit reverse migration or a forward repair.

Shadow a candidate on recorded inputs with effect dispatch disabled. Compare proposed changes, especially destructive operations. The first upgrade test must include an outstanding volume allocation returning after the code changes.

## 5. Scale through sticky ownership

Design for millions of objects across thousands of logical shards. **Start with fixed hash buckets and move their execution ownership in groups.** This keeps the unit of storage fencing stable while allowing the placement controller to change group boundaries. A prefix tree can represent placement later if measurements justify it.

- Hash an immutable object or affinity key into a logical bucket. Route through a locally cached, versioned assignment table. Use affinity sparingly because a hot group limits parallelism.
- A placement leader monitors worker incarnations and proposes moves. Heartbeat workers. Persist assignments and monotonic ownership epochs. Keep coordination off the object commit path. The design requires neither PostgreSQL nor etcd.
- Each bucket has one authoritative storage location. Storage validates authorised ownership transfers and fences prior epochs. During a group move, publish each bucket as ready only after acquisition. A failed coordinator can resume a partially completed move.
- Cache hot state on the owning worker. Run independent objects concurrently. Recover due work from durable indexes and load objects lazily. Never scan every idle object to resume a shard.
- Deliver cross-bucket messages through an atomic outgoing record and a deduplicating destination inbox. Acknowledge delivery only after durable receipt. Keep provider executors independently scalable.

Prefer stable assignments. Rebalance sustained queue age, CPU and memory pressure with a movement budget. Reserve capacity for recovery, apply per-tenant fairness and limit concurrency per downstream service. Test mass recovery under provider throttling before tuning steady-state throughput.

**Trade-off.** A fixed bucket bounds placement granularity. A single hot object still serialises. Defer adaptive splits, delegated leases and independent storage migration until a workload shows which limit matters. If placement becomes unavailable, existing owners may continue while storage can enforce their authority. Reassignment pauses.

## 6. Verification as a developer feature

Run the production WASM artifact against a deterministic model of storage, providers and scheduling. Exhaustively explore small bounded worlds and run seeded simulations for larger ones. Save the shortest discovered failure trace with module digests, input bytes, engine settings and model bounds. Replay it as a regression test.

Start with two workers, one bucket, one database and two controller versions. Inject lost responses, duplicate delivery, stale observations, crashes, ownership transfer and upgrade. Check safety after each step. Test convergence under explicit assumptions that inputs stabilise, providers recover and runnable work gets scheduled. Include infinite retry cycles in liveness analysis. A bounded pass covers only the explored model. Real storage adapters need concurrent fault tests against the same contract.

An operator asking why a database is pending should see its last committed transition, current owner and epoch, dependency chain, pending operation IDs and next wakeup. A coding agent should receive the same evidence in machine-readable form.

## 7. Build order and acceptance gates

| Stage | Deliverable | Evidence needed to proceed |
| --- | --- | --- |
| 1 · Semantics | Rust SDK, simulated providers, in-memory store and deterministic scheduler | Deliberately break allocation deduplication and wakeup tracking. The checker must find and replay both bugs. |
| 2 · Durability | WASM host and one real transactional backend behind a conformance suite | Kill the process around every commit and provider boundary. Recover without lost acknowledged work or silent duplicate allocation. |
| 3 · Distribution | Two workers, explicit ownership transfer, durable routing and a live upgrade | Resume a paused old worker after takeover. Reject its commit, accept the delayed provider result exactly once logically and finish provisioning. |
| 4 · Scale | Sticky placement, lazy recovery, bounded queues and an independent executor pool | Benchmark 10 million objects across 16,384 buckets with skewed demand. Lose a worker under throttling. Measure recovery, cache churn and time to convergence. |

The scale figures are proposed experiments, not capacity claims. Vary idle population at fixed active load to detect hidden full scans. Record p99 ready-to-run delay, oldest pending age by tenant, successful effects per attempt, durable writes per transition and time to first successful commit after takeover.

**First decision after the prototype.** Does the restricted SDK make ambiguous effects and lost wakeups difficult to express while keeping the database controller readable? If it does, select the first production backend by testing atomic commits, fencing and indexed recovery. If it does not, fix the controller API before investing in cluster management.

## Design references

- [Oxide RFD 704](https://rfd.shared.oxide.computer/rfd/0704) — workflow recovery, upgrades and planning one step at a time.
- [Google Slicer, OSDI 2016](https://files.usenix.org/s3fs-public/cdn/osdi16-adya.pdf) — assignment distribution and locality under reassignment.
- [AWS October 2025 incident](https://aws.amazon.com/message/101925/) — stale control actions and recovery congestion.
- [Crossplane managed resources](https://docs.crossplane.io/v2.3/managed-resources/managed-resources/) — ambiguous creation outcomes.
- [Sieve, OSDI 2022](https://www.usenix.org/conference/osdi22/presentation/sun) and [Anvil, OSDI 2024](https://www.usenix.org/conference/osdi24/presentation/sun-xudong) — fault injection and controller liveness.
- [Wasmtime deterministic execution](https://docs.wasmtime.dev/examples-deterministic-wasm-execution.html) and [Stateright](https://github.com/stateright/stateright) — candidates for the execution and checking prototypes.
