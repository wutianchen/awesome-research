# Formal methods curriculum

Free university courses, lecture videos and textbooks for learning formal methods. For
the concepts themselves, see [Formal methods](README.md). Links were checked on
2026-12-27.

Few courses publish full lecture videos, so each entry says whether it offers
**videos**, **notes or slides**, or a **free book**.

## Courses with video lectures

| Course | Topics | Format |
|---|---|---|
| **Leslie Lamport, *The TLA+ Video Course*** | TLA+ from scratch, by its creator | [YouTube playlist](https://www.youtube.com/watch?v=p54W-XOIEF8&list=PLWAv2Etpa7AOAwkreYImYt0gIpOdWQevD); see also [TLA+](formal-specification/tla-plus.md) |
| **CMU 15-414 *Bug Catching: Automated Program Verification*** | Hoare logic, SAT/SMT, model checking, Why3 | The [S21](https://www.cs.cmu.edu/~15414/s21/) and [S22](https://www.cs.cmu.edu/~15414/s22/index.html) course pages say lectures were recorded to YouTube; the channel is linked from the course pages |
| **Oregon Programming Languages Summer School (OPLSS)** | Type theory, Coq/Agda, program logics, semantics, verification; a week of lectures each year | About 20 years of lectures on YouTube; see the [OPLSS site](https://www.cs.uoregon.edu/research/summerschool/summer23), the [2024 playlist write-up](https://i-programmer.info/news/98-languages/17493-watch-the-oregon-programming-language-summer-school-lectures.html) and [OPLSS/videography](https://github.com/OPLSS/videography) |
| **Eric Hehner, *Formal Methods of Software Design*** (Toronto) | Program specification and refinement; programming as mathematics | [34 online lectures](https://www.cs.utoronto.ca/~hehner/FMSD/) (the page says its older YouTube copies are out of date, youtube series https://www.youtube.com/watch?v=89fKiaMxHrA&list=PLfsVAYSMwskseQbJ242TApAzA7fW83KyH) |
| **Toronto CSC410** | Software testing and verification, including Dafny | [Lecture videos](https://www.cs.toronto.edu/~azadeh/teaching/csc410/videos.html) (the page notes the Dafny demos are slightly out of date) |

## University courses with free materials

| Course | Topics | Format |
|---|---|---|
| **MIT 6.820 *Fundamentals of Program Analysis*** (OCW, Fall 2015, Armando Solar-Lezama) | Operational semantics, type systems, axiomatic semantics (Hoare logic, separation logic), abstract interpretation, model checking; uses Coq | [Course](https://ocw.mit.edu/courses/6-820-fundamentals-of-program-analysis-fall-2015/), [lecture notes](https://ocw.mit.edu/courses/6-820-fundamentals-of-program-analysis-fall-2015/pages/lecture-notes); no videos |
| **Stanford CS357S *Formal Methods for Computer Systems*** (Caroline Trippel) | SAT/SMT, model finding, model checking, symbolic execution, synthesis, interactive theorem proving; a research seminar | [Course page](https://web.stanford.edu/class/cs357s) |
| **Stanford CS357 *Advanced Topics in Formal Methods*** (earlier offering) | SAT/SMT and their applications; bounded and IC3 model checking | [Course page](https://web.stanford.edu/class/cs357/) |
| **Oxford *Computer-Aided Formal Verification*** | CTL and LTL model checking, BDDs, symbolic and bounded model checking, k-induction | [Course page](https://www.cs.ox.ac.uk/teaching/courses/2025-2026/computeraidedverification/) |

No Stanford formal-methods course with public lecture videos was found.

## Free textbooks

| Book | Topics |
|---|---|
| **Pierce et al., [*Software Foundations*](https://softwarefoundations.cis.upenn.edu/)** (UPenn) | Logic, programming-language semantics and verification, all in Coq |
| **Chlipala, [*Formal Reasoning About Programs*](https://adam.chlipala.net/frap/)** (MIT) | Semantics, Hoare logic, model checking, refinement; in Coq |
| **Nipkow & Klein, [*Concrete Semantics*](http://www.concrete-semantics.org/)** | Semantics and verification in Isabelle/HOL, with slides |
| **Lamport, [*Specifying Systems*](https://lamport.azurewebsites.net/tla/book.html)** | TLA+; free PDF |
| **Lean community, [*Theorem Proving in Lean 4*](https://lean-lang.org/theorem_proving_in_lean4/)** | Interactive theorem proving in Lean |

## Suggested path

| Step | Goal | Resource |
|---|---|---|
| 1 | Specify and model-check designs | Lamport's TLA+ video course, then *Specifying Systems* |
| 2 | Verify programs | CMU 15-414 videos, or the MIT 6.820 notes |
| 3 | Use a proof assistant | *Software Foundations*, Volume 1; OPLSS lectures for depth |
| 4 | Understand model checking | The Oxford course page, with Clarke, Grumberg & Peled, *Model Checking* |
