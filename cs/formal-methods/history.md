# A history of formal methods

How the field grew from hand proofs of single routines into tools that check operating
systems, compilers, cloud policies and mathematics. For the concepts, see
[Formal methods](README.md); for courses, see the [curriculum](curriculum.md).

```
1940s–60s   ORIGINS          proofs of programs by hand: assertions, Floyd–Hoare logic
1968–80     FOUNDATIONS      the software crisis; derivation, semantics, concurrency, temporal logic
1980s       AUTOMATION       model checking, BDDs, proof assistants, specification languages
1990s       INDUSTRY         expensive failures; hardware verification, B in railways, TLA+
2000s–10s   SCALE            SAT/SMT, static analysers, verified compiler and kernel, cloud
2020s       AI               LLMs that write proofs; formal checkers that judge them
```

## 1. Origins: proving programs by hand (1940s–1960s)

The first programmers already asked how to know a program is right. The answer was to
write **assertions** about the machine state at points in the program, and to show that
each step preserves them.

| Year | Who | Contribution |
|---|---|---|
| 1947 | Goldstine & von Neumann | *Planning and Coding of Problems*: flow diagrams with "assertion boxes" stating what holds at each point |
| 1949 | Alan Turing | *Checking a Large Routine*: proves a factorial routine correct with assertions and a termination argument |
| 1963 | John McCarthy | *A Basis for a Mathematical Theory of Computation*: programs as mathematical objects to reason about |
| 1966 | Peter Naur | *Proof of Algorithms by General Snapshots*: assertions at points in the program |
| 1967 | Robert Floyd | *Assigning Meanings to Programs*: assertions on flowchart edges, loop invariants, and termination by well-founded sets |
| 1969 | Tony Hoare | *An Axiomatic Basis for Computer Programming*: the triple $\{P\}\,C\,\{Q\}$ and proof rules for each statement, now called **Floyd–Hoare logic** |

Turing's three-page paper was largely forgotten until Morris and Jones republished and
annotated it in 1984.

## 2. Foundations: the software crisis (1968–1980)

The 1968 **NATO Software Engineering Conference** in Garmisch named the "software crisis":
large projects ran late, over budget and full of errors. One response was to treat
programming as mathematics.

| Theme | Year | Who | Contribution |
|---|---|---|---|
| Structured programming | 1968 | Dijkstra | *Go To Statement Considered Harmful*: structure makes programs possible to reason about |
| Derivation | 1971 | Niklaus Wirth | *Program Development by Stepwise Refinement*: refine a program from a coarse description |
| Derivation | 1975–76 | Dijkstra | Guarded commands and **weakest preconditions**; *A Discipline of Programming* (1976): derive the program from its specification |
| Semantics | 1971 | Scott & Strachey | **Denotational semantics**: a program means a mathematical function |
| Semantics | 1981 | Gordon Plotkin | **Structural operational semantics**: meaning as rules for execution steps |
| Static analysis | 1977 | Patrick & Radhia Cousot | **Abstract interpretation**: compute sound approximations of all executions |
| Concurrency | 1976 | Owicki & Gries | Hoare logic extended to parallel programs |
| Concurrency | 1977 | Leslie Lamport | *Proving the Correctness of Multiprocess Programs*: the **safety** and **liveness** properties |
| Temporal logic | 1977 | Amir Pnueli | *The Temporal Logic of Programs*: "always" and "eventually" for programs that never terminate |
| Process algebra | 1978, 1980 | Hoare; Robin Milner | **CSP** (1978) and **CCS** (1980): algebras of communicating processes |
| Proof assistants | 1967; 1972–79 | de Bruijn; Milner | **Automath** (1967), the first proof checker; **LCF** (1972, Edinburgh LCF 1979), whose meta-language became **ML** |
| Theorem proving | 1970s | Boyer & Moore | An automated prover for recursive functions (*A Computational Logic*, 1979), later Nqthm and ACL2 |
| Specification | 1970s | IBM Vienna; Abrial | **VDM** from IBM's Vienna lab; **Z**, begun by Jean-Raymond Abrial and developed at Oxford in the 1980s |

Refinement also became a calculus in this period and the next: Back's refinement calculus
(1978), Hehner's predicative programming (1984), Morgan's *Programming from
Specifications* (1990), and Hehner's *A Practical Theory of Programming* (1993).

## 3. Automation: let the machine check it (1980s)

Hand proofs did not scale. The 1980s produced tools that check properties
**automatically**, and proof assistants that check proofs written with human help.

| Year | Who | Contribution |
|---|---|---|
| 1981 | Clarke & Emerson | **Model checking**: decide automatically whether a finite-state system satisfies a temporal-logic (CTL) formula |
| 1982 | Queille & Sifakis | The same idea, independently, in the CESAR tool |
| 1986 | Randal Bryant | **Binary decision diagrams (BDDs)**: compact representations of Boolean functions |
| 1990 | Burch, Clarke, McMillan, Dill & Hwang | **Symbolic model checking** with BDDs: "$10^{20}$ states and beyond". McMillan's SMV followed |
| 1980s | Gerard Holzmann | **SPIN**: explicit-state model checking of protocols, from Bell Labs |
| 1980s | Gordon; Paulson | **HOL** and **Isabelle**, proof assistants in the LCF tradition |
| 1984–88 | Martin-Löf; Coquand & Huet | Dependent type theory; the **Calculus of Constructions** (1988), the basis of **Coq** (first released 1989, now Rocq) |
| 1987 | David Harel | **Statecharts**: hierarchical state machines with exact semantics |

Model checking was the turning point. It needs no proof from the user, and when a property
fails it returns a **counterexample trace**. Clarke, Emerson and Sifakis received the 2007
Turing Award for it.

## 4. Industry takes notice (1990s)

Expensive failures made the case that testing alone was not enough.

| Year | Event | What followed |
|---|---|---|
| 1985–87 | **Therac-25** radiation overdoses, caused partly by a race condition in software | A standard case study in safety-critical software |
| 1994 | **Pentium FDIV bug**: missing entries in a division lookup table. Intel took a charge of about \$475 million | Intel and other chip makers invested heavily in formal verification of arithmetic units |
| 1996 | **Ariane 5 flight 501** destroyed 37 s after launch: a 64-bit float to 16-bit integer conversion overflowed in reused Ariane 4 code | Interest in static analysis that proves the absence of run-time errors |
| 1998 | **Paris Métro Line 14 (Météor)** opens, driverless. Its safety-critical software was developed with the **B method** (Abrial, *The B-Book*, 1996) | B became established for railway signalling |

Specification languages for designs matured as well:

| Year | Who | Contribution |
|---|---|---|
| 1992 | SRI | **PVS**, a proof assistant widely used at NASA |
| 1994 | Lamport | **TLA**, the Temporal Logic of Actions; the TLA+ language and the TLC model checker followed, with *Specifying Systems* (2002) |
| 1999 | Biere, Cimatti, Clarke & Zhu | **Bounded model checking**: unroll the system $k$ steps and hand the result to a SAT solver |
| 1990s–2002 | Daniel Jackson | **Alloy**: lightweight relational models, checked by a SAT-based analyser |

## 5. Scale: verification of real systems (2000s–2010s)

Fast SAT and SMT solvers and mature proof assistants made it possible to verify whole
systems, not just algorithms.

| Year | Who | Result |
|---|---|---|
| 2001 | Moskewicz et al. | **Chaff**: a much faster SAT solver, and the start of modern CDCL solvers |
| 2002 | Ball & Rajamani (Microsoft) | **SLAM**, later the Static Driver Verifier: model checking of Windows device drivers |
| 2002 | Reynolds; O'Hearn | **Separation logic**: local reasoning about pointers and heaps |
| 2003 | Blanchet, Cousot et al. | **Astrée**: abstract interpretation proves the absence of run-time errors in Airbus fly-by-wire code |
| 2005 | Georges Gonthier | The four-colour theorem proved in Coq |
| 2006 | Xavier Leroy | **CompCert**: a C compiler proved in Coq to preserve program meaning |
| 2008 | de Moura & Bjørner (Microsoft) | **Z3**, an SMT solver that became the back end of many tools |
| 2009 | Klein et al. (NICTA) | **seL4**: an operating-system microkernel with a machine-checked proof of functional correctness |
| 2010 | Rustan Leino | **Dafny**: a programming language with built-in verification |
| 2011 | Yang et al. | **Csmith** random testing finds hundreds of bugs in GCC and LLVM, but no wrong-code bugs in CompCert's verified parts |
| 2014 | Hales et al. | **Flyspeck**: a formal proof of the Kepler conjecture (published 2017) |
| 2015 | Newcombe et al. | *How Amazon Web Services Uses Formal Methods*: TLA+ found serious design bugs in DynamoDB, S3 and other systems |
| 2015 | Calcagno et al. (Facebook) | **Infer**: separation-logic analysis run on every code change |
| 2015 | de Moura et al. | **Lean**, a proof assistant; Lean 4 followed in 2021 |
| 2017–19 | Project Everest; MIT | Verified cryptography in production: **HACL\*** in Firefox, **Fiat Cryptography** in Chrome's BoringSSL |
| 2018 | Backes et al. (AWS) | **Zelkova**: SMT-based reasoning about AWS access policies, run for customers |

The 2010s also brought **lightweight formal methods** into everyday engineering:
property-based testing, model-based testing, TLA+ for distributed designs, and analysers
in code review that need no proof from the developer.

## 6. Formal methods and AI (2020s)

| Year | Event |
|---|---|
| 2022 | The **Liquid Tensor Experiment** completes a Lean formalisation of a recent result by Peter Scholze |
| 2024 | DeepMind's **AlphaProof** reaches silver-medal standard at the International Mathematical Olympiad with proofs checked in Lean |
| 2020s | Language models generate code, specifications and proofs. A proof checker or model checker judges the result, because a generated proof is either accepted by the checker or rejected |

The roles have inverted. Formal methods once needed experts to write every proof. Now a
model can propose, and the formal tool acts as the trusted judge.

## Turing Awards for formal methods

| Year | Recipient | Cited for, among other work |
|---|---|---|
| 1972 | Edsger Dijkstra | Structured programming, program derivation |
| 1978 | Robert Floyd | Assigning meanings to programs |
| 1980 | Tony Hoare | Axiomatic semantics, CSP |
| 1991 | Robin Milner | LCF, ML, CCS |
| 1996 | Amir Pnueli | Temporal logic in computer science |
| 2007 | Edmund Clarke, E. Allen Emerson, Joseph Sifakis | Model checking |
| 2013 | Leslie Lamport | Distributed and concurrent systems, including TLA |

## Patterns across the history

| Pattern | Example |
|---|---|
| Ideas arrive decades before tools | Floyd–Hoare logic (1969) became routine only with SMT-backed verifiers such as Dafny (2010) |
| Failures drive adoption | FDIV made hardware verification standard; Ariane 5 pushed static analysis |
| Automation beats expressiveness in practice | Model checking and SMT spread faster than interactive proof |
| Lightweight use spreads first | Teams adopt specs and model checking (TLA+, Alloy) before full proofs |
| The trusted base shrinks | From trusting the programmer, to trusting a small proof checker (the **de Bruijn criterion**) |

## Reference

- A. M. Turing, *Checking a Large Routine*, Conference on High Speed Automatic Calculating Machines, Cambridge, 1949. Annotated in F. L. Morris and C. B. Jones, *An Early Program Proof by Alan Turing*, IEEE Annals of the History of Computing 6(2), 1984
- R. W. Floyd, *Assigning Meanings to Programs*, Proc. Symposia in Applied Mathematics 19, AMS, 1967
- C. A. R. Hoare, [*An Axiomatic Basis for Computer Programming*](https://doi.org/10.1145/363235.363259), CACM 12(10), 1969
- N. Wirth, [*Program Development by Stepwise Refinement*](https://doi.org/10.1145/362575.362577), CACM 14(4), 1971
- E. W. Dijkstra, *Guarded Commands, Nondeterminacy and Formal Derivation of Programs*, CACM 18(8), 1975; *A Discipline of Programming*, Prentice Hall, 1976
- P. Cousot and R. Cousot, *Abstract Interpretation: A Unified Lattice Model for Static Analysis of Programs*, POPL 1977
- A. Pnueli, *The Temporal Logic of Programs*, FOCS 1977
- E. M. Clarke and E. A. Emerson, *Design and Synthesis of Synchronization Skeletons Using Branching Time Temporal Logic*, Logics of Programs, LNCS 131, 1981
- J.-P. Queille and J. Sifakis, *Specification and Verification of Concurrent Systems in CESAR*, International Symposium on Programming, LNCS 137, 1982
- R. E. Bryant, *Graph-Based Algorithms for Boolean Function Manipulation*, IEEE Trans. Computers C-35(8), 1986
- J. R. Burch, E. M. Clarke, K. L. McMillan, D. L. Dill and L. J. Hwang, *Symbolic Model Checking: 10^20 States and Beyond*, LICS 1990
- L. Lamport, *The Temporal Logic of Actions*, ACM TOPLAS 16(3), 1994; [*Specifying Systems*](https://lamport.azurewebsites.net/tla/book.html), Addison-Wesley, 2002
- A. Biere, A. Cimatti, E. Clarke and Y. Zhu, *Symbolic Model Checking without BDDs*, TACAS 1999
- B. Blanchet et al., *A Static Analyzer for Large Safety-Critical Software*, PLDI 2003
- X. Leroy, *Formal Certification of a Compiler Back-End*, POPL 2006
- L. de Moura and N. Bjørner, *Z3: An Efficient SMT Solver*, TACAS 2008
- G. Klein et al., *seL4: Formal Verification of an OS Kernel*, SOSP 2009
- X. Yang, Y. Chen, E. Eide and J. Regehr, *Finding and Understanding Bugs in C Compilers*, PLDI 2011
- C. Newcombe et al., [*How Amazon Web Services Uses Formal Methods*](https://doi.org/10.1145/2699417), CACM 58(4), 2015
- C. Calcagno et al., *Moving Fast with Software Verification*, NASA Formal Methods 2015
- E. C. R. Hehner, [*A Practical Theory of Programming*](https://www.cs.toronto.edu/~hehner/aPToP/), Springer, 1993; free PDF, [also in this folder](a-practical-theory-of-programming.pdf)
- E. M. Clarke, E. A. Emerson and J. Sifakis, *Model Checking: Algorithmic Verification and Debugging*, Turing lecture, CACM 52(11), 2009
