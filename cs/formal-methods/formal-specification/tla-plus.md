# TLA+

**TLA+** is a language for writing **formal specifications** of systems, especially
concurrent and distributed ones, created by Leslie Lamport. It is based on the
**Temporal Logic of Actions** (TLA) plus set theory. A spec describes a system as the set
of its allowed **behaviours** (sequences of states), and tools check that every behaviour
satisfies the properties you care about. For the field as a whole, see
[Formal methods](../README.md).

## TLA+ in formal methods

TLA+ covers several parts of formal methods at once:

| Part of formal methods | Role of TLA+ | Tool |
|---|---|---|
| **Foundations** | Temporal logic (TLA) + Zermelo–Fraenkel set theory | |
| **Formal specification** | The core use: write *what* the system must do as an initial state plus a next-state relation | TLA+, or **PlusCal** (pseudocode-like, translated to TLA+) |
| **Formal verification: model checking** | Explore every reachable state of a finite instance of the spec and check invariants and temporal properties; report a counterexample trace | **TLC**, **Apalache** (symbolic, SMT-based) |
| **Formal verification: theorem proving** | Machine-checked proofs that hold for **all** instances, not just small ones | **TLAPS** (TLA+ Proof System) |
| **Refinement** | "Implementation spec ⇒ abstract spec": a detailed design implements an abstract one when its behaviours are a subset. In TLA this is plain logical implication | TLC, TLAPS |
| **Lightweight formal methods** | Most industrial use: write the spec and model-check small instances, without full proofs | TLC |

On the [levels of rigour](../README.md#levels-of-rigour), typical TLA+ use is **level 0**:
specify the design and model-check it. TLAPS takes it towards level 2, but for the
**design**, not the code.

What TLA+ does **not** do: verify your implementation. It checks a model of the design.
Bugs in code that doesn't match the spec are out of its reach unless you connect the two
(see [below](#connecting-the-spec-to-the-code)).

## A minimal spec

```tla
---- MODULE Counter ----
EXTENDS Naturals
VARIABLE x

Init == x = 0                                   \* initial state
Next == IF x < 3 THEN x' = x + 1 ELSE x' = 0    \* x' is x in the next state
Spec == Init /\ [][Next]_x                      \* every step is a Next step (or stutters)

TypeOK == x \in 0..3                            \* invariant to check
====
```

With a config file `SPECIFICATION Spec` and `INVARIANT TypeOK`, TLC explores all four
reachable states and confirms the invariant. If it failed, TLC would print the shortest
sequence of states leading to the violation.

| Concept | Meaning |
|---|---|
| State | An assignment of values to variables |
| Behaviour | An infinite sequence of states |
| Action | A formula relating the current state (`x`) to the next (`x'`) |
| `[]` (always), `<>` (eventually) | Temporal operators, for safety and liveness properties |
| Stuttering `[Next]_x` | Steps that leave `x` unchanged are allowed, which is what makes refinement work |

## Where it is used

* **AWS** used TLA+ on DynamoDB, S3, EBS and other systems, and found serious design bugs
  that testing and review had missed (Newcombe et al., 2015).
* **Microsoft** used it for Azure Cosmos DB's consistency levels and other services.
* **MongoDB** used it for its replication protocol (Davis, Schvimer, Ganesan, 2020).

## TLA+ and property-based testing

Not a replacement, but they combine well. TLA+ checks the **design**; property-based
testing (PBT) checks the **code**.

| | Property-based testing | TLA+ (TLC) |
|---|---|---|
| What is checked | Your real code (Python, Java, …) | A mathematical model of the design |
| Properties written in | The host language (`assert sorted(out)`) | TLA+ formulas: invariants, temporal properties |
| How inputs are explored | **Random** inputs, shrunk to a minimal failing case | **Every** reachable state (exhaustive), or random behaviours in simulation mode |
| Finds | Bugs in the implementation | Bugs in the **design**: races, lost updates, protocol flaws |
| Misses | Rare interleavings that random sampling doesn't hit | Bugs in code that doesn't match the spec |

### 1. TLC simulation mode: PBT on the spec itself

`-simulate` makes TLC generate **random behaviours** of the spec and check the
invariants on each, instead of exploring every state. It's the closest thing to PBT
inside TLA+, and useful when the state space is too big to explore exhaustively. It still
checks the model, not your code.

```
java -cp tla2tools.jar tlc2.TLC -simulate -depth 100 MySpec.tla
```

### Connecting the spec to the code

```
          design bugs                        implementation bugs
TLA+ spec ──TLC (exhaustive or -simulate)──► invariants hold?
    │  ▲
    │  └─ trace validation: do logged runs of the code fit the spec?   (3)
    └──── test generation: replay spec traces against the code         (2)
                            ▲
      PBT / stateful PBT ───┘  random inputs and operation sequences, run against the real code
```

### 2. Spec → tests: model-based test generation

Use TLC or Apalache to **generate traces** from the spec, replay each trace against the
implementation, and check that it ends in the same states. The spec is both the test
generator and the oracle. MongoDB did this for a replication protocol (*eXtreme
Modelling in Practice*, VLDB 2020).

### 3. Code → spec: trace validation

Log the implementation's real executions (from PBT, fuzzing or chaos tests), then use
TLC to check that **each logged trace is a valid behaviour of the spec**. If it isn't,
either the code or the spec is wrong (Cirstea, Kuppe, Merz et al., 2024).

### A practical setup

1. **Design** in TLA+ and model-check the protocol to find design bugs.
2. **Implement**, and test the code with **stateful PBT** (Hypothesis
   `RuleBasedStateMachine`, QuickCheck state-machine testing). Write the PBT model as a
   simplified version of the TLA+ spec, and reuse the spec's invariants as PBT assertions.
3. Optionally, **log traces** from those runs and validate them against the spec.

TLA+ makes sure the design is right, PBT makes sure the code is right, and trace
validation checks that the code matches the design. See also
[Can LLMs write good property-based tests?](../../../papers/2307.04346-can-llms-write-good-property-based-tests.pdf).

## Tools

| Tool | What it does |
|---|---|
| [TLC](https://github.com/tlaplus/tlaplus) | Explicit-state model checker; exhaustive or `-simulate` |
| [Apalache](https://github.com/apalache-mc/apalache) | Symbolic model checker using SMT; bounded checking of larger state spaces |
| TLAPS | TLA+ Proof System: machine-checked proofs |
| PlusCal | Algorithm language that translates to TLA+ |
| TLA+ Toolbox, VS Code extension | Editors with the parser (SANY), TLC and TLAPS built in |


# Reference

* [How Amazon Web Services Uses Formal Methods](https://cdn.amazon.science/67/f9/92733d574c11ba1a11bd08bfb8ae/how-amazon-web-services-uses-formal-methods.pdf) (Newcombe et al., CACM 2015)
* [PAXOS Algorithm](https://lamport.azurewebsites.net/video/consensus-on-transaction-commit.pdf)
* [TLA plus](https://github.com/tlaplus) on GitHub: TLC, SANY, the Toolbox ([tlaplus/tlaplus](https://github.com/tlaplus/tlaplus))
* Lamport. *Specifying Systems: The TLA+ Language and Tools for Hardware and Software Engineers*. Addison-Wesley, 2002. [lamport.azurewebsites.net/tla/book.html](https://lamport.azurewebsites.net/tla/book.html)
* [My TLA+ Home Page](https://lamport.azurewebsites.net/tla/tla.html) (Lamport)
* [Formal Development of a Network-Centric RTOS](https://www.researchgate.net/profile/Eric-Verhulst/publication/315385340_Formal_Development_of_a_Network-Centric_RTOS/links/58db8c504585154bc67316c4/Formal-Development-of-a-Network-Centric-RTOS.pdf)
* [Lamport TLA+ Course Lecture 1: Introduction to TLA+ (HD)](https://www.youtube.com/watch?v=p54W-XOIEF8&list=PLWAv2Etpa7AOAwkreYImYt0gIpOdWQevD)
* Lamport. *The Temporal Logic of Actions*. ACM TOPLAS, 1994.
* [Apalache](https://github.com/apalache-mc/apalache): symbolic model checker for TLA+.
* Davis, Schvimer, Ganesan. *eXtreme Modelling in Practice*. VLDB 2020. [arXiv:2006.00915](https://arxiv.org/abs/2006.00915)
* Cirstea, Kuppe, Merz et al. *Validating Traces of Distributed Programs Against TLA+ Specifications*. 2024. [arXiv:2404.16075](https://arxiv.org/abs/2404.16075)
* Claessen, Hughes. *QuickCheck: A Lightweight Tool for Random Testing of Haskell Programs*. ICFP 2000.
