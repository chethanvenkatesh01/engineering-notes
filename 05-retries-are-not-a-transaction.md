# Retries are not a transaction

*Engineering note · A synthetic, reproducible study of local crash recovery and concurrent delivery*

A timeout creates ambiguity: did the worker do nothing, do half the work, or finish and fail to acknowledge it? Resending the request is straightforward. Making the intended state true after resending it is the harder problem.

In the [Reliable AI Systems lab](https://github.com/chethanvenkatesh01/reliable-ai-systems), a small SQLite ledger makes that distinction observable. Each synthetic event has a stable ID and an integer amount. Successful processing must leave exactly one matching ledger entry and add the amount to a counter exactly once. The counter is deliberately mundane: it gives the experiment a precise oracle without involving a model, customer system, or external service.

## An idempotency marker is only as good as its commit boundary

Consider three orders of operation:

- **Atomic:** commit the marker and the counter increment in one transaction.
- **Marker first:** commit the marker, then commit the increment.
- **Effect first:** commit the increment, then commit the marker.

The last two are intentionally defective controls. A process can terminate after the first commit but before the second. With marker-first processing, a retry sees the marker and skips an effect that never committed. With effect-first processing, a retry sees no marker and repeats an effect that did commit. In both cases, the retry can report normal completion while the total remains wrong. More retries cannot repair a mistaken definition of success.

An atomic transaction changes the recovery question. If the child exits before commit, both writes are rolled back; if it exits after commit, both are visible to the retry. The two state changes have one local durability boundary, rather than two separately durable narratives about what happened.

## Evidence, not just a diagram

The lab launched separate child interpreters and injected abrupt exits at selected write and commit boundaries. It used a readiness barrier to coordinate concurrent delivery, then replayed all events in a fresh generation of workers. Each matrix trial began with a fresh database. Across three implementations, two worker counts, and two schedules, the experiment ran 12 trials and injected 15 abrupt exits. The counter-error prediction matched the observed result in every trial.

Here are the mixed-fault outcomes after full replay:

| Implementation | 2 workers: expected 248 | 4 workers: expected 508 |
| :--- | ---: | ---: |
| Atomic | 248 | 508 |
| Marker first | 222 | 482 |
| Effect first | 274 | 534 |

The atomic variant passed all four matrix cells; each intentionally defective control passed only its two normal-schedule cells. Crucially, every final ledger matched the synthetic source and subsequent duplicate storms made no further counter change, including the defective controls. **A stable state can be a wrong state.** Neither ledger completeness nor successful duplicate suppression is sufficient evidence on its own.

The study also tested the race a settled-ledger replay misses: two or four workers receiving the same eight previously unseen IDs. Both atomic trials applied exactly eight events; the remaining eight or 24 attempts were recognized as duplicates. A separate forced write-lock probe observed an explicit timeout while the parent retained the lock and a successful atomic application after release.

## What I would carry into an engineering review

- Specify the invariant in terms of observable state before implementing retry logic; a response code can be weaker evidence than state reconciliation.
- Test both sides of a durability boundary, including an abrupt exit just after a successful commit but before acknowledgment.
- Exercise concurrent first deliveries, not only replays against a settled ledger. Use intentionally defective controls to demonstrate that the oracle can detect errors.
- Separate semantic regression gates from performance observations. The lab checks exact state outcomes against a checked-in fixture; recorded wall-clock timing is descriptive and is not a CI latency target.

There is a cost to combining mutations: the transaction must hold its write reservation across the coupled operation. Under contention this can increase waits or refusals. The lock probe demonstrates the existence of that tradeoff, not its magnitude at scale. A bounded retry policy and operational observability remain design work, rather than automatic properties of atomicity.

## Where the conclusion stops

This result supports local atomic application for the specific workloads tested. SQLite serializes writers; the experiments used at most four workers, deterministic data, and selected process-exit boundaries. They did not exercise machine power loss, storage corruption, distributed consensus, queue guarantees, or effects in another service. A local database transaction does not make an external API call atomic; external operations need an independently reasoned consistency and recovery strategy. No production reliability, throughput, latency, or model-performance claim follows from this experiment.

The wider lesson is methodological: build an experiment in which success and failure leave distinguishable evidence, then make both outcomes reproducible. That is a stronger foundation for a reliability argument than a reassuring retry loop.
