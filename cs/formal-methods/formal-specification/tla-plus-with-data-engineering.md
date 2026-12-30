# TLA+ for data engineering

Can a data pipeline be described in [TLA+](tla-plus.md)? **Yes, for its coordination
layer**: offsets, checkpoints, commits, retries, leader changes and concurrent writers.
That's where pipelines lose or duplicate data. TLA+ is a poor fit for checking **what the
transformations compute** (whether a SQL query or join produces the right values); other
formal methods handle that better.

> DBSP tells you **what** the pipeline computes; TLA+ tells you **whether the machinery
> delivers it correctly** despite failures.

## What to model

| Pipeline concern | Property to check | Typical bug TLA+ finds |
|---|---|---|
| **Exactly-once delivery** | Every input record affects the output exactly once, even if any step crashes | Sink writes, then crashes before committing the offset → duplicate on restart |
| **Offset / checkpoint commit** | The committed offset is never ahead of durably written output | Data loss after a failover |
| **Replication** (Kafka, logs) | Acknowledged writes are never lost; replicas never diverge | Leader election picks a replica missing committed data |
| **Concurrent writers to a table** (Iceberg, Delta, Hudi) | Commits are serializable; no lost updates | Two jobs commit over each other's snapshot |
| **Transactions across systems** | Read-process-write is atomic | A consumer sees aborted data |
| **Ordering and watermarks** | Per-key order is preserved; a window closes only after its watermark passes | Late events dropped incorrectly, out-of-order updates |
| **Idempotent retries / backfills** | Reprocessing gives the same result | Retries double-count aggregates |

### The modelling pattern

| Spec part | For a pipeline |
|---|---|
| **Variables** | Source log, consumer offsets, sink contents, in-flight and operator state |
| **Actions** | Read, process, write, commit offset, **crash**, restart |
| **Invariant** | No loss and no duplicates: "sink = f(source[1..committed])" |
| **Liveness** | Every record is eventually processed, if crashes stop |

Allowing `Crash` between any two steps is what makes the model useful: TLC tries every
crash point that testing would rarely hit.

## What TLA+ is not good for here

| Question | Better tool |
|---|---|
| Does this SQL or join compute the right result? Is the incremental version equivalent to the batch query? | Algebraic models: [DBSP](../../../data/pipeline/DBSP.md), differential dataflow; proof assistants |
| Does my code match the protocol? | Trace validation or model-based testing against the spec; see [TLA+ → connecting the spec to the code](tla-plus.md#connecting-the-spec-to-the-code) |
| Latency, throughput | Benchmarks, queueing models |

## Existing work

### TLA+ specs of real data systems

| System | Work |
|---|---|
| **Kafka replication** | [hachikuji/kafka-specification](https://relatedrepos.com/gh/hachikuji/kafka-specification): Jason Gustafson (Confluent), presented at Kafka Summit 2018 ([*Hardening Kafka Replication*](https://de.slideshare.net/ConfluentInc/hardening-kafka-replication)). Older; a fork extends it to tiered storage |
| **Kafka KRaft and KIP-966** | Jack Vanlightly's kafka-tlaplus specs, discussed on the [Kafka dev list](https://mail-archive.com/dev@kafka.apache.org/msg133611.html) |
| **Kafka transactions** | Vanlightly, [*Verifying Kafka Transactions*](https://jack-vanlightly.com/analyses/2024/12/3/verifying-kafka-transactions-diary-entry-2-writing-an-initial-tla-spec) (2024): a diary series building a TLA+ spec step by step |
| **Delta Lake** | Vanlightly, [*Understanding Delta Lake's Consistency Model*](https://jack-vanlightly.com/analyses/2024/4/29/understanding-delta-lakes-consistency-model) (2024). Model checking finds consistency violations when both put-if-absent storage and write coordination are disabled |
| **Hudi** | TLA+ model of copy-on-write tables, in the same [table-formats series](https://jack-vanlightly.com/analyses/category/Table+formats) |
| **Iceberg, Paimon** | Same series, modelled in **Fizzbee** (a Python-like alternative to TLA+); see [Iceberg part 3](https://jack-vanlightly.com/analyses/2024/8/6/apache-icebergs-consistency-model-part-3) |
| **Exactly-once Kafka read-process-write** | [*Modelling Exactly-Once Using TLA+*](https://medium.com/@fqaiser94/exactly-once-modelling-using-tla-3c792655be44): tutorial series; the best small worked example to start from |
| **Elasticsearch** | [elastic/elasticsearch-formal-models](https://github.com/elastic/elasticsearch-formal-models): replication and cluster coordination |
| **Others** | [tlaplus/Examples](https://github.com/tlaplus/Examples): community specs, including snapshot and consensus algorithms |

### Formal models of stream processing (not TLA+)

| Work | Contribution |
|---|---|
| [*Failure Transparency in Stateful Dataflow Systems*](https://arxiv.org/abs/2407.06738) (ECOOP 2024) | Operational semantics of Flink-style checkpointing (asynchronous barrier snapshotting), with a proof that recovery is invisible to the user; a first step towards a verified stateful dataflow stack |
| [*Delivery, Consistency, and Determinism: Rethinking Guarantees in Distributed Stream Processing*](https://arxiv.org/abs/1907.06250) (2019) | Argues "exactly-once" has never been formally defined; gives a formal model and definitions |
| [*CheckMate: Evaluating Checkpointing Protocols*](https://arxiv.org/abs/2403.13629) (2024) | Experimental comparison of checkpointing protocols; not formal, but a map of what to model |
| Carbone et al., [*Lightweight Asynchronous Snapshots for Distributed Dataflows*](https://arxiv.org/abs/1506.08603) (2015) | Flink's checkpoint algorithm; a natural target for a TLA+ spec |
| Chandy, Lamport, *Distributed Snapshots* (ACM TOCS, 1985) | The snapshot algorithm underneath, from TLA+'s author |
| [DBSP](../../../data/pipeline/DBSP.md) and [stream processing formalisms](../../../data/pipeline/stream-processing.md) | What a streaming query computes, as equations |

**Gap:** no published TLA+ spec of Flink's checkpointing was found (as of 2026-12). Flink's
barrier snapshotting plus a two-phase-commit sink, checked for exactly-once under
crashes, would be a worthwhile project.

## Where to start

1. Work through *Modelling Exactly-Once Using TLA+*: Kafka source, processor, sink and
   offsets.
2. Read Vanlightly's Delta Lake analysis to see how a table format's commit protocol is
   modelled.
3. Model your own pipeline's commit path, with crash and restart as actions and the
   invariant "no loss, no duplicates".
