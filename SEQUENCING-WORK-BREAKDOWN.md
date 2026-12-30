# Sequencing Restoration — Work Breakdown

Each chunk is the smallest independently verifiable, independently committable unit of work. After each chunk: the codebase compiles, the sequencing suite passes, and every gate the chunk lists has been run and reported.

## Relationship to the Plan

**Role of this document:** it is the implementation plan: the order of the work, the files each chunk changes, and the checks that show each chunk is done. `SEQUENCING-RESTORATION-PLAN.md` is the specification and the design authority.

This document is a **checklist**, not a design document. For every chunk:

- **Design rationale, code sketches, and performance analysis** → see the referenced Plan section in `SEQUENCING-RESTORATION-PLAN.md`
- **Execution order, dependencies, and verification criteria** → this document

If the Plan and this document conflict, **the Plan wins**. This document was regenerated from the Plan after the review recorded in `SEQUENCING-REVIEW-FINDINGS.md`, and should be regenerated again if they diverge.

Before implementing any chunk, read its referenced Plan section IN FULL. The chunk description here is deliberately brief — it tells you WHAT to do, not WHY or HOW. The Plan tells you WHY and HOW.

**Start with chunk 0.3.** The defects found in review are already fixed, with their tests, in three commits on the PR (`[incubator-kie#7345] fix(sequencing): lost events, stale timer actions and lifecycle leaks found in review`, then `[incubator-kie#7345] fix(sequencing): one event advances a tuple by at most one step`, then `[incubator-kie#7345] fix(sequencing): deliveries that begin inside a delivery`). As in the Plan, "the fix commit" in this document is the first, "the second fix commit" is the second and "the third fix commit" is the third. Chunk 0.3 checks all three are on the branch you implement on and copies the benchmarks from the working folder into `drools/`. Nothing else can be verified until then.

**Notation:**
- **Plan:** the chunk's design authority in `SEQUENCING-RESTORATION-PLAN.md`
- **Gates:** the gates of `SEQUENCING-INSTRUCTIONS.md` to run for this chunk, in order. This list governs; a gate not listed is not run
- **Depends on:** chunk ids that must be committed first
- **Enables:** a review test whose `@Disabled` this chunk removes; the test passing is part of the chunk's verification. Only chunk 7.10 has one
- `SRC` = `drools-base/src/main/java/org/drools/base/reteoo`
- `SRC_SEQ` = `SRC/sequencing`
- `SRC_SP` = `SRC_SEQ/signalprocessors`
- `SRC_STEPS` = `SRC_SEQ/steps`
- `SRC_CORE` = `drools-core/src/main/java/org/drools/core/reteoo`
- `SRC_MC` = `drools-model/drools-model-compiler/src/main/java/org/drools/modelcompiler`
- `SRC_CM` = `drools-model/drools-canonical-model/src/main/java/org/drools/model`
- `TEST` = `drools-test-coverage/test-compiler-integration/src/test/java/org/drools/mvel/integrationtests/phreak/sequencing`
- `TEST_MC` = `drools-model/drools-model-compiler/src/test/java/org/drools/modelcompiler`
- `ORIG` = the original implementation: repository `https://github.com/mdproctor/drools`, commit `5fd8820e67c` (on branch `sequentiallogic`; the branch has later commits that were not reviewed, so use the commit); its tests are at the same path as `TEST`, read with `git show 5fd8820e67c:<path>`
- `BENCH` = `sequencing-review-bench`
- "No adapter registered" in a Verify line means: every element of `SequenceNodeMemory.getActiveFilterMask()` (chunk 1.6) is `0L`
- "No job scheduled" in a Verify line means: `session.getTimerService().getTimeToNextJob() == -1`

**Commands:**
- Build: `make dev` (see the repository's `CLAUDE.md`). `make dev` requires `jbang` on the PATH. Where it is not available, use `mvn -pl drools-test-coverage/test-compiler-integration,drools-model/drools-model-compiler -am test-compile -DskipTests`.
- Sequencing suite (G1): `mvn -pl drools-test-coverage/test-compiler-integration,drools-model/drools-model-compiler -am test -Dtest='SequencingReview*Test,PatternDSLSequence*Test,PhreakSequencer*Test,GatesTest,VetoSignalProcessorTest,SequenceCloneTest,CircularArrayListTest,TestMemories,ZeroAllocationTest' -Dsurefire.failIfNoSpecifiedTests=false`. With the three fix commits this is 299 tests run: 262 passing plus the 37 review tests (36 passing, 1 skipped until chunk 7.10). The 37 are 31 in `SequencingReviewReproducerTest` (19 `bug*` tests, one of them the skipped test, and 12 `defined_*` tests), 2 in `SequencingReviewSessionResetTest` and 4 in `SequencingReviewPathFlushTest`. Maven prints `Tests run: 219` for `drools-model-compiler` and `Tests run: 80, Skipped: 1` for `test-compiler-integration`. The command builds what it tests, so no separate build is needed before it. A new test class is run by this command only if its name matches one of the patterns: name a new class in `TEST` `PhreakSequencer<Capability>Test` and a new class in `TEST_MC` `PatternDSLSequence<Capability>Test`.
- Benchmark prerequisites in `~/.m2` (`run.sh` reads them from there): JMH 1.37 (`jmh-core`, `jmh-generator-annprocess`), `jopt-simple` 5.0.4, `commons-math3` 3.6.1, `slf4j-api` 2.0.17. Chunk 0.3 checks them.
- Benchmarks (G10): `bash sequencing-review-bench/run.sh [benchmark name] [JMH options]`, after the build.
- "Search" in a Verify line means the IDE's text search, or `grep` where the workspace allows it.

## How to Run a Chunk

The procedure for the person running the work is `SEQUENCING-HANDOVER.md`: the one-time setup, the steps for each chunk, how to read a report and when to commit. What the assistant is told is in `CLAUDE.md` and in the prompt the `chunk` script prints (`./chunk <ID>`). None of the three is repeated here. This section holds what the chunks themselves refer to.

**The working folder** is the clone of the repository that holds these documents. `./setup.sh` (Handover, "Before you start") adds to it `drools/` (the clone that is changed, on the implementation branch) and `drools-original/` (the original implementation, read only); both are ignored by the working folder's own git. "The repository root" in this document is `drools/`, and every command here runs there. The script adds the remote that the chunks' git commands use; it is the equivalent of:

```
git remote add analysis https://github.com/mdproctor/drools.git
git fetch analysis sequentiallogic fix/sequencing-review-bugs
```

These are "the two setup commands". A document is read as a file of the working folder; the original implementation is read as `drools-original/<path>` or with `git show 5fd8820e67c:<path>` in `drools/`.

**Rules that hold for every chunk** (`CLAUDE.md` and the prompt give them to the assistant):

- Nothing in a chunk is left to choice. If a step seems to need a decision, or the chunk, the Plan and the code disagree, the assistant stops and reports.
- Every chunk has a review before any change (code against Plan, step by step, and what the chunk does to the hot path) and a review after it (the gates, then the diff read against the Plan and read again for cost). Both are reported.
- One chunk, one commit in `drools/`, made by the person after reading the report; the assistant does not commit. The subject is `[incubator-kie#7345] sequencing chunk <ID>: <chunk heading>` (`./chunk <ID> commit` prints the commands).
- The journal and the learned notes, `SEQUENCING-JOURNAL.md` and `SEQUENCING-LEARNED.md`, are files of the working folder, outside `drools/`. Every chunk reads both first, appends one journal entry and revises the learned notes. They are committed in the working folder and never appear in a chunk's diff.
- A chunk that changes no file in `drools/` (a phase gate, an audit that finds nothing) is committed with `git commit --allow-empty`, with the reported gate results as the commit body, so that every chunk has a commit for G9 to list.
- A fault in a document or in the benchmark sources is not worked around. It is reported, the document is corrected in its repository, and the chunk is started again after a `git pull` (Handover, "For each chunk", step 6).

**Porting conventions.** Every chunk that ports a test class from `ORIG` (2.1b, 2.2b, 3.3b, 3.2, 3.6, 3.7b, 3.9) applies these, in addition to what its own step says (Plan, Test Strategy, "Translations every port needs"). None is a G5 assertion change, and none is listed as one:
- (a) Before chunk 3.2, `sequencerMemory.getCurrentStep()` becomes the existing helper `getCurrentStep(sequencerMemory)`. From 3.2 on, the translation table of Plan 3.2 applies.
- (b) `new B(i, "b")`, `new C(i, "c")` and `new D(i, "d")` become `new BEvent(i, "b")`, `new CEvent(i, "c")` and `new DEvent(i, "d")`, in inserts and in expected values.
- (c) A local that holds `sequencerMemory.getSequenceStack()` and is never read is deleted (line 72 of the original's `PhreakSequencerSequenceLoopTest`). A helper method no test calls (`to(...)`) is not ported.
- (d) Within one `Sequence`, gate indexes and adapter indexes are renumbered 0 to n-1 in step order, with none repeated; a child sequence numbers from 0 again. The original used index 0 throughout; here two steps that share an adapter index share an adapter, which stays bound to the filter of the first.
- (e) `PseudoClockScheduler.getQueue()` does not exist here. `assertThat(pseudo.getQueue().size()).isEqualTo(0)` becomes `assertThat(pseudo.getTimeToNextJob()).isEqualTo(-1)`. `...size()).isEqualTo(1)` becomes `assertThat(pseudo.getTimeToNextJob()).isEqualTo(d)`, where `d` is the time left until the job: in the original's `PhreakSequencerSignalProcessorTimerTest` it is 1000 everywhere except line 207 (`testDelayFromMatch`, after the 500 ms advance), where it is 500. `assertThat(pseudo.getQueue().peek().isCanceled()).isTrue()` (line 87, `testTimeout`) becomes `assertThat(pseudo.getTimeToNextJob()).isEqualTo(-1)`: the scheduler discards cancelled jobs when it looks for the next one. Each asserts the same number of live jobs as the original. The commented-out lines of `testTimeoutWithCountFailure` (103 and 120 to 135) were deleted in 2.2b, at the project lead's decision: they were dead text against APIs that no longer exist. Commented-out code in any other original is kept or deleted by asking the person.
- (f) `sequencerMemory.getEvents()` becomes `sequencerMemory.getData()`; `events.size()` is its `size()`.

---

## Phase 0: Measurement and Regression Tests First

### 0.3 — Defect fixes and benchmarks on the implementation branch

**Plan:** Phase 0.3, Phase 1.5
**Gates:** G1
**Depends on:** nothing
**Files:** `BENCH/.gitignore`, `BENCH/run.sh`, `BENCH/src/seqbench/ReviewBenchmarks.java`, `BENCH/src/seqbench/Support.java`
**Do:**
0. Confirm the remote `analysis` exists in `drools/` with the two refs of "How to Run a Chunk" (`git remote -v`; `git branch -r`). The setup script made it; if it is missing, run the two setup commands.
1. Confirm the implementation branch contains the three fix commits, in this order: `[incubator-kie#7345] fix(sequencing): lost events, stale timer actions and lifecycle leaks found in review` (`git log --oneline --grep='lost events, stale timer actions'`), `[incubator-kie#7345] fix(sequencing): one event advances a tuple by at most one step` (`git log --oneline --grep='one event advances a tuple by at most one step'`) and `[incubator-kie#7345] fix(sequencing): deliveries that begin inside a delivery` (`git log --oneline --grep='deliveries that begin inside a delivery'`). Each command prints one line. If any is missing, tell the person: they cherry-pick it from `fix/sequencing-review-bugs` in `drools/` (`git cherry-pick <commit>`), in that order, before anything else. The assistant does not commit or cherry-pick in `drools/`.
2. Bring the benchmark directory across from the working folder: in `drools/`, `cp -R ../sequencing-review-bench .`, then confirm `git status` shows the four files of this chunk's "Files" field as new and nothing else. The commit is made after the report is read, as for every chunk (Handover, "For each chunk"). From here on the copy in `drools/` is the one that is run and changed; the one in the working folder is not touched again.
3. Confirm the benchmark prerequisites are in `~/.m2`: JMH 1.37 (`jmh-core`, `jmh-generator-annprocess`), `jopt-simple` 5.0.4, `commons-math3` 3.6.1, `slf4j-api` 2.0.17; fetch a missing one with `mvn dependency:get -Dartifact=<group>:<artifact>:<version>`.

**Verify:**
- G1 suite: `SequencingReviewPathFlushTest` 4 pass; `SequencingReviewSessionResetTest` 2 pass; `SequencingReviewReproducerTest` 30 pass, 1 skipped (`bug7_selfTriggeringStepIsRejectedBeforeItStarts`, enabled by chunk 7.10). The 30 are 18 `bug*` tests and 12 `defined_*` tests. They include the four `bug10_*` tests of the second fix commit (`bug10_oneEventAdvancesATupleByOneStepOnly`, `bug10_betaConstrainedStepDoesNotDoubleAdvance`, `bug10_eventMatchingTwoObjectTypesAdvancesOneStepOnly`, `bug10_redeliveredEventIsNotSwallowedByAStaleStamp`) and the six `bug11_*` tests of the third (`bug11_filterEmptiedBeforeANestedDeliveryStaysLinkedForTheOuterDelivery`, `bug11_adapterRegisteredAfterANestedDeliveryDoesNotReceiveTheOuterEvent`, `bug11_adapterRegisteredAfterANestedDeliveryOfAnotherObjectTypeDoesNotReceiveTheOuterEvent`, `bug11_adapterRegisteredByANestedDeliveryDoesNotReceiveTheOuterEvent`, `bug11_adapterRemovedByANestedDeliveryDoesNotReceiveTheOuterEvent`, `bug11_adapterRemovedByATimeoutInsideADeliveryDoesNotReceiveTheEvent`) and, also of the third, `bug12_adapterReachedByANestedEventReceivesTheOuterEventOnce` and `bug12_adapterRegisteredAgainInsideADeliveryDoesNotEndTheWalk`. In later chunks "the delivery tests" means these twelve.
- The benchmark sources compile against the third fix commit, which renamed `SequencerMemory.getDeliveryEpoch()` to `getRegistrationStamp()` and made the `long` argument of `DynamicFilter.addSignalAdapter` a registration stamp and that of `DynamicFilter.assertObject` the event's mark: `Support.StubSequencerMemory` implements `getRegistrationStamp()` returning `-1L`, and `ReviewBenchmarks` calls `addSignalAdapter(adapter, -1L)` and `assertObject(event, null, n)` with an `n` that starts at 1 and that it increments on every call, so every adapter's stamp is below every mark (Plan 1.6, "Defined behaviour", item 6). One constant stamp for every adapter is correct for a benchmark at every chunk: the walk does not depend on stamps being unique or ordered, in the third fix commit or in any chunk (Plan 1.6, "What the walk costs"). No chunk changes what stamps a stub supplies. A benchmark builds its filters with the constructor that takes no depth count, and removes no adapter during a delivery. If the benchmark sources do not compile, stop and report it ("How to Run a Chunk": a fault in the benchmark sources is not worked around).
- `bash sequencing-review-bench/run.sh gatePredicate -f 1 -wi 1 -i 1` prints a result table.

### 0.1 — Benchmark harness and PR baseline

**Plan:** Phase 0.1, Phase 5.5
**Gates:** G1
**Depends on:** 0.3
**Files:** `BENCH/src/seqbench/EndToEndBenchmarks.java` (new), `BENCH/src/seqbench/SessionSupport.java` (new), `BENCH/run.sh`, `BENCH/baseline.txt` (new)
**Do:**
1. `EndToEndBenchmarks`: three JMH benchmarks driven through `session.insert`, in `Mode.Throughput`, with the same warm-up, measurement and fork settings as `ReviewBenchmarks`: `signalThroughput` (3-step AND sequence, 3 filters), `stepTransition` (5-step sequence) and `stepCorrelation` (one beta-constrained step, `@Param({"1", "100", "10000"})` waiting left tuples). The three are built with the DSL (`PatternDSL.sequence(...)`). The sub-sequence, loop and counter benchmarks of Plan 5.5 are not created here; 3.2, 3.3b and 2.1b add them when those capabilities exist. `SessionSupport` (package-private, `final`, static methods only) is what those three later benchmarks use to run a hand-wired `Sequence` in a real session; it is written here, with the classpath it needs (step 2), so that `run.sh` compiles it from the start; chunk 2.1b is its first caller. It does what `AbstractPhreakSequencerSubsequenceTest.initKBaseWithEmptyRule` and `createSession` do: a `KnowledgeBaseImpl` with `EventProcessingOption.STREAM` wrapped in a `SessionsAwareKnowledgeBase`; a `RuleImpl` with one driving pattern and an empty consequence, in a package with the `java` dialect data; `rule.addSequence(sequence)` and `kbase.addPackage(pkg)`; a session with `ThreadSafeOption.NO`. It declares its own driving fact class, three event classes and an alpha constraint, because the test classes are not on the benchmark classpath, and has one method, `static KieSession session(Sequence sequence, Pattern... filters)`, which sets the filters on the sequence, builds the KieBase, creates the session and inserts the driving fact. No benchmark that runs a sequence uses `Support.StubSequencerMemory` (Plan 0.1). `stepCorrelation` is compared with its baseline at every phase gate like the others; its figures are also the recorded baseline for the keyed table of Plan 6.13 Tier 4, which is future work and has no chunk.
2. `run.sh`: build the session-level classpath with `mvn -q -pl drools-model/drools-model-compiler dependency:build-classpath -Dmdep.outputFile=<file>` and add it, with that module's `target/classes`, to the existing classpath.
3. Run every benchmark on the unmodified PR code (the branch as chunk 0.3 leaves it, with all three fix commits in place; chunk 0.3 step 1 is the check). Write the JMH result table, the JDK version and the machine to `BENCH/baseline.txt`. The baseline therefore includes the cost of the third fix commit, which the Plan records in 0.3 (`betaFilterLinear` with 100 waiting left tuples, 192 to 199 ns/op; `leafGates` unchanged); a baseline taken before that commit is not used.

**Verify:**
- `baseline.txt` has a figure for every benchmark that can run on the PR base, including the seven micro-benchmarks from the review.
- No engine source changed (`git diff HEAD --stat` shows `BENCH/` only).
- `bash sequencing-review-bench/run.sh signalThroughput -f 1 -wi 1 -i 1` prints a result table: `run.sh` compiles every file of `src/seqbench`, so `SessionSupport` compiles against the session-level classpath of step 2, which holds `drools-core` and `drools-kiesession`.

### 0.2 — Zero-allocation test, alpha path

**Plan:** Phase 0.2, Phase 6.14
**Gates:** G1
**Depends on:** 0.3
**Files:** `TEST/ZeroAllocationTest.java` (new)
**Do:**
1. Write the test of Plan 6.14 against the PR base. The class extends `AbstractPhreakSequencerSubsequenceTest` and hand-wires one step with one AND gate over filters 0 and 1 (`bpattern`, `cpattern`). Signals enter at `AlphaAdapter.assertObject`, not at `session.insert`, which allocates a fact handle per call: insert one `BEvent` once, keep its handle, and call `assertObject(handle, pctx, session)` on the `BEvent` alpha adapter, where `pctx` is created once before the warm-up: an anonymous subclass of `PhreakPropagationContext` with a `long` field starting at 0 whose `getPropagationNumber()` returns the field after incrementing it (Plan 1.6, items 5 and 6 of "Defined behaviour": every delivery needs its own number; the adapter reads it, so `null` is not accepted). The adapter is found among the sinks of the `BEvent` `ObjectTypeNode`; `SequenceNode` has no getter for it and none is added. Warm up with 500,000 calls, force GC, read `com.sun.management.ThreadMXBean.getCurrentThreadAllocatedBytes()`, make 100,000 calls (none completes the step: no `CEvent` arrives), read again, assert the delta is zero.
2. Add a second case that completes sequences: a one-step sequence completed by `session.insert` and restarted by `session.update` of the driving fact. It records bytes per insert-and-complete and asserts the figure does not exceed the one measured on the PR base (write that figure into the test as a constant).

**Verify:**
- Both cases pass on the unmodified PR code.

---

## Phase 1: Foundational Performance and PR Defects

### 1.6 — Filter mask in place of the active-filter list

**Plan:** Phase 1.6, Phase 6.13 Tier 1
**Gates:** G1, G2, G3, G6, G7
**Depends on:** 0.3, 0.2
**Files:** `SRC_CORE/SequenceNode.java`, `SRC/DynamicFilter.java`, `drools-core/src/main/java/org/drools/core/reteoo/builder/PhreakNodeFactory.java`, `TEST/TestMemories.java`, `TEST/PhreakSequencerActivateDeactivateStepTest.java`, `TEST/SequencingReviewReproducerTest.java`, `BENCH/src/seqbench/ReviewBenchmarks.java`
**Do:**
1. `SequenceNode`: build `int[][] adapterFilterIndexes` (per alpha adapter, the filter indexes it owns) and `int[] filterPosition` (per filter index, its position within its adapter's row) once, in `setDynamicFilters`. `SequenceNodeMemory`: the constructor becomes `SequenceNodeMemory(SequenceNode node, DynamicFilter[] filters)`; it reads the two tables from the node and allocates `long[] activeFilterMask`, one element per alpha adapter, in place of `LinkedList<DynamicFilter>[] activeFilters`. Add `public long[] getActiveFilterMask()`; delete `getActiveFilters()` and `addActiveFilter`. Remove `isLinked`, which exists for the linked list of filters. Keep `deliveryCount`, `nextRegistrationStamp()`, `deliveryEpoch`, `deliveryMark`, `lastEpoch`, `lastMark`, `NO_DELIVERY`, `getDeliveryEpoch()` and `getDeliveryMark()`: they are the mark of Plan 1.6 and do not depend on the list. Keep `delivering`, `pendingRemoval`, `beginDelivery(adapterIdx, epoch)` and `endDelivery(adapterIdx, outerEpoch, outerMark)` with their signatures: each filter's list of adapters still depends on the depth count (Plan 1.6, "No adapter is unlinked during a delivery"). In `endDelivery`, the block that runs when the count returns to zero and `pendingRemoval[adapterIdx]` is set becomes: clear the flag, and for each `i` of `adapterFilterIndexes[adapterIdx]` call `filters[i].sweepRetired()` when `filters[i]` is not null. It no longer unlinks a filter.
2. `AlphaAdapter.assertObject`: iterate the mask as in Plan 6.13 Tier 1, re-reading the live mask after each delivery. Return at once when the mask is zero. Otherwise read `getDeliveryEpoch()` and `getDeliveryMark()` into two locals, call `long mark = memory.beginDelivery(adapterIndex, pctx.getPropagationNumber())`, pass `mark` to each `DynamicFilter.assertObject(factHandle, reteEvaluator, mark)`, and call `memory.endDelivery(adapterIndex, outerEpoch, outerMark)` in a `finally` after the loop, as the method does today around the list walk. The remaining set of the walk is a local; nothing else is added for a delivery that begins inside this one (Plan 6.13 Tier 1, "A delivery inside this walk").
3. Where a filter is added to or removed from the active list today, set or clear its bit instead: `DynamicFilter` gets `final long activeBit` with a getter; its constructors become `DynamicFilter(DynamicFilterProto proto, int[] delivering, boolean[] pendingRemoval, long activeBit)` and, for a filter that no node owns, `DynamicFilter(DynamicFilterProto proto, long activeBit)`, which passes two nulls. `SequenceNodeMemory.getActiveDynamicFilter(filterIndex)` uses the first and passes `1L << filterPosition[filterIndex]` when it creates the filter. `getActiveDynamicFilter` sets `activeFilterMask[adapterIndex] |= activeBit`, and `SequenceNodeMemory.removeActiveFilter(filter)` clears the same bit, at once: it no longer reads `delivering` or sets `pendingRemoval`. The callers (`SequenceMemory.activateSignalAdapter`/`deactivateSignalAdapter` through `SequencerMemory.getActiveDynamicFilter`/`removeActiveFilter`) do not change.
4. Remove the linked-list base class from `DynamicFilter`. `SignalAdapter` keeps its own until 6.1.
5. `PhreakNodeFactory.buildSequenceNode`: throw `IllegalArgumentException` naming the object type when one type has more than 64 filters.
6. `SequenceNodeMemory.reset()`: zero the masks where it clears the lists today. Keep the lines that clear `delivering` and `pendingRemoval`, the `generation` increment and the assignment of `NO_DELIVERY` to `deliveryEpoch` and `lastEpoch`.
7. `TestMemories` and `PhreakSequencerActivateDeactivateStepTest`: each assertion on `getActiveFilters()` becomes the same expectation on `getActiveFilterMask()`. The mask is indexed by alpha adapter as the lists were. One active filter on adapter `i` (`size() == 1` and `getFirst()` is that filter) becomes `getActiveFilterMask()[i] == 1L`; an empty or null list becomes `== 0L`.
8. `ReviewBenchmarks.java`: pass `1L` as the second argument of each `new DynamicFilter(...)`. The prototype classes keep their own logic.

**Verify:**
- `bug1_eventReachesFilterListedAfterAnEmptiedFilter` passes before and after.
- Plan 1.6 invariant (one event advances one left tuple by at most one step): the delivery tests (the four `bug10_*` tests, the six `bug11_*` tests and the two `bug12_*` tests, named in chunk 0.3) pass before and after. The twelve `defined_*` tests pass before and after.
- New test, in `SequencingReviewReproducerTest`, `bug11_nestedDeliveryChangesTheActiveFiltersUnderTheOuterWalk` (Plan 6.13 Tier 1, Acceptance), as the Plan describes it; it passes before and after the chunk.
- Search: the bodies of `DynamicFilter.assertObject`, `addSignalAdapter`, `removeSignalAdapter` and `sweepRetired` are as they were before the chunk (`git diff HEAD` shows no line of any); `assertObject` assigns no field of an adapter.
- Search: `getRegistrationStamp()` is called from `SequenceMemory.activateSignalAdapter` only, within `SRC`, `SRC_SEQ` and `SRC_CORE`, and `nextRegistrationStamp()` from `SequencerMemoryImpl.getRegistrationStamp()` only.
- New test, in `SequencingReviewReproducerTest`, `bug10_fixedWalkOrderDoesNotDoubleAdvance` (Plan 6.13 Tier 1, Acceptance): three single-filter steps on `BEvent`, where filter 0 and filter 1 both pass one event; the first left tuple is on step 1 and the second on step 0; that event leaves the first on step 2 and the second on step 1. It passes before the chunk (the list visits filter 1 first) and after it (the mask visits filter 0 first, and the mark prevents the second advance).
- Search: `DynamicFilter` declares no field whose name contains `Epoch` or `Mark`; `SequenceNodeMemory` declares `deliveryEpoch` and `deliveryMark`, assigned in `beginDelivery`, `endDelivery` and `reset()` only; `removeActiveFilter` reads neither `delivering` nor `pendingRemoval`.
- Search: no `LinkedList<DynamicFilter>` in `SRC_CORE`; no `getNext()` called on a `DynamicFilter`.
- G3 expected count: `AlphaAdapter.assertObject` has seven call sites after the change: `getNodeMemory`, `getDeliveryEpoch`, `getDeliveryMark`, `getPropagationNumber`, `beginDelivery`, `assertObject` and `endDelivery`; it has more today. The four on `SequenceNodeMemory` are calls on a nested class of the same source file that has no subclass, made once per event and not per filter or per adapter. `DynamicFilter.assertObject` is not changed.
- New test: a type with 65 filters is rejected at build time.
- `bash sequencing-review-bench/run.sh gatePredicate -f 1 -wi 1 -i 1` prints a result table (the benchmark sources still compile).

### 1.2 — Cache ContextEntry, including CombinedConstraint

**Plan:** Phase 1.2
**Gates:** G1, G2, G3, G6, G7
**Depends on:** 0.2
**Files:** `SRC/DynamicFilter.java`, `drools-base/src/main/java/org/drools/base/rule/constraint/BetaConstraint.java`, `drools-base/src/main/java/org/drools/base/rule/constraint/CombinedConstraint.java`, `SRC_MC/constraints/LambdaConstraint.java`, `TEST/ZeroAllocationTest.java`
**Do:**
1. `DynamicFilter`: add `private final boolean hasDeclarations`, `private final BetaConstraint<ContextEntry> betaConstraint` and `private final ContextEntry betaContextEntry`, all set in the constructor. When `hasDeclarations` is false the last two are null. When it is true and the constraint is not a `BetaConstraint`, the constructor throws the `IllegalStateException` that `test()` throws today; otherwise `betaConstraint` is the cast constraint and `betaContextEntry = betaConstraint.createContext()`.
2. Replace the `getRequiredDeclarations().length == 0` test in `assertObject()` with `!hasDeclarations`.
3. In the second loop, the one of a filter that tests the left tuple, replace the call of `test(...)` with `betaConstraint.isAllowedLeft(betaContextEntry, current.getAnchorTuple(), factHandle, valueResolver)`. Do not use `isAllowedCachedRight`. Delete `test()`. After the walk, call `betaContextEntry.resetTuple()` so the filter does not keep the last left tuple reachable. The rest of both loops (the read of the next adapter and the stamp test) is not changed.
4. `BetaConstraint`: add `default boolean isAllowedLeft(C context, BaseTuple tuple, FactHandle handle, ValueResolver valueResolver)` that fills the context from the tuple and calls `isAllowedCachedLeft`. `LambdaConstraint` overrides it and calls its evaluator with the tuple directly — no context store, no allocation. `CombinedConstraint` overrides it and passes the tuple to each child through the child's own `isAllowedLeft`, with the per-child contexts.
5. `CombinedConstraint`: `CombinedContextEntry` holds a `ContextEntry[]` parallel to `constraints`, with an entry at each beta child's position and null at each alpha child's, created in `createContext()`; `isAllowedLeft` passes the tuple to each child through the child's own `isAllowedLeft` and calls no `createContext()`.
6. `ZeroAllocationTest`: add a beta-constrained step with two constraints.

**Verify:**
- Search: no `createContext()` call reachable from `DynamicFilter.assertObject()` (check `DynamicFilter` and `CombinedConstraint.isAllowedCachedLeft`).
- `ZeroAllocationTest` passes with the beta case. `PatternDSLSequenceEdgeCaseTest` passes (G1 suite). `CombinedConstraintTest` passes: `mvn -pl drools-base test -Dtest=CombinedConstraintTest`.
- Plan 1.6 invariant: both loops keep the `deliveryMark` argument and the stamp test unchanged, and neither gains a `break`; the delivery tests (chunk 0.3) pass, `bug10_betaConstrainedStepDoesNotDoubleAdvance` and `bug11_adapterRegisteredByANestedDeliveryDoesNotReceiveTheOuterEvent`, which use filters that test the left tuple, among them.
- G3 expected count: the beta path of `DynamicFilter.assertObject` loses the `createContext` and `getRequiredDeclarations` interface calls; the alpha path loses `getRequiredDeclarations`.

### 1.3 — NOR and NAND gate functions

**Plan:** Phase 1.3
**Gates:** G1, G6, G7
**Depends on:** 0.3
**Files:** `SRC_SP/Gates.java`, `TEST/GatesTest.java`
**Do:**
1. Add `nor` as `(a & b) == 0L` and `nand` as `(a & b) != b`. These are not the original's lines; see the Plan.
2. `GatesTest`: the Plan's truth table for 1, 2 and 64 inputs, including bit 63.

**Verify:**
- `GatesTest` passes. G5 is not run: the original functions are not the reference (Plan 1.3).

### 1.1 — Unrolled switch in LogicGateOutputSignalProcessor

**Plan:** Phase 1.1
**Gates:** G1, G2, G3, G6, G7
**Depends on:** 0.1, 0.2
**Files:** `SRC_SP/LogicGateOutputSignalProcessor.java`
**Do:**
1. Constructor accepts `SignalIndex...`; add final fields `gate1`/`index1` through `gate4`/`index4`, `count`, and `signalIndexes` for five or more.
2. `consume()` and `clearParentBit()`: the fall-through switch of the Plan. `clearParentBit` keeps its `(SequenceMemory, ValueResolver)` signature. Targets are dispatched last to first for every count: the switch for one to four, and an indexed loop from `signalIndexes.length - 1` down to 0 for five or more, as the Plan's sketch has it.
3. Existing single-target construction keeps compiling.

**Verify:**
- `VetoSignalProcessorTest`, `PatternDSLSequenceOneOfStepTest`, `PatternDSLSequenceNoneOrAllStepTest` pass.
- New tests: one processor feeding two parent gates sets a bit in each, and `clearParentBit` clears both; a processor with five targets and one with two each deliver to their last constructor argument first (recorded by the order in which the target gates propagate).
- G3 expected count: `consume` and `clearParentBit` each go from one call site to seven (four unrolled `LogicGate` calls, and in the 5-or-more loop `SignalIndex.getGate()`, `SignalIndex.getBitIndex()` and the `LogicGate` call); one of them executes for a one-target processor.
- G10 early check: `outputDispatch`, variant `pr-single`, is within error of `baseline.txt`.

### 1.4 — Comment and Javadoc trim

**Plan:** Phase 1.4
**Gates:** G1, G7
**Depends on:** 0.3
**Files:** `SRC_SP/VetoSignalProcessor.java`, `SRC_SP/LogicGate.java`, `SRC_SP/LogicGateOutputSignalProcessor.java`
**Do:**
1. `VetoSignalProcessor`: the class Javadoc becomes its first sentence only.
2. `LogicGateOutputSignalProcessor.reset`: the three-line comment becomes `// stateless: each downstream gate resets itself`.
3. `LogicGate.PropagationTimer`: delete the three one-line Javadocs on `activated`, `matched` and `failed`.
4. `LogicGate.PropagationTimer.matched()`: replace `// default: propagate immediately` in the empty default body with the line the Plan gives.
5. No other comment is touched. No code changes.

**Verify:**
- `git diff HEAD` shows comment lines only. Suite passes.

### 1.G — Phase 1 gate

**Plan:** Instructions, Per-Phase Gates
**Gates:** G8, G9, G10, G11
**Depends on:** 1.6, 1.2, 1.3, 1.1, 1.4
**Do:** Run the four phase gates and report each result.
- G8: Phase 1 restores no capability that a session can reach (NOR and NAND are gate functions only until 2.2b drives NOR through a session); report "none" and run the G1 suite.
- G9 rows of Comparison section 4: 4.1 #7 → chunk 1.3, `GatesTest`; 4.2 #3 and 4.3 #6 → chunk 1.6, `bug1_eventReachesFilterListedAfterAnEmptiedFilter`; 4.2 #9 and 4.4 #2 → chunk 1.2, `ZeroAllocationTest`; 4.4 #1 → chunk 1.1, its new test; 4.6 → chunk 1.4 (comments only, no test).

**Verify:** G10: no benchmark in `baseline.txt` is worse than its baseline by the rule of G10; `ZeroAllocationTest` passes.

---

## Phase 6a: JIT and Layout Work That Does Not Depend on Restored Capabilities

### 6.20 — Gate function as an opcode switch

**Plan:** Phase 6.20
**Gates:** G1, G2, G3, G6, G7
**Depends on:** 1.3, 0.2
**Files:** `SRC_SP/LogicGate.java`, `SRC_MC/KiePackagesBuilder.java`, `TEST/GatesTest.java`, `BENCH/src/seqbench/ReviewBenchmarks.java`
**Do:**
1. `LogicGate`: add the op constants and `final int op`; add `public boolean matches(long current)` with the Plan's switch (public so that `GatesTest`, in another package, can call it); call it from `consume`, `activate` and `clearInputBit` in place of `predicate.test(...)`.
2. Constructors that take a `LongBiPredicate` stay and set `CUSTOM`. Add `LogicGate(int op, int gateIndex, int[] filterIndexes, int[] signalAdapterIndexes, int nbrOfInputGates)` and the same with a trailing `boolean statusCanRevert`; they leave `predicate` null and throw `IllegalArgumentException` when `op` is `CUSTOM` or out of range.
3. `KiePackagesBuilder`: `predicateFor` returns the op as an `int` (AND, OR, XOR, XNOR; the default still throws). The two direct `new LogicGate(Gates::and, ...)` calls (the absence leaf and the pattern leaf) pass `LogicGate.AND`.
4. `GatesTest`: `matches` agrees with each `Gates` function for every input combination of a 3-input gate.
5. `ReviewBenchmarks.GatePredicate`: add the variant `real-4ops`, built like `real-4types` but with the op constructor (`i & 3`).

**Verify:**
- G3 expected count: `LogicGate.consume` has one fewer interface call site.
- Search: no `Gates::` in `KiePackagesBuilder`.
- `bash sequencing-review-bench/run.sh gatePredicate`: `real-4ops` is within error of `real-1type`. (`real-4types` still passes a `LongBiPredicate` and does not change.)
- The `-XX:+PrintInlining` check of the Plan is made by chunk 6.10.
- Suite passes.

### 6.5 — Pre-computed signalBitMask

**Plan:** Phase 6.5
**Gates:** G1, G2, G3, G6, G7
**Depends on:** 1.1, 6.20
**Files:** `SRC_SP/SignalProcessor.java`, `SRC_SP/LogicGate.java`, `SRC_SP/LogicGateOutputSignalProcessor.java`, `SRC_SP/TerminatingSignalProcessor.java`, `SRC_SP/VetoSignalProcessor.java`, `SRC/SignalAdapter.java`, `BENCH/src/seqbench/Support.java`, `BENCH/src/seqbench/ReviewBenchmarks.java`
**Do:**
1. `SignalAdapter`: add `private final long signalBitMask`, assigned in the constructor after `signalBitIndex` as `1L << (signalBitIndex - 1)` (not as a field initializer, which would run before `signalBitIndex` is assigned); keep `signalBitIndex`.
2. `SignalProcessor.consume(int, ...)` becomes `consume(long signalBitMask, ...)`; update every implementation and caller.
3. `LogicGateOutputSignalProcessor`: add `final long mask1`-`mask4` (`1L << (indexN - 1)`), used by `consume`; `index1`-`index4` stay `int` and are used by `clearParentBit`. The loop for five or more targets passes `1L << (signalIndexes[i].getBitIndex() - 1)`. `SignalIndex` does not change.
4. `Support.java` and `ReviewBenchmarks.java`: update the `SignalProcessor` subclasses and the `consume` callers for the new signature. The prototype classes keep their own logic.

**Verify:**
- G3 expected count: unchanged.
- Search: no `1L << (signalBitIndex - 1)` in `LogicGate.consume`.
- Suite passes. `VetoSignalProcessorTest` calls the overload directly (`consume(1, ...)`) and compiles unchanged: bit index 1 and mask 1 are the same value. Any other direct caller passes a mask, not an index.
- `bash sequencing-review-bench/run.sh gatePredicate -f 1 -wi 1 -i 1` prints a result table.

### 6.6 — One getLogicGateMemory() read per method

**Plan:** Phase 6.6
**Gates:** G1, G2, G3, G6, G7
**Depends on:** 6.5
**Files:** `SRC_SP/LogicGate.java`
**Do:**
1. In `consume()` and `clearInputBit()`, read `memory.getLogicGateMemory()` once into a local. Fields stay private.

**Verify:**
- Search: one `getLogicGateMemory()` call in each of the two methods.
- G2: `consume` is on the Plan 6.15 list and both methods are rewritten here; the local is a `long[]` reference and nothing is allocated.
- G3 expected count: `consume` and `clearInputBit` each make one `getLogicGateMemory()` call where they made more; no other call site changes.
- G7: `clearInputBit` is modified, not removed; each removed line that names it is matched by an added line.

### 6.1 — Adapter array in DynamicFilter

**Plan:** Phase 6.1
**Gates:** G1, G2, G3, G6, G7
**Depends on:** 1.6, 1.2
**Files:** `SRC/DynamicFilter.java`, `SRC/SignalAdapter.java`, `SRC_SEQ/Sequence.java`, `SRC_CORE/SequenceNode.java`, `TEST/SequencingReviewReproducerTest.java`, `BENCH/src/seqbench/ReviewBenchmarks.java`
**Do:**
1. `DynamicFilter`: replace the `LinkedList<SignalAdapter>` with `SignalAdapter[] adapters`, `int size` and `int lowestFreed` (initially `-1`), beside the `registered` count and the two shared arrays it has; `addSignalAdapter(adapter, registrationStamp)`, `removeSignalAdapter` and `sweepRetired()` exactly as in the Plan: always append; while `delivering[adapterIndex] > 0` a removal nulls the slot, records the lowest freed slot and sets `pendingRemoval[adapterIndex]`; otherwise it is a swap-remove; `sweepRetired()` closes the freed slots. Delete the `retired` field (the head of the chain of retired adapters) and the test whether an adapter is linked. `SequenceNodeMemory.endDelivery` is not changed: it already calls `sweepRetired()` on the filters of the alpha adapter (chunk 1.6). The stamp argument of `addSignalAdapter` and the mark argument of `assertObject` stay as chunk 1.6 left them; `DynamicFilter` gets no mark of its own.
2. `SignalAdapter`: remove the linked-list base class; add `int slot`. Delete the retired chain with it: `retired`, `nextRetired`, `isRetired()`, `retire(SignalAdapter)` and `clearRetired()`. `registered(stamp)`, `unregistered()`, `isRegistered()`, `getRegistrationStamp()` and `UNREGISTERED` stay.
3. `assertObject`: write the walk twice, once for a filter that does not test the left tuple and once for one that does, each as in the Plan: read `end = size`, loop `i` from `0` to `end - 1`, and pass over a null slot and an adapter whose stamp is not below `deliveryMark` with `continue`. The walk keeps no count, has no `try`, and stores nothing in an adapter, as before. There is no `break`: neither loop ends early (Plan 6.1, "The rule of 1.6, for an array"). The second loop stays inline in `assertObject` until 6.15 moves it; do not create `assertObjectBeta` here.
4. Remove `getSignalAdapters()`; `isEmpty()` stays (`registered == 0`). Replace each `getSignalAdapters().isEmpty()` that remains (`ReviewBenchmarks.java`; the engine's own were replaced by the third fix commit) with `isEmpty()`. Add two public accessors in place of `getSignalAdapters()`, for the tests, which are in another package: `int slotsInUse()` (`size`) and `SignalAdapter adapterAt(int slot)`.
5. `SignalAdapter`: add `private final BaseTuple anchorTuple`, assigned in the constructor from `memory.getSequencerMemory().getLeftTuple()`; `getAnchorTuple()` returns it (Plan 6.1, "The adapter caches its anchor tuple"). Applied after the chunk, in commit `c25d7fc4612`.

**Verify:**
- Search: no `getNext()` called on a `SignalAdapter`; no `getSignalAdapters()` on a `DynamicFilter`.
- `bash sequencing-review-bench/run.sh gatePredicate -f 1 -wi 1 -i 1` prints a result table.
- New tests: 100 left tuples in one step all receive an event; a hand-wired circuit where two gates of one step share a filter advances one step per event; an adapter added by a restart to the same step does not receive the restarting event.
- New test, no early exit (Plan 6.1, Tests): one step with two single-input gates on the same filter, each with `VetoSignalProcessor` as its output, and two left tuples; one event advances `getStepEpoch()` of each sequence memory by exactly one.
- Plan 1.6 invariant: the delivery tests (chunk 0.3), `bug10_fixedWalkOrderDoesNotDoubleAdvance` and `bug11_nestedDeliveryChangesTheActiveFiltersUnderTheOuterWalk` (chunk 1.6) pass before and after.
- New tests for the fixed positions (Plan 6.1, Tests), in `SequencingReviewReproducerTest`: `bug11_slotFreedDuringADeliveryIsClosedWhenTheDeliveryEnds`, `bug11_slotsFreedByANestedDeliveryStayFreedUntilTheOuterDeliveryEnds`, `bug11_adapterRemovedOutsideADeliveryLeavesNoFreedSlot`, each as the Plan describes it.
- Search: no `break` in `DynamicFilter.assertObject`; no field whose name contains `Epoch` or `Mark` in `DynamicFilter`; no `try` in `assertObject` and no field of `DynamicFilter` that counts walks; `delivering` is read in `removeSignalAdapter` only; `assertObject` assigns no field of an adapter.
- `ZeroAllocationTest` passes after warming to the peak tuple count.
- G7: the node memory's count, epoch and mark remain, with the mark argument of `assertObject` and the stamp argument of `addSignalAdapter`; the retired chain (`DynamicFilter.retired`; `SignalAdapter.retired`, `nextRetired`, `isRetired`, `retire`, `clearRetired`) and the linked test of the third fix commit are removed as this chunk instructs.

### 6.21 — The adapter holds its filter

**Plan:** Phase 6.21
**Gates:** G1, G2, G3, G6, G7
**Depends on:** 6.1, 0.1
**Files:** `SRC/SignalAdapter.java`, `SRC/DynamicFilter.java`, `SRC_SEQ/Sequence.java`, `SRC_SEQ/SequencerMemory.java`, `SRC_CORE/sequencing/SequencerMemoryImpl.java`, `SRC_CORE/SequenceNode.java`, `TEST/TestMemories.java`, `TEST/PhreakSequencerActivateDeactivateStepTest.java`, `TEST/PhreakSequencerNotStepTest.java`, `TEST/SequencingReviewReproducerTest.java`, `BENCH/src/seqbench/Support.java`, `BENCH/src/seqbench/ReviewBenchmarks.java`
**Do:**
1. `SignalAdapter`: add `final DynamicFilter filter` as the last constructor argument; add `boolean active` and `public boolean isActive()`; add `activate(long registrationStamp)` and `deactivate()` as in the Plan, and delete `registered(long)`, `unregistered()`, `isRegistered()` and `UNREGISTERED`: `activate` stores the stamp, and since chunk 6.1 nothing reads the stamp of an adapter that is on no filter.
2. `SequenceMemory`: remove `activeSignalAdapters`, its constructor argument and `getActiveSignalAdapters()`. `activateSignalAdapter` creates the adapter on first use, fetching its filter once through `sequencerMemory.getActiveDynamicFilter(filterIndex)`, and calls `adapter.activate(sequencerMemory.getRegistrationStamp())` on every activation (Plan 1.6: a new stamp is taken at each registration). `deactivateSignalAdapter` returns when the slot is null and otherwise calls `adapter.deactivate()`.
3. `DynamicFilter` gets `final long[] activeMask` beside the `activeBit` of 1.6; its constructors become `DynamicFilter(DynamicFilterProto proto, int[] delivering, boolean[] pendingRemoval, long[] activeMask, long activeBit)` and `DynamicFilter(DynamicFilterProto proto, long[] activeMask, long activeBit)`, and `SequenceNodeMemory.getActiveDynamicFilter` passes its `activeFilterMask` to the first. `addSignalAdapter` loses its stamp argument and its call to `registered`; it sets `activeMask[adapterIndex] |= activeBit` when `registered` goes from zero to one. `removeSignalAdapter` loses its call to `unregistered` and clears the bit when `registered` reaches zero, whether the slot was freed or filled (Plan 6.21: the bit follows `registered`, not `size`). `SequenceNodeMemory.getActiveDynamicFilter` no longer sets the bit.
4. Remove `removeActiveFilter` from `SequencerMemory`, `SequencerMemoryImpl` and `SequenceNodeMemory`; nothing calls it after step 3.
5. Tests: each assertion on `getActiveSignalAdapters()` becomes the same expectation on `getSignalAdapters()`: an adapter that was present in the old array is non-null and `isActive()`; a null in the old array is an adapter that is null or not `isActive()`.
6. Benchmarks: update `Support.java` and `ReviewBenchmarks.java` for the changed constructors (`new DynamicFilter(proto, new long[1], 1L)`). Delete `Support.FilterAdapter` and `stepTransitionAdapterHoldsFilter`, which prototyped this chunk; `stepTransitionPr` keeps its name and now measures the real classes. The `leafGates` adapters pass `null` as `filter` (they are never activated). The `BetaFilter` setup passes its `filter` and replaces `filter.addSignalAdapter(adapter, -1L)` with `adapter.activate(-1L)`. `Support.memory` drops the second `new SignalAdapter[adapters]` argument of `new SequenceMemory(...)`: step 2 removed `activeSignalAdapters`. `Support.StubSequencerMemory` loses its `removeActiveFilter(DynamicFilter)` method: step 4 removed it from `SequencerMemory`; its `getActiveDynamicFilter` and `getRegistrationStamp` stay.

**Verify:**
- G3: not applicable; no method on the Plan 6.15 list changes its calls. For the record, `deactivateSignalAdapter` loses its two `SequencerMemory` interface calls, and `activateSignalAdapter` keeps one, `getRegistrationStamp()`, and makes `getActiveDynamicFilter` only when it creates the adapter.
- `bash sequencing-review-bench/run.sh stepTransitionPr`: not worse than its row in `baseline.txt` by the rule of G10 (`baseline.txt` lists it under two labels of a `variant` parameter this chunk removes; compare with either). The prototype's figure is not the target: it left out the node memory's mask work. Corrected after the chunk; at 6.21 it measured 11.6 ns against 15.8 for the PR base.
- Plan 1.6 invariant: the delivery tests (chunk 0.3), `bug10_fixedWalkOrderDoesNotDoubleAdvance`, `bug11_nestedDeliveryChangesTheActiveFiltersUnderTheOuterWalk` and the three tests of chunk 6.1 pass before and after. Search, within `SRC`, `SRC_SEQ` and `SRC_CORE`: `addSignalAdapter` is called from `SignalAdapter.activate` only, and `activate` from `SequenceMemory.activateSignalAdapter` only.
- New test, in `SequencingReviewReproducerTest`, `bug11_filterEmptiedDuringADeliveryIsInactiveBeforeItsSlotsAreClosed` (Plan 6.21): one left tuple on a single-filter step whose output, the test's `TaskOutput` advancing first, reads `nodeMemory.getActiveFilterMask()[0]` from inside the delivery; the bit of the filter the tuple left is clear at that point.
- Suite passes.

### 6.12 — Autoboxing audit

**Plan:** Phase 6.12
**Gates:** G1, G2
**Depends on:** 6.5
**Files:** none expected
**Do:**
1. For each method on the Plan 6.15 list that exists (`ConditionalSignalCounter` does not until 2.1a), check every call for a primitive passed to an `Object` or type-variable parameter. If one is found, stop and report the method and the call; do not fix it in this chunk.

**Verify:**
- Report the list of methods checked and the result for each. `ZeroAllocationTest` passes.

### 6a.G — Phase 6a gate

**Plan:** Instructions, Per-Phase Gates
**Gates:** G8, G9, G10, G11
**Depends on:** 6.20, 6.5, 6.6, 6.1, 6.21, 6.12
**Do:** Run the four phase gates and report each result.
- G8: Phase 6a restores no capability; report "none" and run the G1 suite.
- G9 rows of Comparison section 4: 4.4 #3 → chunk 6.20, `GatesTest`.

**Verify:** G10: no benchmark in `baseline.txt` is worse than its baseline by the rule of G10; `ZeroAllocationTest` passes.

**G10 exceptions, seven rows:** each row below is judged against the figure in its second column in place of its baseline, by the same rule: it fails when it is worse than that figure by more than the two error terms added together. Figures: JDK 21.0.12, Apple M2, code at `c25d7fc4612`; the first row from 6a.G, the other six from the run against the re-recorded `baseline.txt` (journal, "6a.G, second part"). They hold for this gate and every later G10, including 5.5. They cover no other row, and `baseline.txt` is not edited for them. On another machine or JDK the figures are measured again at that commit. A row that a later chunk deletes drops out.

| Row (ns/op) | Judged against | Baseline |
|---|---|---|
| `betaFilterLinear` 1 tuple | 9.89 ± 0.10 | 8.52 ± 0.34 (first recording) |
| `leafGates` leaf-per-pattern | 12.395 ± 0.063 | 11.862 ± 0.052 |
| `gatePredicate` real-1type | 3.032 ± 0.024 (from 6.8) | 2.694 ± 0.017 |
| `gatePredicate` real-2types | 3.030 ± 0.012 (from 6.8) | 2.640 ± 0.008 |
| `outputDispatch` pr-single | 9.620 ± 0.114 | 9.357 ± 0.139 |
| `outputDispatch` fastpath | 9.892 ± 0.034 | 9.662 ± 0.164 |
| `betaFilterIndexed` 100 | 9.895 ± 0.030 | 9.826 ± 0.037 |

Reasons. The first row: Plan 6.1, "The cost at one waiting tuple is accepted". The `gatePredicate` rows and most of the other loss: the switch of 6.20 costs about 0.11 ns before each call to a predicate (`CUSTOM`) gate, and the DSL builds only op gates, which do not make that call. About half the loss of leaf-per-pattern and pr-single is not explained. `betaFilterIndexed` 100 is over by 0.002 ns. Every end-to-end row passes. The two `gatePredicate` rows were raised on 2026-12-18 to their figures at 6.8 (`5e871e3e861`, full `run.sh` of 2026-12-17), from 2.806 and 2.721: 2.3's shared mask adds about 0.2 ns to a `CUSTOM` gate on top of 6.20's 0.11, and 6.8 did not remove it, because a predicate gate still evaluates through the switch. The DSL builds no `CUSTOM` gate. The project lead accepted these rows on 2026-12-15 and deferred the causes: `SEQUENCING-RETURN-TO.md`, items 2 to 4. **With these, Phase 6a passes G10.**

---

## Phase 2: Signal Processing Capability Restoration

### 2.3 — matchedMask and counterMatchedMask, per-step bound

**Plan:** Phase 2.3
**Gates:** G1, G2, G3, G6, G7
**Depends on:** 6.6, 0.2
**Files:** `SRC_SEQ/Sequence.java`, `SRC_SP/LogicGate.java`, `SRC_SP/LogicCircuit.java`, `TEST/PhreakSequencerMatchedMaskTest.java` (new), `BENCH/src/seqbench/Support.java`, `BENCH/src/seqbench/ReviewBenchmarks.java`
**Do:**
1. `LogicGate`: add `private long matchedBit`, `public long getMatchedBit()` and a package-private `void assignMatchedBit(long bit)`. No constructor changes. The field is not final (Plan 6.11 lists it as assigned once).
2. `LogicCircuit`'s constructor: when `gates.length > Long.SIZE`, throw `IllegalArgumentException("LogicCircuit: supports at most 64 gates; got " + gates.length)`; otherwise call `gates[i].assignMatchedBit(1L << i)` for every gate. A gate belongs to one circuit, and every gate of a step, input gates included, is in its circuit's array.
3. `SequenceMemory`: replace `boolean[] gateMatched` with `long matchedMask`; add `long counterMatchedMask`. The accessors become `isLogicGateMatched(LogicGate)`, `setLogicGateMatched(LogicGate, boolean)` and `resetLogicGateMemory(LogicGate)`; they use `gate.getMatchedBit()` and `gate.getGateIndex()`. `resetLogicGateMemory` clears that gate's bit only and loses its unused `ValueResolver` parameter. Update the callers in `LogicGate` (`consume`, `clearInputBit`, `activate`, `resetPrior`, `deactivate`, `LogicGateTimerAction.execute`).
4. Zero both masks in `setStep` and `incrementStep`, and nowhere else.
5. Remove the `gateMemory.length + counterMemories.length` sizing; the constructor no longer reads its `counterMemories` parameter (2.1a gives it a use).
6. `Support.java`: delete `PredicateGate` and `SwitchGate`, which use the index-taking accessors and have no matched bit. `ReviewBenchmarks.GatePredicate`: delete the variants `copy-4types` and `switch-4ops`; `real-4ops` (6.20) measures the real switch.

**Verify:**
- `bash sequencing-review-bench/run.sh gatePredicate -f 1 -wi 1 -i 1` prints a result table (the benchmark sources still compile).
- New tests, in `PhreakSequencerMatchedMaskTest`: `and(oneOf(A, B), C)` with A, B, C restarts and does not advance (the mask is not cleared by `resetPrior`); a circuit of 65 gates is rejected by the `LogicCircuit` constructor; a sequence with 100 gates over many steps runs (the bound is per step); a gate matched in step 0 is not reported matched after the step advances; and, on a `SequenceMemory` directly, `setStep` and `incrementStep` zero both masks. A session test alone cannot show the zeroing, because `LogicGate.deactivate` clears each gate bit before the step changes.
- Search: no `boolean[]` in `SequenceMemory`; `matchedMask = 0` appears in `setStep` and `incrementStep` only.
- G3 expected count: unchanged in `LogicGate.consume`; each index-taking accessor call becomes one gate-taking call.
- G7: `VetoSignalProcessorTest`, `PatternDSLSequenceOneOfStepTest`, `PatternDSLSequenceNoneOrAllStepTest` pass.

### 2.1a — ConditionalSignalCounter and counter memory

**Plan:** Phase 2.1
**Gates:** G1, G2, G3, G6, G7
**Depends on:** 2.3, 6.5
**Files:** `SRC_SP/ConditionalSignalCounter.java` (new), `SRC_SEQ/Sequence.java`, `SRC_SP/LogicGate.java`, `SRC_CORE/sequencing/SequencerMemoryImpl.java`
**Do:**
1. `public class ConditionalSignalCounter extends SignalProcessor`. Fields: `private final int counterIndex` (unique within the sequence, `0..n-1`), `private final long matchedBit` (`1L <<` the counter's position among the counters of its step), `private final LongPredicate constraint`, `private SignalProcessor output`. Constructor: `ConditionalSignalCounter(int counterIndex, long matchedBit, LongPredicate constraint)`. Accessors: `getCounterIndex()`, `getMatchedBit()`, `getOutput()`, `setOutput(SignalProcessor)`. `output` is not final: an input counter's output is its gate, which holds the counter (Plan 6.11).
2. `public static final LongPredicate ANY` (always true; the original's `ONE` is not restored, Plan 2.1); `public static LongPredicate atLeast(long n)` (`c >= n`) and `exactly(long n)` (`c == n`). No `NONE`.
3. The private `count(memory)` helper and the two `consume` overloads of the Plan (input: `consume(long signalBitMask, ...)`; output: `consume(memory, vr)`). Each fails with `memory.getSequence().fail(memory, FailureCause.COUNTER, this, vr)` when the counter stops matching. `reset(memory, vr)` calls `memory.resetCounterMemory(this)`.
4. `SequenceMemory`: `private final long[] counterMemories`, assigned from the constructor parameter of that name (null when the sequence has no counters); `getCounterMemories()`; `isCounterMatched(ConditionalSignalCounter)`, `setCounterMatched(ConditionalSignalCounter, boolean)` and `resetCounterMemory(ConditionalSignalCounter)`, which use `counter.getMatchedBit()` on `counterMatchedMask` and `counter.getCounterIndex()` on `counterMemories`. `resetCounterMemory` zeroes the count and clears the bit.
5. `SequencerMemoryImpl`: pass `null` as `counterMemories`. 2.1b sizes it, when a gate can report its counters.
6. Failure cause and source (Plan 2.1, "The failure cause and its source arrive here"; Plan 3.9). This chunk introduces both. `Sequence`: add the nested `public enum FailureCause { DEADLINE, STEP_TIMEOUT, DELAY, COUNTER }` (asked for by Plan 2.1; G6 step 4), and change `fail(SequenceMemory, ValueResolver)` to `fail(SequenceMemory m, FailureCause cause, SignalProcessor source, ValueResolver vr)`; its body is unchanged and reads neither `cause` nor `source` (3.8 does). Update the two existing callers: `SequenceTimerAction.execute` passes `FailureCause.DEADLINE` and `null`; `LogicGateTimerAction.execute` (`SRC_SP/LogicGate.java`) passes `FailureCause.STEP_TIMEOUT` and its gate.

**Verify:**
- The class compiles and nothing constructs it yet; the suite passes. Its tests are in 2.1b.
- Search: no two-argument call of `Sequence.fail` in the repository; every `fail(` call on a sequence passes a `FailureCause` and a source (the gate, the counter, or `null` from `SequenceTimerAction`). Search, within `SRC_SEQ`: no `int` constant named `DEADLINE`, `STEP_TIMEOUT` or `COUNTER`.
- G6: the diff adds one nested enum, `Sequence.FailureCause`, named by Plan 2.1, and no other type.
- G2: no `new`, `->` or `::` in `count` or either `consume`.
- G3 expected count: `ConditionalSignalCounter.count` has 4 call sites and each `consume` 3, two of them on the failure branch (by `javap -c`); no change when no counter is configured.

### 2.1b — Counter wiring, reset, and the ported tests

**Plan:** Phase 2.1
**Gates:** G1, G2, G3, G5, G6, G7
**Depends on:** 2.1a, 1.6
**Files:** `SRC_SP/LogicGate.java`, `SRC_SP/LogicCircuit.java`, `SRC_SP/TerminatingSignalProcessor.java`, `SRC_SEQ/Sequence.java`, `SRC_CORE/sequencing/SequencerMemoryImpl.java`, `TEST/PhreakSequencerSignalProcessorCounterTest.java` (port from ORIG), `TEST/SequencingReviewReproducerTest.java` (its `TaskOutput.reset` becomes a no-op, because `deactivate` now calls `output.reset`), `TEST/ZeroAllocationTest.java`, `BENCH/src/seqbench/EndToEndBenchmarks.java`, `BENCH/baseline.txt`
**Do:**
1. `LogicGate`: add `private ConditionalSignalCounter[] inputCounters`, initialised to a shared static empty array; `getInputCounters()`; `setInputCounters(ConditionalSignalCounter[])`, which throws `IllegalArgumentException` unless the array has one element per filter input (`filterIndexes.length`), in `filterIndexes` order, null where that input has no counter. Add `getOutput()`. Neither field is final here (6.11).
2. Input position: the wiring is `counter.setOutput(gate)` and the counter in the gate's array. `LogicGate.activate` passes `inputCounters[i]` when the array is not empty and the element is not null, and otherwise `this`, to `memory.activateSignalAdapter`, whose `LogicGate gate` parameter becomes `SignalProcessor output`. The bit passed is unchanged, so the counter hands the gate the bit of its input.
3. Output position: the wiring is `gate.setOutput(counter)` and `counter.setOutput(next)`. No engine change.
4. Reset. `LogicGate.resetPrior()` and `LogicGate.deactivate()` each call `memory.resetCounterMemory(counter)` for every non-null element of `inputCounters`; `resetPrior` does it through `private void resetInputCounters(SequenceMemory)`, behind `if (inputCounters != EMPTY_INPUT_COUNTERS)` (added after the chunk, `1b57e5aefe2`). `deactivate()` also calls `output.reset(memory, vr)`, as its last line. `TerminatingSignalProcessor.reset` becomes a no-op.
5. `LogicCircuit`'s constructor counts the counters of its gates (non-null input counters, plus one for each gate whose `getOutput()` is a `ConditionalSignalCounter`) and throws `IllegalArgumentException("LogicCircuit: supports at most 64 counters; got " + n)` above `Long.SIZE`. A gate's output and counters are set before its circuit is constructed.
6. `SequencerMemoryImpl.getOrCreateSequenceMemory`: count the counters of `sequence.getGates()` the same way and pass `new long[n]`, or `null` when `n` is 0.
7. Port `ORIG` `PhreakSequencerSignalProcessorCounterTest`, all five tests. `new ConditionalSignalCounter(s, k, c)` (the original's `signalIndex`, `counterIndex`, constraint) becomes `new ConditionalSignalCounter(k, 1L << k, c)`, the constructor of 2.1a (`counterIndex`, `matchedBit`, constraint): the original's first argument is dropped, and each test has one step, so the counter's position among the counters of its step is its index. A positional port would give `matchedBit` 0, a counter that never records that it matched, and the ported tests would still pass. `setInputSignalCounters` becomes `setInputCounters`, whose array has one element per filter input (step 1), the counter at the position of the input it counts (the original's `s`) and null elsewhere: `new ConditionalSignalCounter[]{counter}` on the two-filter gates of `testEventCountLessThan` and `testEventCountBetween` becomes `{counter, null}`. The porting conventions of "How to Run a Chunk" apply. Two assertions read an output counter after its step has been deactivated and become 0, because the counter is reset on deactivation (Plan 2.1): line 199 of the original's `PhreakSequencerSignalProcessorCounterTest` (`testSingleOutputCounter`, 3 becomes 0) and line 262 (`testCompositeInputAndOutputCounters`, `counter2`: 2 becomes 0). Line 261 (`counter1` is 0) is not changed. G5: list each changed assertion with the Plan sentence that authorises it.
8. `ZeroAllocationTest`: add a case with an input counter (`atLeast(1_000_000)`, so the gate never matches). `EndToEndBenchmarks`: add `counterOverhead`, with `@Param({"none", "any"})`: the three steps of `signalThroughput` hand-wired, with no counter and with an `ANY` counter on every filter input. It is built with `SessionSupport` (chunk 0.1) and driven through `session.insert`, never through `Support.StubSequencerMemory`; the `none` variant is its own reference, so the delta does not depend on how the DSL builds `signalThroughput`. Run it and append its result table to `baseline.txt` under the heading `added by 2.1b`; G10 compares against those figures from the next phase gate (Plan 0.1).

**Verify:**
- Ported tests pass.
- New tests, in `PhreakSequencerSignalProcessorCounterTest`:
  - `exactly(2)` on one input of a two-input AND: the second event on that input sets its bit in the gate (the gate does not match, its other input is not set); the third fails the sequence (step is `steps.length`, no adapter registered). A gate that matched would propagate and reset the count, so the third event could not fail.
  - A gate with a counter on input 0 only: input 1 reaches the gate directly on its first event.
  - `Sequence.restart` after one of two counted events: the count is 0 and the counter is not matched (reset on deactivation).
  - A beta-constrained input with a counter counts only the events that pass the constraint.
  - A circuit with 65 counters is rejected by the `LogicCircuit` constructor.
- `ZeroAllocationTest` passes.
- G3 expected count: no method on the Plan 6.15 list changes its call sites; `SignalAdapter.receive` already calls `consume` on a `SignalProcessor`. Off the list, `LogicGate.deactivate` gains `output.reset`, and `deactivate` and `resetPrior` each gain one `resetCounterMemory` call per input counter, none for a gate without counters.

### 2.2a — Timers stop holding their gate; one place where a gate becomes matched

**Plan:** Phase 2.2
**Gates:** G1, G2, G3, G6, G7
**Depends on:** 2.3, 1.4
**Files:** `SRC_SP/LogicGate.java`, `SRC_SEQ/Sequence.java`, `SRC_MC/KiePackagesBuilder.java`, `TEST/PhreakSequencerTimeoutTest.java`, `TEST/SequencingReviewReproducerTest.java`
**Do:**
1. `PropagationTimer`: four abstract methods, no default bodies: `activated`, `matched` and `failed`, each taking `(LogicGate gate, SequenceMemory memory, ValueResolver vr)`, and `boolean holdsMatch()`. The empty default body of `matched()` goes, and with it the comment line chunk 1.4 put in it; that is why this chunk depends on 1.4, which edits lines this chunk deletes.
2. `LogicGate`: add `public static final int TIMEOUT = 0, DELAY = 1, DELAY_FROM_MATCH = 2` (the job kinds; `DELAY` is a delay from activation, and the last two are first used by 2.2b) and `void schedule(Timer timer, int kind, SequenceMemory memory, ValueResolver vr)` (package-private), which first calls `memory.cancelJobHandle(gateIndex, vr)`, so a gate never has two jobs, and then runs the scheduling code of today's `TimeoutTimer.activated`, and last calls `ctx.setJobHandle(handle)` with the handle it stored in the memory. `LogicGateTimerJobContext`'s constructor becomes `(ValueResolver, LogicGate, SequenceMemory, int kind)`, with `final int kind` and `getKind()`; it still captures `stepEpoch`. Its `jobHandle` field, setter and getter are the PR's and do not change; the field stays non-final.
3. `TimeoutTimer`: constructor `TimeoutTimer(Timer)`, no gate field. `activated` calls `gate.schedule(timer, TIMEOUT, memory, vr)`; `holdsMatch()` returns `false`; `matched` and `failed` each call `memory.cancelJobHandle(gate.getGateIndex(), vr)` and nothing else.
4. Add `private void onMatched(SequenceMemory, ValueResolver)` with the Plan's body, and call it from the three places that mark a gate matched (`consume`, `activate`, `clearInputBit`). Order inside it: set the matched flag; with no timer, propagate; with a timer, call `matched` and then propagate unless the timer holds matches and the gate has a job pending (`propagationTimer.holdsMatch() && memory.hasJobHandle(gateIndex)`). Add `public boolean hasJobHandle(int gateIndex)` to `SequenceMemory`, beside `cancelJobHandle`: `jobHandles != null && jobHandles[gateIndex] != null`. The second test is not optional and is not folded into `holdsMatch()`: a match is held only while a job is pending to release it (Plan 2.2, invariant 6).
5. `activate()`, in this order: register the adapters; call `propagationTimer.activated(this, memory, vr)` when there is a timer; then, when the gate is not already matched and its function is true, call `onMatched`.
6. `LogicGateTimerAction.execute` gets the current-job check (Plan 2.2, invariant 7) and is otherwise not changed here, apart from the accessor of 2.3; 2.2b gives it the `kind` branch. Add `public JobHandle getJobHandle(int gateIndex)` to `SequenceMemory`, beside `hasJobHandle`: `jobHandles == null ? null : jobHandles[gateIndex]`. In `execute`, in this order: the existing epoch and validity check; then `if (memory.getJobHandle(gate.getGateIndex()) != jobCtx.getJobHandle()) return;`; then the existing `clearJobHandle` line and the rest. The new line is not moved before the first check and not after `clearJobHandle`.
7. Update the constructions of `TimeoutTimer` and `LogicGateTimerJobContext` in `KiePackagesBuilder` and the two test classes (`kind` is `LogicGate.TIMEOUT`).

**Verify:**
- `PhreakSequencerTimeoutTest`, `PatternDSLSequenceWithinTest` (including `pooledSessionReuseWithPendingWithinJobDoesNotFailNextRun`) and both `bug2_*` tests pass.
- Plan 2.2, "Order of a timer action and an insert": `defined_threadSafeSession_timeoutBeforeTheFlushFailsASequenceWhoseEventIsQueued` and `defined_threadSafeSession_timeoutQueuedDuringADeliveryIsStaleOnceTheGateHasMatched` pass before and after; the order of a timer action and an insert is not changed by this chunk or by 2.2b.
- Search: `setLogicGateMatched(` with `true` appears once in `LogicGate`, inside `onMatched`; `scheduleJob(` appears once in `LogicGate`, inside `schedule`.
- New tests, in `PhreakSequencerTimeoutTest`:
  - A timed gate that feeds a parent AND gate with a second, unmatched input: after the timed gate matches, no job is scheduled, and advancing the clock past the deadline leaves the step waiting (the job is cancelled at the match, not at deactivation).
  - Activation order (Plan 2.2, invariant 5): a gate that is true at activation (XNOR with no input matched) with a `TimeoutTimer`: the step advances, `hasJobHandle` is false for the gate, and advancing the clock past the timeout fails nothing. (That `activated` schedules the job and `matched` cancels it within the call is not observable with a `TimeoutTimer`; the test asserts the outcome.)
  - `Sequence.restart` on a step with a timed gate leaves exactly one job scheduled, due one full timeout after the restart (deactivation cancels; activation schedules).
  - Invariant 7, a job cancelled after it fired: the same circuit as the first test (a timed gate feeding a parent AND gate with a second, unmatched input). Before any event, build a `LogicGateTimerAction` on a `LogicGateTimerJobContext` whose handle is the gate's (`ctx.setJobHandle(memory.getJobHandle(gateIndex))`); it stands for an action queued just before the match. Insert the event that matches the timed gate, then run the action: the sequence has not failed, the step is unchanged and the parent still holds the gate's bit. Run once with a non-revertable timed gate and once with a revertable one.
  - A `TimeoutTimer` on a child gate with no match: when the timeout elapses the sequence fails, although the parent's other input has matched.
  - A `TimeoutTimer` on a revertable child gate (two-input XOR) under a parent AND gate with an unmatched filter input: the first event matches the child, and no job is scheduled; the second reverts it and clears the parent's bit; advancing the clock past the timeout fails nothing, and the step still waits (the timer is not re-armed on reversion; Plan 2.2, "A `TimeoutTimer` may be on any gate").
  - A `TimeoutTimer` on a veto gate (a single-filter gate whose output is `VetoSignalProcessor`): an event on it within the timeout restarts the sequence and leaves exactly one job scheduled, due one full timeout after the restart; with no event, the sequence fails when the timeout elapses; when the step's other gate matches first, the step advances and no job is scheduled. The same three cases, with the `TimeoutTimer` moved to the step's main root, give the same three outcomes (Plan 2.2: on a veto root the timer behaves exactly as on the main root).- G3 expected count: `LogicGate.consume` is unchanged when the gate has no timer; with a timer the match branch makes two interface calls (`matched`, `holdsMatch`) where it made one, and `hasJobHandle` is reached only when `holdsMatch()` is true.

### 2.2b — Delay timers and the unified timer action

**Plan:** Phase 2.2
**Gates:** G1, G2, G5, G6, G7
**Depends on:** 2.2a, 2.1b, 1.3
**Files:** `SRC_SP/LogicGate.java`, `TEST/PhreakSequencerSignalProcessorTimerTest.java` (port from ORIG)
**Do:**
1. Add `DelayFromActivatedTimer` and `DelayFromMatchTimer` as in the Plan: `public static final` nested classes of `LogicGate`, each with one `final Timer timer` and the constructor `(Timer)`.
2. `LogicGateTimerAction.execute`, in this order: keep the existing first check (`stepEpoch` and `isValid()`; return when stale); keep the current-job check of 2.2a; keep the `clearJobHandle` line; then the Plan's branches on `jobCtx.getKind()`. `TIMEOUT`: fail the sequence with `memory.getSequence().fail(memory, FailureCause.STEP_TIMEOUT, gate, vr)` when the gate is not matched, and return. `DELAY`: `gate.propagate(memory, vr)` when the gate is matched, otherwise `memory.getSequence().fail(memory, FailureCause.DELAY, gate, vr)`. `DELAY_FROM_MATCH`: `gate.propagate(memory, vr)` when the gate is matched, otherwise nothing. `DelayFromActivatedTimer.activated` schedules with `DELAY` and `DelayFromMatchTimer.matched` with `DELAY_FROM_MATCH`. The cause follows the job's kind, not the timer class (Plan 3.9), and a `DELAY_FROM_MATCH` job never fails a sequence (Plan 2.2, invariant 8). Nothing is added to `resetPrior` (Plan 2.2, "A timed gate reset by its parent").
3. Port `ORIG` `PhreakSequencerSignalProcessorTimerTest`, all four tests (`testTimeoutWithCountFailure` uses the counter of 2.1b). The timer constructors lose their gate argument. G5 step 1 does not apply to `DelayFromActivatedTimer` (Plan 2.2); the Plan's semantics table is the reference.
4. The NOR gates of the new tests are constructed with `statusCanRevert = true` (Plan 1.3): the six-argument `LogicGate` constructor. Without it an event inside the delay does not clear the held match.

**Verify:**
- Ported tests pass.
- New tests, in `PhreakSequencerSignalProcessorTimerTest`:
  - `DelayFromActivatedTimer`: a match before the delay does not advance the step until the delay elapses, and advances it then; no match by the delay fails the sequence.
  - `DelayFromMatchTimer`: nothing is scheduled at activation; a match schedules the job and the step advances one delay after the match.
  - NOR gate with `DelayFromActivatedTimer`: no event within the delay advances the step; an event within the delay fails the sequence when the delay elapses.
  - For each delay timer, a `LogicGateTimerAction` built at scheduling time and run after the step has advanced does nothing (same shape as `bug2_staleStepTimeoutActionDoesNotFailAnAdvancedSequence`).
  - A held match is released once: after the release, no job is scheduled and the step is the next one.
  - A match after the job has fired is not held (Plan 2.2, invariant 6): a revertable two-input XNOR child gate with a `DelayFromActivatedTimer` feeds a parent AND gate whose other input is a filter that has not matched. The child matches at activation and is released into the parent when the delay elapses; one event reverts it and the parent loses the bit; a second event matches it again. The parent holds the bit at once, no job is scheduled, and the step still waits for the parent's other input.
  - Every event in these tests is inserted strictly before or strictly after the delay elapses, never at the same clock value (Plan 2.2, "An event at exactly T").
  - `Sequence.restart` while a match is held, once per delay timer. `DelayFromMatchTimer`: no job is scheduled after the restart. `DelayFromActivatedTimer`: exactly one job is scheduled, due one full delay after the restart. In both, advancing the clock to the old due time leaves the sequence at step 0 and does not release the old match.
  - One job per gate: a revertable two-input XNOR gate with a `DelayFromMatchTimer` matches at activation, reverts on the first event and matches again on the second, all within the delay. One job is scheduled, due one delay after the second match; the step advances then and not before.
  - A `DelayFromMatchTimer` never fails a sequence (Plan 2.2, invariant 8, and the semantics table): the same gate matches at activation and reverts on one event, with no second event. When the delay has passed, the sequence has not failed, the step is unchanged with its adapters registered, and no job is scheduled. A second event then matches the gate again: one job is scheduled, and the step advances one delay after that match.
  - A timed input gate reset by its parent, one test per job kind (Plan 2.2, "A timed gate reset by its parent", and invariant 4). The circuit in all three: a two-input OR gate that is not the step's root (it feeds an AND gate whose other input is a filter that has not matched), with two single-filter input gates, the first of them timed. An event on the second input gate makes the OR gate propagate and reset the first, whose job stays scheduled.
    - `TIMEOUT`: the first input gate has a `TimeoutTimer` and has not matched. The sequence fails when the timeout elapses.
    - `DELAY`: the first input gate has a `DelayFromActivatedTimer` and matched before the reset, so its match was held and is discarded. The sequence fails when the delay elapses.
    - `DELAY_FROM_MATCH`: the first input gate has a `DelayFromMatchTimer` and matched before the reset. When its delay elapses nothing fails, the step is unchanged, and no job is scheduled.
  - Invariant 7, a job replaced after it fired: the same gate matches at activation. Build a `LogicGateTimerAction` on a `LogicGateTimerJobContext` of kind `LogicGate.DELAY_FROM_MATCH` whose handle is the gate's (`ctx.setJobHandle(memory.getJobHandle(gateIndex))`); it stands for the first job's action, queued and not yet run. Insert the event that reverts the gate and the event that matches it again, then run the action: the step has not advanced, and exactly one job is scheduled, due one delay after the second match. Advancing the clock to that time advances the step, and no job is scheduled afterwards.

### 2.4 — Patterns as direct gate inputs

**Plan:** Phase 2.4
**Gates:** G1, G3, G6, G7
**Depends on:** 2.3
**Files:** `SRC_MC/KiePackagesBuilder.java`, `TEST_MC/PatternDSLSequenceCompositeTest.java`
**Do:**
1. In `buildStepGate`, for a composite whose child is a plain pattern, add the pattern's filter index and adapter index to the composite's own `filterIndexes` and `signalAdapterIndexes` and create no leaf gate. The pattern is still built, added to `filters` and bound to its variable as today. A child gate is created only for a nested composite; that is the only other kind of child `buildStepGate` accepts (a nested `within(...)` is rejected at its first line, and absence guards are built by `buildSequenceElement`).
2. Bit positions within the composite: direct filters first, in child order (`LogicGate.activate` gives them bits 1 to `d`), then child gates in child order, wired with `SignalIndex.of(parent, d + k + 1)`. The composite's `nbrOfInputGates` is the number of child gates.
3. A step that is a single pattern keeps its one gate.

**Verify:**
- `PatternDSLSequenceCompositeTest`, `PatternDSLSequenceOneOfStepTest`, `PatternDSLSequenceNoneOrAllStepTest`, `PatternDSLSequenceAbsentStepTest`, `PatternDSLSequenceWithinTest` pass unchanged.
- New tests, in `PatternDSLSequenceCompositeTest`: the sequence built for `and(A, B)` has one gate; the sequence built for `and(oneOf(A, B), C)` has two.
- G3 expected count: per signal into `and(A, B)`, one `LogicGate.consume` instead of two and no `LogicGateOutputSignalProcessor.consume`.
- `bash sequencing-review-bench/run.sh signalThroughput` is not worse than its figure in `baseline.txt` by the rule of G10.

### 2.G — Phase 2 gate

**Plan:** Instructions, Per-Phase Gates
**Gates:** G8, G9, G10, G11
**Depends on:** 2.3, 2.1b, 2.2b, 2.4
**Do:** Run the four phase gates and report each result.
- G8: counters → `PhreakSequencerSignalProcessorCounterTest`; delay timers → `PhreakSequencerSignalProcessorTimerTest`.
- G9 rows of Comparison section 4: 4.1 #6 → chunks 2.1a and 2.1b, `PhreakSequencerSignalProcessorCounterTest`; 4.1 #8 and #9 → chunks 2.2a and 2.2b, `PhreakSequencerSignalProcessorTimerTest`; 4.3 #1 → chunk 2.3, `PhreakSequencerMatchedMaskTest`; 4.4 "One gate per pattern" → chunk 2.4, `PatternDSLSequenceCompositeTest`; 4.5 BUG-6 → chunk 2.2a, its `onMatched` search line.

**Verify:** G10: no benchmark in `baseline.txt` is worse than its baseline by the rule of G10; `ZeroAllocationTest` passes.

**G10 at 2.G (decision of 2026-12-17).** Phase 2 did not pass G10: with the exceptions of 6a.G and the guard of `1b57e5aefe2`, five rows fail (journal 2.G, table 1). They are not excepted. Their cause is measured (2.3's shared mask, 2.1b's loop) and the fix is in chunk 6.8; until 6.8 they are reported, and a later chunk reports such a row as new only if it is worse than the "with guard" column of table 1. `gatePredicate real-4ops` has no row in `baseline.txt` (the PR base cannot build it); from this gate on it is judged against 3.256 ± 0.009 ns/op (JDK 21.0.12, Apple M2, `1b57e5aefe2`) by the rule of G10. Not attributed, and deferred: `SEQUENCING-RETURN-TO.md` item 8.

---

## Phase 3: State Machine Capability Restoration

### 3.1a — Array stack; Sequencer.start pushes the root; stop takes the sequencer memory

**Plan:** Phase 3.1
**Gates:** G1, G6, G7
**Depends on:** 2.G
**Files:** `SRC_SEQ/SequencerMemory.java`, `SRC_CORE/sequencing/SequencerMemoryImpl.java`, `SRC_SEQ/Sequencer.java`, `SRC_CORE/SequenceNode.java`, `TEST/AbstractPhreakSequencerSubsequenceTest.java`, `TEST/TestMemories.java`, `BENCH/src/seqbench/Support.java`
**Do:**
1. `SequencerMemory`: add `void pushSequence(SequenceMemory)`, `SequenceMemory popSequence()`, `SequenceMemory getCurrentSequence()`, `int getStackDepth()`, `void clearStack()` and `SequenceMemory getParentSequence(SequenceMemory child)` (the entry below `child` on the stack; null for the root and for a memory that is not on the stack). This chunk introduces `getParentSequence`; its first caller is a failure handler of a test in 3.9. Remove `setChildSequenceMemory` and `getChildSequenceMemory`; the root is read with `getSequenceMemory(getSequencer().getSequence())`.
2. `SequencerMemoryImpl`: `private final SequenceMemory[] stack`, sized `sequencer.getSequences().length`, and `private int depth`; the six methods with the Plan's bodies (`getParentSequence` scans the stack from the top for `child` and returns the entry below it). The array is allocated in the constructor body, after `this.sequencer` is assigned, and not in a field initialiser, which would run first and read a null `sequencer`. `getCurrentSequence()` returns null at depth 0. Remove the `childSequenceMemory` field.
3. `Sequencer.start(SequencerMemory sm, ValueResolver vr)`, in this order: get or create the root memory, `sm.pushSequence(root)`, `sequence.start(root, vr)`. It is called only at depth 0: after the sequencer memory is created, or after `stop`.
4. `Sequencer.stop` becomes `stop(SequencerMemory sm, ValueResolver vr)`. It reads the root with `sm.getSequenceMemory(sequence)`; when that is not null it runs today's body on it (cancel the deadline, deactivate the current step, set the step to `steps.length`); then it calls `sm.clearStack()` in every case. The two call sites in `SequenceNode` (`doLeftDeletes`, `doLeftUpdates`) pass the sequencer memory and no longer look up the sequence memory.
5. `AbstractPhreakSequencerSubsequenceTest.getCurrentStep`: read the root with `sqncrMemory.getSequenceMemory(sqncrMemory.getSequencer().getSequence())`. `TestMemories`: replace `setChildSequenceMemory(m)` with `pushSequence(m)`.
6. `Support.StubSequencerMemory`: remove `getChildSequenceMemory` and `setChildSequenceMemory`; add the six stack methods as stubs (`pushSequence` and `clearStack` empty, `popSequence`, `getCurrentSequence` and `getParentSequence` return null, `getStackDepth` returns 0). The stubs are correct because no benchmark on `StubSequencerMemory` starts, advances or completes a sequence: every gate of `ReviewBenchmarks` outputs to `CountingSink`, and none calls `Sequence.start`, `next`, `complete`, `abort` or `fail`, or `Sequencer.start` or `stop`. A benchmark that runs a sequence uses a real session (`SessionSupport`, chunk 0.1), never the stub.

**Verify:**
- `bash sequencing-review-bench/run.sh gatePredicate -f 1 -wi 1 -i 1` prints a result table (the benchmark sources still compile).
- Search: no `getChildSequenceMemory` or `setChildSequenceMemory` in the repository; no `ArrayList` in `SequencerMemoryImpl`.
- New tests, in `TestMemories`. Each builds its rule as `testInitialisedMemoryBeforeStart` does, up to `kbase.addPackage(pkg)`, and then calls `createSession()` of the base class, which inserts the driving fact, fires, and sets `sequencerMemory` to the memory the node created and started. None uses the hand-built `LeftTuple` of `testInitialisedMemoryBeforeStart`: step 5 has already pushed the root onto that memory's stack, which has one slot for a one-sequence node, so `Sequencer.start` on it would push a second entry and throw `ArrayIndexOutOfBoundsException`.
  - After `Sequencer.start`: `getStackDepth() == 1`, `getCurrentSequence()` is the root memory and `getParentSequence(root)` is null. The case with a child on the stack is verified by 3.2, the first chunk that pushes one.
  - After `Sequencer.stop`: `getStackDepth() == 0`, `getCurrentSequence()` is null, and the root memory, still returned by `getSequenceMemory`, is at `steps.length`. A second `stop` changes nothing and does not throw.
  - After `session.update` of the driving fact: `getStackDepth() == 1` and the root is at step 0 (stop, then start).
- Suite passes.

### 3.1b — complete, abort, fail

**Plan:** Phase 3.1
**Gates:** G1, G2, G3, G6, G7
**Depends on:** 3.1a
**Files:** `SRC_SEQ/Sequence.java`, `SRC_SEQ/Sequencer.java`, `TEST/PhreakSequencerLifecycleTest.java` (new)
**Do:**
1. `Sequence`: add `static void complete(SequenceMemory m, ValueResolver vr)` (package-private) and `public void abort(SequenceMemory m, ValueResolver vr)` (`SequenceStep`, in another package, calls it from 3.2), with the Plan's bodies.
   - `complete`, in this order: `m.cancelDeadline(vr)`; then, at stack depth above 1, pop and call `next` on the new current sequence; otherwise `sm.match(vr)`. The root is not popped on completion.
   - `abort`, in this order: `m.cancelDeadline(vr)`; then, when `m.getStep() < steps.length`, deactivate that step and `m.setStep(steps.length)`. A second `abort` does nothing but the cancel.
2. `Sequence.fail(m, cause, source, vr)` (the four-argument form of 2.1a) becomes `sm.getSequencer().stop(sm, vr)` on `m.getSequencerMemory()`, and nothing else; `cause` and `source` are still not read. This is its body until 3.8, which depends on this chunk: 3.8 moves the line into `FailStackFailureHandler` and makes `fail` call the current step's `onFail` (Plan 3.9).
   - `SequenceTimerAction.execute`: delete the test of the step around its `fail` call. After the stale check and the line that clears the handle, the call `fail(memory, FailureCause.DEADLINE, null, vr)` is unconditional (Plan 3.1, "A deadline that expires at the end of a pass"). The stale check is not changed. `complete` and `abort` both advance `runEpoch`, so an action that passes that check belongs to a sequence that has not finished; the test of the step would drop a deadline that expires while `onEnd` (3.5) or a loop predicate (3.4) runs, when the step already reads `steps.length`.
3. `Sequencer.stop(sm, vr)` becomes: read the root; when it is not null, `sequence.abort(root, vr)`; then `sm.clearStack()`.
4. `DefaultController.end` calls `Sequence.complete(m, vr)`. `TimeoutController.end` is removed: `complete` cancels the deadline.
5. `Sequence.start` is not changed here (3.3b adds the count, 3.5 the callback). `SequenceNodeMemory.reset()` is not changed: it has no `ValueResolver`, and a reset is already safe (Plan 3.1, "Session reset").
6. Already done by the fix commit, do not redo: `clearData()` in `Sequence.start`, the zero-step constructor check, the private constructor used by `clone()`.

**Verify:**
- `bug3_*`, `bug4_*`, `bug7_emptySequence*` and both `bug8_*` tests pass before and after. `defined_sequenceCompleteAtActivationMatchesOncePerTuple` passes before and after (Plan 3.1, "Completion evaluates the path at once"). `PatternDSLSequenceLifecycleTest`, `PatternDSLSequenceCompleteWithinTest`, the `pooledSessionReuse*` tests pass.
- New tests, in `PhreakSequencerLifecycleTest` (hand-wired, two steps, with a `TimeoutController`), one per invariant of Plan 3.1:
  - Completion: the rule fires once; stack depth is 1; the root is at `steps.length`; no adapter registered; no job scheduled.
  - Failure by the whole-sequence deadline, and failure by a per-step `TimeoutTimer`: stack depth is 0; the root is at `steps.length`; no adapter registered; no job scheduled; a later matching event changes nothing.
  - Deleting the driving fact after completion, and after a failure: no exception; stack depth is 0.
  - `session.update` of the driving fact after a failure: stack depth is 1, the root is at step 0, and one deadline job is scheduled.
  - `abort` called twice on the same memory: the second call changes nothing.
- Search: `SequenceTimerAction.execute` does not read `getStep()`. Its behaviour at `steps.length` is tested by 3.5 (`onEnd`) and 3.4 (the loop predicate), the first chunks with caller code that runs there.
- Search, within `SRC_SEQ`: `match(` is called from `Sequence.complete` only; `cancelDeadline(` is called from `complete`, `abort` and `TimeoutController.start` only; `clearStack(` from `Sequencer.stop` only; `popSequence(` from `Sequence.complete` only.
- G2: `Sequence.complete` runs under `DefaultController.next` (Plan 6.15 list) through `end`; it and `abort` contain no `new`, `->` or `::`.
- G3 expected count: `DefaultController.next` is not changed. `DefaultController.end` makes one static call, to `Sequence.complete`, where it called `match`; report the interface calls `complete` makes on the sequencer memory. They are made once per completion, none per signal.

### 3.3a — Controller interface without defaults; DefaultController as the only step-advance code

**Plan:** Phase 3.3
**Gates:** G1, G2, G3, G6, G7
**Depends on:** 3.1b
**Files:** `SRC_SEQ/Sequence.java`
**Do:**
1. `SequenceController`: four abstract methods, no default bodies.
2. `DefaultController`: `protected` constructor; `start`, `final next`, `end`, `restart` exactly as in the Plan, less what later chunks add: the `onEnd` block of `next` (3.5), and in `restart` the `m.setCount(0)` line (3.3b), the `onStart` block (3.5) and the output-slot line (3.7a).
3. `TimeoutController` keeps extending it.

**Verify:**
- G3 expected count: `Sequence.next` → `controller.next` unchanged.
- Search: no `default` method in `SequenceController`.
- Suite passes.

### 3.3b — LoopController

**Plan:** Phase 3.3
**Gates:** G1, G2, G3, G5, G6, G7
**Depends on:** 3.3a
**Files:** `SRC_SEQ/Sequence.java`, `TEST/PhreakSequencerSequenceLoopTest.java` (port from ORIG), `BENCH/src/seqbench/EndToEndBenchmarks.java`, `BENCH/baseline.txt`
**Do:**
1. `SequenceMemory`: `int count` with `getCount()` and `setCount(int)`; `Sequence.start` sets it to 0 as its first line. The reset is a deviation from the original, which never reset the count (Plan 3.3); no ported assertion depends on it.
2. `public static class LoopController extends DefaultController`, constructor `LoopController(Predicate<SequenceMemory>)`, overriding `end` only, as in the Plan: read `stepEpoch` and `runEpoch`, test the predicate, return if either epoch has changed (Plan 3.1, "A callback that inserts an event, or moves the clock"), then increment, then `clearData(); start(m, vr)` or `Sequence.complete`. The test of the early return needs a looping sequence with a deadline and is a Verify line of chunk 3.4. The order is the original's and is not changed: the predicate sees the number of passes that ended before the one that has just ended, so `m.getCount() < n - 1` makes `n` passes (Plan 3.3, "What `getCount()` returns").
3. `DefaultController.restart`: add `m.setCount(0);` directly before `m.clearData()`. A veto discards every pass of the attempt (Plan 3.3, "Activation, attempt, pass").
4. Port `ORIG` `PhreakSequencerSequenceLoopTest`; its predicate `m.getCount() < 2` and its `getCount()` assertions (1, 2, 3, and 3 after the loop has ended) are kept as they are; the porting conventions of "How to Run a Chunk" apply. `EndToEndBenchmarks`: add `loopOverhead`, a hand-wired one-step sequence under `LoopController(m -> m.getCount() < 99)`, which makes 100 passes, against the same step repeated 100 times in a flat sequence. Both are built with `SessionSupport` (chunk 0.1) and driven through `session.insert`, never through `Support.StubSequencerMemory`. Run it and append its result table to `baseline.txt` under the heading `added by 3.3b`; G10 compares against those figures from the next phase gate (Plan 0.1).

**Verify:**
- Ported tests pass. New tests, in `PhreakSequencerSequenceLoopTest`:
  - A root loop with `m.getCount() < 2` makes three passes and fires the rule once, after the third; with `m.getCount() < 3` it makes four.
  - `getCount()` by position: a predicate that records the count it is given sees 0, 1 and 2 over three passes; `getCount()` read from the memory during pass *k* is *k* - 1, and after the loop has ended it is 3.
  - A veto during pass two of a three-pass loop (a veto gate hand-wired on a step, as in `VetoSignalProcessorTest`): after the vetoing event `getCount()` is 0 and the sequence is at step 0; the rule fires after three further passes and not after two.
  - A looping sequence whose step carries a `DelayFromMatchTimer` releases each pass at its own delay (2.2b).
- G2: `LoopController.end` runs under `DefaultController.next` (Plan 6.15 list) and contains no `new`, `->` or `::`; the predicate is a final field.
- Search: `LoopController` does not call `restart(` and does not read the stack depth; `setCount(` is called from `Sequence.start`, `LoopController.end` and `DefaultController.restart` only.
- G3 expected count: `DefaultController.next` is not changed. `LoopController.end` makes one interface call, `predicate.test`, once per pass. A new method has no count before the chunk: report its call sites.

### 3.5 — onStart and onEnd

**Plan:** Phase 3.5
**Gates:** G1, G2, G3, G6, G7
**Depends on:** 3.3b
**Files:** `SRC_SEQ/Sequence.java`, `TEST/PhreakSequencerCallbacksTest.java` (new)
**Do:**
1. `Sequence`: `private final Consumer<SequenceMemory> onStart, onEnd`. Add `public Sequence(int sequenceIndex, Consumer<SequenceMemory> onStart, Consumer<SequenceMemory> onEnd, StepFactory... stepFactories)`; the existing public constructor delegates to it with two nulls. The private constructor used by `clone()` takes both as well, and `clone()` passes its own. No setters.
2. Call `onStart` in `Sequence.start()` after `clearData()` and before `controller.start`; call `onEnd` in `DefaultController.next()` immediately before `end(m, vr)`. Each call is guarded by a null test and is written as the block of the Plan's sketches (3.1 for `start`, 3.3 for `next`): read `stepEpoch` and `runEpoch` into two locals, call the callback, and return when either differs afterwards (Plan 3.1, "A callback that inserts an event, or moves the clock").
3. `onStart` runs once per attempt (Plan 3.3, "Activation, attempt, pass"; Plan 3.5): add the same block for `s.onStart` to `DefaultController.restart`, after `m.clearData()` and directly before `start(m, vr)`. 3.7a puts its output-slot line between `clearData()` and this line, so that `onStart` runs after the output is cleared. `LoopController.end` does not call it.

**Verify:**
- New test, in `PhreakSequencerCallbacksTest`: a looping root sequence (`m.getCount() < 2`) with both callbacks, three passes: `onStart` once, `onEnd` three times, each seeing that pass's data and a `getCount()` of 0, 1 and 2 in turn (Plan 3.3). A veto restart during pass two calls `onStart` a second time, with a `getCount()` of 0 and every slot of the sequence null, and does not call `onEnd`; over the three passes that follow, `onEnd` is called three more times and `onStart` not again. The same on a looping child sequence is verified by 3.2.
- Search, within `SRC_SEQ`: `onStart.accept(` appears twice, in `Sequence.start` and in `DefaultController.restart`. No original test covers the callbacks, so G5 is not run.
- New test, in `PhreakSequencerCallbacksTest` (Plan 3.1, "A callback that throws"): a two-step root sequence under a `TimeoutController` whose `onEnd` throws a `RuntimeException`. The test catches whatever the completing `session.insert` throws; then it deletes the driving fact and asserts stack depth 0, no adapter registered and no job scheduled.
- New tests, in `PhreakSequencerCallbacksTest` (Plan 3.1, "A callback that inserts an event, or moves the clock"), each with `createSession()` of the test base, which is not thread-safe and uses the pseudo clock, and a two-step root sequence under a `TimeoutController`:
  - `onEnd` advances the clock past the deadline (Plan 3.1, "A deadline that expires at the end of a pass": the root is at `steps.length` while `onEnd` runs, and the deadline fails it there because chunk 3.1b removed the test of the step from `SequenceTimerAction.execute`): the completing `session.insert` returns; stack depth is 0, the root is at `steps.length`, no adapter registered, no job scheduled, and `fireAllRules()` fires nothing.
  - `onStart` advances the clock past the deadline when it is called by a veto restart (a veto gate hand-wired on step 0, as in `VetoSignalProcessorTest`; the callback does nothing on its first call): after the vetoing event the same five assertions hold.
  - `onEnd` inserts an event that a second left tuple, waiting on step 0, accepts: the second tuple is on step 1, and the first completed and fires the rule once.
- Search, within `SRC_SEQ`: each `onStart.accept(` and `onEnd.accept(` is followed by a comparison of `getStepEpoch()` and of `getRunEpoch()` with the two locals read before it.
- `SequenceCloneTest` passes.
- G3 expected count: `DefaultController.next` gains one interface call site, `onEnd.accept`, behind the null test and reached only at the end of a pass; `Sequence.next` → `controller.next` is unchanged.

### 3.4 — TimeoutController.arm and CompositeController

**Plan:** Phase 3.4
**Gates:** G1, G2, G3, G5, G6, G7
**Depends on:** 3.3b
**Files:** `SRC_SEQ/Sequence.java`, `TEST/PhreakSequencerCompositeControllerTest.java` (new)
**Do:**
1. `TimeoutController`: add `void arm(SequenceMemory m, ValueResolver vr)` (package-private): `m.cancelDeadline(vr)`, then the scheduling lines of today's `start` (the job context captures `runEpoch` after the cancel). `start` becomes `arm(m, vr); super.start(m, vr)`. No `end` override.
2. `public static class CompositeController implements SequenceController`, constructor `CompositeController(DefaultController primary, TimeoutController[] modifiers)`, as in the Plan: `start` and `restart` arm every modifier and then call the primary; `next` and `end` call the primary. The constructor throws `IllegalArgumentException` unless `modifiers.length == 1` and `primary` is not an instance of `TimeoutController`: a sequence memory has one whole-sequence job handle, and a second `arm` would cancel the first deadline. The parameter stays an array.
3. Nothing is ported. `ORIG` `PhreakSequencerSequenceTimerTest` has two tests, `testSequenceTimeout` and `testSequenceComplete`; `PhreakSequencerTimeoutTest.globalDeadlineExpiresSequenceFails` and `sequenceCompletesBeforeGlobalDeadlineTerminates` cover them. G5 for this chunk: step 1 does not apply (Instructions G5 names `CompositeController`); in place of the list of step 2, report that mapping, original test to PR test, and that both PR tests pass in the G1 output; for step 3, report that nothing of the PR is removed except `TimeoutController.end`, which chunk 3.1b already removed. `ORIG` `PhreakSequencerSubsequenceTimerTest` is ported by 3.9, when sub-sequences exist.

4. Test wiring, for every test of this chunk: a hand-wired root sequence of two single-filter steps in `PhreakSequencerCompositeControllerTest`, which extends `AbstractPhreakSequencerSubsequenceTest`; the controller is installed with the PR's setter, `seq0.setController(new CompositeController(new LoopController(predicate), new TimeoutController[]{new TimeoutController(new DurationTimer(millis))}))`, before `rule.addSequence(seq0)` (chunk 7.9 moves the tests to the builder); the session is `createSession()` of the base class, which is not thread-safe and uses the pseudo clock, read with `(SessionPseudoClock) session.getSessionClock()`, as `PhreakSequencerTimeoutTest` does. A veto is a third, veto gate hand-wired on step 0, as in `VetoSignalProcessorTest`.

**Verify:**
- G2: `CompositeController.next` and `end` run on the path of `Sequence.next` (Plan 6.15 list) and contain no `new`, `->` or `::`; the modifier loop is indexed and is in `start` and `restart` only.
- G3 expected count: `Sequence.next` → `CompositeController.next` → `primary.next` (final, direct). One extra call for sequences with a composite, none otherwise, while a rule base uses at most two controller classes; with more, `controller.next` in `Sequence.next` is megamorphic for every sequence (Plan 6.10, "Controllers").
- New tests, in `PhreakSequencerCompositeControllerTest`, Composite(Loop, Timeout): three passes inside the deadline fire once and leave no job scheduled; the deadline is not re-armed by a loop pass (one job, with the original due time, during pass two); the deadline expiring during pass two fails the sequence and leaves no adapter registered; a veto during pass one re-arms (one job, due one full deadline after the veto). The loop predicate of these tests is `m.getCount() < 2` (three passes).
- New test, same class: a veto during pass two. After the vetoing event `getCount()` is 0, the sequence is at step 0, and one job is scheduled, due one full deadline after the veto; three further passes inside that deadline fire the rule once.
- New test, same class (Plan 3.1, "A callback that inserts an event, or moves the clock"; Plan 3.3, "A predicate that stops the sequence"), with a session that is not thread-safe: the loop predicate advances the pseudo clock past the deadline when it is called at the end of pass one. The root is at `steps.length` while the predicate runs, and the deadline fails it there because chunk 3.1b removed the test of the step from `SequenceTimerAction.execute` (Plan 3.1, "A deadline that expires at the end of a pass"). After the event that ends pass one: stack depth is 0, the root is at `steps.length`, `getCount()` is 0 (the count was not incremented), no adapter registered, no job scheduled, and the rule does not fire.
- New test, same class: `new CompositeController(primary, modifiers)` throws `IllegalArgumentException` for an empty `modifiers` array, for an array of two `TimeoutController`s, and for a `TimeoutController` as `primary` with one modifier.
- `PhreakSequencerTimeoutTest` and `PatternDSLSequenceCompleteWithinTest` pass.
- Search, within `SRC_SEQ`: `cancelDeadline(` is called from `complete`, `abort` and `TimeoutController.arm` only.

### 3.8 — Step interface, StepFactory skeleton and the step failure handler

**Plan:** Phase 3.8, Phase 3.9
**Gates:** G1, G6, G7
**Depends on:** 3.1b
**Files:** `SRC_STEPS/Step.java`, `SRC_STEPS/AbstractStep.java`, `SRC_STEPS/LogicCircuitStep.java`, `SRC_SEQ/Sequence.java`
**Do:**
1. `Step`: add the nested `enum StepFactoryType { LOGIC_CIRCUIT }`. `StepFactory` gets five `private final` fields, `StepFactoryType type`, `LogicCircuit circuit`, `Sequence sequence`, `Consumer<SequenceMemory> action`, `StepFailureHandler failureHandler`, set by one constructor that takes all five; `setCircuit` is removed. `Step.of(LogicCircuit)` passes `(LOGIC_CIRCUIT, circuit, null, null, FailStackFailureHandler.getInstance())`. 3.2, 3.6 and 3.7b each add one enum constant, one factory method and one `case`.
2. `StepFactory.createStep()` takes no argument and is a `switch (type)` with the `LOGIC_CIRCUIT` case, which returns `new LogicCircuitStep(circuit, failureHandler)`, and `default: throw new IllegalArgumentException("Unsupported step type: " + type)`. The `Sequence` constructor calls `stepFactories[i].createStep()`.
3. `StepFactory`: add `public StepFactory onFail(StepFailureHandler handler)`, which returns a new factory with the same other four fields and that handler, and throws `IllegalArgumentException` for null. The factory it is called on is not changed.
4. `AbstractStep`: remove the `sequence` field and the constructor parameter that sets it; nothing reads the field. Add the nested `public interface StepFailureHandler { void onFail(Step step, FailureCause cause, SignalProcessor source, SequenceMemory memory, ValueResolver vr); }` (`cause` is the `Sequence.FailureCause` of 2.1a; `source` is the gate or counter that failed, null for `DEADLINE`) and the nested `public static final class FailStackFailureHandler implements StepFailureHandler`, a stateless singleton with `getInstance()`, whose `onFail` is the line `Sequence.fail` has after 3.1b: `sm.getSequencer().stop(sm, vr)` on `memory.getSequencerMemory()`, for every cause. Add `protected final StepFailureHandler failureHandler`, set by the constructor `AbstractStep(StepFailureHandler)`, and `public void onFail(FailureCause cause, SignalProcessor source, SequenceMemory memory, ValueResolver vr)`, which calls `failureHandler.onFail(this, cause, source, memory, vr)`.
5. `Step`: add `void onFail(FailureCause cause, SignalProcessor source, SequenceMemory memory, ValueResolver vr)`. `LogicCircuitStep`'s constructor becomes `LogicCircuitStep(LogicCircuit, StepFailureHandler)`.
6. `Sequence.fail(m, cause, source, vr)` becomes the Plan 3.9 sketch: read the step; when it is `steps.length`, use `steps.length - 1`; call `steps[step].onFail(cause, source, m, vr)`. It no longer calls `stop` itself, it passes on the cause and the source its caller gave, and it has no early return: at `steps.length` the sequence is at the end of a pass, with its deadline expiring inside `onEnd` or a loop predicate, and the handler of the last step decides (Plan 3.9, "At the end of a pass the handler is the last step's").
7. `Step.getParentSequence()` is not added (Plan 3.8).

**Verify:**
- Suite passes, including `PhreakSequencerLifecycleTest` (3.1b), whose failure tests now run through the default handler. `Step.of(LogicCircuit)` unchanged for callers.
- Search: no `sequence` field in `SRC_STEPS/AbstractStep.java`; no `setCircuit` in the repository; no `stop(` and no `return` in `Sequence.fail`.
- The tests of the handler are in 3.9, which has the four failure sites and a sub-sequence to run them in.
- G2 and G3 are not run: failure-path code only, and no method on the Plan 6.15 list changes.

### 4.5 — Owned slots and per-sequence clearing

**Plan:** Phase 4.5
**Gates:** G1, G2, G3, G6, G7
**Depends on:** 3.1b
**Files:** `SRC_SEQ/Sequence.java`, `SRC_SP/LogicGate.java`
**Do:**
1. Restore `LogicGate.getFilterIndexes()`.
2. `Sequence`: `private int[] ownedSlots` with `getOwnedSlots()`, computed at the end of `populateLogicGates()` from its gates' filter indexes (child sequences and output slots are added by 3.2 and 3.7a). A filter index may appear more than once. `clone()` copies the array reference, as it copies `gates`.
3. `SequenceMemory.clearData()` becomes a loop over the sequence's `ownedSlots` that calls `data.set(slot, null)`; it no longer calls `clearSlots()`.

**Verify:**
- Suite passes: for a single sequence the owned slots are all its slots.
- `PatternDSLSequenceConsequenceTest`, `SequenceCloneTest` and `bug4_leftTupleUpdateClearsMatchedFacts` pass.
- New test, in `SequenceCloneTest`: a clone has the same `getOwnedSlots()` as its original.
- G3 expected count: no method on the Plan 6.15 list changes. `clearData` makes one `data.set` call per owned slot where it made one `clearSlots` call, once per start, loop pass or restart and never per signal.

### 3.2 — SequenceStep

**Plan:** Phase 3.2, Phase 4.4, Phase 4.5
**Gates:** G1, G2, G3, G5, G6, G7
**Depends on:** 3.8, 4.5, 3.3b, 3.5
**Files:** `SRC_STEPS/SequenceStep.java` (new), `SRC_STEPS/Step.java`, `SRC_SEQ/Sequencer.java`, `SRC_SEQ/Sequence.java`, `TEST/PhreakSequencerSubsequenceTest.java` and `TEST/PhreakSequencerSubsequenceLoopTest.java` (port from ORIG), `TEST/AbstractPhreakSequencerSubsequenceTest.java`, `TEST/ZeroAllocationTest.java`, `BENCH/src/seqbench/EndToEndBenchmarks.java`, `BENCH/baseline.txt`
**Do:**
1. `public class SequenceStep extends AbstractStep`, constructor `SequenceStep(Sequence childSequence, StepFailureHandler failureHandler)` (the handler goes to `AbstractStep`, 3.8), with `activate`, `deactivate` and `getChildSequence()` as in the Plan.
   - `activate`, in this order: get or create the child's memory with the shared slot list (`sm.getData()`), `sm.pushSequence(child)`, `childSequence.start(child, vr)`.
   - `deactivate`: when `sm.getCurrentSequence() != parent`, `childSequence.abort(childMemory, vr)` and then `sm.popSequence()`; otherwise nothing. The child is aborted before it is popped, so a grandchild is aborted and popped first.
2. `Step`: enum constant `SEQUENCE`, `Step.of(Sequence)` passing `(SEQUENCE, null, sequence, null, FailStackFailureHandler.getInstance())`, and the `case` that returns `new SequenceStep(sequence, failureHandler)`.
3. `Sequencer.populateSequences`: the recursive walk of Plan 4.4. Each sequence of a node has a distinct `sequenceIndex` in `0..n-1`; the root is 0. The `Sequencer` constructor checks it, and rejects a `Sequence` met twice (Plan 4.4, "The sequences are checked when they are collected"; added after the chunk, `db0126b928c`).
4. `Sequence.populateLogicGates()`: add each child sequence's `ownedSlots` to the parent's. `gates` is unchanged: it holds the sequence's own gates only.
5. `AbstractPhreakSequencerSubsequenceTest`: add `public int getCurrentSequenceStep(SequencerMemory sm)`, which returns -1 when `sm.getStackDepth() == 0` or the current sequence is at `steps.length`, and otherwise `sm.getCurrentSequence().getStep()`. The existing `getCurrentStep` (the root's step, 3.1a) is not changed. Add the fields `Sequence seq1; Sequence seq2;` beside `seq0`: the original's base class had them, and the ports of this chunk, 3.7b and 3.9 assign them.
6. Port the two `ORIG` test classes with the translation table of Plan 3.2 ("Porting the original's sub-sequence tests"), and no other translation: `sequencerMemory.getCurrentStep()` becomes `getCurrentSequenceStep(sequencerMemory)`; `stack.size()` becomes `getStackDepth()`; `stack.get(1)` at depth 2 becomes `getCurrentSequence()` with `getStackDepth() == 2`; `stack.get(0)` becomes the bottom of the stack, reached through `getParentSequence`, with the depth asserted (corrected after the chunk: the first version of the table looked the root up by its sequence, which cannot fail); `stack.isEmpty()` after the root completed becomes `getStackDepth() == 1` with the root at `steps.length`. The loop predicates (`m.getCount() < 2`) and the `getCount()` assertions are kept. G5: the changed assertions are the `stack.isEmpty()` ones, authorised by Plan 3.1 invariant 2. Extend `ZeroAllocationTest` with a sub-sequence inside a loop. `EndToEndBenchmarks`: add `subSequenceOverhead`, the steps of `signalThroughput` hand-wired flat, as one child sequence, and as a child inside a child (`@Param({"0", "1", "2"})` levels). All three are built with `SessionSupport` (chunk 0.1) and driven through `session.insert`, never through `Support.StubSequencerMemory`, whose `getOrCreateSequenceMemory` returns null and whose stack is empty. Run it and append its result table to `baseline.txt` under the heading `added by 3.2`; G10 compares against those figures from the next phase gate (Plan 0.1). The porting conventions of "How to Run a Chunk" apply to the two ports; the changed assertions are line 106 of the original's `PhreakSequencerSubsequenceTest` and line 145 of the original's `PhreakSequencerSubsequenceLoopTest`.

**Verify:**
- Search: `SequenceStep.activate` contains no `new`; `popSequence(` is called from `Sequence.complete` and `SequenceStep.deactivate` only.
- Ported tests pass.
- New tests, in `PhreakSequencerSubsequenceTest`, one per invariant of Plan 3.2:
  - One level and two levels of nesting complete and fire the rule once; the stack depth is 2 (or 3) while the innermost child waits and 1 after completion.
  - Normal completion of a child pops it once: after the child's last event the parent is the current sequence and is on its next step.
  - Delete the driving fact while a child is active, then insert an event the child was waiting for: nothing fires, stack depth is 0, no adapter registered, no job scheduled. The same with a grandchild active.
  - Update the driving fact while a child is active: a fresh root is at depth 1, the child's memory is reused when it is entered again, and its slots are cleared (Plan 3.2 invariant 2; added after the chunk).
  - The four rejections of Plan 4.4's check: two sequences with one index, an index of n, a root not at 0, one child at two steps.
  - `Sequence.fail(childMemory, FailureCause.DEADLINE, null, session)` while the child is active: stack depth is 0 and every sequence memory is at `steps.length`.
  - `getParentSequence` (Plan 3.1): while a grandchild waits, `getParentSequence(grandchildMemory)` is the child's memory, `getParentSequence(childMemory)` is the root's and `getParentSequence(rootMemory)` is null; after the grandchild completes, `getParentSequence(grandchildMemory)` is null.
  - `Sequence.restart` on the parent while the child is active: the child is aborted and popped (depth 1 before the parent reaches the child step again), and the child activates again without `activateSignalAdapter` throwing.
  - A child loop pass clears the child's slots and leaves a parent slot written before the child started.
  - A looping child (`m.getCount() < 2`) with `onStart` and `onEnd` (3.5), three passes: `onStart` once per attempt of the child (once here, where there is no veto, and once more for each activation of the child by a looping parent), `onEnd` three times, and the parent advances once.
  - `onStart` in `Sequence.start` stops the sequence (Plan 3.1, "A callback that inserts an event, or moves the clock"), with a session that is not thread-safe: a parent under a `TimeoutController` whose second step is a child with an `onStart` that advances the pseudo clock past the parent's deadline. After the event that completes the parent's first step: stack depth is 0, both memories are at `steps.length`, no adapter registered, no job scheduled, and the rule does not fire.
- `ZeroAllocationTest` passes: a second and later activation of a child allocates nothing.
- G3 expected count: `DefaultController.next` is not changed; its `activate` and `deactivate` call sites now also see `SequenceStep` as a receiver, which chunk 6.10 records. Report the call sites of `SequenceStep.activate` and `deactivate`: each is made once per step transition and none per signal. A new method has no count before the chunk: report its call sites.

### 3.6 — ActionStep

**Plan:** Phase 3.6
**Gates:** G1, G2, G3, G5, G6, G7
**Depends on:** 3.8
**Files:** `SRC_STEPS/ActionStep.java` (new), `SRC_STEPS/Step.java`, `TEST/PhreakSequencerActionTest.java` (port from ORIG)
**Do:**
1. `public class ActionStep extends AbstractStep`, constructor `ActionStep(Consumer<SequenceMemory> action, StepFailureHandler failureHandler)`, as in the Plan: `activate` reads `stepEpoch` and `runEpoch`, runs the action, returns if either epoch has changed (Plan 3.1, "A callback that inserts an event, or moves the clock"), and otherwise calls `memory.getSequence().next(memory, vr)`; `deactivate` is empty.
2. `Step`: enum constant `ACTION`, `Step.of(Consumer<SequenceMemory>)` passing `(ACTION, null, null, action, FailStackFailureHandler.getInstance())`, and the `case` that returns `new ActionStep(action, failureHandler)`.
3. Port `ORIG` `PhreakSequencerActionTest`. Its actions read the head of the original's event stream; the port reads the slot of the step before the action (`m.getSequencerMemory().getData().getOrNull(filterIndex)`). The porting conventions of "How to Run a Chunk" apply: lines 84 and 85 of the original's `PhreakSequencerActionTest` (`getEvents()`, `events.size()` is 0) become `assertThat(sequencerMemory.getData().size()).isEqualTo(0)`; the second circuit is gate 1, adapter 1; the unused `to(...)` helper is not ported.

**Verify:**
- G2: `ActionStep.activate` runs under `DefaultController.next` (Plan 6.15 list) and contains no `new`, `->` or `::`; the action is a final field.
- Ported tests pass. New test, in `PhreakSequencerActionTest`: an action as the first, a middle and the last step of a sequence each run once.
- New tests, in `PhreakSequencerActionTest` (Plan 3.1, "A callback that inserts an event, or moves the clock"; Plan 1.6, item 4), with a session that is not thread-safe and a three-step root sequence (pattern, action, pattern) under a `TimeoutController`: an action that advances the pseudo clock past the deadline leaves stack depth 0, the root at `steps.length`, no adapter registered and no job scheduled, and the rule does not fire; an action that inserts an event which a second left tuple, waiting on step 0, accepts leaves the second tuple with its own action run once and waiting on step 2, and the first tuple waiting on step 2.
- G3 expected count: `DefaultController.next` is not changed; its `activate` and `deactivate` call sites now also see `ActionStep` as a receiver (chunk 6.10 records it). `ActionStep.activate` has 7 call sites by G3's rule (the four epoch reads and `getSequence` are non-final methods of the non-final `SequenceMemory`; `action.accept`; `Sequence.next`), run once per activation of the step, not per signal. A new method has no count before the chunk: report its call sites.
- G7: `Step.java` gains an enum constant, a factory method and a `case`; no line of the G7 list is removed.

### 3.7a — Event history and output slot

**Plan:** Phase 3.7
**Gates:** G1, G2, G3, G6, G7
**Depends on:** 3.5, 4.5, 3.2
**Files:** `SRC_SEQ/Sequence.java`, `SRC_SEQ/Sequencer.java`, `SRC/SignalAdapter.java`, `SRC_SP/SignalProcessor.java`, `SRC_SP/LogicGate.java`, `SRC_SP/ConditionalSignalCounter.java`, `SRC_SP/LogicCircuit.java`, `SRC_CORE/sequencing/SequencerMemoryImpl.java`, `TEST/PhreakSequencerEventHistoryTest.java` (new), `TEST/ZeroAllocationTest.java`, `BENCH/src/seqbench/Support.java`
**Do:**
1. `Sequence`: `private final boolean recordsEvents` and `private final int outputSlot`, with `isRecordsEvents()` and `getOutputSlot()`. Add `public Sequence(int sequenceIndex, Consumer<SequenceMemory> onStart, Consumer<SequenceMemory> onEnd, boolean recordsEvents, int outputSlot, StepFactory... stepFactories)`; the two shorter public constructors delegate to it with `false` and `-1`. The private constructor used by `clone()` takes both as well. `outputSlot` is `-1` or an index in the node-wide slot numbering that no filter uses.
2. `SequenceMemory`: `private Object[] history` (null until the first recorded event) and `private int historySize`, with `getHistory()` and `getHistorySize()`. `public void record(Object)`: allocate `new Object[8]` on first use, double when full, append; the array is never shrunk. `public void clearHistory()`: `if (historySize != 0) { ... }` around a loop that nulls `history[0 .. historySize)` and then sets `historySize = 0`; the test comes first because `history` is null on a sequence that has recorded nothing, and the array is kept. `clearData()` calls `clearHistory()` after the owned slots.
3. `SequenceMemory`: `public Object getOutput()` (`data.getOrNull(outputSlot)`) and `public void setOutput(Object)` (`data.put(outputSlot, o)`; `put`, not `set`, so that `getOrNull` sees the slot). Both throw `IllegalStateException` when the sequence's `outputSlot` is `-1`.
4. `SignalAdapter`: `private final boolean records`, set in the constructor to `memory.getSequence().isRecordsEvents() && !output.isVetoInput()` (no new constructor argument). `receive()` calls `memory.record(handle)` when it is set, between `setData` and `output.consume`.
   - Inputs of a veto tree are not recorded (Plan 3.7, "Inputs of a veto tree are not recorded"). `SignalProcessor`: add `public boolean isVetoInput() { return false; }`. `LogicGate`: add `private boolean vetoInput`, the override `isVetoInput()` that returns it, and the package-private `void assignVetoInput(boolean)`. `ConditionalSignalCounter`: override `isVetoInput()` to return `output.isVetoInput()`.
   - `LogicCircuit`'s constructor assigns the flag, after the gates are known: first it marks every gate whose `getOutput()` is `VetoSignalProcessor.get()`, or is a `ConditionalSignalCounter` whose `getOutput()` is, and every gate reachable from a marked gate through `inputGates` (read with `LogicGate`'s public `getInputGates()`, added here where not present); then it clears the mark on every gate reachable through `inputGates` from a gate whose output is neither the veto processor, nor a `LogicGateOutputSignalProcessor`, nor a counter in front of either (a root of the main tree), that gate included. A gate that feeds both kinds of tree therefore records. `reversionOutput` is not read: a `oneOf` gate is not a veto input.
   - `isVetoInput()` is called from `SignalAdapter`'s constructor only; `receive()` has the one branch on `records` and nothing else new.
5. `Sequence.populateLogicGates()`: a parent's `ownedSlots` also include the `outputSlot` of each child sequence that has one. A sequence's own `outputSlot` is not in its own `ownedSlots`.
6. `SequencerMemoryImpl`: size the slot list as the largest of 4, the root's filter count and `1 +` the largest `outputSlot` among `sequencer.getSequences()`. `CircularArrayList` indexes with a mask, so a slot at or beyond its capacity would silently alias another.
7. `Support.memory(...)` passes a real, non-recording `Sequence` (one step over a one-gate circuit) in place of `null`: `SignalAdapter`'s constructor now reads `memory.getSequence()`.
8. `Sequence.complete` and `Sequence.abort`: add `m.clearHistory()` as the second line of each, directly after `m.cancelDeadline(vr)`; in `abort` it is outside the test on the step. Nothing else in either method changes (3.1b).
9. `Sequencer`'s constructor throws `IllegalArgumentException` when the root's `getOutputSlot() >= 0`, before `populateSequences`. A root may record.
10. `DefaultController.restart`: add `if (s.outputSlot >= 0) m.setOutput(null);` directly after `m.clearData()` and before the `onStart` line of 3.5, so that `onStart` runs with the output cleared. A veto discards every pass of the attempt, and the slot holds their result (Plan 3.3, Plan 3.7 invariant 3). `LoopController.end` does not clear the slot.
11. No field or class added here is `Serializable` or `Externalizable`: the history, the output value and the count are not marshalled (Plan 3.10).

**Verify:**
- `bash sequencing-review-bench/run.sh leafGates -f 1 -wi 1 -i 1` prints a result table (the adapters of the micro-benchmarks are still constructed).
- G3 expected count: unchanged; one branch on a final field added to `receive()`. `isVetoInput()` is not on the signal path. Search: `isVetoInput(` is called from `SignalAdapter`'s constructor and from `ConditionalSignalCounter.isVetoInput` only; `assignVetoInput(` from `LogicCircuit`'s constructor only.
- New tests, in `PhreakSequencerEventHistoryTest`, one per invariant of Plan 3.7. A test reads a history inside the sequence's `onEnd`, with a callback that copies `getHistory()[0 .. getHistorySize())` to a list, and asserts on the copy: after `onEnd` returns the pass is over and the history is cleared.
  - A non-recording sequence: `getHistory()` is null after events.
  - A recording sequence whose one filter matches three times in a pass (an `atLeast(3)` input counter): at `onEnd` the history holds the three handles in arrival order, and the slot holds the last.
  - A recording sequence whose step is an AND gate over two filters that accept the same type: one event completes the step, and at `onEnd` the history holds that handle twice.
  - A recording looping sequence: at each `onEnd` the history holds that pass's events only.
  - A recording child under a non-recording parent: the parent's events are not in the child's history, and the parent's `getHistory()` stays null. A non-recording child under a recording parent: at the parent's `onEnd` its history holds the events of its own steps and none of the child's.
  - A recording, looping child with an output slot and a veto gate on its step: pass one writes the output; in pass two one event arrives and then the vetoing event. After the veto the child's `getHistorySize()` is 0, `getOutput()` is null and `getCount()` is 0 (the veto discards the whole attempt, Plan 3.3); the parent's step is unchanged and the stack depth is 2.
  - The same child with an `onStart` that calls `setOutput(new ArrayList<>())` and an `onEnd` that adds the pass's events to that list: after the veto in pass two `getOutput()` is a new, empty list (`onStart` ran again, after the output was cleared), and at the next `onEnd` the list holds that pass's events and none of pass one's (Plan 3.7, "State kept outside the output slot").
  - Veto inputs are not recorded (Plan 3.7 invariant 2): a recording sequence whose step has a veto gate over filter X with an `atLeast(3)` input counter, and a positive gate over filter A. Two X events and then one A event: at `onEnd` the history holds the A event only, and the sequence was not restarted. A third X event in another run restarts it, as before.
  - Fan-out and the veto flag: a gate that is an input of a veto tree's root and of the main root (one `LogicGateOutputSignalProcessor` with two targets) has `isVetoInput()` false, and its events are in the history; the gate that feeds the veto root only has `isVetoInput()` true.
  - After a recording child completes, and after `Sequence.fail` on its memory part-way through a pass, `getHistorySize()` is 0 and `getHistory()[0]` is null.
  - `new Sequencer(root)` over a root with `outputSlot` 0 throws `IllegalArgumentException`; over a recording root with `outputSlot` -1 it does not.
  - A child with an output slot under a looping child controller: a value written with `setOutput` in pass one is read with `getOutput` in pass two; `Sequence.restart` on the parent clears it.
  - A node with four filters and a child `outputSlot` of 4: `setOutput` leaves slot 0 unchanged.
- `ZeroAllocationTest`: a non-recording sequence allocates nothing; a recording sequence allocates nothing after warm-up to its longest pass.
- `bash sequencing-review-bench/run.sh signalThroughput` is not worse than its figure in `baseline.txt` by the rule of G10.

### 3.7b — AggregatorStep and the ported test

**Plan:** Phase 3.7
**Gates:** G1, G5, G6, G7
**Depends on:** 3.7a, 3.2
**Files:** `SRC_STEPS/AggregatorStep.java` (new), `SRC_STEPS/Step.java`, `TEST/PhreakSequencerAggregatorTest.java` (port from ORIG)
**Do:**
1. `public class AggregatorStep extends SequenceStep`, constructor `AggregatorStep(Sequence childSequence, StepFailureHandler failureHandler)`. It adds no state and overrides nothing. The constructor throws `IllegalArgumentException` unless `childSequence.isRecordsEvents()` and `childSequence.getOutputSlot() >= 0`.
2. The aggregation callback is the child sequence's `onEnd` constructor argument (3.5). It reads `getHistory()[0 .. getHistorySize())` and reads and writes the result with `getOutput()` and `setOutput(Object)` (3.7a); the history is empty once the callback's pass is over, so the callback copies what it keeps. The original's `Step.of(Sequence, Consumer<SequenceMemory>)` is not restored: `onEnd` is final on the child and cannot be installed by a factory.
3. `Step`: enum constant `AGGREGATOR`, `static StepFactory aggregate(Sequence child)` passing `(AGGREGATOR, null, child, null, FailStackFailureHandler.getInstance())`, and the `case` that returns `new AggregatorStep(sequence, failureHandler)`.
4. Port `ORIG` `PhreakSequencerAggregatorTest`. The original uses filter 0 for every circuit and one event stream; with one slot per filter the port uses three filters, `{bpattern, cpattern, dpattern}`: the parent's first step on filter 0 (`BEvent`), both steps of the child on filter 1 (`CEvent`), the parent's last step on filter 2 (`DEvent`), and `outputSlot = 3`. The child is built with `recordsEvents = true`, `outputSlot = 3`, the aggregation callback as `onEnd`, and `LoopController(m -> m.getCount() < 2)`. `Step.of(seq1, aggregator)` becomes `Step.aggregate(seq1)`. Gate and adapter indexes are numbered per sequence, with none repeated (the original used gate 0, filter 0 and adapter 0 for every gate; here an adapter stays bound to the filter it was created with, so reusing adapter 0 for the parent's last step would write the `DEvent` into slot 0). Parent: first step gate 0, filter 0, adapter 0; last step gate 1, filter 2, adapter 1. Child: gates 0 and 1, both on filter 1, adapters 0 and 1. `seq1.setOutputSize(1)` is dropped: the output slot is a constructor argument. The events are `BEvent(0)`, `CEvent(1)` to `CEvent(6)` and `DEvent(7)`, and the insert after completion is `DEvent(8)`. `events.size()` is 0 at the start becomes `sequencerMemory.getData().size()` is 0; `events.size()` is 3 at the end is replaced by the three slot assertions of step 5. `getCurrentStep()` becomes `getCurrentSequenceStep(sequencerMemory)` (Plan 3.2 table). The other porting conventions of "How to Run a Chunk" apply.
5. G5: the recorder holds the child's events of passes one, one to two, and one to three (the original's `b1, b2`; `b1..b4`; `b1..b6`, now six `CEvent`s) at the same points of the test; at the end slot 0 holds the first fact, slot 3 the recorder and slot 2 the last fact (the original's `[b0, recorder, b7]`). List each changed assertion with the Plan sentence that authorises it.

**Verify:**
- Ported test passes.
- New tests, in `PhreakSequencerAggregatorTest`: `new AggregatorStep` over a child that does not record, or has no output slot, throws; `Sequence.restart` on the parent after pass two clears slot 3 (`getOutput()` is null at the first `onEnd` of the child's next activation).
- G7: `Step.java` gains an enum constant, a factory method and a `case`; no line of the G7 list is removed.

### 3.9 — Every failure site goes through Sequence.fail() and the step's failure handler

**Plan:** Phase 3.9
**Gates:** G1, G5, G6, G7
**Depends on:** 3.2, 3.8, 2.2b, 2.1b
**Files:** `TEST/PhreakSequencerFailureTest.java` (new), `TEST/PhreakSequencerSubsequenceTimerTest.java` (port from ORIG); and, only for a site that step 1 finds bypassing `Sequence.fail`, the file that holds it: `SRC_SEQ/Sequence.java`, `SRC_SP/LogicGate.java` or `SRC_SP/ConditionalSignalCounter.java`
**Do:**
1. Search for the four failure sites and report each: `SequenceTimerAction.execute` (whole-sequence deadline), `LogicGateTimerAction.execute` (per-step timeout and delay timers, two calls) and `ConditionalSignalCounter` (two calls). Each calls `memory.getSequence().fail(memory, cause, source, vr)` with the cause and the source of the Plan 3.9 table: `FailureCause.DEADLINE` and `null` in `SequenceTimerAction`, with no test of the step before the call (chunk 3.1b); `FailureCause.STEP_TIMEOUT` in the `TIMEOUT` branch and `FailureCause.DELAY` in the `DELAY` branch of `LogicGateTimerAction`, each with the action's gate; `FailureCause.COUNTER` and `this` in both `ConditionalSignalCounter.consume` overloads. The `DELAY_FROM_MATCH` branch has no `fail` call (Plan 2.2, invariant 8). Chunks 2.1a and 2.2b wrote them so. A site that does anything else (calls `stop` or `abort` itself, or passes another site's cause or source) is changed to that one call and listed in the report. No engine file changes when all four already do.
2. Search: at each of the four sites the call to `fail` is the last statement that uses the sequence memory (Plan 3.9, "A handler that inserts an event, or moves the clock"); report any that is not. Search: `onFail(` on a step is called from `Sequence.fail` only; `Sequencer.stop` is called from `FailStackFailureHandler.onFail` and from `SequenceNode` (`doLeftDeletes`, `doLeftUpdates`) only.
3. Port `ORIG` `PhreakSequencerSubsequenceTimerTest` (three tests; `TimoutController` is the PR's `TimeoutController`), with the translation table of Plan 3.2, the `getCurrentSequenceStep` helper of chunk 3.2 and the porting conventions of "How to Run a Chunk". The two failure tests (`testSubSequenceFailSeq1`, `testSubSequenceFailSeq2`) end by asserting that everything has finished and the stack is empty; with the default handler that holds here too (`getCurrentSequenceStep` is -1 and the depth is 0), and those assertions are not changed. G5: the one changed assertion is the last of `testSubSequenceComplete`, where `stack.isEmpty()` becomes `getStackDepth() == 1` with the root at `steps.length` (Plan 3.1 invariant 2).

**Verify:**
- Ported tests pass.
- New tests, in `PhreakSequencerFailureTest`, each run once for each of the four sites (whole-sequence deadline on the child, `TimeoutTimer`, `DelayFromActivatedTimer` with no match, counter that stops matching), each inside a sub-sequence:
  - Invariant 1, default handler: stack depth is 0, every sequence memory is at `steps.length`, no adapter registered, no job scheduled.
  - Invariant 2, a recording handler installed with `Step.of(circuit).onFail(handler)` on the child's step: it is called exactly once per failure, with that step, the child's memory, and the cause and source of the site: `FailureCause.DEADLINE` with a null source, `FailureCause.STEP_TIMEOUT` and `FailureCause.DELAY` each with the timed gate, and `FailureCause.COUNTER` with the counter, in the order of the four sites above.
  - Invariant 3, a handler that does nothing: after the failure the stack depth is 2, the child is at the same step, and that step's adapters are still registered.
- New tests, same class, run once each:
  - A parent under a `TimeoutController` whose deadline expires while its child is active, with one recording handler on the parent's `SequenceStep` (`Step.of(child).onFail(h1)`) and another on the child's step: `h1` is called once with `FailureCause.DEADLINE`, a null source, the `SequenceStep` and the parent's memory; the child's handler is not called.
  - A recording handler that does nothing, on a step with a `TimeoutTimer` of 1 s, in a sequence under a `TimeoutController` of 10 s: after 2 s it has been called once with `FailureCause.STEP_TIMEOUT` and the timed gate; after 11 s a second time with `FailureCause.DEADLINE` and a null source, for the same step; the step is still active and no job is scheduled.
  - The source names the gate (Plan 3.9, "The handler is told the source"): a step with a `TimeoutTimer` of 1 s on a gate of a veto tree and one of 2 s on its main root, with a recording handler that does nothing: after 1.5 s the handler has been called once with the veto tree's gate; after 2.5 s a second time with the main root.
  - `DelayFromMatchTimer` is not a failure site (Plan 2.2, invariant 8): a revertable gate with a `DelayFromMatchTimer` matches and reverts, with a recording handler on its step; when the delay has passed the handler has not been called.
  - Handing a failure to the parent (Plan 3.9, invariant 5): the child's step has a handler that calls `getParentSequence(memory)` on the sequencer memory and then `parent.getSequence().fail(parent, cause, source, vr)`; the parent's `SequenceStep` has a recording handler that does nothing. A `TimeoutTimer` on the child's gate fires: the parent's handler is called once, with the `SequenceStep`, the parent's memory, `FailureCause.STEP_TIMEOUT` and the child's gate; the stack depth is still 2.
  - Counter site, handler that does nothing (Plan 3.9 invariant 3, `FailureCause.COUNTER`), on the circuit of Plan 4.2 (`and(xor(A, B), C)` with `exactly(2)` on input A; events B, A, A, A): after the third A the handler has been called once, the counter is not matched, and the bit of input A in the XOR gate's entry of `getLogicGateMemory()` is still set; a fourth A does not call the handler again.
  - Delay site, handler that does nothing (Plan 3.9 invariant 3, `FailureCause.DELAY`; Plan 2.2 invariant 6), on a step whose gate has a `DelayFromActivatedTimer`: after the delay has elapsed with no match the handler has been called once with `FailureCause.DELAY` and that gate, and no job is scheduled; an event that then matches the gate advances the step at once, and no job is scheduled.
  - The end of a pass (Plan 3.9, "At the end of a pass the handler is the last step's"), with a session that is not thread-safe: a two-step root under a `TimeoutController` whose `onEnd` advances the pseudo clock past the deadline, with a recording handler that does nothing on the last step. The handler is called once, with the last step, `FailureCause.DEADLINE`, a null source and a memory whose step is `steps.length`; the rule then fires once and no job is scheduled. The same sequence with the default handler is the `onEnd` test of chunk 3.5 and still passes.
- `Step.of(circuit).onFail(null)` throws `IllegalArgumentException`; `onFail(handler)` returns a different factory and leaves the first one with the default handler.
- G2 and G3 are not run: failure-path code only, and no method on the Plan 6.15 list changes.

### 3.G — Phase 3 gate

**Plan:** Instructions, Per-Phase Gates
**Gates:** G8, G9, G10, G11
**Depends on:** 3.4, 3.5, 3.6, 3.7b, 3.9
**Do:** Run the four phase gates and report each result.
- G8: sub-sequences → `PhreakSequencerSubsequenceTest`; step failure handler → `PhreakSequencerFailureTest`; loops → `PhreakSequencerSequenceLoopTest`; composite controller → `PhreakSequencerCompositeControllerTest`; callbacks → `PhreakSequencerCallbacksTest`; action steps → `PhreakSequencerActionTest`; aggregation → `PhreakSequencerAggregatorTest`.
- G9 rows of Comparison section 4: 4.1 #1 → chunks 3.1a, 3.1b and 3.2, `PhreakSequencerSubsequenceTest`; 4.1 #2 → chunk 3.3b, `PhreakSequencerSequenceLoopTest`; 4.1 #3 → chunk 3.6, `PhreakSequencerActionTest`; 4.1 #4 and #11 → chunks 3.7a and 3.7b, `PhreakSequencerEventHistoryTest` and `PhreakSequencerAggregatorTest`; 4.1 #5 → chunk 3.4, `PhreakSequencerCompositeControllerTest`; 4.1 #10 → chunk 3.5, `PhreakSequencerCallbacksTest`; 4.2 #4 and 4.3 #7 → chunk 3.1b, `PhreakSequencerLifecycleTest`; 4.3 #2 → chunks 3.1b and 3.3a, `PhreakSequencerLifecycleTest`; 4.3 #3 → chunk 3.4, `PhreakSequencerCompositeControllerTest`; 4.1 #12 → chunks 3.8 and 3.9, `PhreakSequencerFailureTest`; 4.3 #5 → chunk 3.7a, `PhreakSequencerEventHistoryTest`; 4.5 "`SequenceController.next()` empty default" → chunk 3.3a, its search line.

**Verify:** G10: no benchmark in `baseline.txt` is worse than its baseline by the rule of G10; `ZeroAllocationTest` passes.
- Search (Plan 3.10): the words `Serializable` and `Externalizable` do not appear in `SRC_SEQ` or `SRC_CORE/sequencing`, as before chunk 0.3 (the job contexts are serializable only through `JobContext`); `drools-serialization-protobuf/src/main` has no reference to a sequencing class.

---

## Phase 4: Architectural Alignment

### 4.7 — clearParentBit on the SignalProcessor base class

**Plan:** Phase 4.7
**Gates:** G1, G2, G3, G6, G7
**Depends on:** 2.G
**Files:** `SRC_SP/SignalProcessor.java`, `SRC_SP/LogicGateOutputSignalProcessor.java`, `SRC_SP/LogicGate.java`
**Do:**
1. `SignalProcessor`: add `public void clearParentBit(SequenceMemory memory, ValueResolver vr) { }`, a concrete no-op. `LogicGateOutputSignalProcessor`'s existing method gets `@Override`. `ConditionalSignalCounter` does not override it.
2. `LogicGate`: remove the two `instanceof LogicGateOutputSignalProcessor` checks, in `consume` and in `clearInputBit`, and call `output.clearParentBit(memory, vr)` in their place.

**Verify:**
- G3 expected count: the reversion branch goes from one `instanceof` plus one call to one virtual call.
- Search: no `instanceof` in `LogicGate`; no `clearParentBit` in `ConditionalSignalCounter`.
- `PatternDSLSequenceNoneOrAllStepTest`, `PatternDSLSequenceOneOfStepTest` pass.

### 4.1 — Veto and sub-sequences

**Plan:** Phase 4.1
**Gates:** G1, G7
**Depends on:** 3.2
**Files:** `TEST/PhreakSequencerSubsequenceTest.java`
**Do:**
1. Add the two tests of the Plan, hand-wired, to `PhreakSequencerSubsequenceTest`.
   - Veto inside a child, driven by an event: the child's step has an absence gate whose output is `VetoSignalProcessor`. After the vetoing event the child is at its step 0 with `getCount() == 0`, the parent's step is unchanged and the stack depth is 2. Both sequences have a counting `onStart`: the child's has been called twice (one activation, two attempts) and the parent's once.
   - Veto in the parent while the child is active, invoked directly with `VetoSignalProcessor.get().consume(parentMemory, session)`, as `VetoSignalProcessorTest` does. No event can reach it: the parent's current step is the `SequenceStep`, which has no gate. After the call the stack depth is 1, the parent is at step 0 and the parent's `onStart` has been called a second time; when the parent reaches the child step again the child activates without `activateSignalAdapter` throwing.

**Verify:** Both pass. `git diff HEAD --stat` shows the test file only (no change to `VetoSignalProcessor`).

### 4.2 — Reversion and counters

**Plan:** Phase 4.2
**Gates:** G1, G7
**Depends on:** 2.1b
**Files:** `TEST/PhreakSequencerSignalProcessorCounterTest.java`
**Do:**
1. Add the test of the Plan to `PhreakSequencerSignalProcessorCounterTest`: one step, a revertable XOR gate over filters A and B with an `exactly(2)` counter on input A, feeding an AND gate whose other input is filter C. Insert B, A, A, A. Assert after the second A: the XOR gate is not matched, and the counter's count is 2. Assert after the third A: the step is `steps.length` and no adapter is registered.
2. The scenario is the Plan's and is not simplified: with the counter on a gate that propagates on the counter's second event, `resetPrior` zeroes the count and no third event is counted.

**Verify:** Passes. Search: no `clearInputBit` and no `clearParentBit` in `ConditionalSignalCounter`.

### 4.3 — Epoch mark and sub-sequence push

**Plan:** Phase 4.3
**Gates:** G1, G7
**Depends on:** 3.2, 6.1
**Files:** `TEST/PhreakSequencerSubsequenceTest.java`
**Do:**
1. Add a test to `PhreakSequencerSubsequenceTest`: a parent step and the first step of the child it leads into use the same filter; one event advances the parent and is not consumed by the child (the child is at its step 0 with stack depth 2); a second event of the same type advances the child.
2. Add the same test with two filters of one type that the one event both passes, the parent step on the filter with the lower index and the child's first step on the other, and a second left tuple already waiting in the child's first step so that its filter is active: the event advances the first tuple's parent step only, and advances the second tuple's child step.

**Verify:** Passes. The delivery tests (chunk 0.3) pass.

### 4.G — Phase 4 gate

**Plan:** Instructions, Per-Phase Gates
**Gates:** G8, G9, G10, G11
**Depends on:** 4.7, 4.1, 4.2, 4.3, 3.G
**Do:** Run the four phase gates and report each result.
- G8: Phase 4 restores no capability; report "none" and run the G1 suite.
- G9: no row of Comparison section 4 names Plan 4.1, 4.2, 4.3 or 4.7; list the four chunk commits.

**Verify:** G10: no benchmark in `baseline.txt` is worse than its baseline by the rule of G10; `ZeroAllocationTest` passes.

---

## Phase 6b: Performance Work That Depends on Restored Features

### 6.8 — Common-case-first consume, with revert() out of line

**Plan:** Phase 6.8
**Gates:** G1, G2, G3, G6, G7, G11
**Depends on:** 2.2b, 2.3, 2.4, 4.7, 6.20
**Files:** `SRC_SP/LogicGate.java`, `TEST/PhreakSequencerLogicGateTest.java`
**Do:**
1. `consume(long signalBitMask, SequenceMemory memory, ValueResolver vr)` becomes the Plan's body, in this order: read the gate memory array once; OR the bit into the gate's word and store it; evaluate `matches`; when false, call `revert(memory, vr)` if `statusCanRevert`, and return; when true, `onMatched(memory, vr)`. It contains no other statement.
2. Add `private void revert(SequenceMemory memory, ValueResolver vr)` with the Plan's body: return when the gate is not matched; clear the matched flag; then `reversionOutput.consume(memory, vr)` when there is a reversion output, otherwise `output.clearParentBit(memory, vr)`.
3. `clearInputBit` is not changed. It does not call `revert()`: when it finds the gate no longer matching it clears the flag and calls `output.clearParentBit` only, and does not fire `reversionOutput` (Plan 6.8, invariant 5).
4. `onMatched` and `resetPrior` as Plan 6.8, "The matched bit only where it is read": a gate with no timer that cannot revert propagates without setting its matched bit, `onMatched` returns when the gate is already matched, and `resetPrior` zeroes only the register of a gate with no timer. `propagate`, `activate` and `deactivate` are not changed.
5. Plan 6.8, "Why an empty loop cost 0.3 ns": run its two measurements and report them, whatever G10 shows. Keep the `inputGates` guard only if a row improves by more than its error.

**Verify:**
- Invariant 1 (reversion): `PatternDSLSequenceOneOfStepTest`, `PatternDSLSequenceNoneOrAllStepTest`, `VetoSignalProcessorTest` and `PhreakSequencerAbsentOneOfNoneOrAllStepTest` pass.
- Invariant 2 (timer): `PhreakSequencerTimeoutTest` and `PhreakSequencerSignalProcessorTimerTest` pass.
- Invariant 3 (`resetPrior`): `PhreakSequencerMatchedMaskTest` passes (its `and(oneOf(A, B), C)` test).
- New tests, in `PhreakSequencerLogicGateTest`:
  - Invariant 4: a two-input OR gate holding a match under a `DelayFromMatchTimer` receives an event on its other input: one job is scheduled and its due time has not moved.
  - Invariant 5: an XOR gate with `VetoSignalProcessor` as its reversion output, one of whose inputs is a revertable XNOR child gate that is matched at activation, feeding an AND parent. An event that makes the XNOR child revert clears the XOR gate's match through `clearInputBit`: the sequence is not restarted (the slot the event wrote is still set) and the AND parent's bit for the XOR gate is cleared.
- Search: `revert(` is called once in `LogicGate`, from `consume`; `reversionOutput` is read in `revert` only.
- `javap -c` size of `LogicGate.consume` is at most 325 bytes; report the figure.
- New test: a gate with no timer that cannot revert, matched and propagated, never has its bit set in `matchedMask` (read from inside its output's `consume`). `setLogicGateMatched(` with `true` appears once in `LogicGate`, in `onMatched`.
- `bash sequencing-review-bench/run.sh`: the rows that failed at 2.G (journal 2.G, table 1) are reported against their limits, beside 2.G's "with guard" figures. Expected: `leafGates`, `outputDispatch` and `betaFilterIndexed` 100 inside their limits; `real-4ops` well under its 2.G reference.
- The two measurements of step 5, reported with the safepoint flags named.
- G3 expected count: `consume` goes from 6 call sites to 1 by G3's rule (`reversionOutput.consume` and `output.clearParentBit` move to `revert`, `isLogicGateMatched` moves to `onMatched`); `onMatched` goes from 6 to 8 (the shortcut's `propagate`, and `isLogicGateMatched`); `resetPrior` from 2 to 3 (`getLogicGateMemory`). On the common path, a gate with no timer that cannot revert, the sites run per match go from 4 to 2.

### 6.11 — final fields, first step

**Plan:** Phase 6.11
**Gates:** G1, G6, G7, G11
**Depends on:** 3.G, 6a.G, 4.7
**Files:** `SRC_SP/LogicGate.java`, `SRC/SignalAdapter.java`, `SRC/DynamicFilter.java`, `SRC_SEQ/Sequence.java`
**Do:**
1. Declare `final` every field of the Plan's "Final from this section" table that is not final yet: `LogicGate.allMatched`, `signalAdapterIndexes` and `statusCanRevert`; `SignalAdapter.output`, `filterIndex` and `memory`; `DynamicFilter.constraint` and `adapterIndex`; `Sequence.steps`; `SequencerMemoryImpl.sequencer` and `nodeMemory`; `SequenceNodeMemory.leftTupleMemory`, `stagedChildTuples`, `filters` and `node`.
2. `LogicGate.statusCanRevert`: the private constructor of 6.20 gains `boolean statusCanRevert` and is the only one that assigns it; every public constructor without the argument passes `false` (corrected after the chunk: a constructor that starts with `this(...)` cannot assign a final field). `allMatched` is computed in a local and assigned once; its visibility does not change.
3. Nothing else changes. No setter is removed, no public constructor signature changes, no method is added, and `KiePackagesBuilder` is not touched. The fields of the "Final from 7.9" table (`LogicGate.output`, `reversionOutput`, `propagationTimer`, `inputCounters`; `Sequence.controller`, `filters`) keep their setters and stay non-final; 7.9 finishes them. The build order of the Plan is implemented by 7.1 and 7.2.

**Verify:**
- Invariant 1: for each class in the Plan's three tables, list its instance fields and the table each is in; every field that is not `final` is in the "cannot be final" table or the "Final from 7.9" table. Report the list (this is G11 step 2).
- Invariant 2: the suite passes with the same test count as before the chunk.
- Invariant 3: Search: `setOutput`, `setReversionOutput`, `setPropagationTimer`, `setInputCounters`, `setInputGates`, `setController` and `setFilters` are all still declared.
- `SequenceCloneTest` passes.

### 6.2 — Hot-field ordering on LogicGate

**Plan:** Phase 6.2
**Gates:** G1, G6, G7
**Depends on:** 6.11
**Files:** `SRC_SP/LogicGate.java`
**Do:**
1. Reorder the instance field declarations: the hot fields first, in the order Plan 6.2 lists them, then the cold ones in the order it lists them. Static fields stay where they are. No other change.

**Verify:** `git diff HEAD` shows moved declarations only. G7: each removed declaration that names a term of the G7 list (`statusCanRevert` among them) is matched by the same line added.

### 6.15 — Beta path factored out of DynamicFilter.assertObject

**Plan:** Phase 6.15
**Gates:** G1, G2, G3, G6, G7, G11
**Depends on:** 6.21, 6.11
**Files:** `SRC/DynamicFilter.java`, `TEST/PhreakSequencerDynamicFilterTest.java` (new)
**Do:**
1. Add `private void assertObjectBeta(FactHandle factHandle, long deliveryMark, ValueResolver valueResolver)` and move the second branch of `assertObject` into it without rewriting it: the read of `end`, the loop that passes over a null slot and an adapter whose stamp is not below the mark, `betaConstraint.isAllowedLeft(betaContextEntry, adapter.getAnchorTuple(), factHandle, valueResolver)` and `receive`; after the loop, `betaContextEntry.resetTuple()`.
2. `assertObject` keeps its `deliveryMark` argument and the alpha branch as they are; its `else` branch becomes the one call `assertObjectBeta(factHandle, deliveryMark, valueResolver)`. `DynamicFilter` has no mark of its own (Plan 1.6).

**Verify:**
- `javap -c` size of each method on the Plan 6.15 list is at most 325 bytes; report each.
- Search: `DynamicFilter` has no field whose name contains `Epoch` or `Mark`; `deliveryMark` appears in it only as the argument of `assertObject` and `assertObjectBeta` (invariant 1); no `break` and no `try` in either method, and no assignment to a field of an adapter in either (invariant 2); `betaConstraint` and `betaContextEntry` are read in `assertObjectBeta` and the constructor only (invariant 4).
- Plan 1.6 invariant: the delivery tests (chunk 0.3), `bug10_fixedWalkOrderDoesNotDoubleAdvance`, `bug11_nestedDeliveryChangesTheActiveFiltersUnderTheOuterWalk` (chunk 1.6) and the three tests of chunk 6.1 pass before and after.
- New tests, in `PhreakSequencerDynamicFilterTest` (hand-wired, a beta-constrained step):
  - Invariants 1 and 2: a `Sequence.restart` caused by an event returns the sequence to the same beta-constrained step; the new adapter does not receive that event.
  - Invariant 2: two left tuples wait in the step and the event matches both; the delivery to the first advances it and removes its adapter; the second receives the event once.
  - Invariant 2, a delivery inside a delivery: three left tuples wait in the step, each with its own key; the event for the first tuple advances it, and its step's output inserts the event for the third tuple, which advances the third; the outer walk then passes over the third tuple's freed slot and the second tuple stays where it is. After the delivery the filter holds one adapter in slot 0.
- Invariant 3: `PatternDSLSequenceEdgeCaseTest` (`betaExprInSequenceStepOnlyMatchesOwnAnchor`) and `PatternDSLSequenceAbsentStepTest` (`betaAbsenceVetoesOnlyTheCorrelatedAnchor`) pass.
- Invariant 5: `ZeroAllocationTest` passes, including its beta case.
- G7: each line removed from `assertObject` that names `deliveryMark` is matched by a line added to `assertObjectBeta`.
- G3 expected count: `assertObject` goes from 8 call sites to 3 by the rule: the two beta-path interface calls, `receive`, `getRegistrationStamp` and `getAnchorTuple` move to `assertObjectBeta`; the call it gains is to a private method.

### 6.10 — Inlining record and call-site table

**Plan:** Phase 6.10, Phase 6.9
**Gates:** G1, G7
**Depends on:** 6.8, 6.15, 3.G
**Files:** `docs/sequencing-call-sites.md` (new), `SRC_SP/LogicGate.java` (one-line pointer)
**Do:**
1. Run `bash sequencing-review-bench/run.sh signalThroughput -f 1 -jvmArgsAppend "-XX:+UnlockDiagnosticVMOptions -XX:+PrintInlining"` with its output redirected to a file. In `docs/sequencing-call-sites.md` record, for each method on the Plan 6.15 list, whether the output shows it inlined and at what depth, quoting the line.
2. In the same document write the call-site table of Plan 6.9, with the receiver classes that exist in the code at this chunk for each site, including `controller.next` in `Sequence.next` (Plan 6.10, "Controllers").
3. `LogicGate.java`: add the one line `// Call sites and inlining record: docs/sequencing-call-sites.md` above the class declaration.

**Verify:**
- The benchmark output has no line with `LongBiPredicate::test` and `failed to inline: virtual call` under `LogicGate::consume` (Plan 6.20's check); quote the search result.
- `git diff HEAD` on `LogicGate.java` shows the one added line.

### 6b.G — Phase 6b gate

**Plan:** Instructions, Per-Phase Gates
**Gates:** G8, G9, G10, G11
**Depends on:** 6.8, 6.11, 6.2, 6.15, 6.10, 4.G, 6a.G, 1.G
**Do:** Run the four phase gates and report each result.
- G8: Phase 6b restores no capability; report "none" and run the G1 suite.
- G9: no row of Comparison section 4 names Plan 6.2, 6.8, 6.9, 6.10, 6.11 or 6.15; list the five chunk commits.
- Before the gates, the field-order measurement of `SEQUENCING-RETURN-TO.md` item 10 (brought forward by the project lead, 2026-12-28): the committed order of 6.2 against at least two others, for example the per-signal fields first and the measured-read order of Plan 6.2, in one session, offsets checked first. Report each variant beside the committed one. Change the order only when a variant is better by more than the two errors and the 1% floor on a row, in two runs of the pair (a single pair can be one outlier), and no row is worse; otherwise keep 6.2's order. Either way the result is recorded in the journal.

**Verify:** G10: no benchmark in `baseline.txt` is worse than its baseline by the rule of G10; `ZeroAllocationTest` passes.

---

## Phase 7: API and UX

### 7.1 — LogicGate builder

**Plan:** Phase 7.1
**Gates:** G1, G6, G7
**Depends on:** 6.11, 6.20
**Files:** `SRC_SP/LogicGate.java`, `TEST/PhreakSequencerBuilderTest.java` (new)
**Do:**
1. Add `public static Builder builder(int gateIndex)` and the `public static final` nested class `LogicGate.Builder` with exactly the methods of Plan 7.1: `function(int op)`, `function(LongBiPredicate)`, `filterBinding(int filterIndex, int signalAdapterIndex)`, `inputGates(int count)`, `output(SignalProcessor)`, `reversionOutput(SignalProcessor)`, `timer(PropagationTimer)`, `counter(int input, int counterIndex, long matchedBit, LongPredicate constraint)`, `revertable()`, `build()`. There is no `matchedBit` method: the circuit assigns a gate's matched bit (2.3).
2. Add the private constructor that takes every field (signature in Plan 7.1); the public constructors delegate to it with null, null, null and the empty counter array. The setters stay until 7.9.
3. `build()` in the Plan's order: validate; create the input counters without an output, one array element per filter binding and null where none; construct the gate with the array; call `counter.setOutput(gate)` for each.
4. `statusCanRevert` is true for XOR, XNOR, NOR and NAND, or after `revertable()`; otherwise false.
5. The gate builder's own validation rules (Plan 7.1, "Validation in `build()`"), each an `IllegalArgumentException`. Messages get their final wording in 7.8.
6. Add the accessors `getOp()`, `getPredicate()`, `getReversionOutput()`, `getPropagationTimer()`, `getInputGates()` and `getAllMatched()`, where not present.

**Verify:** New tests, in `PhreakSequencerBuilderTest`:
- Invariant 1: a gate from the builder has the same value in every accessor as the same gate built with the public constructor and the setters; once for a plain AND gate and once for a gate with a timer, a reversion output and an input counter.
- Invariant 2: the input counter's `getOutput()` is the gate, and `getInputCounters()` has one element per filter binding, null where none was asked for.
- Invariant 3 and the validation rules: one test per rule (no function, no output, no input, 65 inputs, a negative index, a counter on an input that does not exist, two counters on one input), each asserting the exception.
- `statusCanRevert`: true for each of XOR, XNOR, NOR, NAND; false for AND and OR; true for a custom function after `revertable()`.
- The suite passes with no existing test changed.

### 7.2 — LogicCircuit builder

**Plan:** Phase 7.2, Phase 6.11 (build order)
**Gates:** G1, G6, G7
**Depends on:** 7.1, 2.4
**Files:** `SRC_SP/LogicCircuit.java`, `SRC_SP/LogicGate.java`, `SRC_MC/KiePackagesBuilder.java`, `TEST/PhreakSequencerBuilderTest.java`
**Do:**
1. `LogicCircuit`: add the static methods `builder()`, `builder(int firstGateIndex, int firstAdapterIndex, int firstCounterIndex)`, `gate(int op)`, `gate(LongBiPredicate)`, `filter(int filterIndex)`, and the three `public static final` nested classes `Builder`, `GateSpec` and `InputSpec`, with exactly the methods of Plan 7.2, including both `vetoGate` forms and both `build` forms. `vetoGate(InputSpec)` is `vetoGate(gate(LogicGate.AND).input(filter))` and nothing else. `build()` is `build(...)` with the three values given to `builder(...)`. Before `build()`, each `next…Index()` returns its `first…` value.
2. `LogicGate`: add the package-private `void wireInputs(LogicGate[] inputGates)`, which assigns `inputGates` and throws `IllegalStateException` on a second call. `setInputGates` stays until 7.9.
3. `Builder.build(...)` in the Plan's five steps: compute every index and every `statusCanRevert` by the numbering table; construct every gate, veto trees and main tree, in one pass in descending gate-index order (so a gate shared by two trees can be built), each gate through `LogicGate.builder`, the root of a veto tree with `VetoSignalProcessor.get()` as its output, each child's output a `LogicGateOutputSignalProcessor` on its parents' bits (several parents: one processor, targets in descending order of the parents' gate indexes; one `GateSpec` given twice to one parent: its two targets in descending bit order) and an output counter in front of it where asked for; `wireInputs` once per gate with child gates; construct the `LogicCircuit` from the gate array in gate-index order.
4. The numbering rules are the Plan's table and are not varied: bits (direct filters first, then child gates), adapter indexes (veto trees in call order, then the main tree, each depth-first as written), gate indexes (veto trees in call order, then the main tree, each in post-order), counter indexes and counter matched bits (gate-array order; input counters, then the output counter).
5. `KiePackagesBuilder`: `buildStepGate` returns a `LogicCircuit.GateSpec` and constructs no gate; `buildSequenceElement` builds each step's circuit with `LogicCircuit.builder(nextGate, nextAdapter, nextCounter)`, a `.vetoGate(filter(i))` per absence pattern, the `within` timer on the root spec, and reads the three `next...` values back. It no longer calls `setInputGates`, `setOutput`, `setReversionOutput` or `setPropagationTimer`.
6. Two misuse checks are implemented here, each throwing `IllegalStateException` (Plan 7.2, "Built once" and the bit-order row): a second `build` call on a `Builder`; and, on a `GateSpec` created with `gate(LongBiPredicate)`, `input(InputSpec)` after `input(GateSpec)`, thrown at that call. `build` marks every spec it reaches as built. The inputs of a custom gate are never reordered.
7. Rules C1, C4, C5, C6 and C7 of Plan 7.10 are not implemented here; 7.10 adds them, including the C1 clause that rejects a spec built earlier. C2 is `LogicCircuit`'s constructor check (2.3, 2.1b), and C3 and C8 are withdrawn.

**Verify:** New tests, in `PhreakSequencerBuilderTest`:
- Invariant 1: for `and(filter0, or(filter1, filter2))` with one veto gate, assert each gate's index, its position in `getGates()`, its filter and adapter indexes, and `allMatched`, against the values the numbering table gives. All `PatternDSLSequence*Test` pass unchanged.
- Invariant 2: the OR gate's output is a `LogicGateOutputSignalProcessor` whose one `SignalIndex` is the AND gate and bit 2.
- Invariant 3: `getInputGates()` of the AND gate is the OR gate only; a second `wireInputs` call throws `IllegalStateException`.
- A gate with no child gates is never given `wireInputs`: its `getInputGates()` is the shared empty array (`EMPTY_INPUT_GATES`) after `build`. Anything that tests for that array by identity depends on it (6.8).
- Invariant 4: a second circuit built from the first one's `nextGateIndex()`, `nextAdapterIndex()` and `nextCounterIndex()` shares no index with it.
- Invariant 5: the veto gate is in `getGates()` before the tree's gates, its output is `VetoSignalProcessor.get()`, and it is in no gate's `getInputGates()`. `vetoGate(filter(3))` and `vetoGate(gate(LogicGate.AND).input(filter(3)))` build gates with the same indexes, function and output.
- Veto tree: a circuit whose veto is an AND gate over filters 2 and 3, in a two-step sequence at step 1: an event on filter 2 alone leaves the sequence at step 1; a following event on filter 3 restarts it at step 0. The veto tree's gates are in `getGates()` before the main tree's.
- Invariant 7: on `gate(custom)`, `input(gate(...))` then `input(filter(0))` throws `IllegalStateException` at the second call; `input(filter(0))` then `input(gate(...))` builds, with the filter on bit 1 and the child gate on bit 2.
- Invariant 8: a second `build()` on one builder throws `IllegalStateException`. `build(4, 7, 2)` on `LogicCircuit.builder()` numbers from gate 4, adapter 7 and counter 2.
- Fan-out, structure: one `GateSpec` given as an input to two parents is built once, with one output processor of two targets, its `SignalIndex` arguments in descending order of the parents' gate indexes, so that delivery (last argument first, 1.1) reaches the parent with the lower gate index first.
- Fan-out, behaviour: a revertable XOR sub-gate over filters A and B is an input of two AND parents, each with a filter input of its own, under an OR root. After an event on A the sub-gate's bit is set in the gate memory of both parents; after an event on B the sub-gate has reverted and the bit is cleared in both. The delivery order itself is covered by the structure test above and the order test of 1.1.
- Counters: an input counter and an output counter in one circuit get consecutive counter indexes and matched bits `1L` and `2L` in gate-array order; `PhreakSequencerSignalProcessorCounterTest` passes.
- `statusCanRevert`: an AND gate over an XOR child is revertable.
- Search: no `setInputGates`, `setOutput`, `setReversionOutput`, `setPropagationTimer`, no `new LogicGate(` and no `new LogicCircuit(` in `KiePackagesBuilder`. (It constructs a `LogicCircuit` in two places today; step 5 replaces both, and 7.9 makes that constructor private without listing `KiePackagesBuilder`.)

### 7.3 — Sequence builder

**Plan:** Phase 7.3
**Gates:** G1, G6, G7
**Depends on:** 7.2, 3.2, 3.6, 3.7b, 3.4
**Files:** `SRC_SEQ/Sequence.java`, `SRC_STEPS/Step.java`, `SRC_MC/KiePackagesBuilder.java`, `TEST/PhreakSequencerBuilderTest.java`
**Do:**
1. Add `public static Builder builder(int sequenceIndex)` and the `public static final` nested class `Sequence.Builder` with exactly the methods of Plan 7.3: `label`, `step(LogicCircuit.Builder)`, `step(LogicCircuit)`, `step(Sequence)`, `step(StepFactory)`, `action`, `aggregate(Sequence child)`, `onStart`, `onEnd`, `recordsEvents`, `outputSlot`, `loop`, `completeWithin`, `filters`, `build`. `step(StepFactory)` is how a step with its own failure handler is added (`step(Step.of(circuit).onFail(handler))`, 3.8); the other step methods are shorthand for it. `StepFactory` gets the public getters `getType()`, `getCircuit()` and `getSequence()`, which the builder's validation reads (7.10).
2. Add the private constructor that takes every field (signature in Plan 7.3); the public constructors delegate to it. Add `getController()` and `getLabel()`. The constructor used by `clone()` carries `label`.
3. Controller composition in `build()`, as the Plan's four cases: `DefaultController.getInstance()`; `LoopController`; `TimeoutController`; `CompositeController` over a `LoopController` and a one-element `TimeoutController[]`.
4. Numbering in `build()`, as Plan 7.3 states it: three running indexes from 0; a step given as a `LogicCircuit.Builder` is built with `build(gate, adapter, counter)`; after every circuit step, built there or given built (directly or in a `StepFactory`), each index advances by that circuit's number of gates, adapter indexes and counters. A child sequence does not advance them. A second `Sequence.Builder.build()` throws `IllegalStateException`.
5. `KiePackagesBuilder.buildSequenceElement` builds its sequence through the builder and no longer calls `setFilters` or `setController`. It passes each step's `LogicCircuit.Builder` to `step(...)`, creates it with `LogicCircuit.builder()`, and no longer holds the three running indexes of 7.2 or reads the `next...` getters. The setters stay until 7.9.
6. The rules S2, S3 and S4 of Plan 7.10 are not implemented here; 7.10 adds them. S1 is the constructor's existing check.

**Verify:** New tests, in `PhreakSequencerBuilderTest`:
- Invariant 1: a builder given a circuit step, an action, a child sequence and an aggregated child, in that order, has steps of classes `LogicCircuitStep`, `ActionStep`, `SequenceStep`, `AggregatorStep`, in that order.
- Invariant 2: one test per case of the composition: neither, `loop` only, `completeWithin` only, both; each asserts the class of `getController()`.
- Invariant 3: a two-step sequence from the builder, driven by the same events as the same sequence built with the constructor and setters, reaches the same step after each event.
- Invariant 4: a three-step sequence given three `LogicCircuit.Builder`s has the same gate, adapter and counter indexes on every gate as the same three circuits built by hand with `LogicCircuit.builder(first...)` and the `next...` getters. A sequence that mixes a circuit given built (numbered from 0) with a following circuit given as a builder numbers the second after the first.
- A second `build()` on one sequence builder throws `IllegalStateException`.
- `.aggregate(child)` with a child built without `.recordsEvents()` throws.
- `.step(Step.of(circuit).onFail(handler))`: the built step is a `LogicCircuitStep`, and a failure in it calls `handler` (one of the 3.9 sites, driven through the builder).
- All `PatternDSLSequence*Test` pass unchanged. Search: no `setFilters`, `setController`, `nextGateIndex`, `nextAdapterIndex`, `nextCounterIndex` and no `new Sequence(` in `KiePackagesBuilder`.

### 7.10 — Topology validation

**Plan:** Phase 7.10, Phase 2.2 ("A `TimeoutTimer` may be on any gate"; "A timer and an output counter do not go on the same gate"), Phase 4.7 (why a counter does not pass a reversion on)
**Gates:** G1, G6, G7
**Depends on:** 7.3
**Enables:** `bug7_selfTriggeringStepIsRejectedBeforeItStarts`
**Files:** `SRC_SP/LogicCircuit.java`, `SRC_SEQ/Sequence.java`, `TEST/SequencingReviewReproducerTest.java`, `TEST/PhreakSequencerBuilderValidationTest.java` (new)
**Do:**
1. `LogicCircuit.Builder.build()`: compute "matches at activation" and "propagates at activation" for each gate spec, child gates first, by the two definitions of Plan 7.10. Implement rules C1, C4, C5, C6 and C7 before any gate is constructed. C6: a `GateSpec` with both `timer(...)` and `outputCounter(...)` is rejected, for any of the three timers, and so is a main root with `timer(...)` when the builder's `output` is a `ConditionalSignalCounter`; a timer on a gate whose filter inputs have input counters is accepted. C7: a `GateSpec` that is revertable (the `statusCanRevert` computed in 7.2) and has `outputCounter(...)` is rejected unless it is the main root or the root of a veto tree; a revertable main root is accepted with `outputCounter(...)` and with a `ConditionalSignalCounter` as the builder's `output`. C2 stays in `LogicCircuit`'s constructor.
2. C3 and C8 are withdrawn and have no check: a `TimeoutTimer` is accepted on any gate, the main root, a child gate, or a gate of a veto tree (Plan 2.2, "A `TimeoutTimer` may be on any gate"), and on a gate that matches at activation, where the step advances at once and the job never fires (Plan 2.2, "A `TimeoutTimer` on a gate that matches at activation"). C1 includes the clause that a spec built by an earlier `build` is rejected (the mark is set since 7.2). C5 applies to the root of every veto tree as well as to the main root when the builder's `output` is `VetoSignalProcessor`.
3. `LogicCircuit`: add `private final boolean completesAtActivation`, set from the root's "propagates at activation", with `isCompletesAtActivation()`. A circuit built with the public constructor gets `false`.
4. `Sequence.Builder.build()`: implement S2 (only when `filters(...)` was called, over this sequence and every sequence below it), S3 and S4. S4 runs after the numbering of 7.3, over this sequence's own circuit steps: collect every gate index, every adapter index (`LogicGate.getSignalAdapterIndexes()`) and every counter index (input counters, and an output that is a counter); each of the three sets must be exactly 0 to n-1 with none repeated. Add `private final boolean completesWithoutEvent` to `Sequence`, with `isCompletesWithoutEvent()`, computed by the Plan's definition and passed as a further argument of the private constructors of 7.3 (the all-fields one and the one `clone()` uses); a sequence built with a public constructor gets `false`.
5. No check is written for a sequence that contains itself, and the 64-filters-per-type check stays in `PhreakNodeFactory` (Plan 7.10, "Not checked, and why").
6. `SequencingReviewReproducerTest`: remove `@Disabled` from `bug7_selfTriggeringStepIsRejectedBeforeItStarts`, the only review test still disabled, and rewrite its body on the builders as the Plan says: an XNOR gate over one filter as the root of a circuit whose output is `VetoSignalProcessor`; `build()` throws.
**Verify:**
- The `bug7` test passes.
- New tests, in `PhreakSequencerBuilderValidationTest`, one per rule, each asserting `IllegalArgumentException`:
  - C1: no `root`; `root` twice; one `InputSpec` used twice; two specs that are inputs of each other; a veto root that is also an input of a gate; one spec given as the root of a veto tree and of the main tree; a spec that an earlier builder built.
  - C2 (checked by `LogicCircuit`'s constructor; the tests of 2.3 and 2.1b assert it too): a circuit of 65 gates and a circuit of 65 counters, built through the builder, are each rejected.
  - C3 (withdrawn; these assert that `build()` does not throw): a `TimeoutTimer` on a child gate; on a veto root; on a child gate of a veto tree; on the main root.
  - C4: a NOR root with no timer is rejected, and a NAND root likewise. Accepted: a NOR gate with a `DelayFromActivatedTimer`; a NOR gate under an AND with a filter sibling.
  - C5: the `bug7` circuit; a veto tree whose root is an XNOR gate over one filter. Accepted: an XOR gate over an XNOR child with `VetoSignalProcessor` as its reversion output.
  - C6: a gate with an output counter and a `DelayFromActivatedTimer`; with a `DelayFromMatchTimer`; with a `TimeoutTimer`; a main root with a `TimeoutTimer` in a builder whose `output` is a `ConditionalSignalCounter`. Accepted: a gate with a `TimeoutTimer` whose filter input has an input counter.
  - C7: a revertable XNOR gate over two filters with `outputCounter(atLeast(1))`, as a child of an AND gate that has a filter input, is rejected; so is an AND gate over an XOR child, itself a child of an OR root, with an output counter. Accepted: the same XNOR gate with `outputCounter(atLeast(2))` as the main root. That circuit also runs: the gate matches at activation (count 1), one event reverts it, a second matches it again (count 2) and the step advances.
  - C8 (withdrawn; these assert that `build()` does not throw and that the step runs): a circuit whose root is an XNOR gate over two filters with a `TimeoutTimer` builds; its step advances at activation and no job is scheduled (`hasJobHandle` is false for the gate and advancing the clock past the timeout fails nothing). The same XNOR gate as a child of an AND gate with a filter sibling, with the `TimeoutTimer` on the XNOR gate, builds.
  - S1: a builder with no step.
  - S2: a gate that reads a filter index equal to the number of filters; a child's `outputSlot` below the number of filters; two children with the same `outputSlot`; a root built with `filters(...)` and an `outputSlot`.
  - S4: two circuits both built with `LogicCircuit.builder()` and given built to one sequence builder (every index repeated); two circuits numbered by hand with a gap between them. Accepted: the same two circuits given as builders.
  - S3: a looping sequence of two action steps is rejected; a looping sequence of an action step and a pattern step is accepted and runs three passes.
- All `PatternDSLSequence*Test` pass unchanged: no sequence the DSL builds today is rejected by these rules.

### 7.6 — Step and filter labels

**Plan:** Phase 7.6, Phase 7.7
**Gates:** G1, G2, G6, G7
**Depends on:** 7.3
**Files:** `SRC_SEQ/Sequence.java`, `SRC/DynamicFilterProto.java`, `SRC/DynamicFilter.java`, `drools-core/src/main/java/org/drools/core/reteoo/builder/PhreakNodeFactory.java`, `TEST/PhreakSequencerBuilderTest.java`
**Do:**
1. `Sequence`: `private final String[] stepLabels` (one element per step, null where none) with `getStepLabels()`, passed as a further argument of the private constructors of 7.3 (the all-fields one and the one `clone()` uses); the builder gets `step(String label, LogicCircuit.Builder circuit)`, `step(String label, LogicCircuit circuit)`, `step(String label, Sequence child)` and `step(String label, StepFactory factory)`. `Sequence.toString()` names the label and the step labels.
2. `DynamicFilterProto`: `private final String label` with `getLabel()`, set by a new three-argument constructor; the two-argument constructor passes null. `PhreakNodeFactory.buildSequenceNode` passes `patterns[i].getObjectType().getClassName()`.
3. `DynamicFilter`: a `final String label` copied from the proto, and `toString()` returning `"DynamicFilter{" + label + "}"`.

**Verify:**
- New tests, in `PhreakSequencerBuilderTest`: `getStepLabels()` is in step order with null for an unlabelled step; a `DynamicFilterProto` built with a label gives a `DynamicFilter` whose `toString()` contains it.
- Search: no label read from any method on the Plan 6.15 list.

### 7.8 — Builder error messages

**Plan:** Phase 7.8
**Gates:** G1, G6, G7
**Depends on:** 7.10, 7.6
**Files:** `SRC_SP/LogicGate.java`, `SRC_SP/LogicCircuit.java`, `SRC_SEQ/Sequence.java`, `TEST/PhreakSequencerBuilderTest.java`, `TEST/PhreakSequencerBuilderValidationTest.java`
**Do:**
1. Give every `IllegalArgumentException` thrown by the three builders the prefix of its builder, from the table of Plan 7.8, followed by the rule that failed and the offending value. A builder's `IllegalStateException` (a second `build`, a filter input after a gate input on a custom gate) gets the same prefix. C2's messages from `LogicCircuit`'s constructor get the circuit builder's prefix; `AggregatorStep`'s constructor message is not prefixed (Plan 7.8).
2. The sequence builder names the sequence by its label in single quotes, or by its index without one; a step by its index, and its label when it has one.
3. The sequence builder does not catch and re-word an exception from a gate or circuit builder.

**Verify:** The validation tests of 7.1 and 7.10 additionally assert the message: its prefix, and the gate index, step index or label it names. One test: a labelled sequence with a labelled step that breaks S2 names both labels.

### 7.9 — Setters removed; tests and benchmarks on the builders

**Plan:** Phase 7.9, Phase 6.11 ("Final from 7.9")
**Gates:** G1, G6, G7, G10, G11
**Depends on:** 7.8, 4.G, 6b.G
**Files:** `SRC_SP/LogicGate.java`, `SRC_SP/LogicCircuit.java`, `SRC_SP/ConditionalSignalCounter.java`, `SRC_SEQ/Sequence.java`, every file in `TEST` that calls a removed setter or constructor, `BENCH/src/seqbench/ReviewBenchmarks.java`, `BENCH/src/seqbench/EndToEndBenchmarks.java`, `BENCH/src/seqbench/Support.java`, `BENCH/src/seqbench/SessionSupport.java`
**Do:**
1. Migrate to the builders every test in `TEST` that constructs a `LogicGate`, `LogicCircuit` or `Sequence` directly: the `PhreakSequencer*Test` classes, `SequencingReview*Test`, `GatesTest`, `VetoSignalProcessorTest`, `SequenceCloneTest`, `TestMemories` and `ZeroAllocationTest`. A test keeps its assertions: it expects the same results, though the form of an assertion may change; an assertion on a gate or adapter index follows the numbering of Plan 7.2. The comparison tests of 7.1 and 7.3 that build the same object with constructor and setters lose that half and assert the expected values directly. A step whose gates all feed `VetoSignalProcessor` migrates with its last gate as `.root(...)` under `.output(VetoSignalProcessor.get())` and each other gate as `.vetoGate(...)`. A step with two terminating gates migrates as an OR root over the two as child gates. Each circuit step is passed to `Sequence.Builder.step(LogicCircuit.Builder)` unbuilt. Only a step with its own failure handler is built by the test, numbered with `LogicCircuit.builder(first...)`.
2. Migrate the benchmark sources in `BENCH` the same way, including the `Sequence` that `Support.memory` builds since 3.7a.
3. No test is deleted. The 2.2a tests of a `TimeoutTimer` on a gate that feeds a parent gate and on a veto gate migrate like the others: the circuit builder accepts those circuits (Plan 7.10, C3 withdrawn). No test written before this chunk builds a circuit that C7 rejects: no chunk puts an output counter on a revertable child gate. The activation-order test of 2.2a puts a `TimeoutTimer` on an XNOR gate, which the circuit builder accepts (C8 is withdrawn). If the migration finds one, stop and report it; do not change the test or the rule.
4. Remove `setOutput`, `setPropagationTimer`, `setInputGates`, `setReversionOutput` and `setInputCounters` from `LogicGate`, and `setController` and `setFilters` from `Sequence`.
5. Declare `final`: `LogicGate.output`, `reversionOutput`, `propagationTimer`, `inputCounters`; `Sequence.controller`, `filters`. The private `Sequence` constructor that `clone()` uses takes `controller` and `filters` as arguments from here on; `clone()` no longer assigns them after construction.
6. `ConditionalSignalCounter.setOutput` becomes package-private.
7. Remove the public constructors of `LogicGate`, `LogicCircuit` and `Sequence` that nothing calls after the migration; only those the builders and `clone()` call remain, and they are private. `Step.of`, `Step.aggregate` and the step, controller, timer and counter constructors stay public.

**Verify:**
- Search: `LogicGate` declares none of its five and the class `Sequence` neither of its two; `SequenceMemory.setOutput(Object)` and `ConditionalSignalCounter.setOutput` remain; no `new LogicGate(`, `new LogicCircuit(` or `new Sequence(` outside those three classes, in main, test or benchmark sources.
- The suite passes; the test count is the count before the chunk. Report both counts.
- G11 step 2: every instance field of the classes in the Plan 6.11 tables is `final` or is in the "cannot be final" table; the "Final from 7.9" table has no field left non-final. Report the list.
- `bash sequencing-review-bench/run.sh` compiles and runs; G10: no benchmark is worse than its baseline by the rule of G10.

### 7.4 — Lifecycle document and isFinished()

**Plan:** Phase 7.4
**Gates:** G1, G6, G7
**Depends on:** 3.G
**Files:** `SRC_SEQ/Sequence.java`, `docs/sequencing-lifecycle.md` (new)
**Do:**
1. Add `public boolean isFinished() { return step == sequence.steps.length; }` to `SequenceMemory`.
2. Use it at the two sites of the Plan, both in `Sequence.java`: `Sequence.abort` and `DefaultController.restart`. `DefaultController.next` and `Sequence.fail` keep their comparisons: in `fail`, `steps.length` means the end of a pass, not a finished sequence (Plan 3.9). `SequenceTimerAction.execute` has no test of the step (chunk 3.1b).
3. Write `docs/sequencing-lifecycle.md`: the two-state table and one line per transition with its method, as Plan 7.4 lists them, and the two overlaps of the encoding that Plan 7.4 states (the second, `onStart` on a repeat start, added after the chunk): at the end of a pass the step reads `steps.length`, and `isFinished()` is true, while `onEnd` and a loop predicate run.
4. `Sequence.java`: add the one line `// Lifecycle: docs/sequencing-lifecycle.md` above the class declaration.

**Verify:** Search: no comparison of the step with `steps.length` outside `isFinished()`, `DefaultController.next` and `Sequence.fail`. The suite passes.

### 7.11 — Thread-safety documentation

**Plan:** Phase 7.11
**Gates:** G1, G7
**Depends on:** 6b.G
**Files:** `SRC_SEQ/Sequence.java`, `SRC_CORE/sequencing/SequencerMemoryImpl.java`, `SRC/DynamicFilter.java`, `SRC_CORE/SequenceNode.java`
**Do:**
1. Add the class-level Javadoc of the Plan 7.11 table to each of the five classes, with the Plan's exact text. No annotation; no comment on a field. Where a class has a class-level Javadoc already, the sentence becomes its last sentence.

**Verify:** `git diff HEAD` shows comment lines only, in five places.

### 7.12 — FULLY_PARALLEL refused for a sequence; negative input count rejected

**Plan:** Phase 7.11 ("Decided: a KieBase that contains a sequence refuses `FULLY_PARALLEL`"), Phase 7.1 (validation)
**Gates:** G1, G2, G7
**Depends on:** 7.11
**Files:** `drools-core/src/main/java/org/drools/core/impl/KnowledgeBaseImpl.java`, `SRC_SP/LogicGate.java` (`Builder.validate`), `TEST/PhreakSequencerBuilderValidationTest.java`, a new test class in `TEST` for the parallel option, and a DSL test in `TEST_MC`
**Do:**
1. Read `KnowledgeBaseImpl.checkParallelEvaluation` and `disableParallelEvaluation`, and how the query case is found and reported. Add the case for a rule whose condition tree contains a `Sequence`, with a message that names the rule and says why (two threads on one sequence node memory, Plan 7.11). If the mechanism can keep `PARALLEL_EVALUATION` while refusing `FULLY_PARALLEL`, keep it; if it can only disable parallel execution as a whole, do that, and report which.
2. `LogicGate.Builder.validate` rejects a negative `inputGates(count)`, with the builder's prefix and the count in the message (Plan 7.8). The learned note of 7.1 ("Reported document faults") is removed.
3. Tests: a KieBase with a sequence rule built with `FULLY_PARALLEL` runs sequentially (or as step 1 found) and logs the message; one without a sequence keeps `FULLY_PARALLEL`; the rule's behaviour under the refused option is the same as without it (one fire). `inputGates(-1)` throws; `inputGates(0)` behaves as before.

**Verify:** G1; the new tests fail on HEAD (the option is kept; the builder accepts -1).

---

### 7.13 — `onStart` sees step 0 on every start

**Plan:** Phase 3.1 (the order of `Sequence.start`), Phase 3.5 (`onStart`), Phase 7.4 (the second overlap)
**Gates:** G1, G2, G3, G6, G7, G11
**Depends on:** 7.4, 7.9
**Files:** `SRC_SEQ/Sequence.java`, `docs/sequencing-lifecycle.md`, `TEST/PhreakSequencerCallbacksTest.java`, `TEST/PhreakSequencerLifecycleTest.java`
**Do:**
1. `Sequence.start`: after `clearData()` and before `onStart`, set the step to 0 (`memory.setStep(0)`), as the original did. Read the two epochs after it, not before: `setStep` advances the step epoch. `DefaultController.restart`: the same, after the output slot is cleared and before `onStart`. `DefaultController.start` keeps its own `setStep(0)`.
2. A callback that stops the sequence (`Sequencer.stop` from `onStart`) now reaches `Sequence.abort` with the step at 0, not finished, so `abort` deactivates step 0, which was never activated. Before the change, read every `Step.deactivate` and what it calls on a step that was not activated: `LogicGate.deactivate` (`deactivateSignalAdapter`, `propagationTimer.failed`, `resetLogicGateMemory`, the counters, `output.reset`), `SequenceStep.deactivate`, `ActionStep.deactivate`. Each must leave no effect: no failure handler run, no timer cancelled that belongs to something else, no slot freed. Report what each does. If one has an effect, stop and report it: do not guard it in this chunk. The same path exists today in `restart`: a step already deactivated is deactivated again when `onStart` stops the sequence; report it as well.
3. `docs/sequencing-lifecycle.md`: delete the second overlap (`onStart` on a repeat start).
4. Tests: `onStart` reads step 0 and `isFinished()` false on a first start, on a start after a left-tuple update, on a child entered again by its parent, and on a veto restart; a sequence whose `onStart` stops it, on a repeat start and on a veto restart, ends with no failure handler run and no job left; a failure handler that calls `restart` at the end of a pass (the step reads `steps.length`) starts the sequence again at step 0 and a further event completes it (no test covered that branch; journal 7.4, Open 3).

**Verify:** G1; the `onStart` tests fail on HEAD; G3 and G11 steps 1 and 3 for `Sequence.start` and `DefaultController.restart`.

---

### 7.G — Phase 7 gate

**Plan:** Instructions, Per-Phase Gates
**Gates:** G8, G9, G10, G11
**Depends on:** 7.9, 7.4, 7.11, 7.12, 7.13
**Do:** Run the four phase gates and report each result.
- G10: rerun failing rows on 6b.G's commit (`61f5155ef50`), by G10's rule for a failing row (decision of 2026-12-30).
- `betaFilterIndexed` 10,000 moved between 6b.G and 7.8 (journal 7.9). Find the chunk: that row alone, on 6b.G's commit and on each of 7.1, 7.2, 7.3, 7.10, 7.6 and 7.8, interleaved. Say whether the builders build the benchmark's workload differently (as for `real-4ops`) or the code costs more. A changed workload: re-record the row's figure here, with the reason. A cost: report the chunk and the cause; the exception is the project lead's, and the row goes in `SEQUENCING-RETURN-TO.md`.
- `real-4ops`: re-record its reference (Breakdown 2.G) from this gate's run. Since 7.9 its XOR and XNOR gates are revertable and hold their match, so it measures more work than the 2.G figure (journal 7.9). Breakdown 5.5's comparison with `real-1type` stands, on the new figure.
- G8: Phase 7 restores no capability; report "none" and run the G1 suite.
- G9 rows of Comparison section 4: 4.2 #18 and 4.5 BUG-7 (self-triggering) → 7.10, test `bug7_selfTriggeringStepIsRejectedBeforeItStarts`.

**Verify:** G10: no benchmark in `baseline.txt` is worse than its baseline by the rule of G10; `ZeroAllocationTest` passes.

---

## Phase 4.6: DSL Layer Extensions

Each chunk adds one DSL form: its view item and condition, its conversion and validation in `ViewPatternBuilder`, its translation in `KiePackagesBuilder`, and its tests. Existing signatures do not change, and one existing behaviour does: `within` around a step that matches on activation, accepted today with no effect, is rejected from 4.6c (Plan 4.6, invariants 1 and 14). Plan 4.6 gives every class name, signature and placement rule; the chunks say which part each one implements. `SequenceScopeTest` is not matched by the G1 patterns; a chunk that touches `SequenceScope` runs it with `mvn -pl drools-model/drools-model-compiler test -Dtest=SequenceScopeTest`.

### 4.6a — subsequence(...)

**Plan:** Phase 4.6
**Gates:** G1, G6, G7
**Depends on:** 7.G
**Files:** `SRC_CM/PatternDSL.java`, `SRC_CM/view/SubsequenceViewItem.java` (new), `SRC_CM/impl/ViewPatternBuilder.java`, `SRC_MC/KiePackagesBuilder.java`, `TEST_MC/PatternDSLSequenceSubsequenceTest.java` (new), `docs/sequencing-call-sites.md` (its call-site table: `SequenceStep` at the step sites of `DefaultController.next`; Plan 6.9)
**Do:**
1. `PatternDSL.subsequence(SequenceStep... steps)` returning `SubsequenceViewItem` (implements `ViewItem` and `SequenceStep`; state and `getVariables()` as the Plan's table; the getter is `getSteps()`). A null array or no steps throws `IllegalArgumentException("subsequence() requires at least one step")` at the call. Every getter name and every message of an exception thrown at a DSL call, in this chunk and in 4.6b to 4.6e, is in Plan 4.6, "Accessors and messages". `SubsequenceViewItem.completeWithin(Duration)` and `getDeadlineMillis()`, with the body and the two exceptions of `SequenceViewItem.completeWithin` (`PatternDSL.java`). `getVariables()` never returns null, and `getFirstVariable()` is overridden to return null when the array is empty and its first element otherwise: the default reads `getVariables()[0]`, and a sub-sequence whose steps are all actions (4.6d) has none. The view item implements neither `ModelComponent` nor `equals`/`hashCode`, and the nested condition is a plain `SequenceConditionImpl`, which has neither (Plan 4.6, "Callback types and model equality").
2. `ViewPatternBuilder`: extract `private static List<Condition> sequenceSteps(SequenceStep[] steps)` from the `SequenceViewItem` branch; the sub-sequence branch calls it and produces a nested `SequenceConditionImpl` with the item's `deadlineMillis`. Extend `hasPositiveTrigger`, `isNonPositiveGuardStep` and `matchesOnActivation` for a sub-sequence as the Plan lists. `within(...)` rejects a sub-sequence with the Plan's message, which points at `completeWithin`. Add the guard-placement check of Plan 4.6 to `sequenceSteps`, on the flattened steps and before `rewriteRevertingGateSteps`: a step for which `isAbsenceStep` or `isNonPositiveGuardStep` is true, directly followed by a `SubsequenceViewItem`, throws `IllegalArgumentException` with the Plan's message; 4.6d and 4.6e add their item to the same test.
3. `ViewPatternBuilder`, conversion only inside a sequence (Plan 4.6, "Conversion only inside a sequence"): move the body of `ruleItem2Condition` to `private static Condition toCondition(RuleItem item, boolean inSequence)`; `ruleItem2Condition(item)` returns `toCondition(item, false)`; every recursive call passes its own flag on, and `sequenceSteps` converts with `true`. The `SubsequenceViewItem` branch throws `IllegalArgumentException("subsequence(...) is only valid as a step of sequence(...)")` when the flag is false. 4.6c, 4.6d and 4.6e give their branch the same first line.
4. `ViewPatternBuilder`, structural check on the steps as written (Plan 4.6, step 1 of the order of work): at the start of `sequenceSteps`, before `flattenNonPositiveAndSteps`, walk each step's view tree (the expressions of a `CombinedExprViewItem`, the expression of an `ExistentialExprViewItem`, the step of a `TimedExprViewItem`) and throw `IllegalArgumentException` with the Plan's message for a `SubsequenceViewItem` found beneath any of them. 4.6c adds the step of a `CountViewItem` to the walk and the second rule; 4.6d and 4.6e add their item to the first rule.
5. `KiePackagesBuilder`: extract `private Sequence buildSequence(RuleContext ctx, GroupElement group, SequenceConditionImpl condition, int seqIdx, SequenceNodeBuild node)` and the private static nested class `SequenceNodeBuild` (`filters`, `nextSequenceIndex`; 4.6b adds `bindings` and 4.6e `nextOutputSlot`, each with its first reader). `buildSequenceElement` keeps `ctx.sequences().open()` and `addSequence(root)` and calls `buildSequence` once. A nested `SequenceConditionImpl` step is built by a recursive call and added with `.step(child)`. Gate, adapter and counter indexes restart at 0 for each sequence; slots and sequence indexes are node-wide. A sequence at any level whose condition has `getDeadlineMillis() > 0` gets `.completeWithin(new DurationTimer(deadlineMillis))`; only the root gets `.filters(...)`.
6. `buildStepGate` throws `UnsupportedOperationException` for a sub-sequence nested in a gate; this is defensive, and after step 4 no DSL input reaches it.

**Verify:** New tests, in `PatternDSLSequenceSubsequenceTest`:
- One level and two levels of sub-sequence fire once.
- Invariant 2: a rule with a sequence that has a sub-sequence, followed by a second `sequence(...)`, binds the second sequence's variable correctly in the consequence.
- Invariant 3: the consequence binds a variable matched two levels down and one matched in the root, and gets the right fact for each.
- Placement, invariant 9: `sequence(a, and(b, subsequence(c)))`, `sequence(a, oneOf(b, subsequence(c)), d)` and `sequence(a, absent(subsequence(b)), c)` are rejected with `IllegalArgumentException` when the rule is built; `within(Duration.ofSeconds(1), subsequence(b))` throws `IllegalArgumentException` at the call, and its message contains `completeWithin`. `and(a, subsequence(b))` can be constructed: the call does not throw.
- Invariant 8: `rule(..).build(subsequence(a), on(..).execute(..))` and a rule-level `and(p, subsequence(a))` are rejected with `IllegalArgumentException`.
- Invariant 6: `sequence(a, absent(x), subsequence(b))` and `sequence(a, oneOf(x, y), subsequence(b))` are rejected with `IllegalArgumentException`; `sequence(a, subsequence(b, absent(x), c))` is accepted.
- Restart scope: in `sequence(a, subsequence(b, absent(x), c), d)` an `x` after `b` restarts the child only: `b`, `c`, `d` then fire the rule with no second `a`.
- A child deadline, `sequence(a, subsequence(b, c).completeWithin(Duration.ofSeconds(1)), d)` on a pseudo clock: `a`, `b`, `c` inside one second, then `d`, fires once. `a`, `b`, the clock advanced two seconds, then `c` and `d`: no firing, because the child's deadline stopped the whole stack (Plan 3.9, invariant 1). `a`, the clock advanced two seconds, then `b`, `c`, `d` inside one second: fires, because the deadline is armed when the child is activated, not when the root is. A second `completeWithin` on one sub-sequence throws `IllegalStateException`; a null or zero duration throws `IllegalArgumentException`.
- A sub-sequence of guards only is rejected with `IllegalArgumentException`.
- `subsequence()` with no steps throws `IllegalArgumentException` at the call.
- Invariant 1: all existing `PatternDSLSequence*Test` pass unchanged.
- One filter per pattern (Plan 4.5): in `sequence(a, subsequence(b, absent(a2), c))`, where `a2` matches the same type as `a`, the parent's and the child's patterns have different filter indexes, so a restart of the child leaves the slot the parent's step wrote.

### 4.6b — loop(...)

**Plan:** Phase 4.6
**Gates:** G1, G6, G7
**Depends on:** 4.6a
**Files:** `SRC_CM/SequenceContext.java` (new), `SRC_CM/PatternDSL.java`, `SRC_CM/view/SubsequenceViewItem.java`, `SRC_CM/patterns/SequenceConditionImpl.java`, `SRC_CM/impl/ViewPatternBuilder.java`, `SRC_MC/SequenceContextImpl.java` (new), `SRC_MC/KiePackagesBuilder.java`, `SRC_SEQ/Sequence.java`, `TEST_MC/PatternDSLSequenceLoopTest.java` (new), `docs/sequencing-call-sites.md` (its call-site table: `LoopController` at `controller.next` in `Sequence.next` (three classes with `DefaultController` and `TimeoutController`); Plan 6.9)
**Do:**
1. `org.drools.model.SequenceContext` with `int getPass()` and `<T> T get(Variable<T> variable)`; 4.6e adds the other four methods. The interface has no `getCount()`: the DSL shows the 1-based number of the current pass, not the engine's count (Plan 4.6, "`getPass()`, not the engine's count"). The Javadoc of `get` is the Plan's wording: the most recent event that passed the pattern's filter since its sequence last cleared its slots, whether or not its gate or counter has matched; what a nested sequence's variable returns; and that a variable bound outside this `sequence(...)` or by an `absent` pattern is not readable in this version and the exception is not to be relied on.
2. `org.drools.modelcompiler.SequenceContextImpl`: package-private, `final`, three final fields (`SequenceMemory memory`, `Map<Variable<?>, int[]> bindings`, `Class<?> outputType`), a private constructor, and `static SequenceContextImpl of(SequenceMemory m, Map<Variable<?>, int[]> bindings, Class<?> outputType)` with the Plan's body: return `m.getContext()` when it is not null, otherwise create the object, store it with `m.setContext(...)` and return it. `getPass()` returns `memory.getCount() + 1` and nothing else: the same expression whichever callback asks, with no state on the context. `get(variable)` as the Plan says: no entry in `bindings` throws `IllegalArgumentException`; otherwise read the slot with `getData().getOrNull(slot)` and return null, the object itself (`kind` 1) or the fact handle's object (`kind` 0). `SequenceMemory` (`SRC_SEQ/Sequence.java`): add `private Object context` with `public Object getContext()` and `public void setContext(Object context)`; no engine code reads, sets or clears the field.
3. `.loop(Predicate<SequenceContext>)` and `getLoopPredicate()` on `SequenceViewItem` (a nested class of `PatternDSL`) and `SubsequenceViewItem`; null and a second call are rejected as the Plan says. The parameter type is `java.util.function.Predicate`, held in a plain field; it is not a model functional interface and is not passed to `LambdaPrinter` (Plan 4.6, "Callback types and model equality"). `SequenceContextImpl` is not `Serializable` (Plan 3.10).
4. `SequenceConditionImpl`: a three-argument constructor with `loopPredicate` and `getLoopPredicate()`; the two-argument one delegates with null. `ViewPatternBuilder` passes the predicate.
5. `KiePackagesBuilder`: `SequenceNodeBuild` gets `final Map<Variable<?>, int[]> bindings = new HashMap<>()`; the place that calls `ctx.sequences().bindVariable(var, seqIdx, slot)` also does `node.bindings.put(var, new int[]{slot, 0})`. In `buildSequence`, a loop predicate becomes `.loop(m -> predicate.test(SequenceContextImpl.of(m, bindings, null)))`, adapted once, with `bindings` a local holding `node.bindings`. The third argument is the sequence's `outputType`, null until 4.6e.

**Verify:** New tests, in `PatternDSLSequenceLoopTest`:
- `sequence(a, b).loop(c -> c.getPass() < 3)` fires once, after three passes (Plan 4.6: the predicate of pass *k* reads *k*); with `< 4` it fires after four, and with `< 1` after one.
- Invariant 13: a predicate that records `getPass()` sees 1, 2 and 3 over three passes, while `SequenceMemory.getCount()` read by the test at the same points is 0, 1 and 2 (the value in a sequence that does not loop is asserted by 4.6d, which adds the first callback such a sequence can have). Search: `SequenceContext` declares no `getCount`.
- A veto in a looping sequence discards the attempt: in `sequence(a, absent(x), b).loop(c -> c.getPass() < 3)`, after two passes and then `a`, `x`, the predicate's next reading of `getPass()` is 1, and the rule fires after three further passes and not after one.
- A looping sub-sequence inside a non-looping sequence.
- Loop with `completeWithin`: the deadline expiring during pass two means no firing. The same on a child, `subsequence(b, c).loop(p).completeWithin(d)`: the child's deadline covers its whole loop and, expiring during pass two, stops the stack.
- `loop(null)` and a second `loop(...)` throw.
- Model equality (Plan 4.6 invariant 11): a model built twice from the same source with `sequence(a, b).loop(p)`: `((ModelComponent) rule1).isEqualTo((ModelComponent) rule2)` is false. The test records the behaviour an incremental update depends on: such a rule is always removed and re-added.
- Invariant 5: Search: no `org.drools.base` import in `drools-canonical-model`.
- Invariant 10, `get`: in `sequence(a, subsequence(b, c).loop(p), d)` the predicate `p` reads `ctx.get(aVar)` and gets the root's fact, reads `ctx.get(cVar)` and gets the `c` fact of the pass that has just ended, and reads `ctx.get(dVar)`, bound by a later step, and gets null; `ctx.get(v)` for a variable the sequence does not bind throws `IllegalArgumentException`: one case with a variable of no pattern, one with the variable of the rule's driving pattern, which the consequence can read and `get` cannot, and one with the variable of an `absent` pattern of the sequence. In each the exception comes out of the `session.insert` of the first event that runs the predicate, and building the KieBase does not throw. The most recent event: in `sequence(a, and(b, c)).loop(p)` with events `a`, `b1`, `b2`, `c`, the predicate reads `ctx.get(bVar)` and gets `b2`. A loop that ends on a fact's value: `sequence(a, b).loop(c -> !c.get(bVar).isLast())` fires on the first `b` that is last.
- Invariant 7: a loop predicate that records the object it is given: over three passes (`getPass() < 3`) for one driving fact it is the same object each time, and a second driving fact gets a different one. Search: `new SequenceContextImpl(` occurs once, in `SequenceContextImpl.of`; `setContext(` is called from `SequenceContextImpl.of` only.

### 4.6c — count(...)

**Plan:** Phase 4.6
**Gates:** G1, G6, G7
**Depends on:** 4.6a
**Files:** `SRC_CM/PatternDSL.java`, `SRC_CM/view/CountViewItem.java` (new), `SRC_CM/patterns/CountConditionImpl.java` (new), `SRC_CM/impl/ViewPatternBuilder.java`, `SRC_MC/KiePackagesBuilder.java`, `TEST_MC/PatternDSLSequenceCountTest.java` (new), `TEST_MC/PatternDSLSequenceWithinTest.java`, `docs/sequencing-call-sites.md` (its call-site table: `ConditionalSignalCounter` at the output site of `SignalAdapter.receive` (bimorphic); also record `ConditionalSignalCounter.consume`'s inlining, with `run.sh counterOverhead -f 1 -jvmArgsAppend "-XX:+UnlockDiagnosticVMOptions -XX:+PrintInlining"`; Plan 6.9)
**Do:**
1. `PatternDSL.count(LongPredicate constraint, SequenceStep step)` returning `CountViewItem`; `atLeast(long n)` and `exactly(long n)` returning `LongPredicate` (`java.util.function`). `CountViewItem` keeps the default `getFirstVariable()`. Neither it nor `CountConditionImpl` implements `ModelComponent` or `equals`/`hashCode` (Plan 4.6, "Callback types and model equality").
2. `CountConditionImpl` in the shape of `TimedConditionImpl`: `getInner()`, `getConstraint()`; `getType()` returns `inner.getType()`, `getSubConditions()` returns `Collections.singletonList(inner)`, `getBoundVariables()` returns `inner.getBoundVariables()`.
3. `PatternDSL.count(...)` throws `IllegalArgumentException` for a null argument, and unless its step is a `PatternDef` or a `CombinedExprViewItem` whose type is not `NOR`. The test is a list of what is accepted, so it rejects `within`, both forms of `absent`, `subsequence`, `action`, `aggregate` and another `count` whether or not their classes exist yet. `within(...)` rejects a `CountViewItem` whose step is not a `PatternDef`.
4. `ViewPatternBuilder`: convert a `CountViewItem`, throwing `IllegalArgumentException("count(...) is only valid as a step of sequence(...)")` when `inSequence` is false (4.6a step 3). `hasPositiveTrigger` is the wrapped step's. `matchesOnActivation` is false for a `CountViewItem`. The structural walk of 4.6a step 4 descends into the step of a `CountViewItem` and gets the Plan's second rule: a `CountViewItem` whose step is a `CombinedExprViewItem` of type `XOR` or `XNOR`, or has one anywhere beneath it, throws `IllegalArgumentException` with the Plan's message.
5. `KiePackagesBuilder.buildStepGate`: a count over a pattern becomes `filter(i).counter(constraint)` on the gate that takes the pattern; a count over a composite becomes `.outputCounter(constraint)` on that composite's gate. It tests for `CountConditionImpl` before the condition's type.
6. `KiePackagesBuilder`, the absence loop: unwrap each child of the `NOT`/`NOR` condition before the pattern test. A `CountConditionImpl` whose `getInner()` is a `PatternImpl` is built as that pattern and added with `.vetoGate(filter(i).counter(constraint))`; a plain `PatternImpl` stays `.vetoGate(filter(i))`; anything else throws as today. The cast to `PatternImpl` is made on the unwrapped condition.
7. `ViewPatternBuilder`, `within` over a step that matches on activation (Plan 4.6, "`within` over a step that matches on activation is rejected"): in the structural checks on the steps as written (4.6a step 4), before `flattenNonPositiveAndSteps`, for a step that is a `TimedExprViewItem`, throw `IllegalArgumentException` when `matchesOnActivation` is true for its wrapped step. The message is the Plan's: `within(...) around a step that matches on activation has no effect: the timeout can never fire and the step is not applied as a guard. Write within(d, and(guard, step)) to bound the guard and the step that follows it.` The same branch then calls the existing `validateActivationMatching` on the wrapped step (Plan 4.6), so a `oneOf` with two children that match at activation is rejected inside `within` as it is outside. `PatternDSLSequenceWithinTest` is in this chunk's Files for this: rename the existing test `withinStepMatchesImmediatelyOnActivation` to `withinAroundAStepThatMatchesOnActivationIsRejected` and rewrite it to build `within(Duration.ofSeconds(5), noneOrAll(a, b))`, with its rule and patterns unchanged, and to expect the `IllegalArgumentException` of the DSL, whose message contains `within`. This is the one existing test of the plan whose assertion a chunk replaces; this step is the authority the prompt asks for. The DSL chunks run after the builder chunks (Phase 7, then 7.G, which 4.6a depends on); the circuit builder accepts a `TimeoutTimer` on a gate that matches at activation (7.10, C8 withdrawn). Until this chunk lands the form is accepted and has no effect, as today.

**Verify:** New tests, in `PatternDSLSequenceCountTest`:
- `count(atLeast(3), pattern)` as a step advances on the third event.
- `and(count(exactly(2), a), b)`: the count is on input `a` of the AND gate. A third `a` before `b` fails the sequence: `b` then does not fire the rule, and a new `a`, `a`, `b` does not either until the driving fact is updated (the stack is stopped, not restarted).
- `count(exactly(2), and(a, b))` advances after the gate has matched twice.
- Nested, both accepted: `within(Duration.ofSeconds(1), and(a, count(exactly(2), and(b, c))))` and `count(exactly(2), and(count(atLeast(3), a), b))`, the second completing after two rounds of three `a` and one `b`.
- `within(Duration.ofSeconds(1), count(atLeast(2), a))` is accepted and times out when one event arrives.
- `within` over a step that matches on activation (Plan 4.6, "`within` over a step that matches on activation is rejected"), in `PatternDSLSequenceWithinTest`, tests of their own with no `count` in them, which this chunk puts here because it is the first chunk of 4.6 that tests `within` against a composite. The rewritten `withinAroundAStepThatMatchesOnActivationIsRejected` (step 7) passes. The old test inserted only the next step's event and asserted the rule fired, so it would have passed with the step removed. `within(d, or(noneOrAll(a, b), c))` and `within(d, oneOf(noneOrAll(a, b), c))` (`matchesOnActivation` is true for the `oneOf`, which has one child that matches at activation) are each rejected with the same exception when the rule is built. `within(d, oneOf(noneOrAll(a, b), noneOrAll(c, e)))` is rejected with the existing message of `validateActivationMatching`. `within(d, and(a, noneOrAll(b, c)))` and `within(d, oneOf(a, b))` are accepted, and with no event the sequence fails when `d` elapses.
- Tolerate n-1 occurrences: in `sequence(a, absent(count(atLeast(3), x)), b)`, `a`, `x`, `x`, `b` fires the rule; `a`, `x`, `x`, `x`, `b` does not, and a following `a`, `x`, `b` does (the third `x` restarted the sequence and the restart reset the count). `absent(count(exactly(2), and(x, y)))` is rejected when the rule is built.
- A count inside `absent` (Plan 4.6, "`absent(count(c, pattern))` is supported"): `absent(count(exactly(3), x))` behaves as `atLeast(3)` does in the test above, in all three event orders; with `absent(count(c -> c <= 2, x))`, `a`, `x`, `b` does not fire (the veto fires on the first `x`, as a plain `absent(x)` does); and in none of these cases is the sequence failed: after any number of `x`, a following `a`, `b` fires the rule without an update of the driving fact.
- Revertible composite, invariant 9: `sequence(count(exactly(2), and(noneOrAll(a, b), c)), d)` and `sequence(a, count(atLeast(2), oneOf(b, c)), d)` are rejected with `IllegalArgumentException` when the rule is built, with the Plan's message ("on such a gate a count is not a count of occurrences").
- Placement, at the call: `within` over a count over a composite, `count` over `within`, `count` over `absent(x)`, `count` over `absent(x, y)`, `count` over `count` and `count` over `subsequence(b)` each throw `IllegalArgumentException`.
- Invariant 8: `rule(..).build(count(atLeast(2), p), on(..).execute(..))` is rejected with `IllegalArgumentException`.
- Invariant 1: every other existing `PatternDSLSequence*Test` passes unchanged.

### 4.6d — action(...)

**Plan:** Phase 4.6
**Gates:** G1, G6, G7
**Depends on:** 4.6b, 4.6c
**Files:** `SRC_CM/PatternDSL.java`, `SRC_CM/view/ActionViewItem.java` (new), `SRC_CM/patterns/ActionConditionImpl.java` (new), `SRC_CM/impl/ViewPatternBuilder.java`, `SRC_MC/KiePackagesBuilder.java`, `TEST_MC/PatternDSLSequenceActionTest.java` (new), `docs/sequencing-call-sites.md` (its call-site table: `ActionStep` at the step sites; Plan 6.9)
**Do:**
1. `PatternDSL.action(Consumer<SequenceContext> action)` returning `ActionViewItem`; null throws `IllegalArgumentException`. `ActionViewItem.getVariables()` returns an empty array and `getFirstVariable()` is overridden to return null (the default reads `getVariables()[0]`, and the constructors of `CombinedExprViewItem` and `ExistentialExprViewItem` call it). The parameter type is `java.util.function.Consumer`. Neither `ActionViewItem` nor `ActionConditionImpl` implements `ModelComponent` or `equals`/`hashCode` (Plan 4.6, "Callback types and model equality").
2. `ActionConditionImpl`: holds the consumer; `getType()` returns `Condition.Type.SEQUENCE`; empty sub-conditions and bound variables. No constant is added to `Condition.Type`.
3. `ViewPatternBuilder`: convert an `ActionViewItem`, throwing `IllegalArgumentException("action(...) is only valid as a step of sequence(...)")` when `inSequence` is false (4.6a step 3). `hasPositiveTrigger`, `isNonPositiveGuardStep` and `matchesOnActivation` are all false for an action; the trailing check looks at the last step that is not an action, and a sequence needs at least one step with a positive trigger; an action does not count as a preceding positive step for the leading-absence check. The guard-placement check of 4.6a also rejects a guard directly followed by an `ActionViewItem`, and the first rule of the structural walk of 4.6a step 4 also rejects an `ActionViewItem`. `within(...)` rejects an `ActionViewItem`.
4. `KiePackagesBuilder.buildSequence`: an `ActionConditionImpl` step becomes `.action(m -> action.accept(SequenceContextImpl.of(m, bindings, outputType)))`, with the `bindings` and `outputType` of the sequence being built (4.6b step 5; `outputType` is null until 4.6e). `buildStepGate` throws `UnsupportedOperationException` for an action nested in a gate; this is defensive.

**Verify:** New tests, in `PatternDSLSequenceActionTest`:
- The action runs once between two pattern steps, after the first and before the second.
- `sequence(a, action(f))` is accepted and the action runs before the rule fires.
- Invariant 4: in `sequence(a, action(f), absent(x), b)` the action runs once, when `a` arrives, and the guard is folded into `b`'s step, not the action's: an `x` after `a` restarts the sequence.
- `sequence(action(f), action(g))` is rejected with `IllegalArgumentException`.
- `and(a, action(f))`, `and(action(f), a)`, `oneOf(a, action(f))` and `absent(action(f))` can each be constructed: the call does not throw.
- `and(a, subsequence(action(f)))` can be constructed (the sub-sequence has no variables, 4.6a step 1), and `sequence(a, and(b, subsequence(action(f))))` is rejected with `IllegalArgumentException` carrying the structural message, not with `ArrayIndexOutOfBoundsException`.
- Placement, invariant 9: `sequence(a, and(b, action(f)))`, `sequence(a, and(action(f), action(g)), b)` (which the flatten would otherwise turn into two action steps) and `sequence(a, absent(action(f)), b)` are rejected with `IllegalArgumentException` when the rule is built; `within(Duration.ofSeconds(1), action(f))` throws `IllegalArgumentException` at the call. `count(atLeast(2), action(f))` throws at the call (4.6c step 3).
- Invariant 8: `rule(..).build(action(f), on(..).execute(..))`, a rule-level `and(p, action(f))` and `not(action(f))` are rejected with `IllegalArgumentException`, not with `ClassCastException`.
- Invariant 6: `sequence(a, absent(x), action(f), b)` and `sequence(a, oneOf(x, y), action(f), b)` are rejected with `IllegalArgumentException` carrying the guard-placement message.
- Invariant 10: in `sequence(a, action(f), b)` the action reads `ctx.get(aVar)` and gets the `a` fact, and `ctx.get(bVar)` is null.
- Invariant 13: in `sequence(a, action(f), b)` the action reads `getPass()` and gets 1; in `sequence(a, action(f), b).loop(c -> c.getPass() < 3)` it gets 1, 2 and 3, the value the predicate of the same pass gets.
- An action as the first step, `sequence(action(f), a)`: `f` has run once after the driving fact is inserted and the session is fired, before any event of the sequence is inserted.

### 4.6e — aggregate(...)

**Plan:** Phase 4.6, Phase 3.7
**Gates:** G1, G6, G7
**Depends on:** 4.6b, 4.6c, 4.6d
**Files:** `SRC_CM/PatternDSL.java`, `SRC_CM/SequenceContext.java`, `SRC_CM/view/AggregateViewItem.java` (new), `SRC_CM/patterns/AggregateConditionImpl.java` (new), `SRC_CM/impl/ViewPatternBuilder.java`, `SRC_MC/SequenceContextImpl.java`, `SRC_MC/KiePackagesBuilder.java`, `SRC_MC/SequenceScope.java`, `SRC_MC/consequence/LambdaConsequence.java`, `TEST_MC/SequenceScopeTest.java`, `TEST_MC/PatternDSLSequenceAggregateTest.java` (new), `docs/sequencing-call-sites.md` (its call-site table: `AggregatorStep` at the step sites; Plan 6.9)
**Do:**
1. `SequenceContext` gains `getHistorySize()`, `getHistoryEvent(int)`, `getOutput()` and `setOutput(Object)`; `SequenceContextImpl` implements them as the Plan says. `getHistoryEvent(i)` throws `IndexOutOfBoundsException` when `i < 0 || i >= getHistorySize()`, tested before the array is read, and otherwise returns the fact object, not the handle. `setOutput(value)`: with a null `outputType` it calls the memory, which throws `IllegalStateException`; otherwise it throws `IllegalArgumentException` unless `value == null || outputType.isInstance(value)`, and then calls the memory.
2. `PatternDSL.aggregate(Variable<R> result, Consumer<SequenceContext> onEnd, SequenceStep... steps)` returning `AggregateViewItem`, with `.loop(...)`, `.completeWithin(Duration)` and `getDeadlineMillis()` as on `SubsequenceViewItem`. A null `result`, a null `onEnd` and no steps each throw `IllegalArgumentException`, and so does a `result` for which `isFact()` is false (a global; Plan 4.6, "The result variable of an aggregate"). `AggregateViewItem.getVariables()` is `result` followed by the variables of its steps, and the default `getFirstVariable()` is kept. `AggregateConditionImpl extends SequenceConditionImpl` with `result` and `onEnd`, and the five-argument constructor of the Plan. Neither class implements `ModelComponent` or `equals`/`hashCode`; `onEnd` is a `java.util.function.Consumer` (Plan 4.6, "Callback types and model equality").
3. `ViewPatternBuilder`: the aggregate branch throws `IllegalArgumentException("aggregate(...) is only valid as a step of sequence(...)")` when `inSequence` is false (4.6a step 3), and otherwise calls `sequenceSteps` and passes the item's deadline and loop predicate; the three predicates treat an aggregate as a sub-sequence. `within(...)` rejects an aggregate with the message that points at `completeWithin`. The guard-placement check of 4.6a also rejects a guard directly followed by an `AggregateViewItem`, and the first rule of the structural walk of 4.6a step 4 also rejects an `AggregateViewItem`.
4. `KiePackagesBuilder`: add `int nextOutputSlot` to `SequenceNodeBuild`. It starts at the number of `PatternImpl` instances reachable from the root condition through `getSubConditions()` (not the number of conditions whose type is `PATTERN`: a `TimedConditionImpl` or `CountConditionImpl` over a pattern reports that type too), counted before anything is built. `buildSequence` tests for `AggregateConditionImpl` before `SequenceConditionImpl`, builds the child with `.recordsEvents()`, `.outputSlot(slot)` for `int slot = node.nextOutputSlot++`, `.onEnd(m -> onEnd.accept(SequenceContextImpl.of(m, bindings, outputType)))`, its loop and its deadline, and adds it with `.aggregate(child)`. When it assigns the slot it calls `ctx.sequences().bindOutput(aggregate.getResult(), seqIdx, slot)` and `node.bindings.put(aggregate.getResult(), new int[]{slot, 1})`. For the sequence it is building, `outputType` is `aggregate.getResult().getType()` when the condition is an `AggregateConditionImpl` and null otherwise; the loop predicate (4.6b), the `onEnd` callback and every action (4.6d) of that sequence are adapted with that value. The slot list is sized by 3.7a from the largest output slot; nothing is reserved here beyond choosing the number.
5. `SequenceScope`: add `void bindOutput(Variable variable, int sequence, int slot)`; `hasVariables()` is true when a filter position or an output is bound; `variableRef` returns `{skip, slot, kind}`, `kind` 0 for a fact-handle slot and 1 for an output slot. `bindOutput` throws `IllegalArgumentException` when the variable already has a filter position or an output binding; `bindVariable` throws `IllegalArgumentException` when the variable has an output binding (Plan 4.6 invariant 12). Update `SequenceScopeTest` to the three-element result, and add three cases: only an output is bound and `hasVariables()` is true; `bindOutput` twice for one variable throws; `bindOutput` and `bindVariable` for one variable, in either order, throw.
6. `LambdaConsequence`, three places (Plan 4.6, the "`aggregate` result" bullet): add `private static final int SEQ_ENTRY_KIND_IDX = 2` beside `SEQ_ENTRY_SKIP_IDX` and `SEQ_ENTRY_FILTER_IDX`; in `initConsequence`, pass `entry[SEQ_ENTRY_KIND_IDX]` to a new `int kind` constructor argument and final field of `SequencerFactSupplier`; in `declarationsToFacts` and in `SequencerFactSupplier.resolveAndStore`, assign `getOrNull(slot)` to an `Object` and, for a `kind` of 1, use that object as the argument, with no cast to `FactHandle`, no `getOriginalFactHandle` and no `fhLookup.put`. For `kind` 0 both keep today's code. Nothing else on the consequence path changes: the result variable has no `Declaration`, `RuleContext.getDeclaration` and `RuleTerminalNode.initDeclarations` yield null for it as they do for a step variable today, and a variable with a sequence entry never reads its declaration.

**Verify:** New tests, in `PatternDSLSequenceAggregateTest`:
- A looping aggregate of three passes (`.loop(c -> c.getPass() < 3)`) whose callback adds each pass's events to a list in the output: the consequence receives the list with every event of every pass, in order. The callback also records `getPass()`: 1, 2 and 3 (invariant 13).
- A veto in a looping aggregate discards the attempt (Plan 3.3, Plan 3.7): `aggregate(r, f, a, absent(x), b).loop(c -> c.getPass() < 3)` whose callback creates the list when `getOutput()` is null. After two passes and then `a`, `x`, three further passes complete the aggregate, and the consequence receives a list with the events of those three passes only.
- Tolerated veto events are not in the history (Plan 3.7 invariant 2): `aggregate(r, f, a, absent(count(atLeast(3), x)), b)` with events `a`, `x`, `x`, `b`: the callback's history holds `a` and `b` and no `x`.
- The rule's consequence takes both the aggregate's result and a fact variable matched in the root.
- Invariant 3: an aggregate after a sub-sequence with patterns of its own: the output slot is not a pattern's slot (the consequence gets the list, and every pattern variable its own fact).
- `getHistoryEvent(-1)` and `getHistoryEvent(getHistorySize())` throw `IndexOutOfBoundsException`, the second also in a callback that runs before any event is recorded (an action as the first step of the aggregate); `getOutput()` in a `loop` predicate of a plain sequence throws `IllegalStateException`.
- `setOutput` with a value that is not an instance of the result variable's type throws `IllegalArgumentException`; `setOutput(null)` is accepted. `aggregate(null, f, a)`, `aggregate(r, null, a)` and `aggregate(r, f)` with no steps throw `IllegalArgumentException`.
- A consequence that takes the aggregate's result and no pattern variable receives the result.
- The result on each consequence path: a rule with a first-level `or(...)` beside the sequence receives the result (the `declarationsToFacts` path); a consequence that takes `drools` and the result receives it; a named, non-default consequence placed after the sequence receives it.
- The result variable: `aggregate(globalOf(List.class, "g"), f, a)` throws `IllegalArgumentException` at the call. One result variable used by two aggregates of one sequence, and a result variable that is also the variable of a step's pattern, are each rejected with `IllegalArgumentException` when the KieBase is built (`SequenceScope`, step 5).
- `and(a, aggregate(r, f, b))` and `absent(aggregate(r, f, b))` can be constructed: the call does not throw. `aggregate(r, f, a).getVariables()[0]` is `r`.
- Placement, invariant 9: `sequence(a, and(b, aggregate(r, f, c)))` is rejected with `IllegalArgumentException` when the rule is built; `within(Duration.ofSeconds(1), aggregate(r, f, a))` throws at the call with a message that contains `completeWithin`. `count(atLeast(2), aggregate(r, f, a))` throws at the call (4.6c step 3).
- Invariant 8: `rule(..).build(aggregate(r, f, a), on(..).execute(..))` is rejected with `IllegalArgumentException`.
- A deadline on an aggregate: `sequence(a, aggregate(r, f, b, c).completeWithin(Duration.ofSeconds(1)), d)` with the clock advanced two seconds between `b` and `c` does not fire.
- Invariant 6: `sequence(a, absent(x), aggregate(r, f, b))` and `sequence(a, noneOrAll(x, y), aggregate(r, f, b))` are rejected with `IllegalArgumentException`.
- Invariant 7: in a looping aggregate, the `onEnd` callback and the loop predicate are given the same `SequenceContext` object on every pass for one driving fact.
- `aggregate(r, f, a, subsequence(b, c))`: the callback's history holds the `a` event only (the events of a nested sub-sequence are not in it).
- Invariant 10: a rule whose aggregate is followed by `action(g)` in the parent: `g` reads the result with `ctx.get(r)` and gets the object the consequence later receives; `g` calling `getOutput()` still throws `IllegalStateException`, because the parent has no output slot. In `aggregate(r2, f2, aggregate(r1, f1, a), b)` the outer callback `f2` reads `ctx.get(r1)` and gets the inner result.
- `SequenceScopeTest` passes (run separately, command in the phase introduction). All existing `PatternDSLSequence*Test` pass unchanged, apart from the one test chunk 4.6c rewrote.

### 4.6.G — Phase 4.6 gate

**Plan:** Instructions, Per-Phase Gates
**Gates:** G8, G9, G10, G11
**Depends on:** 4.6c, 4.6d, 4.6e
**Do:** Run the four phase gates and report each result.
- G8: the five DSL forms; run the five new `PatternDSLSequence*Test` classes and the G1 suite.
- G9 rows of Comparison section 4: 4.2 #10 → 4.6a to 4.6e, with the new test class of each.

**Verify:** G10: no benchmark in `baseline.txt` is worse than its baseline by the rule of G10; `ZeroAllocationTest` passes.
- Search (Plan 4.6 invariant 11): none of `SubsequenceViewItem`, `CountViewItem`, `ActionViewItem`, `AggregateViewItem`, `CountConditionImpl`, `ActionConditionImpl`, `AggregateConditionImpl` and `SequenceConditionImpl` contains `ModelComponent`, `LambdaPrinter`, `IntrospectableLambda` or `boolean equals(`.

---

## Phase 5: Final Performance Validation

### 6.14 — Zero-allocation test, final run

**Plan:** Phase 6.14
**Gates:** G1, G2
**Depends on:** 4.6.G
**Files:** `TEST/ZeroAllocationTest.java`
**Do:**
1. Confirm the test covers: alpha, beta with a combined constraint, counter, sub-sequence in a loop, recording sequence. Add any missing case.

**Verify:** Every case passes; the per-completion figure does not exceed the PR base figure.

### 5.5 — Benchmarks, final run

**Plan:** Phase 5.5
**Gates:** G1, G10
**Depends on:** 4.6.G
**Files:** `BENCH/baseline.txt`
**Do:**
1. Run every benchmark with `bash sequencing-review-bench/run.sh`. Append the result table to `baseline.txt` under the heading `final`; the baseline section is not edited.

**Verify:** No benchmark is worse than its baseline by the rule of G10. The three review comparisons hold, each judged by the same rule (the two error terms added): gate evaluation with four gate types (`real-4ops`) is not worse than with one type; `signalThroughput` (the `and(A, B)` path after 2.4) is not worse than its baseline, while the two `leafGates` variants are reported as recorded and are not a pass criterion; step transition is not worse than the adapter-holds-filter figure.

### 5.1 — Allocation, dispatch, layout and comparison audit

**Plan:** Phase 5.1, 5.2, 5.3, 5.4
**Gates:** G1, G2, G3
**Depends on:** 6.14, 5.5
**Files:** `docs/sequencing-final-audit.md` (new), `docs/README.md` (index `sequencing-final-audit.md`, `sequencing-call-sites.md` and `sequencing-lifecycle.md`, which 6.10 and 7.4 added without an entry)
**Do:**
1. Walk the tree of Plan 5.1 against the final code and report, per node, allocation or none.
2. Count the dispatches of Plan 5.2 in the final code and report against the table.
3. For each row of the Plan 5.3 table, report the declared type of the structure in the final code.
4. For the Plan 5.4 rows that have a benchmark (`gatePredicate`, `signalThroughput`, `stepCorrelation`), report the final figure beside the baseline figure from `baseline.txt`.
5. Write the four reports to `docs/sequencing-final-audit.md`. The Plan document is not edited.

**Verify:** The document has the four sections; every node of 5.1 reports "none" on the signal path; the dispatch counts equal the Plan 5.2 figures, or each difference is explained.

### 5.G — Final gate

**Plan:** Instructions, Per-Phase Gates
**Gates:** G8, G9, G10, G11
**Depends on:** 5.1
**Do:** Run the four phase gates over the whole change and report each result.
- G8: every capability of the earlier phase gates, by running the full G1 suite.
- G9: every row of Comparison section 4 that names a Plan section, with the chunk and test reported by the phase gate that covered it. Rows marked KEEP are covered by G7; rows marked deferred are not reported.
- G11: the diff is everything since the commit before chunk 0.3.

**Verify:** G10: no benchmark is worse than its baseline by the rule of G10, on the `final` figures of 5.5.

---

## Plan Sections With No Chunk of Their Own

| Plan section | Covered by |
|---|---|
| 3.10 Session marshalling | No work: a statement of what is not done; no file in `drools-serialization-protobuf`. Its search line is in chunk 3.G |
| 4.4 `populateSequences` recursive walk | Chunk 3.2 |
| 5.2, 5.3, 5.4 | Chunk 5.1 |
| 1.5 Timer epochs | Done on the PR by the fix commit (chunk 0.3 checks it is present) |
| 6.3 Final fields on SignalAdapter and DynamicFilter | Chunk 6.11 |
| 6.7 Cached `activeFilters` reference | Superseded by chunk 1.6 |
| 6.9 Call-site table | Chunk 6.10 |
| 6.13 Tier 1 | Chunk 1.6 |
| 6.13 Tier 2 (constraint index) | No work: future work, see Plan |
| 6.13 Tier 3 (range constraints) | No work: the Plan recommends not indexing them |
| 6.13 Tier 4 (keyed table for beta-constrained steps) | No work: future work, see Plan |
| 6.18 False sharing prevention | Chunk 7.11 |
| 7.7 Filter labels | Chunk 7.6 |
| 6.4, 6.16, 6.17, 6.19, 7.5 | No work: analysis or decisions only |

## Review Findings and the Chunks That Apply Them

For anyone tracing a finding in `SEQUENCING-REVIEW-FINDINGS.md` to the work. Findings about document wording only (most ACC and DOC findings) were applied to the documents and have no chunk.

| Finding | Chunk |
|---|---|
| BUG-1, BUG-2, BUG-3, BUG-4, BUG-7 (empty), BUG-8, ACC-13 | Fixed on the PR by the fix commit; chunk 0.3 checks it is present |
| BUG-10 | Fixed on the PR by the second fix commit; chunk 0.3 checks it is present. Its tests are Verify lines of 1.6, 1.2, 6.1, 6.21 and 6.15 |
| BUG-11 | Fixed on the PR by the third fix commit; chunk 0.3 checks it is present. Its tests are Verify lines of 1.6, 1.2, 6.1, 6.21, 6.15 and 4.3 |
| BUG-12 | Fixed on the PR in the third fix commit; chunk 0.3 checks it is present. Its two tests are among the delivery tests, Verify lines of 1.6, 1.2, 6.1, 6.21, 6.15 and 4.3 |
| BUG-6 | 2.2a |
| BUG-7 (self-triggering) | 7.10 |
| ACC-1 | 3.7a, 3.7b, 4.6e |
| ACC-2, DES-11 | 2.1a, 2.1b |
| ACC-3 | 1.3 |
| ACC-4, DES-9 | 2.2a, 2.2b |
| ACC-10, DOC-1 | 1.2 |
| DES-1, DES-2 | 3.3a, 3.3b |
| DES-3, DES-4, DOC-7 | 3.4 |
| DES-5 | 3.1a, 3.1b, 3.2 |
| DES-6 | 3.5 |
| DES-7 | 4.5, 3.2 |
| DES-8 | 2.3 |
| DES-10 | 6.6 |
| DES-12 | 6.1, 1.6 |
| DES-13 | 6.8 |
| DES-14 | 6.11 |
| DES-15 | 2.2a, 2.2b |
| DES-16 | 7.10 |
| DES-17 | 2.2b |
| DES-18 | 7.2, 7.3, 7.10 |
| DES-19 | 7.2, 7.10 |
| DES-20 | 7.2 |
| DES-21 | 7.2, 7.3, 7.10 |
| DES-22 | 3.7a, 7.10 |
| DES-23 | 3.7a, 3.7b |
| DES-24 | 4.6e (superseded by DES-40) |
| DES-25 | 4.6a, 4.6d, 4.6e |
| DES-26 | 3.7a |
| DES-27 | 4.6b, 4.6d, 4.6e |
| DES-28 | 3.7a, 4.6e |
| DES-29 | 3.3b, 3.5, 3.4, 3.2, 4.6b, 4.6e |
| DES-30 | 3.3b, 3.4, 3.7a, 4.1 |
| DES-31 | 2.1a, 2.2b, 3.1b, 3.8, 3.9 |
| DES-32 | 3.9 |
| DES-33 | 3.2, 3.9 |
| DES-34 | 3.4 |
| DES-35 | 3.1a, 3.5 |
| DES-36 | 4.6d |
| DES-37 | 4.6a, 4.6c, 4.6d, 4.6e |
| DES-38 | 4.6a, 4.6c, 4.6d, 4.6e |
| DES-39 | 4.6c |
| DES-40 | 4.6b, 4.6d, 4.6e |
| DES-41 | 4.6a, 4.6b, 4.6e |
| DES-42 | 4.6c |
| DES-43 | 4.6c, 4.6e |
| DES-44 | 4.6a, 4.6b, 4.6c, 4.6d, 4.6e |
| DES-45 | 2.2a, 2.2b |
| DES-46 | 2.2a, 7.9, 7.10 |
| DES-47 | 2.2b |
| DES-48 | 7.10 |
| DES-49 | 2.2b, 3.9 |
| DES-50 | 0.2, 0.3, 1.6, 1.2, 6.1, 6.21, 6.15, 4.3 |
| DES-51 | 1.6, 2.1a, 3.9, 4.6e, 6.21, 7.6, 7.9, 7.10; Instructions G2, G5 and P11 |
| DES-52 | 4.6e |
| DES-53 | 4.6a, 4.6c, 4.6d, 4.6e |
| DES-54 | 4.6a, 4.6b, 4.6c, 4.6d, 4.6e, 4.6.G |
| DES-55 | 3.7a, 4.6b, 3.G; Plan 3.10 has no chunk |
| DES-56 | 2.1b, 2.2b, 3.3b, 3.2, 3.6, 3.7b, 3.9 (the porting conventions of "How to Run a Chunk") |
| DES-57 | 0.1, 2.1b, 3.1a, 3.3b, 3.2 |
| DES-58 | 6.21, 7.2; Plan 3.1 and 3.3 |
| DES-59 | 3.3b, 3.5, 3.2, 3.7a, 4.1 (`onStart` once per attempt; the terms activation, attempt, pass) |
| DES-60 | 4.6b |
| DES-61 | 3.7a, 4.6c, 4.6e |
| DES-62 | 7.10 (rule C7), 4.6c, 7.9; Plan 4.7 states the reason and its chunk does not change |
| DES-63 | 2.2a (the third job kind), 2.2b, 3.9 |
| DES-64 | 2.1a (`FailureCause` and the `source` argument), 2.2b, 3.1a (`getParentSequence`), 3.1b, 3.8, 3.2, 3.9; Instructions G5 |
| DES-65 | 2.2a, 7.10 (rule C8, withdrawn by DES-71), 7.9 |
| DES-66 | 3.3b, 4.6b, 4.6d, 4.6e |
| DES-67 | 0.3, 0.1, 1.6, 1.2, 6.1, 6.21, 6.15, 4.3; Instructions G2 and G3 |
| DES-68 | 3.3a, 3.3b, 3.5, 3.4, 3.2, 3.6, 3.9 |
| DES-69 | 0.3 (the twelve `defined_*` tests), 1.6, 2.2a, 3.1b; Plan 3.10 and 7.11 have no work of their own for it |
| DES-70 | 0.3, 2.1b, 4.6c, 6.1, 6.21, 7.2, 7.10 |
| DES-71 | 2.2a, 4.6c, 7.2, 7.9, 7.10 |
| DES-72 | 3.1b (`SequenceTimerAction`), 3.8 (`Sequence.fail`), 3.9, 3.5, 3.4, 7.4 |
| DES-73 | Gates of 2.1a, 2.1b, 2.3, 3.1b, 3.2, 3.3b, 3.4, 3.5, 3.6, 3.7b, 4.5, 6.2, 6.6, 6.10, 6.15, 7.4, 7.6, 7.8, 7.11; dependencies of 2.2a and 4.6d; 3.1a, 4.6a, 4.6c, 4.6e |
| DOC-6 | 0.1, 0.2 |
| DOC-10 item 1 | 3.8, 3.9. The finding's decision to drop the failure handler is reversed: the handler is restored (Plan 3.9) |
| PERF-1 | 6.20 |
| PERF-2 | 2.4 |
| PERF-3 | 6.10 (the limits are in Instructions P9; the chunk records the measured inlining) |
| PERF-4 | Deferred: future work (Plan 6.13 Tier 4) |
| PERF-5 | Deferred: future work (Plan 6.13 Tier 2) |
| PERF-8, READ-5 | 6.21 |
| READ-1 | 3.1b, 7.4 |
| READ-2 | 2.2a, 6.8 |
| READ-3 | 3.3a |
| READ-4 | 1.4, 2.2a |
| READ-6 | 3.1a, 2.1a, 2.3, 3.8 |
| Withdrawn: BUG-5, BUG-9, PERF-7; PERF-6 reduced to the wording of Plan 5.1 | none |
| Rejected: READ-7, READ-8 | none |

## Parallelism Map

Generated from the "Depends on" fields: each chunk is in the earliest wave its dependencies allow. All chunks in a wave are independent of each other, but chunks that edit the same file must still be done one after another. The "Depends on" fields are authoritative; regenerate this table if they change.

When working on one chunk at a time, ignore the waves and follow the order of this document, which satisfies every dependency.

| Wave | Chunks | Same file: do one after another |
|---|---|---|
| 1 | 0.3 | — |
| 2 | 0.1, 0.2, 1.3, 1.4 | — |
| 3 | 1.6, 1.2, 1.1, 6.20 | 1.6, 1.2 (`DynamicFilter.java`); 1.6, 6.20 (`ReviewBenchmarks.java`) |
| 4 | 1.G, 6.5, 6.1 | 6.5, 6.1 (`ReviewBenchmarks.java`); 6.5, 6.1 (`SignalAdapter.java`) |
| 5 | 6.6, 6.21, 6.12 | — |
| 6 | 6a.G, 2.3 | — |
| 7 | 2.1a, 2.2a, 2.4 | 2.2a, 2.4 (`KiePackagesBuilder.java`); 2.1a, 2.2a (`LogicGate.java`); 2.1a, 2.2a (`Sequence.java`) |
| 8 | 2.1b | — |
| 9 | 2.2b, 4.2 | — |
| 10 | 2.G | — |
| 11 | 3.1a, 4.7 | — |
| 12 | 3.1b, 6.8 | — |
| 13 | 3.3a, 3.8, 4.5 | 3.3a, 3.8, 4.5 (`Sequence.java`) |
| 14 | 3.3b, 3.6 | — |
| 15 | 3.5, 3.4 | 3.5, 3.4 (`Sequence.java`) |
| 16 | 3.2 | — |
| 17 | 3.7a, 3.9, 4.1, 4.3 | 3.7a, 3.9 (`ConditionalSignalCounter.java`); 3.7a, 3.9 (`LogicGate.java`); 4.1, 4.3 (`PhreakSequencerSubsequenceTest.java`); 3.7a, 3.9 (`Sequence.java`) |
| 18 | 3.7b | — |
| 19 | 3.G | — |
| 20 | 4.G, 6.11, 7.4 | 6.11, 7.4 (`Sequence.java`) |
| 21 | 6.2, 6.15, 7.1 | 6.2, 7.1 (`LogicGate.java`) |
| 22 | 6.10, 7.2 | 6.10, 7.2 (`LogicGate.java`) |
| 23 | 6b.G, 7.3 | — |
| 24 | 7.10, 7.6, 7.11 | 7.6, 7.11 (`DynamicFilter.java`); 7.10, 7.6, 7.11 (`Sequence.java`) |
| 25 | 7.8 | — |
| 26 | 7.9 | — |
| 27 | 7.G | — |
| 28 | 4.6a | — |
| 29 | 4.6b, 4.6c | 4.6b, 4.6c (`KiePackagesBuilder.java`); 4.6b, 4.6c (`PatternDSL.java`); 4.6b, 4.6c (`ViewPatternBuilder.java`) |
| 30 | 4.6d | — |
| 31 | 4.6e | — |
| 32 | 4.6.G | — |
| 33 | 6.14, 5.5 | — |
| 34 | 5.1 | — |
| 35 | 5.G | — |
