# Exams

Past papers sit in this folder as `<year>-<type>.pdf`. Below: the pattern analysis,
then the midterm and final preparation checklists.

Built by reading every past paper in this folder. The midterm
structure has not changed in five years.

## Midterm — the recurring five-question shape

| Q | Points | Task | Week |
|---|--------|------|------|
| P1 | 20 | **Construct a DFA** — two languages | [3](../weeks/03-regular-languages-finite-automata.md) |
| P2 | 20 | **Construct an NFA** — two languages, *minimum states* | [3](../weeks/03-regular-languages-finite-automata.md) |
| P3 | 15-25 | **Prove a language is not regular** — pumping lemma | [4](../weeks/04-pumping-lemma-regular.md) |
| P4 | 20-30 | **Give a CFG _and_ a PDA** for one language | [5](../weeks/05-context-free-grammars.md), [6](../weeks/06-pushdown-automata.md) |
| P5 | 10-20 | **Prove a language is not context-free** — CFL pumping lemma | [7](../weeks/07-pumping-lemma-cfl.md) |

Verified across 2020, 2022, 2023 and 2024. The 2020 paper swapped P5 for a Turing
machine variant equivalence proof (`HopTM`), so week 9 is not entirely safe to skip.

**The scoring rule on P2 matters:** *"Use as few states as you can. Fewest gets full
point, every extra state halves your point."* A correct NFA with one extra state
scores 50%. Practice minimizing, not just constructing.

## Actual questions asked

| Year | P1 DFA | P2 NFA | P3 not regular | P4 CFG + PDA | P5 not CF |
|------|--------|--------|----------------|--------------|-----------|
| 2020 | no `00` or `11`; 1s in groups of 2 or 4 | every 3rd position is 1; `1*(001+)*` | `{aᵏbᵐcⁿ : k+m+n=100}`, `{0ᵐ1ⁿ : m≠n}`, `{1ᵏy : y has ≤ k 1s}` | odd length, first=middle=last; `{aᵐbⁿ : m ≤ n ≤ 3m}`; `{aᵐbⁿ : m divides n}` | *(TM variant `HopTM` instead)* |
| 2022 | starts/ends same symbol, ≤ two 1s; #a not a multiple of 3 | last three symbols equal; starts/ends given, exactly two `a`, no repeats | `{aᵐbⁿ : n divides m}` | `{aᵏbᵐcⁿ : k+n=m}` | `{0ᵐ1ⁿ0ᵐ1ⁿ}` |
| 2023 | `10` before `011`; even #0s and ends `00`/`11` | no `aa`/`bb`/`cc`; ≥ one 1 and last three have one or two 0s | `{wwᴿy}` | *(see paper)* | *(see paper)* |
| 2024 | even #0s and ≤ two 1s; binary number divisible by 5 | last two symbols equal; `a`/`t` alternate ignoring `c`/`g` | `{0ᵏ1ᵐ0ⁿ : k>m>n>0}` | `{aᵏbᵐcⁿ : k ≥ m+n}` | `{0ᵐ1ⁿ0ᵏ : k=mn}` |

Recurring tricks worth drilling:
- **Divisibility / counting mod k** as DFA states (`#a mod 3`, binary value mod 5).
- **"Last k symbols"** languages — trivial as an NFA, exponential as a DFA. This is
  the point of the minimum-state scoring rule.
- **Linear constraints on `aᵏbᵐcⁿ`** for the CFG+PDA question — `k+n=m`, `k ≥ m+n`,
  `m ≤ n ≤ 3m` are all variations of the same stack-counting idea.
- **Nonlinear constraints** (`m divides n`, `k = mn`) are the not-context-free ones.

Reported by students who took the course in 2025-2026 (second-hand, not from a paper):
- The instructor told the class to pay attention to the exercises in the textbook.
- In proofs the order of the statements is graded: sentences written out of order get
  crossed out. Learn each proof as a sequence of steps, in the order used in lectures.
- Before the exam the instructor posted on Teams which topics would be asked.

## Instructor's midterm review — 26 Oct 2026 (Teams recording)

Dr. Murat Ak solved the whole 2024 midterm live. Typed key:
[2024-midterm-solutions.pdf](./2024-midterm-solutions.pdf); his final board pages:
[resources/2026-2027-fall/2026-10-26-midterm-2024-solved-board.pdf](../resources/2026-2027-fall/2026-10-26-midterm-2024-solved-board.pdf).
What he said that matters for the exam:

**Scope and format**
- Midterm covers Sipser Part 1 (chapters 0-2) **except 2.4** (deterministic CFLs).
- End-of-chapter exercises and problems can be asked. He chose the 2024 paper because
  "the coverage is the same" — same five-question shape, ending with a not-context-free proof.
- He will "probably" ask a fewest-states NFA question again with the halving rule. He
  floated −2/−3 points per extra state instead, undecided. Reason for the harsh rule:
  NFA → DFA can blow up to 2ⁿ states, so the penalty is exponential too. Drawing a
  correct NFA is easy; minimizing is the actual question.

**DFA / NFA**
- `A and B` languages: draw a DFA for each, then the product (Cartesian) construction.
  Under time pressure this is safer than hunting for a clever idea. Finish with a
  completeness check: every DFA state has one edge per symbol (send overflow to a dead state).
- Divisible by k (binary, left to right): start state + k remainder states, `r → 2r+b mod k`.
  The start state is separate because ε is not a number. Leading zeros were accepted.
- Accept ε when nothing breaks the condition: "a and t alternate", "even number of 0s"
  both contain ε (like 0 being divisible by 5). He expects you to see this without an example.
- 2024 P2(a) trap: three separate accept states for aa/bb/cc are correct but 2 extra
  states → ¼ score. Merge end states that have no outgoing edges.

**PDA / CFG**
- PDAs have no state-count concern. Keep it "so simple that it's obviously correct":
  one state per phase, `ε,ε→ε` jumps between phases.
- Mistakes he named: popping for b and c in the same state (accepts `aaaabcbc`, b/c order broken); jumping
  into the c-phase on a `c,a→ε` edge (fails when there are zero c's); finishing with one
  "`ε,a→ε` or `ε,$→ε`" edge instead of a pop-leftover state followed by `ε,$→ε`.
- CFGs: read the string like an onion — match the outermost layer first, then go inward
  (stack = last in, first out). `aᵏbᵐcⁿ, k ≥ m+n`: `S→aSc|B, B→aBb|A, A→aA|ε`.

**Pumping lemma proofs**
- Always write the full "Assume L is regular/CF. By the pumping lemma ∃p ∈ ℤ⁺ such that
  ∀s ∈ L, |s| ≥ p … conditions 1-2-3" opening in the exam — asked directly, he said yes.
  Own wording is fine; the proof must flow so each sentence follows from the previous ones.
- Pick the most "critical" string, the one easiest to push out of L
  (`0^(p+2) 1^(p+1) 0^p` for `k>m>n>0`, not `0^(3p) 1^(2p) 0^p`).
- "After you select s you must guarantee that however the split is done, the string
  eventually leaves the language" — go case by case, not only the split you like.
- `k = mn`: `s = 0 1^p 0^p` and `0^2 1^p 0^(2p)` fail (pump one 1 with m zeros together
  forever). The first block must depend on p: `s = 0^p 1^p 0^(p²)`.

**Grading and strategy (said in Turkish at the end)**
- The midterm has **no make-up exam** (bütünleme); only a medical report gets an excuse
  exam. A low midterm (e.g. 12/40) needs a very high final to reach 60, and the final
  topics (undecidability, NP-completeness) are harder. "If I were a student now I would
  give the midterm more weight than the final."
- He sometimes gives a bonus for leaving early (as in Discrete Math) but warned not to
  leave early and lose points.

## Final

Only one past final is available (2019, then coded CSE 436). Assume it is
comprehensive and weighted toward weeks 8-14: Turing machines, decidability,
undecidability, reducibility, NP-completeness.

## The archive

| File | Year | Type | Has solutions |
|------|------|------|---------------|
| [2019-midterm-solutions.pdf](./2019-midterm-solutions.pdf) | 2019 | Midterm | yes |
| [2019-final.pdf](./2019-final.pdf) | 2019 | Final | no |
| [2020-midterm.pdf](./2020-midterm.pdf) | 2020 | Midterm | no |
| [2020-makeup.pdf](./2020-makeup.pdf) | 2020 | Make-up | no |
| [2022-midterm.pdf](./2022-midterm.pdf) | 2022 | Midterm | no |
| [2023-midterm-solutions.pdf](./2023-midterm-solutions.pdf) | 2023 | Midterm | yes (handwritten) |
| [2024-midterm.pdf](./2024-midterm.pdf) | 2024 | Midterm | no |
| [2024-midterm-solutions.pdf](./2024-midterm-solutions.pdf) | 2024 | Midterm key | yes (instructor's solutions, typed) |

Collected from previous cohorts; original authors unknown. Treat the handwritten
2023 solutions as one student's answers, not an official key.

## Midterm — 40%

**Date:** TBD · **Duration:** 90 minutes (every past paper) · **Scope:** weeks 1-7

The question shape has been identical for five years. See the pattern analysis above.


| Q | Points | Task |
|---|--------|------|
| P1 | 20 | Construct a DFA (two languages) |
| P2 | 20 | Construct an NFA — **minimum states, extra states halve your score** |
| P3 | 15-25 | Prove a language is not regular |
| P4 | 20-30 | Give a CFG **and** a PDA for one language |
| P5 | 10-20 | Prove a language is not context-free |

### Preparation

- [ ] Work [2024-midterm.pdf](./2024-midterm.pdf) under timed conditions (90 min)
- [ ] Work [2022-midterm.pdf](./2022-midterm.pdf) under timed conditions
- [ ] Work [2020-midterm.pdf](./2020-midterm.pdf) under timed conditions
- [ ] Check 2024 answers against [2024-midterm-solutions.pdf](./2024-midterm-solutions.pdf) (instructor's own solutions)
- [ ] Check answers against [2023-midterm-solutions.pdf](./2023-midterm-solutions.pdf) and [2019-midterm-solutions.pdf](./2019-midterm-solutions.pdf)
- [ ] Drill NFA state minimization — this is where points are lost cheaply
- [ ] Write out the regular pumping lemma and the CFL pumping lemma from memory
- [ ] Review the `aᵏbᵐcⁿ` linear-constraint CFG/PDA family
- [ ] Read [2020-makeup.pdf](./2020-makeup.pdf) — the make-up paper's TM question

### My notes

<!-- What I got wrong in practice, and why. -->

## Final — 60%

**Date:** TBD · **Scope:** comprehensive, weighted toward weeks 8-14

Only one past final is available: [2019-final.pdf](./2019-final.pdf) (coded
CSE 436 that year). Plan for Turing machines, decidability, undecidability,
reducibility and NP-completeness on top of the whole midterm scope.

### Preparation

- [ ] Work [2019-final.pdf](./2019-final.pdf)
- [ ] Redo the midterm papers — the first half of the course is still examinable
- [ ] Reproduce the `A_TM` diagonalization proof from memory
- [ ] Do three reductions from `A_TM` without looking
- [ ] Do the 3SAT → CLIQUE reduction in full
- [ ] Draw the full class hierarchy: regular ⊂ CFL ⊂ P ⊆ NP ⊆ PSPACE ⊂ decidable ⊂ recognizable
- [ ] State the pumping lemmas, Rice's theorem, Savitch's theorem, Cook-Levin

### My notes
