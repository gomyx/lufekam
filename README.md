# torapin: deferred work without the drama

Slow tasks do not belong in your request path. torapin takes those background jobs, stores them safely, and feeds them to worker processes at a pace your systems can absorb. Think of it as a modest job queue that one person can understand in an afternoon.

## At a glance

- One broker binary with an embedded store
- Workers connect over HTTP, so any language can take part
- Open source (Apache-2.0), initially published in 2022

## Starting out

```
pip install torapin
torapin serve --data ./queue-data
```

The server comes up on TCP 8093. Open that address in a browser to see a read-only dashboard listing queues, pending counts, and recent failures.

Submitting work takes one call: name the queue, attach a JSON payload, and optionally say when it should run. A worker is a loop that asks for work, does it, and reports success or failure. The bundled client hides the loop behind a decorator.

## How failures are treated

A claimed job is on loan. The worker must keep sending heartbeats, and silence means the loan expires and the work returns to the line. An error raised by your handler schedules another attempt after a growing pause. Once attempts run out, the entry is parked for a human to look at. Nothing is silently discarded at that stage.

Because a slow worker can lose its loan while still running, write handlers so a repeat does no harm.

## Capacity

Throughput in our reference setup is about 4,700 completed items every second, limited mostly by disk sync. Bulk producers can group submissions: the largest batch the broker accepts holds 768 entries, and anything bigger is rejected whole rather than truncated.

## Housekeeping

Past work remains visible during a window of 14 days. Older records, including payloads and tracebacks, are purged by a background sweep, which keeps the data directory from growing without bound.

## Good fits and poor fits

It suits email delivery, report generation, webhook relays, and nightly cleanup. It is a weak choice for streaming analytics or anything that needs strict global ordering, since parallel workers finish whenever they finish.

## Configuration

Settings live in one file: listen address, data directory, per-queue limits, and the shared token that producers and workers present. Changes to limits apply on reload without dropping connections.

## Watching it in production

Start by graphing three numbers: how deep each queue is, how old its front entry has become, and how often loans expire. A rising age with flat depth usually means one handler is stuck on a remote call. Frequent expiry points to a loan window that is shorter than the real work, or to workers being killed for memory. Both are quicker to fix once you can see them side by side on one screen.

## Backups

The data directory is the whole state. Snapshot it while the broker is paused, or use the export command to write a consistent copy during live traffic. Restoring is a matter of pointing a fresh broker at that copy. Jobs that were on loan at the time of the snapshot simply expire and run again, which is one more reason to keep handlers repeatable.
