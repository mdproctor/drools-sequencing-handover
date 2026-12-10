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

- The implementation branch's three fix commits have different hashes from `analysis/fix/sequencing-review-bugs` (they were cherry-picked). G1 baseline since 1.6 is 306 tests, 1 skipped (`drools-model-compiler` 219; `test-compiler-integration` 87, 1 skipped); the Breakdown's "299" predates `ZeroAllocationTest` and the tests of 1.6. Verified by the G1 run. [0.3, 0.2, 1.6]
- The test fixture `AlphaConstraint.getRequiredDeclarations()` returns `new Declaration[0]`, and `DynamicFilter.assertObject` calls it on every delivery until 1.2: 16 bytes per signal that C1 never removes and C2 removes only some of the time. Since 1.6 the alpha case of `ZeroAllocationTest` fails on some default-JVM runs (66,672, 155,488 or 1,600,000 bytes) and passes on others; `-XX:+LogCompilation` hides the failure. Before blaming the engine, run C1 only: exactly 1,600,000 bytes is the fixture. Verified by C1 runs with and without a non-allocating constraint. [0.2, 1.6]
- `SequenceNodeMemory.getActiveDynamicFilter` sets the filter's mask bit on every call, and `Sequence.deactivateSignalAdapter` calls it before removing, so deactivation sets and then clears the bit. Since 1.6 a filter is active exactly when its bit is set; `getActiveFilterMask()[adapterIndex]` is what tests assert on. Verified by reading `Sequence.deactivateSignalAdapter` and by `PhreakSequencerActivateDeactivateStepTest`. [1.6]

## Traps

Mistakes that were made, or nearly made, and how to avoid each.

- A benchmark that runs a session must have a logback configuration with a level above DEBUG on the classpath, or each operation logs agenda state to stdout and the figure is about 40 times too low with no error; `run.sh` writes `target/logback.xml` for this. Verified: 14,317 ops/s without it, 670,079 with it. [0.1]
- `-DargLine=...` never reaches the surefire fork here (`kie-parent` hard-codes `<argLine>`), and the run passes as if the flag had applied. Pass JVM flags to a test run with `JAVA_TOOL_OPTIONS`, and check `java.vm.info` in the surefire XML report. Verified: `-DargLine=-Xint` ran in "mixed mode". [0.2]
- In an allocation measurement, build the test's own objects before the first counter read: `new BEvent(i, "b")` inside the window added 40 bytes (the event and the boxed `Integer`). [0.2]
- The `~/.m2` 999-SNAPSHOT jars of drools-core and drools-base are older than the module output of this checkout (the jar's `SequenceNodeMemory` lacks members of the fix commits). Any classpath built for a run puts `target/classes` of each module first, and a test run of one module always uses `-am`: `mvn -pl drools-test-coverage/test-compiler-integration surefire:test` without it runs against the stale jars and gives false results (in 1.6, a counter of 0). Verified with `javap` on both, and by the contradictory runs. [0.1, 1.6]

## Performance

What was measured: which changes moved a benchmark or the allocation test and by how
much, and patterns that cost more than they looked.

- Baseline of the PR base, JDK 21.0.12, Apple M2: `signalThroughput` 645,369 ops/s, `stepTransition` 479,997, `stepCorrelation` 1,059,071 / 686,352 / 11,113 (1 / 100 / 10,000 tuples); the full table is `sequencing-review-bench/baseline.txt`. `betaFilterLinear` at 100 tuples is 245.6 ns/op here, above the 183 to 199 of the review's machine: compare with the file, not the Plan's figures. [0.1]

## Working method

What made a chunk go smoothly or badly: commands, build order, what to read first, where
a search was misleading.

- `./sequencing-review-bench/run.sh` only works after the modules it compiles against are built (since 0.1: `drools-model-compiler` and what it depends on, not only `drools-base`); the G1 suite command compiles them, so run G1 first. Its `target/` is git-ignored. Verified by running it. [0.3, 0.1]
- To show that a zero-allocation result is not the JIT's doing, run the case with `JAVA_TOOL_OPTIONS=-XX:TieredStopAtLevel=1` (C1 removes no allocation); `-XX:-DoEscapeAnalysis -XX:-EliminateAllocations` was not enough to make C2 keep the fixture's empty array. [0.2]
- A full `run.sh` (all 25 benchmark rows) takes about 12 minutes; run it in the background and poll the log. A single benchmark with `-f 1 -wi 1 -i 1` takes about 15 seconds including the Maven classpath step. [0.1]
- A benchmark's `@TearDown` that compares completions with operations is how to know a session benchmark ran its sequence; it failed correctly when a filter was made unmatchable (`operations 1426539, completions 0`). Copy it into every later session benchmark. [0.1]
- `SessionSupport` has one method and no filter helper; its first caller (2.1b) builds each filter as `new Pattern(0, new ClassObjectType(type), text)` with `addConstraint(new SessionSupport.AlphaConstraint(...))`. [0.1]
- Any step that needs a git write in `drools/` (cherry-pick, commit) is the person's: stop and ask rather than run it. [0.3]

## Reported document faults

Faults reported and not yet corrected in the documents. Remove a line when a
`git pull` brings the correction.

- reported: Plan's table of mutable fields, `SequenceNodeMemory` row, says `delivering` and `pendingRemoval` live "until 6.13 Tier 1 deletes them"; Plan 1.6, 6.13 Tier 1, 6.1 and Breakdown 1.6 keep them, and so does the code. [1.6]
- reported: Breakdown 0.3 step 1 tells the assistant to cherry-pick the fix commits, but CLAUDE.md section 7 forbids commits in `drools/`. [0.3]
