# The crash between two writes

**Engineering note 03 · Chethan Venkatesh**

Retrying a failed task can make a system more reliable or less reliable. The difference is whether the task can distinguish work that never committed from work that committed but did not acknowledge completion.

## A small counterexample

Consider a consumer receiving an event with a stable identifier and a synthetic value of 11. It has two responsibilities: record the event ID and increment a counter by the value. The desired postcondition is exactly one record of the ID and one increment, even after a retry.

One might write a marker first, then perform the effect. If the process dies after the marker commits, a retry sees the marker and believes the work already happened. The event has been silently lost.

Reversing the order is not sufficient. If the effect commits first and the process dies before recording the marker, the retry applies the effect again.

The [reliability experiment](https://github.com/chethanvenkatesh01/reliable-ai-systems) tests these two intentionally flawed approaches alongside an atomic local transaction. Each trial creates a fresh SQLite database, launches a child process, uses abrupt termination at a specified boundary, reads persisted state and replays the same event in another child.

| Implementation | Successful invariant checks |
| --- | ---: |
| Shared database transaction | 4/4 |
| Commit marker first | 2/4 |
| Commit effect first | 2/4 |

The marker-first counter remains zero after two crash schedules; the effect-first counter becomes 22 after two schedules. The atomic variant recovers to 11 in all four tested schedules. The experiment also tests reuse of the same event ID with a different payload and rejects the mismatch.

## The boundary matters more than the label

Calling the atomic method "exactly-once" without qualification would be misleading. The local mutation is atomic because its event record and intended effect share one database transaction. An external network call might succeed while a local database write fails; conversely, a local database might record a pending effect that was never successfully sent.

A genuine design review therefore asks:

- Which state changes can share a transaction?
- Which external effects can be repeated safely?
- What stable identifier correlates an attempt with durable intent?
- How can a consumer distinguish failure from an unknown or partially applied outcome?

The answers differ across databases, APIs, queue protocols and business operations.

## Evidence before optimism

This is a single-machine subprocess-crash experiment, not a distributed-systems qualification. It does not establish behavior under power loss, split-brain conditions, concurrent delivery or external side effects. It establishes a narrower invariant under four explicit schedules.

The value of a boundary-specific experiment is that it reveals a real counterexample. Reliability is not an adjective added to an architecture diagram; it is a set of postconditions evaluated under the failures the architecture claims to tolerate.
