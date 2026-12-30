# Improvements to return to

Things that would make the restoration better, deferred until it is done: after 5.5 and
5.1, unless the project lead brings one forward. **No chunk works on them.** Each says
what is known, where the evidence is, and what would settle it, so that coming back does
not start from nothing.

The project lead adds and removes items. A session that finds a cost or a lead for later
writes it in its journal entry's **Open**; it moves here only by the project lead's
decision.

## 1. Keyed lookup for beta-constrained steps

A step whose constraint is an equality between an event field and a tuple value could
find its tuples in a keyed table, chosen by the kind of constraint when the rule is
built; every other constraint keeps the array walk of 6.1. The prototype finds a tuple in
10 to 21 ns at 1 to 10,000 waiting tuples, against 24,076 ns for the walk at 10,000; its
figures leave out keeping the table up to date.
**Settles it:** a prototype with that upkeep, at 1, 10, 100 and 10,000 tuples, on
`stepCorrelation` and `stepTransition` as well as the micro-benchmarks. It also says
whether a switch by size is needed.
**Evidence:** journal, "Future work — keyed lookup"; Plan 6.13 Tier 4.

## 2. The cost of 6.20's switch for predicate gates

The opcode switch of 6.20 costs about 0.11 ns before each call to a `CUSTOM` (predicate)
gate: all of the `gatePredicate` real-1type and real-2types loss, and about half of
`leafGates` leaf-per-pattern and `outputDispatch` pr-single. The DSL builds only op
gates, which do not make the call, so rules written in the DSL do not pay it.
**Settles it:** whether anything outside the DSL builds predicate gates. If nothing
does, close this item; if something does, try putting `CUSTOM` first in the switch or
giving predicate gates their own path.
**Since 6.8** these rows stand at 3.032 and 3.030 ns against baselines of 2.694 and
2.640: 6.20's 0.11 ns plus about 0.2 ns from 2.3's shared mask, which 6.8 removed for op
gates but not for predicate gates. Their G10 limits were raised to those figures on
2026-12-18 (Breakdown 6a.G), so the gates stop reporting a known cost. Coming back to this
item means finding that 0.3 ns, then lowering the two limits again.
**Evidence:** journal, "6a.G, second part" (A/B on `LogicGate`).

## 3. The unexplained half of two micro rows

About half the loss of `leafGates` leaf-per-pattern (+4.5%) and `outputDispatch`
pr-single (+2.8%) against the re-recorded baseline is not 6.20. Candidates: 1.1 and 6.5,
which changed `LogicGateOutputSignalProcessor`; not measured. No end-to-end row shows it.
**Settles it:** an A/B of each row with 1.1 and with 6.5 reverted, in one hour.
**Evidence:** journal, "6a.G, second part". These rows have G10 exceptions (Breakdown
6a.G).

## 4. The other half of the one-tuple cost

The array walk costs about 1.4 ns more than the list at one waiting tuple. About half is
C2's safepoint handling of a counted loop. The other half is not explained. Loop shape,
unrolling, loop predication and range-check elimination were tried and do not move it.
**Settles it:** a look at the C2 assembly of both walks (`-XX:+PrintAssembly` or JMH's
`perfasm`). Worth doing only if one-tuple steps turn out to be the common load.
**Evidence:** journal, 6a.G, Unexpected (2); Plan 6.1.

## 5. Micro rows whose baseline error is below the daily drift

**Done on 2026-12-18:** the 1% floor is in Instructions G10. Kept here as the record.

Some micro rows have baseline errors under 1% (`leafGates direct-inputs` ± 0.3%), and
they move by about 1% within a day with no change to the code. G10 can fail them on
drift alone, as it did `direct-inputs` at 6a.G and `betaFilterIndexed` 100 against the
re-recorded baseline. Each failure costs an A/B and a decision.
**Settles it:** a noise floor in G10 for micro rows, for example: a row fails only when
it is worse by more than both the two error terms added together and 1%. Bring it
forward if these failures keep coming.
**Evidence:** journal, 6a.G, Unexpected (3); learned notes, Performance.

## 6. End-to-end benchmarks the gains cannot be seen in

No end-to-end benchmark has a DSL composite (`and(A, B)`), so 2.4's gain is seen only in
`leafGates`. None mixes gate functions, so 6.20's gain is seen only in `real-4ops`, which
has no baseline row. 6.5 and 6.6 moved no benchmark.
**Settles it:** an end-to-end benchmark with composites and mixed gate functions, run on
the PR base and on the final code the same day.
**Evidence:** journal, 2.4 Open and "6a.G, second part" Open.

## 7. Megamorphic timer call sites

Since 2.2b the `PropagationTimer` call sites in `LogicGate.onMatched`, `activate` and
`deactivate` can see three receiver classes, so they are megamorphic in a rule base that
uses all three kinds of timer. No benchmark uses timers.
**Settles it:** a benchmark of a rule base with all three timers; if the calls show, a
switch on the timer kind as 6.20 did for gate functions.
**Evidence:** journal, 2.2b.

## 8. Losses of Phase 2 that are not attributed

`counterOverhead` any (sequences with counters) lost about 5% between 2.1b and the
gate, and the guard of `1b57e5aefe2` does not touch it (it skips the loop only when
there are no counters). `gatePredicate` real-1type is 0.2 ns over the phase start
after the 2.G proposal; it is a `CUSTOM` gate, which the DSL does not build.
**Settles it:** an A/B per commit of 2.1b to 2.4 on `counterOverhead` any, in one
session, with `signalThroughput` as the control.
**Evidence:** journal, 2.G, Unexpected and Open (4).

## 9. The controller call site

Since 3.4 `SequenceController` has two direct implementors, `DefaultController` and
`CompositeController`, so `controller.next` in `Sequence.next` turns megamorphic in a rule
base that uses three or more controller classes, and `DefaultController.next` stops being
inlined there for every sequence. Not measured.
**Settles it:** a benchmark with default, loop, timeout and composite controllers in one
rule base; if the cost shows, `CompositeController extends DefaultController`.
**Evidence:** Plan 6.10, "Controllers"; review of 3.4.

## 10. Field order of LogicGate

**Done at 6b.G (2026-12-29):** 6.2's order against the measured-read order and its reverse, offsets checked, two runs each, 12 rows: no order measured better (one apparent win did not repeat). 6.2's order kept. Field order is below what these benchmarks resolve.

6.2 committed one order. The Plan's first lists, a reading of the code and the measured
reads each gave a different answer, and no benchmark compared orders. The likely gain is
small: the object is about 72 bytes and is not aligned to a cache line, so line sharing
depends on its address more than its order. Low priority.
**Settles it:** variants of `LogicGate.java` with the field block in another order,
compiled ahead of `drools-base/target/classes` on `run.sh`'s classpath, offsets checked
with JOL or `-XX:+PrintFieldLayout`, run on `gatePredicate`, `leafGates` and
`stepTransition` in one session.
**Evidence:** journal, 6.2; Plan 6.2.

## 11. Inlining depth on the completion path

`SequencerMemoryImpl.match` is reached at inlining level 11 from `ObjectTypeNode`, and the
drools-core rule-firing calls below it print `inlining too deep` at level 17
(`MaxInlineLevel` 15). Every sequencing method on the path inlines; only drools-core's
calls under a completed match do not. It runs once per completed match, not per signal,
and inlining cold completion code into the hot signal methods could make them worse.
**Settles it:** the whole-session profile. Only if completions are as frequent as signals
in a realistic workload (nearly every event completes a sequence) and the completion path
shows in the profile: shorten the sequencing part of the chain (for example
`TerminatingSignalProcessor.consume` → `Sequence.next` → `controller.next`) and measure.
**Evidence:** journal, 6.10, Unexpected (1); `docs/sequencing-call-sites.md`.

## 12. Topology checks the DSL cannot reach

The rules of Plan 7.10 are built to their text, with limitations accepted at 7.10 and confirmed on 2026-12-30
(Plan 7.10, "Known limitations"): "propagates at activation" ignores output counters, so
a veto XNOR over a counted, non-revertable custom child restarts without bound and a
root whose counter is false at 1 counts as propagating; C5 (main root) and S3 miss a veto
behind a counter; C4 passes a NOR or NAND gate with one qualifying AND parent among
several; a revertable gate with a delay timer and a veto reversion output is accepted.
None is reachable from the DSL, and the DSL layer could not guard them.
**Settles it:** a direct user of the builders, or a DSL extension, that can reach one of
them: then guard it in Plan 7.10's checks.
**Evidence:** journal, 7.10; Plan 7.10, "Known limitations".
