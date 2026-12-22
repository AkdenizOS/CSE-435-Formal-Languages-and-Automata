# Week 3 — Regular Languages and Finite Automata

> Syllabus (TR): *Düzenli Diller, Sonlu Otomatlar*

**Previous:** [Week 2](02-mathematical-preliminaries.md) · **Next:** [Week 4](04-pumping-lemma-regular.md)

## Goals
- Build a DFA or NFA for a given language and state its formal 5-tuple.
- Convert NFA → DFA by subset construction; convert regex ↔ finite automaton.
- Apply closure properties (union, concatenation, star, intersection, complement).

## Key concepts
- DFA as `(Q, Σ, δ, q₀, F)`; the language recognized, `L(M)`.
- NFA `(Q, Σ, δ, q₀, F)` with `δ: Q × Σ_ε → P(Q)`; nondeterminism as parallel guessing.
- **Subset construction**: every NFA has an equivalent DFA — worst case `2ⁿ` states.
- Regular expressions; Kleene's theorem: regex ≡ NFA ≡ DFA.
- GNFA and the state-elimination method (DFA → regex).
- Closure under ∪, ∘, *, ∩, complement — proved by construction on automata.

## Reading

- [Sipser — Ch. 1.1 (finite automata)](../resources/books/sipser-introduction-to-the-theory-of-computation-3e.pdf#page=55)
- [Sipser — Ch. 1.2 (nondeterminism)](../resources/books/sipser-introduction-to-the-theory-of-computation-3e.pdf#page=71)
- [Sipser — Ch. 1.3 (regular expressions)](../resources/books/sipser-introduction-to-the-theory-of-computation-3e.pdf#page=87)
- [Board notes, Sep 21, 2026](../resources/2026-2027-fall/2026-09-21-Note-12-22.pdf) (Fall 2026-2027: languages over {0,1}, first DFAs — even binary numbers, their reversal, "ends with 01", "starts with 10", and both at once)
- [Board notes, Sep 28, 2026](../resources/2026-2027-fall/2026-09-28-Note-12-17.pdf) (Fall 2026-2027: closure under union by running two DFAs side by side, DFA vs NFA, "third symbol from the end", why `0ⁿ1ⁿ` has no DFA, subsets of NFA states as DFA states, star)

## Practice
- [ ] Subset construction on a 3-state NFA by hand
- [ ] State elimination to get a regex from a DFA
- [ ] Sipser exercises 1.1-1.21

## Checklist
- [ ] Lecture attended
- [ ] Textbook section read
- [ ] Exercises done
- [ ] Notes written below

---

This file is the shared plan — improve it if the course changes, but keep it general.
Personal notes go below, one `## Notes — <Name> (<term>)` section per person.

## Notes — Efe (2026-2027 Fall)

### Lecture
<!-- What was actually covered, and what the lecturer emphasised. -->

### Worked out by hand
<!-- Derivations, proofs, traced algorithms. -->

### Questions
<!-- Unclear things. Ask, then answer them here. -->

### Exam-worthy
<!-- Formulas, conditions, algorithm steps, pitfalls. -->
