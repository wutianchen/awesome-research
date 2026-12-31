# Formal methods

**Formal methods** are mathematically rigorous techniques for **specifying, developing
and verifying** software and hardware. Instead of describing a system in prose and
checking it with a few tests, you describe it in a language with exact meaning (logic,
set theory, automata) and reason about **every** possible behaviour.

Proving a system correct (**formal verification**) is the best-known part, but not the
whole field. Writing a precise specification, without proving anything, already counts
as a formal method.

| Topic | Note |
|---|---|
| History: from Turing's 1949 proof to model checking, verified systems and AI | [history.md](history.md) |
| Curriculum: free courses, lecture videos and textbooks | [curriculum.md](curriculum.md) |
| TLA+: specifying and model-checking designs, and combining it with property-based testing | [tla-plus.md](formal-specification/tla-plus.md) |
| TLA+ for data pipelines: exactly-once, checkpoints, table-format commits, and existing specs of Kafka and Delta Lake | [tla-plus-with-data-engineering.md](formal-specification/tla-plus-with-data-engineering.md) |

## What it consists of

```
formal methods
├── foundations              logic, set theory, type theory, automata, program semantics
├── formal specification     say precisely WHAT the system must do
├── formal verification      prove the system DOES it
├── refinement / synthesis   derive the implementation FROM the spec
└── lightweight methods      use specs without full proofs: spec-based testing, runtime checks
```

### 1. Foundations

| Area | Used for |
|---|---|
| Propositional and first-order logic | Writing properties; SAT and SMT solvers decide them |
| Temporal logic (LTL, CTL) | Properties over time: "always", "eventually", "until" |
| Set theory, relations | Modelling data and state (Z, B, Alloy, TLA+) |
| Type theory | Proof assistants (Coq/Rocq, Lean); "propositions as types" |
| Automata, transition systems | Modelling behaviour as states and transitions |
| Program semantics: operational, denotational, axiomatic | Giving programs an exact meaning. **Hoare logic** $\{P\}\,C\,\{Q\}$: if $P$ holds before $C$ runs, $Q$ holds after |

### 2. Formal specification

A **specification** states what a system must do, independent of how it does it.

| Style | Idea | Languages |
|---|---|---|
| Model-based (state) | State plus operations that change it, with pre- and postconditions | Z, VDM, B / Event-B |
| State machines and actions | The system as a set of allowed behaviours (sequences of states) | **[TLA+](formal-specification/tla-plus.md)**, PlusCal |
| Relational | Structures and constraints, checked for small instances | **Alloy** |
| Algebraic | Data types defined by equations between operations | CASL, OBJ |
| Process algebras | Concurrent processes communicating | CSP, CCS, π-calculus |
| Contracts in code | Pre- and postconditions and invariants attached to functions | Dafny, SPARK, JML, Eiffel |

Typical properties:

| Kind | Meaning | Example |
|---|---|---|
| **Safety** | Nothing bad ever happens | "Two nodes are never leader at the same time" |
| **Liveness** | Something good eventually happens | "Every request eventually gets a response" |
| **Invariant** | Always true in every reachable state | "The balance is never negative" |
| **Functional correctness** | Output matches the specification | "`sort` returns a sorted permutation of its input" |

### 3. Formal verification

Proving, for **all** inputs and executions, that a system satisfies its specification.

| Technique | How it works | Automation | Tools |
|---|---|---|---|
| **Model checking** | Explore every reachable state of a finite model; return a counterexample trace on failure | Push-button | TLC (TLA+), SPIN, NuSMV, CBMC (bounded) |
| **Interactive theorem proving** | A human writes the proof; the tool checks every step | Manual, most expressive | Coq/Rocq, Isabelle/HOL, Lean |
| **Deductive (auto-active) verification** | Annotate code with contracts and loop invariants; an SMT solver discharges the proof obligations | Semi-automatic | Dafny, Why3, Frama-C, SPARK, Verus |
| **Abstract interpretation** | Over-approximate all runs to prove no errors of a class (overflow, null, division by zero) | Automatic, can raise false alarms | Astrée, IKOS |
| **Equivalence checking** | Prove two designs behave identically | Automatic | Hardware design flows, translation validation |
| **SAT / SMT solving** | The engine underneath most of the above | Automatic | Z3, CVC5 |

### 4. Refinement and synthesis

Instead of verifying code after it is written, **derive** it from the specification in
small steps, each proven to preserve correctness: **correct by construction**.

| Approach | Example |
|---|---|
| Stepwise refinement | Abstract spec → more concrete model → code, each step proven (B method, Event-B) |
| Code extraction | Write and prove a function in Coq, extract runnable OCaml or Haskell (CompCert) |
| Program synthesis | Generate a program that meets a specification automatically |

### 5. Lightweight formal methods

Use a formal specification for its precision, but check it cheaply instead of proving
it (Jackson & Wing, 1996).

| Method | Checks |
|---|---|
| Writing a spec only | Nothing automatic; the act of writing exposes ambiguities and design bugs |
| Bounded checking (Alloy, TLC on small models) | All cases up to a size limit ("small scope hypothesis": most bugs show up in small cases) |
| **Property-based testing** | A formal property on many **random** inputs (QuickCheck, Hypothesis). See [Can LLMs write good property-based tests?](../../papers/2307.04346-can-llms-write-good-property-based-tests.pdf) |
| Runtime verification | Monitor a running system against a temporal-logic spec |
| Design by contract | Assertions checked at run time |

## Levels of rigour

| Level | What you do | Cost | Example |
|---|---|---|---|
| 0: Formal specification | Write the spec; review and maybe model-check it | Low | AWS's TLA+ specs of DynamoDB and S3 protocols |
| 1: Formal development | Refine the spec to code with proof obligations, partly automated | Medium | Paris Métro Line 14 (B method) |
| 2: Machine-checked proof | Full proof of the implementation in a proof assistant | High | seL4, CompCert |

## Where it is used

| Domain | Example |
|---|---|
| Hardware | Model checking and equivalence checking became standard in chip design, notably after Intel's 1994 Pentium FDIV bug |
| Avionics | Astrée proved the absence of run-time errors in Airbus flight-control software; DO-333 is the formal-methods supplement to the DO-178C certification standard |
| Rail | B method for driverless metro lines |
| Operating systems | **seL4**: microkernel proven to implement its specification |
| Compilers | **CompCert**: C compiler proven to preserve program meaning |
| Distributed systems and cloud | TLA+ at AWS, Microsoft (Azure Cosmos DB) and others for protocol design |
| Cryptography | Verified implementations such as HACL* (used in Firefox) |
| Streaming and dataflow | Kahn networks, Lustre, DBSP: see [stream processing](../../data/pipeline/stream-processing.md) |

## Limits

| Limit | Why |
|---|---|
| **A proof is only as good as its spec** | If the spec is wrong or incomplete, a verified system can still do the wrong thing |
| **Undecidability** | Rice's theorem: no algorithm decides any non-trivial behavioural property for all programs. Tools either restrict the problem, approximate, or need human help |
| **State explosion** | Model checking grows exponentially with the number of variables and processes |
| **Cost and expertise** | Full proofs can take far more effort than writing the code (seL4: on the order of 20 person-years) |
| **The model ≠ the system** | Proofs about a model say nothing about the compiler, hardware or environment unless those are modelled too |

> "Program testing can be used to show the presence of bugs, but never to show their
> absence." — Edsger W. Dijkstra (1970)

## Formal methods vs formal verification

| | Formal methods | Formal verification |
|---|---|---|
| Scope | The whole discipline | One activity within it |
| Question | "How do we use math to get systems right?" | "Does this system satisfy this property, for all inputs?" |
| Needs a proof? | No | Yes: a proof, or an exhaustive check |
| Output | Specs, models, refined designs, proofs | A proof, or a counterexample |

## Key terms

### Specification vs model

A **specification** says *what must be true*. A **model** is an abstract, mathematical
description of *how a system behaves*. Verification checks one against the other:

```
model  M        how the system behaves       e.g. a state machine of a protocol
property φ      what must hold               e.g. "never two leaders"
verification    M ⊨ φ                        does every behaviour of M satisfy φ?
```

| | Specification | Model |
|---|---|---|
| Answers | **What** must hold: requirements, properties, contracts | **How** the system behaves, abstractly |
| Form | Logical formulas: invariants, temporal logic, pre- and postconditions | A state machine or transition system: states and steps |
| Completeness | Usually **partial**: only the properties that matter | Usually **complete** at its level: every possible behaviour |
| Satisfied by | Many systems: any that has the properties | One abstract system |
| Example | "Every request eventually gets a response"; "balance ≥ 0" | "Server is Idle or Busy; a request moves it to Busy, a reply back to Idle" |

"Model" has two meanings:

| Sense | Meaning |
|---|---|
| **Model of a system** (engineering) | A simplified mathematical representation of a system's behaviour: a transition system, automaton or Petri net |
| **Model of a formula** (logic) | A structure in which a formula is true: "M is a model of φ". **Model checking** gets its name from this: it checks whether the system's model is a model of the specification |

The line blurs because many specification languages are **model-oriented**: you specify a
system by writing an abstract model of it.

| Style | The spec is… | Languages |
|---|---|---|
| **Property-oriented** | A set of properties, with no model inside | LTL, CTL, algebraic specs |
| **Model-oriented** | An abstract model, plus the properties it must satisfy | Z, VDM, B, TLA+, Alloy |

A TLA+ module contains both, and its own tools use "model" in a third, narrower sense: a
**TLC model** is a configuration that makes the spec finite (constant values, what to
check). See [TLA+](formal-specification/tla-plus.md).

```tla
Spec    == Init /\ [][Next]_vars        \* the model: every allowed behaviour
TypeOK  == x \in 0..3                   \* a property: what must hold
THEOREM Spec => []TypeOK                \* verification: the model satisfies the property
```

#### "Model" is everywhere, and overloaded

"Model" is one of the most common terms in formal methods. Because it is overloaded, the
context has to tell you which meaning is intended:

| Where it appears | Meaning |
|---|---|
| **Model checking** (Clarke, Emerson, Sifakis; 2007 Turing Award) | A finite state-transition model of the system, checked against a property. The name also refers to the logic sense: checking that the model *is a model of* the formula |
| **Modelling** / "formal modelling" | Writing an abstract description of a system. Abrial's textbook is *Modeling in Event-B* |
| **Model-based (model-oriented) specification** | Specifying a system by writing an abstract model of it: Z, VDM, B, TLA+ |
| **Event-B / Rodin** | Each refinement level is a model, built from "machines" and "contexts" |
| **Model theory** (logic) | A structure in which a formula is true |
| **TLC model** (TLA+ tooling) | A check configuration: constant values plus which properties to check ([TLA+](formal-specification/tla-plus.md)) |
| **Model-based testing** | Generating tests from a formal model |

The confusing part is how "model" relates to "specification":

| Relationship | When | Example |
|---|---|---|
| **Opposites** | The model is *how the system behaves*, the specification is *what must hold*, and you check one against the other | Model checking: does M ⊨ φ? |
| **The same thing** | In model-oriented languages, the specification *is* an abstract model | A TLA+ `Spec == Init /\ [][Next]_vars` |
| **Relative** | In refinement, the model at one level is the specification for the level below | Abstract queue model → spec for the replicated-log design |

Good practice is to say which one you mean: "system model" vs "property", or "abstract
model" vs "concrete model".

### Refinement

System C **refines** specification A (written $C \sqsubseteq A$ or "C implements A") if
**every observable behaviour of C is a behaviour that A allows**. C may be more detailed,
more deterministic or more efficient, but it never does anything A forbids.

```
A   abstract spec        "the queue delivers each message exactly once, in order"
│   refines
B   design               "a leader replicates a log; followers ack; commit on majority"
│   refines
C   implementation       Raft-style code with timeouts, retries, persistence
```

Each arrow is a separate, small proof. Refinement is **transitive**, so C implements A,
and a model at one level is the specification for the level below.

| Kind | What becomes more concrete | Correctness condition | Example |
|---|---|---|---|
| **Operation (algorithmic) refinement** | *How* an operation computes its result | **Weaken the precondition, strengthen the postcondition** | Spec: "return any element of the set". Refinement: "return the smallest" |
| **Data refinement** | The *representation* of state | An **abstraction function** (or simulation relation) maps concrete states to abstract ones, and every concrete step maps to an allowed abstract step | Abstract `set` → sorted array; `abs(array) = set of its elements` |
| **Behavioural (trace) refinement** | The *sequence of steps* in a concurrent or distributed system | **Trace inclusion**: every concrete behaviour, seen through the mapping, is an abstract behaviour | One atomic "transfer money" step → debit, message, credit across two nodes |

| Property | Why it matters |
|---|---|
| **Safety is preserved** | If A never does something bad and C's behaviours are a subset of A's, C never does it either. Prove invariants once, on the small spec |
| **Divide and conquer** | Many small local proofs instead of one proof from spec straight to code |
| **Correct by construction** | Develop by refining, instead of verifying afterwards (B method, Event-B) |
| **Liveness needs care** | A system that does nothing has no bad behaviours, so it trivially refines a safety spec. "Eventually responds" must be shown separately, e.g. with fairness |

In TLA+, refinement is plain implication, `Impl => Spec`, under a **refinement mapping**
that writes the abstract variables as functions of the concrete ones. **Stuttering** makes
it work: concrete steps that don't change the abstract state count as abstract "do
nothing" steps (Abadi & Lamport, 1991).

| | Verification | Refinement |
|---|---|---|
| Relates | A system and a **property** | Two **models** at different levels of detail |
| Question | Does C satisfy P? | Does C implement A? |

#### When a refinement implements a correct spec wrongly

A wrong refinement shows up as a **failed proof obligation** with a **counterexample**.
"C refines A" is a claim you must *prove* or *check*. If C does something A forbids, the
check fails and the tool shows how. The verdict is always relative to A: it means "C does
not implement A", not "C is bad".

```
A  correct abstract spec        "each message delivered exactly once, in order"
│  claimed: C refines A
C  concrete design              retries on timeout
                                       │
   check  C ⇒ A  ───────────────────────┘
   ✗ counterexample: send m1 → timeout → resend m1 → deliver m1 → deliver m1   (duplicate)
```

Each refinement step comes with **proof obligations**:

| Obligation | Meaning | If it fails |
|---|---|---|
| **Initialisation** | Every concrete initial state maps to an abstract initial state | C can start in a state A doesn't allow |
| **Step correspondence** (simulation) | Every concrete step maps to an abstract step, or to a stutter | C takes a step A forbids: a **safety** violation |
| **Invariant preservation** | The linking (gluing) invariant between concrete and abstract state is kept | The mapping breaks partway through |
| **Guard strengthening / no new behaviour** | A concrete event happens only when its abstract counterpart could | C acts too early or in the wrong state |
| **Liveness / progress** | Under fairness, C eventually does what A promises | C deadlocks, or loops on internal steps forever |
| **Convergence** (Event-B) | New internal events can't run forever (a decreasing *variant*) | C diverges and never makes abstract progress |

How the tools report it:

| Method | How a wrong refinement shows up |
|---|---|
| **TLA+ / TLC** | Check `PROPERTY AbsSpec` (the abstract spec under a refinement mapping) on the concrete spec. TLC prints the shortest **behaviour of C that is not a behaviour of A** |
| **TLA+ / TLAPS** | The proof of `Impl => AbsSpec` doesn't go through; the unproven step names the action that breaks it |
| **B / Event-B** (Rodin, Atelier B) | Proof obligations are generated automatically. An **undischarged obligation** blocks the refinement and names the event and the invariant |
| **CSP / FDR** | FDR is a dedicated refinement checker: "Spec ⊑ Impl?" gives yes, or a **counterexample trace** (or a failure/divergence) |
| **Coq, Isabelle, Lean** | The simulation lemma can't be proved; the open proof goal shows the failing case |

Kinds of "wrong", and how each is caught:

| Kind | Example | Caught by |
|---|---|---|
| **Does something forbidden** (safety) | Duplicate delivery after a retry | Step correspondence: a counterexample trace |
| **Does nothing** (liveness) | Deadlock, so no bad behaviour but no progress | **Not** by safety refinement, since an idle system trivially refines a safety spec. Needs fairness and liveness checking |
| **Busy but stuck** (divergence) | Retries forever, never delivers | Liveness or convergence (variant) obligations |
| **A vacuous proof** | A refinement mapping that sends everything to the abstract initial state, so every step "stutters" and the proof passes while hiding the bug | Liveness checks; checking that the mapping makes abstract progress; review |
| **The mapping is wrong, not C** | C is correct, but the proof fails | Fix the mapping; sometimes it needs **history or prophecy variables** (Abadi & Lamport, 1991) |
| **The code ≠ the lowest model** | The model refines A, but the hand-written code doesn't match the model | Outside the refinement proof: code generated from the model, verified compilation, **translation validation**, or conformance and trace checking against the model |

What to do when it fails:

| Cause | Fix |
|---|---|
| C is genuinely wrong | Fix the concrete design (e.g. deduplicate on retry) and re-check |
| A is too strict (over-specified) | If A forbids something harmless, such as an ordering nobody needs, **weaken A**. That's a validation decision about the requirement, not a proof fix |
| The mapping or invariant is too weak | Strengthen the gluing invariant, or add auxiliary variables |
| The step is too big | Insert an intermediate model and refine in two smaller steps |

So formal methods never assume a refinement is right: every step carries obligations, and a
failure comes back as a concrete counterexample you can replay. There are two blind spots.
**Liveness and vacuity**: "does nothing" passes a safety-only check. **The code below the
last model**: that needs generated or verified code, or testing against the model.

### Simulation

"Simulation" has two meanings, and only one of them is a formal concept:

| Sense | Meaning | Formal? | Used in |
|---|---|---|---|
| **1. Simulation relation** | A relation R between the states of two systems: B **simulates** A if, whenever A takes a step, B can take a matching step and stay related. **Bisimulation** means each simulates the other, so they are behaviourally equivalent | **Yes** | Process algebra (CCS, CSP), equivalence checking; **forward and backward simulations are the standard way to prove refinement** |
| **2. Simulation as execution** | Run or step through a model on concrete or random inputs and observe what happens | **No**: it samples behaviours, it doesn't cover them all | TLC's `-simulate` mode, hardware design, Simulink, deterministic simulation testing |

They meet in refinement: one way to *prove* that C refines A is to *exhibit a simulation
relation* between them. In hardware, "simulation" (sense 2) is the usual contrast to
"formal verification": simulation tests some input sequences, while formal verification
covers all of them.

### Model checking, bounded model checking and simulation

| | Explores | Guarantee |
|---|---|---|
| **Model checking** | **Every** reachable state of a finite model | Property holds for the model, or a counterexample trace |
| **Bounded model checking** | **Every** behaviour up to depth *k*, usually encoded for a SAT solver (Biere et al., 1999) | Holds up to *k* steps; nothing beyond |
| **Simulation / testing** | **Some** behaviours: chosen, random or replayed | Only for the behaviours that ran |

### Verification vs validation

| | Verification | Validation |
|---|---|---|
| Question | *"Did we build the system right?"* | *"Did we build the right system?"* (Boehm) |
| Checks | The system against its **specification** | The specification against the **requirement** (intent) |
| Can a tool decide it? | Often: proofs, model checking, type checking | No: needs people, acceptance tests and review |

The step from an informal requirement to a formal specification is **formalisation**, and
no tool can check it. That's why a proof is only as good as its spec
(see [Limits](#limits)).


# Reference

* Hoare. *An Axiomatic Basis for Computer Programming*. CACM, 1969.
* Jackson, Wing. *Lightweight Formal Methods*. IEEE Computer, 1996.
* Clarke, Grumberg, Peled. *Model Checking*. MIT Press, 1999.
* Jackson. *Software Abstractions: Logic, Language, and Analysis* (Alloy). MIT Press, 2006.
* Abrial. *Modeling in Event-B: System and Software Engineering*. Cambridge University Press, 2010.
* Klein et al. *seL4: Formal Verification of an OS Kernel*. SOSP 2009.
* Leroy. *Formal Verification of a Realistic Compiler* (CompCert). CACM, 2009.
* Newcombe et al. *How Amazon Web Services Uses Formal Methods*. CACM, 2015.
* Woodcock, Larsen, Bicarregui, Fitzgerald. *Formal Methods: Practice and Experience*. ACM Computing Surveys, 2009.
* Pierce et al. [*Software Foundations*](https://softwarefoundations.cis.upenn.edu/) (Coq textbook, free online).
* Wirth. *Program Development by Stepwise Refinement*. CACM, 1971.
* Milner. *An Algebraic Definition of Simulation Between Programs*. IJCAI 1971.
* Hoare. *Proof of Correctness of Data Representations*. Acta Informatica, 1972. (Abstraction functions.)
* Back. *On the Correctness of Refinement Steps in Program Development*. PhD thesis, University of Helsinki, 1978. (Refinement calculus.)
* Park. *Concurrency and Automata on Infinite Sequences*. 1981. (Bisimulation.)
* Boehm. *Software Engineering Economics*. Prentice Hall, 1981. (Verification vs validation.)
* Morgan. *Programming from Specifications*. Prentice Hall, 1990.
* Abadi, Lamport. *The Existence of Refinement Mappings*. Theoretical Computer Science, 1991.
* Lynch, Vaandrager. *Forward and Backward Simulations*. Information and Computation, 1995.
* Biere, Cimatti, Clarke, Zhu. *Symbolic Model Checking without BDDs* (bounded model checking). TACAS 1999.
* Pnueli, Siegel, Singerman. *Translation Validation*. TACAS 1998.
* Roscoe. *Understanding Concurrent Systems*. Springer, 2010. (CSP refinement and the FDR checker.)
