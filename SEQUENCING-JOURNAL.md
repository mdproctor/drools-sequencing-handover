# Sequencing Implementation Journal

Each chunk's assistant appends an entry here before ending. At the start of each
chunk, read the latest entry's **Carried forward** section and the entries for
any chunk the current one depends on. The rest is there for reference when you
need to trace a specific decision, but you do not need to read it all.

This is not a status log. It is a knowledge transfer document. Write it for the
next session that will read it cold: what does it need to know that it cannot get
from the Plan or the code alone? Nuances, surprises, non-obvious invariants,
things that only make sense if you were there when the code was written.

Do not edit earlier entries. If a later chunk invalidates something, note it in
the new entry and update the Carried forward section to reflect the correction.

The journal is a file of the working folder, outside `drools/`. Each entry is committed
there after its chunk is committed, so an entry that is in `git log` belongs to a chunk
whose gates passed.

The journal is the record. What a later session should do differently because of an
entry goes, in one or two lines, into `SEQUENCING-LEARNED.md`, which every session is
given as standing instructions.

## Entry format

```
### <chunk ID> — <heading>
**Carried forward:** <cumulative summary of what later chunks need to know from all earlier entries: key signatures as built, departures from the Plan, open items, and patterns that worked or failed. Start from the previous entry's Carried forward and add what this chunk contributes; remove anything this chunk made obsolete. If this is the first entry, write the initial summary. Keep it under 300 words>
**What changed:** <files modified, key implementation choices — be specific about signatures and patterns chosen>
**Differed from Plan:** <anything implemented differently from the Plan sketch, with the reason — or "nothing". Include the Plan section and what was changed. This is what stops the next session from expecting the Plan's version of the code>
**Nuances:** <non-obvious behavior, subtle invariants, hidden constraints, things that only work because of some other thing. Name the file and method where each lives: `LogicGate.onMatched` — the re-read of the mask after propagation is load-bearing because... These are what become code comments and commit message context. If there are none, say "nothing non-obvious">
**Unexpected:** <things the Plan didn't predict, things that surprised, edge cases found during implementation, existing code that behaved differently from what the Plan assumed>
**Pivots:** <where the approach changed significantly from the Plan during implementation, and why — or "none". Distinct from "Differed": a pivot is a deliberate change in direction, not a minor signature adjustment>
**Open:** <anything unresolved, any concern for later chunks — or "nothing">
**Squash group:** <which earlier or later chunks this naturally belongs with for a semantic commit — name the group by what it does, e.g. "filter-dispatch: 1.6 + 6.13-tier1" or "signal-processing-perf: 1.1 + 1.3 + 6.20". The implementer decides the final grouping; this is your suggestion>
```

---

### 0.3 — Defect fixes and benchmarks on the implementation branch
**Carried forward:** Branch `feature/sequence-within-completewithin-timeouts` in `drools/` now holds the three fix commits (`1b91046cfa0`, `f3506a93082`, `ffd5935fc1a`, in that order, hashes differ from `analysis/fix/sequencing-review-bugs` because they were cherry-picked) on top of `6c60f3cca75`. G1 baseline: 299 tests run, 1 skipped (`bug7_selfTriggeringStepIsRejectedBeforeItStarts`, enabled by 7.10): `drools-model-compiler` 219, `test-compiler-integration` 80 with 1 skipped. `SequencingReviewReproducerTest` runs 31 (30 pass, 1 skipped), `SequencingReviewSessionResetTest` 2, `SequencingReviewPathFlushTest` 4. `sequencing-review-bench/` is copied into `drools/` (four files, uncommitted until the person commits); `target/` is git-ignored. `run.sh` needs `drools-base` etc. compiled first; the G1 suite command does that. JDK 21.0.12 on this machine (the review used Corretto 22.0.2): chunk 0.1 re-records the baseline. Benchmarks print a Compiler Blackholes notice; that is expected.
**What changed:** No engine source. New files: `sequencing-review-bench/{.gitignore,run.sh,src/seqbench/ReviewBenchmarks.java,src/seqbench/Support.java}`. The three fix commits were cherry-picked by the person (the assistant may not commit in `drools/`).
**Differed from Plan:** nothing in the code. Procedure: step 1 says to cherry-pick, CLAUDE.md section 7 forbids committing in `drools/`; the session stopped, the person ran the cherry-picks, then the chunk continued from step 2.
**Nuances:** nothing non-obvious in code. `run.sh` reads jars from `~/.m2` at fixed versions (JMH 1.37, jopt-simple 5.0.4, commons-math3 3.6.1, slf4j-api 2.0.17); all present.
**Unexpected:** the three fix commits were missing from the branch at the start, so step 1 was not a mere confirmation. The benchmark sources compiled against them without change.
**Pivots:** none
**Open:** the Breakdown/CLAUDE.md conflict about cherry-picking is a document fault to report to the maintainer (suggest: make the cherry-pick a step of the person in the `chunk` script).
**Squash group:** benchmark-baseline: 0.3 + 0.1 + 0.2

### 0.1 — Benchmark harness and PR baseline
**Carried forward:** Branch `feature/sequence-within-completewithin-timeouts` in `drools/` is at `8ef840a610f` (chunk 0.3: `6c60f3cca75` plus the three fix commits `1b91046cfa0`, `f3506a93082`, `ffd5935fc1a`). G1 baseline: 299 tests run, 1 skipped (`bug7_selfTriggeringStepIsRejectedBeforeItStarts`, enabled by 7.10): `drools-model-compiler` 219, `test-compiler-integration` 80 with 1 skipped; re-run unchanged after 0.1. `sequencing-review-bench/` in `drools/` now has `ReviewBenchmarks`, `Support`, `EndToEndBenchmarks` (`signalThroughput`, `stepTransition`, `stepCorrelation` with 1/100/10000), `SessionSupport`, `run.sh` and `baseline.txt` (all uncommitted until the person commits). `baseline.txt` holds every figure of the PR base on JDK 21.0.12, Apple M2, 8 cores: end-to-end in ops/s (`signalThroughput` 645,369; `stepTransition` 479,997; `stepCorrelation` 1,059,071 / 686,352 / 11,113), micro-benchmarks in ns/op. G10 compares against it; later chunks that add a benchmark (2.1b, 3.2, 3.3b) append figures under a heading naming themselves. `SessionSupport.session(Sequence, Pattern...)` builds a real STREAM session with `Driver`, `BEvent`, `CEvent`, `DEvent`, `AlphaConstraint` (nested classes) and inserts and fires one `Driver`; the caller builds the filter `Pattern`s (a `Pattern` with a `SessionSupport.AlphaConstraint`) and finds the sequencer through the driver's fact handle. `run.sh` builds its classpath from `mvn dependency:build-classpath` on `drools-model-compiler`, puts each module's `target/classes` ahead of the stale `~/.m2` SNAPSHOT jars, and writes a WARN-level `logback.xml` into `target/`. Every end-to-end state fails in `@TearDown` unless completions equal operations. A full `run.sh` takes about 12 minutes.
**What changed:** `sequencing-review-bench/` only: new `EndToEndBenchmarks.java`, `SessionSupport.java`, `baseline.txt`; `run.sh` extended. No engine source (`git diff HEAD --stat` shows `run.sh` only plus three untracked files).
**Differed from Plan:** nothing in what was built. Plan 0.1 says the end-to-end benchmarks report ops/s; they use `OutputTimeUnit(SECONDS)` so JMH prints ops/s.
**Nuances:** `EndToEndBenchmarks`: one operation inserts the events, fires, deletes the events and updates the driving fact (the restart), so the figure includes session insert, delete and update, not only the sequence; later chunks compare like with like. `stepCorrelation` uses N `Driver` facts, so N sequencers wait and each event is checked against N left tuples; the event key is chosen by `nextKey` (stride 7919), and the operation restarts only the one driver that completed. `run.sh`: without the `logback.xml` the forks log every agenda state at DEBUG to stdout and the figure is 40 times lower. `run.sh`: the `~/.m2` drools-core jar is older than the module output (its `SequenceNodeMemory` lacks members of the fix commits), so module output goes first on the classpath.
**Unexpected:** the first `signalThroughput` run measured 14,317 ops/s because of the DEBUG logging, and no error showed it; the completion check passed. `betaFilterLinear` at 100 tuples is 245.6 ns/op here against the 183 to 199 ns/op of the review: a different JDK (21 against Corretto 22) and CPU, and the baseline is this file's, not the Plan's. `SessionSupport` has no caller in this chunk; it was checked with a throwaway program (deleted) that wired one AND gate over a `BEvent` and a `CEvent` filter: step 0 after start, 0 after `B`, 0 after a non-matching `C`, 1 (steps.length 1, complete) after a matching `C`.
**Pivots:** none
**Open:** `SessionSupport` has no filter-building helper (the chunk gives it one method); 2.1b must build its filter patterns itself, or the Plan must add the helper. Machine noise: the error terms are 1 to 8 percent; G10 should be run on a quiet machine.
**Squash group:** benchmark-baseline: 0.3 + 0.1 + 0.2

### 0.2 — Zero-allocation test, alpha path
**Carried forward:** Branch `feature/sequence-within-completewithin-timeouts` in `drools/` is at `bcacff3d368` (chunk 0.1) plus the uncommitted `ZeroAllocationTest` of 0.2. G1 baseline is now 301 tests, 1 skipped: `drools-model-compiler` 219; `test-compiler-integration` 82 with 1 skipped (`bug7_selfTriggeringStepIsRejectedBeforeItStarts`, enabled by 7.10). `sequencing-review-bench/baseline.txt` holds the PR-base figures (0.1); G10 compares against it. `ZeroAllocationTest` (in `TEST`, extends `AbstractPhreakSequencerSubsequenceTest`) has two cases: `alphaSignalsThatDoNotCompleteAStepAllocateNothing` (one step, `and` over filters 0 (B) and 1 (C); 500,000 warm-up and 100,000 measured calls of `AlphaAdapter.assertObject` with one `BEvent` handle and a `CountingPropagationContext`; asserts 0 bytes, and that the context's counter reached 600,000, which proves that every call was a delivery) and `insertThatCompletesAOneStepSequenceAllocatesNoMoreThanOnThePrBase` (one step over B alone; measures `session.insert` of a pre-built `BEvent` only; asserts at most `PR_BASE_BYTES_PER_INSERT_AND_COMPLETE = 512`). 1.2, 2.1, 3.2 and 3.7 extend this class. The alpha zero on the default JVM depends on C2: see Nuances.
**What changed:** new `TEST/ZeroAllocationTest.java` only. Private nested `CountingPropagationContext extends PhreakPropagationContext` (no-argument constructor; `getPropagationNumber()` returns `++propagationNumber`, so the first number is 1). `alphaAdapterOf(Class)` finds the adapter among `ObjectTypeNode.getObjectSinkPropagator().getSinks()` with `instanceof SequenceNode.AlphaAdapter`. The completion case restarts with `fireAllRules`, `delete` of the event, `update` of the driving `A` and `fireAllRules`, all outside the measured window, and asserts step -1 after each insert and step 0 after each restart.
**Differed from Plan:** nothing in what the test asserts. Choices inside the test bodies: the completion window holds the insert alone (the event object is built first; with it inside, the figure was 552, of which 40 bytes were the `BEvent` and the boxed `Integer` of its constructor argument); the event is deleted on each restart so that the object store does not grow; 20,000 warm-up and 20,000 measured completions; the figure is the floor of the mean. The test prints the figure to stdout.
**Nuances:** `ZeroAllocationTest.alphaSignalsThatDoNotCompleteAStepAllocateNothing`: the fixture `AlphaConstraint.getRequiredDeclarations()` returns `new Declaration[0]`, and `DynamicFilter.assertObject` calls it on every delivery. With C1 only (`JAVA_TOOL_OPTIONS=-XX:TieredStopAtLevel=1`) the case measures 1,600,000 bytes (16 per signal); with C2 it measures 0, even with `-XX:-DoEscapeAnalysis -XX:-EliminateAllocations`. With the B filter on a constraint that returns a shared constant array (a temporary experiment, reverted) the case measures 0 under C1 too: the engine path allocates nothing, the fixture does. Comment at that place.
**Unexpected:** `-DargLine=...` does not reach the surefire fork in this repository: `kie-parent` hard-codes `<argLine>`. A JVM flag for a test run goes in `JAVA_TOOL_OPTIONS`; `java.vm.info` in the surefire XML report shows the mode the fork ran in.
**Pivots:** none
**Open:** whether the fixture's allocation should be removed (a shared constant in `AlphaConstraint`, a file outside this chunk) so that the alpha case does not depend on C2: a decision for the person, reported.
**Squash group:** benchmark-baseline: 0.3 + 0.1 + 0.2
