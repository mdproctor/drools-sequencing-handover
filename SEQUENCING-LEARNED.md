# Learned notes

Standing guidance that earlier chunks earned. `CLAUDE.md` imports this file, so every
session starts with it. The journal is the record of what happened in each chunk; this
file is what to do differently because of it.

**It is revised at the end of every chunk** (`CLAUDE.md`, section 5, "After the gates"). The rules:

- A note is a rule or a fact that will change what a later session does. "Chunk 2.3 is
  done" is not a note. "`SequenceMemory` accessors take the gate, not its index, since
  2.3: every sketch in the Plan before 2.3 shows the old form" is.
- Every note ends with the chunk that taught it, in brackets: `[2.3]`. The journal entry
  of that chunk holds the detail.
- Edit, merge and delete. A note that a later chunk made untrue is removed, not
  contradicted by a second note. Keep the file under about 60 notes; when it grows past
  that, merge the ones that say the same thing.
- A note never overrides the Plan, the Instructions, a gate or a chunk's steps. If what
  was learned contradicts a document, the document has a fault: report it and write the
  note as "reported: ..." until the document is corrected.
- A note records what was verified, by a test, a search or a reading of the code, and
  says which. A guess does not go in.
- The person running the work reads the diff of this file with each report and may
  change or remove a note.

## How the code really is

Facts about the code as built that differ from what the Plan's sketches show, or that the
Plan does not mention.

- The implementation branch's three fix commits have different hashes from `analysis/fix/sequencing-review-bugs` (they were cherry-picked). G1 baseline since 6.1 is 367 tests, 1 skipped (`drools-model-compiler` 221, including the 2 of `PatternDSLSequenceZeroAllocationTest`; `test-compiler-integration` 146, 1 skipped; `GatesTest` 45, `PhreakSequencerOutputFanOutTest` 15, `SequencingReviewReproducerTest` 42). The Breakdown's "299" predates `ZeroAllocationTest` and the tests of 1.6, 1.2, 1.3 and 1.1. `CombinedConstraintTest` is in `drools-base` and is not part of the suite. Verified by the G1 run. [0.3, 0.2, 1.6, 1.2, 1.3, 1.1, 1.G, 6.20, 6.1]
- Since the person's commit `ee24a073df3` (a proposed 1.2 correction, not a chunk), `DynamicFilter`'s beta loop calls `BetaConstraint.isAllowedLeft(context, tuple, handle, valueResolver)` once per adapter and `betaContextEntry.resetTuple()` after the walk. `isAllowedLeft` is a default method on the interface; `LambdaConstraint` and `CombinedConstraint` override it. Plan 1.2 and 6.15 were corrected for it (`ed20667`); Plan 6.1's sketch was not, and 6.1 kept the code's form. Verified by reading the phase diff and the Plan. [1.G, 6.1]
- Since 1.2 `DynamicFilter` calls `getRequiredDeclarations()` only in its constructor, so the test fixture `AlphaConstraint`'s `new Declaration[0]` is off the path and both zero cases of `ZeroAllocationTest` measure 0 under C1 too; the 1.6 intermittency (some default-JVM runs at 66,672 to 1,600,000 bytes) is gone. If a zero case fails again, run it C1 only first: a figure that is an exact multiple of the signal count (16 or 40 bytes per signal) is a per-signal object, not JIT noise. Verified: old engine C1 alpha 1,600,000 and beta 4,000,000; new engine 0 and 0 under C1 and in three default runs. [0.2, 1.6, 1.2]
- Since 1.G, `ZeroAllocationTest.insertThatCompletesAOneStepSequenceAllocatesNoMoreThanOnThePrBase` asserts at most 512 bytes per insert that completes the sequence. Before 1.G it asserted nothing. After Phase 1 it measured 496, so the headroom is 16 bytes: one new object per completion on that path fails it. To read the current figure, set the constant to 0 for one run; the failure message prints it. Verified by that run, with the file restored and checked with `cmp`. [1.2, 1.G]
- `CombinedConstraint` treats a child as beta when it is `instanceof BetaConstraint`, and every `MutableTypeConstraint` is one, including the test `AlphaConstraint` and `XpathConstraint`, whose `createContext()` throws. Since 1.2 the child contexts are built in `CombinedConstraint.createContext()`, at filter construction, so such a child in a mixed step fails at activation. A test's alpha child of a mixed step must not be a `BetaConstraint`: `new NegConstraint(false)` passes every non-negated handle. Verified by reading and by `ZeroAllocationTest`. [1.2]
- Since 6.1 `DynamicFilter` holds `SignalAdapter[] adapters`, `size`, `registered` and `lowestFreed`; tests read it through `slotsInUse()` and `adapterAt(int)`, and an adapter's package-private `slot` by reflection (`SequencingReviewReproducerTest.slotOf`, `assertSlotsClosed`). The walk reads the `adapters` field on every pass; holding it in a local is still correct only because a removed adapter is stamped `UNREGISTERED` (mutant passed every test). 6.21 deletes `UNREGISTERED`: from then on the field read is load-bearing, and `bug11_slotsFreedAfterTheArrayGrewInsideADeliveryAreFreedForTheOuterWalk` is the test that must catch a local. Verified by mutation. [6.1]
- `SequenceNodeMemory.getActiveDynamicFilter` sets the filter's mask bit on every call, and `Sequence.deactivateSignalAdapter` calls it before removing, so deactivation sets and then clears the bit. Since 1.6 a filter is active exactly when its bit is set; `getActiveFilterMask()[adapterIndex]` is what tests assert on. Verified by reading `Sequence.deactivateSignalAdapter` and by `PhreakSequencerActivateDeactivateStepTest`. [1.6]

- `LogicGate`'s constructor rejects only more than 64 inputs; a zero-input gate gets `allMatched == 0`, on which `Gates.nand` is false and `Gates.nor` true. Plan 1.3's "`allMatched` is non-zero" holds for the topologies built, not by construction. `LogicGate` has no `allMatched` accessor, so a test cannot read it without a change to that file. Verified by reading `LogicGate`'s constructor and a search. [1.3]

- A gate without `statusCanRevert` clears its own register and matched flag when it propagates (`LogicGate.propagate` → `resetPrior` → `resetLogicGateMemory`), so a test cannot assert "matched" on a gate after it propagated: assert what its output received. Verified by the failing first version of a 1.1 test. [1.1]
- Since 6.20 a `LogicGate` built with a `LongBiPredicate` is `CUSTOM` and still calls it through `matches`; only the op constructors (`LogicGate.AND` .. `NAND`) take the switch, and `KiePackagesBuilder` uses only those. A hand-wired test or benchmark that should exercise the switch must use an op constructor. A method added under a hot method is declared `final` when nothing overrides it: G3 counts a non-final method of the non-final `LogicGate` as a virtual site, and the Plan's dispatch counts assume a direct call. `matches` is `final` for this reason (`consume` 10 sites by G3's rule after 6.20, 11 before; 9 since 6.6, `clearInputBit` 6). Verified with `javap -c` and by reading. [6.20, 6.6]
- Since 6.5 `SignalProcessor.consume` takes `long signalBitMask`, and an `int` argument widens silently and is read as a mask (index 1 = mask 1, index 2 = mask 2, index 3 is not a mask). `clearInputBit` still takes an index. The bench prototypes `PredicateGate` and `SwitchGate` take `long signalBitIndex` and still shift; `PlanSwitchOutput` and `FastPathOutput` pass their `int` index to the real `LogicGate.consume`, which is correct only while every benchmark target is bit 1. A new test or benchmark that drives a gate directly passes `1L << (bit - 1)`. Verified by reading after the G1 run. [6.5]
- Gates and output processors can be unit-tested without a session: `new SequenceMemory(null, null, null, new SignalAdapter[1], new SignalAdapter[1], new long[gates], new long[0])` with a null `ValueResolver`, a parent with `new int[0]` filters and N input gates, and a `SignalProcessor` subclass as output that records the gate index. Holds while no timer or adapter activation is reached. Verified by `PhreakSequencerOutputFanOutTest`. [1.1]

## Traps

Mistakes that were made, or nearly made, and how to avoid each.

- A benchmark that runs a session must have a logback configuration with a level above DEBUG on the classpath, or each operation logs agenda state to stdout and the figure is about 40 times too low with no error; `run.sh` writes `target/logback.xml` for this. Verified: 14,317 ops/s without it, 670,079 with it. [0.1]
- `-DargLine=...` never reaches the surefire fork here (`kie-parent` hard-codes `<argLine>`), and the run passes as if the flag had applied. Pass JVM flags to a test run with `JAVA_TOOL_OPTIONS`, and check `java.vm.info` in the surefire XML report. Verified: `-DargLine=-Xint` ran in "mixed mode". [0.2]
- `CombinedConstraint.getRequiredDeclarations()` runs the children's declarations through `distinct()`, and `Declaration.hashCode` dereferences the pattern and the read accessor: a test constraint that returns `new Declaration()` gives an NPE in a step of two or more constraints. Use `new Declaration("a", new PatternExtractor(type), new Pattern(0, type))`. Verified by the NPE in the first G1 run of 1.2. [1.2]
- In an allocation measurement, build the test's own objects before the first counter read: `new BEvent(i, "b")` inside the window added 40 bytes (the event and the boxed `Integer`). [0.2]
- The `~/.m2` 999-SNAPSHOT jars of drools-core and drools-base are older than the module output of this checkout (the jar's `SequenceNodeMemory` lacks members of the fix commits). Any classpath built for a run puts `target/classes` of each module first, and a test run of one module always uses `-am`: `mvn -pl drools-test-coverage/test-compiler-integration surefire:test` without it runs against the stale jars and gives false results (in 1.6, a counter of 0). Verified with `javap` on both, and by the contradictory runs. [0.1, 1.6]

## Performance

What was measured: which changes moved a benchmark or the allocation test and by how
much, and patterns that cost more than they looked.

- Baseline of the PR base, JDK 21.0.12, Apple M2: `signalThroughput` 645,369 ops/s, `stepTransition` 479,997, `stepCorrelation` 1,059,071 / 686,352 / 11,113 (1 / 100 / 10,000 tuples); the full table is `sequencing-review-bench/baseline.txt`. `betaFilterLinear` at 100 tuples is 245.6 ns/op here, above the 183 to 199 of the review's machine: compare with the file, not the Plan's figures. [0.1]
- Removing an allocation that C2 already escape-analyses away does not move a micro-benchmark: after 1.2 `betaFilterLinear` at 100 tuples was 253.4 ± 152.3 ns/op in a short run, against 245.6 ± 6.2 (one monomorphic constraint class). The evidence for such a change is the C1 zero-allocation run, not the benchmark. [1.2]

- 6.1 as specified (adapter array) fails G10 on `stepCorrelation` 10,000 (8,100 against 11,113 ± 310; HEAD 10,650) and `betaFilterLinear` 1 (9.9 against 8.52 ± 0.34), although `betaFilterLinear` 10,000 halves. The session walk's cost is the load chain from each adapter to its tuple; under G1 the list got those objects laid out in walk order, the array does not (equal under Epsilon GC). A micro-benchmark whose objects sit in allocation order does not predict the session: check `stepCorrelation` 10,000 for any change to the walk or to adapter layout. A prototype with parallel `stamps` and `anchors` arrays (journal 6.1, Open) gives +20% there but fails `stepTransitionPr` and the 1-tuple row. Verified by A/B runs, async-profiler and an Epsilon run. [6.1]
- G10 at the end of Phase 1 passed all 25 rows. `stepCorrelation` (10,000 tuples) is the closest to its limit: 10,513.7 ± 561.9 against 11,112.8 ± 310.1, so 599 ops/s worse against a limit of 872. A run with smaller error terms can fail it; check that row first at every phase gate. Verified by the full `run.sh` of 1.G. [1.G]

## Working method

- G11 step 3: for a method's bytecode size, take the offset of its last instruction in `javap -c -p` and add 1 (every hot method ends in a one-byte `return` or `athrow`). The figures at the end of Phase 1 are in the 1.G journal entry; the largest was `LogicGate.consume` at 174, 165 since 6.20 and 6.5, 167 since 6.6 (`LogicGate.matches` is 156); `DynamicFilter.assertObject` 169 since 6.1, 159 before. Only locals in slots 0 to 3 have one-byte loads and stores; a `long` parameter takes two slots and pushes later locals past 3. So removing instructions does not always shrink a method: in 6.6, caching a getter result in a local (slot 5) to remove one of two calls grew `consume` and `clearInputBit` by 2 bytes each. Read the size, do not predict it. Verified with `javap` after G1. [1.G, 6.20, 6.5, 6.6, 6.1]

What made a chunk go smoothly or badly: commands, build order, what to read first, where
a search was misleading.

- `./sequencing-review-bench/run.sh` only works after the modules it compiles against are built (since 0.1: `drools-model-compiler` and what it depends on, not only `drools-base`); the G1 suite command compiles them, so run G1 first. Its `target/` is git-ignored. Verified by running it. [0.3, 0.1]
- To show that a zero-allocation result is not the JIT's doing, run the case with `JAVA_TOOL_OPTIONS=-XX:TieredStopAtLevel=1` (C1 removes no allocation); `-XX:-DoEscapeAnalysis -XX:-EliminateAllocations` was not enough to make C2 keep the fixture's empty array. [0.2]
- To show a new test catches what the chunk fixes, write the HEAD version of each engine file over it with `git show HEAD:<path> > <path>` (copies kept in the scratchpad), run the test, copy back and `cmp`; no stash or checkout, which are git writes. The next `-am` run rebuilds `target/classes`. A mutation (one line changed with `sed` on a scratchpad copy) is run with `-Dmaven.test.failure.ignore=true` so that both modules report. After any such run `target/classes` holds the mutant: run G1 again on the restored sources before G2, G3 or a benchmark. Assert the mutation's target string occurs once: in 6.1 a replace of `continue;` hit `sweepRetired` instead of the walk. A mutant that survives is either a gap or a guard elsewhere: find which by reading before adding a test. Verified in 1.6, 1.2, 6.5 and 6.1. [1.6, 1.2, 6.5, 6.1]
- To prove a change touches no code (a comment trim, a Javadoc edit), write the HEAD sources to the scratchpad with `git show HEAD:<path>`, compile both sets with `javac -nowarn -g:none -cp drools-base/target/classes:<kie-api jar>` and `cmp` the class files: without debug info a comment-only change gives byte-identical classes, including nested ones. Run it after G1, which builds `target/classes`. Verified: eight identical classes. [1.4] The same `javac` of the HEAD source gives G3's "before" call sites (`javap -c -p` on the scratchpad class), with no need to catch `target/classes` before the build. [6.20]
- To find where a benchmark lost time: an A/B on the same machine and day, with HEAD's sources written over the change (as for the "before" test runs), built with `mvn -o -q -pl drools-model/drools-model-compiler -am compile`, and run between two runs of the change, so drift shows. Experiment variants are single-file copies in the scratchpad. async-profiler is installed (`/opt/homebrew/lib/libasyncProfiler.dylib`): `-prof "async:libPath=...;output=jfr;dir=..."` then `jfrconv --lines -o collapsed`; the agent has no `lines` option, and 1 ms sampling disturbs the score (use the profile, not the figure). `-jvmArgsAppend '-XX:+UnlockExperimentalVMOptions -XX:+UseEpsilonGC -Xms12g -Xmx12g'` separates object layout from code. Verified in 6.1. [6.1]
- A full `run.sh` (all 25 benchmark rows) takes about 12 minutes; run it in the background and poll the log. A single benchmark with `-f 1 -wi 1 -i 1` takes about 15 seconds including the Maven classpath step. [0.1]
- A benchmark's `@TearDown` that compares completions with operations is how to know a session benchmark ran its sequence; it failed correctly when a filter was made unmatchable (`operations 1426539, completions 0`). Copy it into every later session benchmark. [0.1]
- `test-compiler-integration` has JUnit 5 params (`@ParameterizedTest`, `@MethodSource`) through `junit-jupiter`; a `Stream<Arguments>` source whose first argument is a row label, with `name = "{0}"`, is how 1.3 drove a truth table through two gate functions. Verified by the G1 run (`GatesTest` 31). [1.3]
- `SessionSupport` has one method and no filter helper; its first caller (2.1b) builds each filter as `new Pattern(0, new ClassObjectType(type), text)` with `addConstraint(new SessionSupport.AlphaConstraint(...))`. [0.1]
- G6 step 5: list every added comment with `git diff HEAD -U0 | grep -E '^\+\s*(//|/\*|\*)'` and judge each line, including on fields; in 6.1 a pass over the comments one remembered writing missed a "what" comment on `size` and one on `addSignalAdapter`. Verified by the person's review. [6.1]
- Any step that needs a git write in `drools/` (cherry-pick, commit) is the person's: stop and ask rather than run it. [0.3]

## Reported document faults

Faults reported and not yet corrected in the documents. Remove a line when a
`git pull` brings the correction.

- reported, decision pending before 6a.G: Plan 6.1 as specified fails G10 on two rows; 6.21 and 6.12 do not change the walk. The evidence and a measured alternative are in the 6.1 journal entry, Open. [6.1]
- reported: Plan 6.1's sketch of the beta loop still shows `updateFromTuple` then `isAllowedCachedLeft`; the code, Plan 1.2 and Plan 6.15 have `isAllowedLeft` and the `resetTuple()` after the walk. [6.1]
- reported: Plan's table of mutable fields, `SequenceNodeMemory` row, says `delivering` and `pendingRemoval` live "until 6.13 Tier 1 deletes them"; Plan 1.6, 6.13 Tier 1, 6.1 and Breakdown 1.6 keep them, and so does the code. [1.6]
- reported: Plan 1.2 says a `DynamicFilter` is "node-level and shared by every left tuple"; it is per node memory, so per session (`SequenceNodeMemory.getActiveDynamicFilter`, dropped by `reset()`). The safety conclusion holds. [1.2]
- reported: Plan 6.20's sketch has `public boolean matches(long current)`; the code has `public final boolean` at the person's decision (G3's rule, and Plan 5.2's count of 2 dispatches after 6.20). [6.20]
- reported: Breakdown 0.3 step 1 tells the assistant to cherry-pick the fix commits, but CLAUDE.md section 7 forbids commits in `drools/`. [0.3]
- reported: Breakdown 1.1 and Plan 1.1 state that G3 finds `consume` and `clearParentBit` each going from one call site to five; by G3's rule each has 7, because the 5-or-more loop of the Plan's sketch also calls `SignalIndex.getGate()` and `getBitIndex()` (no subclass, cold). Verified with `javap -c`. [1.1]
