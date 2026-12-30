# Sequencing Restoration Plan: Best of Both, Zero Loss

**Role of this document:** it is the specification and the design authority: every signature, class name, ordering rule, final field and validation rule is decided here, and `SEQUENCING-WORK-BREAKDOWN.md` is the implementation plan that applies it.

**Read `SEQUENCING-COMPARISON.md` FIRST.** It explains what's good in the current PR (don't touch), what was removed (must restore), and the hard rules for all code changes. This document assumes you've read it.

**Goal:** Merge the original's full capability set and metal-to-meta performance philosophy with the PR's genuine improvements (bug fixes, hardening, DSL layer, new capabilities). Zero performance regression. Zero capability loss. Architectural coherence throughout.

**Base:** PR #7346 codebase (it has the DSL layer, bug fixes, Phreak lifecycle stubs filled in). Restore into this base.

**How to use this plan:**
- Each phase lists specific changes with file paths, design rationale, and code sketches.
- Follow the phase ordering — later phases depend on earlier ones. Phase 0 comes first: it puts the benchmark, the zero-allocation test and the review's reproducer tests in place before any engine code changes.
- This plan incorporates the findings of `SEQUENCING-REVIEW-FINDINGS.md`. Finding IDs (ACC-n, DES-n, DOC-n, PERF-n, BUG-n) are cited where a design decision rests on one; the findings file holds the traces and measurements.
- For each change, the plan explains what the original did, what the PR did, and what the merged design should be. The merged design is often different from both — it takes the best of each and sometimes adds new optimisations.
- The 17 dimensions of the "Review Dimensions" section below are the design checklist behind the principles; what is run per chunk is the gates the chunk lists.
- If in doubt about whether a change is acceptable, check the "Hard Rules" in `SEQUENCING-COMPARISON.md`. Performance constraints are non-negotiable.

---

## Review Dimensions

Every change — in this plan and in future work on the sequencing engine — is evaluated across these 17 dimensions. They serve as the review checklist for any PR, refactor, or capability addition.

### Performance Dimensions (Metal to Meta)

| # | Dimension | Question to Ask |
|---|-----------|----------------|
| 1 | **Hot-path allocation** | Does this introduce any `new`, lambda, boxing, iterator, or stream on the signal dispatch path? |
| 2 | **Cache locality** | Does this introduce pointer chasing, linked lists, or scattered memory access on a hot path? Are data structures contiguous and prefetcher-friendly? |
| 3 | **JIT compilation** | Does this break monomorphic call sites? Use non-`final` fields where `final` works? Defeat escape analysis? |
| 4 | **Inlining** | Does this add a call site that sees more than two receiver classes, a hot method over 325 bytecodes, or a method that only forwards? (`MaxInlineLevel` is 15 on JDK 14 and later, so depth alone rarely binds; see 6.10.) |
| 5 | **Branch prediction** | Does this put the rare case in the fall-through position? Is the common case an early return? |
| 6 | **Method dispatch** | Does this add virtual dispatch where concrete/static dispatch works? Does it undo unrolled dispatch patterns? |
| 7 | **Data representation** | Does this use object wrappers where primitives work? Collections where arrays work? Modulo where bitmask works? |
| 8 | **GC pressure** | Does this increase young-gen allocation rate during sustained throughput? Does it introduce card-marking overhead? |
| 9 | **Instruction cache** | Does this bloat hot methods with cold code (error handling, diagnostics, rare paths)? Are cold paths factored out? |
| 10 | **Search/index scalability** | Is the cost proportional to matches, not candidates? Does the strategy scale up and down? Is the index maintenance cost zero or near-zero? |

### Design Dimensions (Coherence and Usability)

| # | Dimension | Question to Ask |
|---|-----------|----------------|
| 11 | **Capability completeness** | Is every capability the original supported still achievable? The implementation can — and should — differ when the alternative is cleaner, faster, or simpler. What's non-negotiable is the capability surface, not the code path. |
| 12 | **Capability integration** | Do new and restored features compose without tension? Can loops + timeouts + sub-sequences + counters + reversion + veto all coexist in the same sequence? |
| 13 | **Correctness** | Are bug fixes preserved? Are re-entrancy guards in place? Are bounds checked at construction? Are monotonicity invariants maintained? |
| 14 | **API ergonomics** | Are builders used instead of error-prone multi-arg constructors? Does misconfiguration fail fast with contextual messages? Is the DSL intuitive? |
| 15 | **Execution path structure** | Can someone trace the path from event arrival → constraint → signal → gate → step transition → sequence advancement by reading the code linearly for the common case? Is the hot path visibly separated from cold paths (timers, error handling, diagnostics)? Does delegation clarify the flow or obscure what actually happens? A method chain that bounces through 6 files to do one thing is a design smell regardless of how well-named each method is. |
| 16 | **Readability** | Is naming consistent? Is the state machine lifecycle documented? Are hot/cold field regions visible in the code structure? |
| 17 | **Immutability** | Are runtime structures frozen after build? Do `final` fields enforce it? Is accidental mutation of gate topology, step arrays, or controller state impossible? |

### Decision Principle

**Every change — restoration, improvement, or new addition — must be demonstrably the best design for its context.** "Best" is evaluated across all 17 dimensions, with this hierarchy:

1. **Performance trumps non-performance design choices.** If a cleaner API adds a virtual dispatch to the hot path, the cleaner API loses. If a more readable method structure adds an inlining level that pushes past the JIT budget, the more readable structure loses. Performance is the tiebreaker and the override.

2. **Among performance-equivalent alternatives, prefer the one that scores highest on design dimensions** (execution path clarity, API ergonomics, capability integration, readability).

3. **Neither the original nor the PR is automatically correct.** If the PR found a better way, use it. If the original had a better pattern, restore it. If neither is optimal, design something new. The goal is the best possible design, not loyalty to either codebase.

---

## Terminology

These terms have specific meanings in the sequencing engine. Use them consistently:

| Term | Meaning |
|------|---------|
| **filter** | `DynamicFilter` — the container that holds a constraint and routes matching events to signal adapters |
| **constraint** | `AlphaNodeFieldConstraint` or `BetaConstraint` — the evaluation logic that tests whether an event matches a filter |
| **predicate** (gate) | `LongBiPredicate` — the boolean function on a `LogicGate` that determines if the gate's bitmask satisfies its condition (e.g., `Gates::and`, `Gates::or`). From 6.20 the built-in functions are selected by a `final int op` and evaluated in a `switch`; the `LongBiPredicate` field remains for custom functions |
| **predicate** (loop) | `Predicate<SequenceMemory>` — the condition that determines whether a `LoopController` should repeat |
| **adapter** | `SignalAdapter` — routes a matched event from a `DynamicFilter` to a `LogicGate` at a specific bit index |
| **processor** | `SignalProcessor` — abstract base for anything that consumes a signal: `LogicGate`, `ConditionalSignalCounter`, `TerminatingSignalProcessor`, `VetoSignalProcessor`, `LogicGateOutputSignalProcessor` |
| **gate** | `LogicGate` — evaluates a bitmask of received signals against a predicate to determine if a step condition is met |
| **circuit** | `LogicCircuit` — a group of `LogicGate`s that form one step's signal processing |
| **step** | One stage in a `Sequence` — has a circuit (or sub-sequence, or action) |
| **sequence** | `Sequence` — an ordered array of steps with a controller managing transitions |
| **controller** | `SequenceController` — owns the lifecycle (start/next/end/restart) of a sequence |
| **register** | A slot in a primitive array (`long[]`), or a bit of a `long` bitmask, used to store per-gate or per-counter state — named by analogy with CPU registers |
| **pass** | One run of a sequence from step 0 to completion. A looping sequence makes several passes |
| **slot** | The position in the node-wide data list where the fact matched by one filter is stored, indexed by `filterIndex` |

---

## Performance Principles

Every change in this plan is evaluated against these non-negotiable constraints:

1. **Zero allocation on the signal hot path.** The path `assertObject → DynamicFilter → SignalAdapter → LogicGate → output → Sequence.next` must create no objects. No lambdas, no boxing, no iterators, no streams, no `new` of any kind.

2. **Minimum virtual dispatch.** The hot path currently has 3 virtual calls (SignalProcessor.consume × 2, LongBiPredicate.test). Restored features must not add more unless unavoidable. A call site is profiled by its bytecode position, not per object: a site that every gate executes is shared by all gates, and once it has seen more than two receiver classes it is not inlined (6.9, 6.20).

3. **Register-indexed primitives over objects.** State lives in `long[]`, `long` bitmasks, `int[]` — never in enum arrays, wrapper objects, or collections of state objects.

4. **Lazy allocation for optional features.** Counter memory, job handles, sub-sequence memory — allocated on first use, not eagerly. Null-check is cheaper than empty-array iteration.

5. **Power-of-2 bitmask arithmetic** everywhere a modulo or index wrap is needed.

6. **No method exists solely to redirect to another method.** If a method's only job is to call another method with the same parameters, inline it.

7. **CPU-friendly patterns.** Unrolled dispatch for small fixed-size targets. Fall-through switches. Branch-prediction-friendly hot paths (common case first, rare case in else/default).

---

## Phase 0: Measurement and Regression Tests First

Nothing in the engine changes in this phase. It puts in place what every later gate reads.

### 0.1 Benchmark harness and PR baseline

**Comparison:** Section 3.6
**Instructions:** P1, P2 (the harness itself is not hot-path code)

**Files:** `sequencing-review-bench/` (JMH sources and `run.sh`, which compiles and runs against the module output of the checkout)

**What:** The directory already holds the review's micro-benchmarks: `gatePredicate`, `leafGates`, `outputDispatch`, `betaFilterLinear`, `betaFilterIndexed`, `stepTransitionPr`, `stepTransitionAdapterHoldsFilter`. Add `EndToEndBenchmarks`, driven through `session.insert`, in `Mode.Throughput` with the warm-up, measurement and fork settings of the micro-benchmarks: `signalThroughput` and `stepTransition` (the first two measurements of 5.5) and `stepCorrelation`, one beta-constrained step with 1, 100 and 10,000 waiting left tuples (the end-to-end form of `betaFilterLinear`; it gates 6.13 Tier 4). The other three measurements of 5.5 (sub-sequence, loop, counter) are added by 3.2, 3.3 and 2.1, when the capability exists. Those three have no DSL form until 4.6, so their sequences are hand-wired; they still run in a real session, driven through `session.insert`. The directory therefore gets `SessionSupport`, which builds a STREAM-mode `KnowledgeBaseImpl` wrapped in a `SessionsAwareKnowledgeBase`, a rule with one driving pattern and an empty consequence, `rule.addSequence(sequence)`, `kbase.addPackage(pkg)` and a session, as `AbstractPhreakSequencerSubsequenceTest` does for the tests; it has its own event classes and alpha constraint, because test classes are not on the benchmark classpath. The three benchmarks of this section are built with the DSL. No benchmark that runs a sequence uses `Support.StubSequencerMemory`: the stub has no stack, no sequence memories and no slot list, and exists for the micro-benchmarks, whose gates end in a counting sink and never start, advance or complete a sequence (3.1). A benchmark added by a later section has no figure from the PR base; the section that adds it records its first figures in `baseline.txt` under a heading that names the section, and G10 compares against them from then on. `run.sh` takes the session-level classpath from `mvn dependency:build-classpath` on `drools-model-compiler`. The micro-benchmarks report time per operation (ns/op, lower is better); the end-to-end ones report throughput (ops/s, higher is better); G10 states the pass rule for each. Run everything on the unmodified PR base and record the results in `sequencing-review-bench/baseline.txt`, with the JDK and machine. G10 compares against that file. The micro-benchmarks were measured in review on Corretto 22.0.2, arm64; those figures are quoted in the sections they justify (2.4, 6.13, 6.20) and are re-recorded by this step on the implementation machine.

### 0.2 Zero-allocation test

**Comparison:** Hard Rule 1
**Instructions:** P1

**Files:** `ZeroAllocationTest.java` in the sequencing test directory

**What:** The test of 6.14, written now against the PR base for the alpha path only. Later sections extend it: 1.2 adds the beta path, 2.1 a counter, 3.2 a sub-sequence, 3.7 a recording sequence. G2 runs it on every chunk that touches a hot method.

### 0.3 Defect fixes and benchmarks on the implementation branch

**Comparison:** Section 3.7
**Instructions:** none: prerequisite and tooling files only

**What:** The defects of Comparison 3.7 were fixed on the PR itself, ahead of this plan, in three commits with their regression tests, on branch `fix/sequencing-review-bugs`: `[incubator-kie#7345] fix(sequencing): lost events, stale timer actions and lifecycle leaks found in review` ("the fix commit" in this plan), after it `[incubator-kie#7345] fix(sequencing): one event advances a tuple by at most one step` ("the second fix commit"), and after that `[incubator-kie#7345] fix(sequencing): deliveries that begin inside a delivery` ("the third fix commit"). The implementation branch must contain all three, in that order, before any other section is started. Nothing in this plan re-does those fixes; the sections that redesign the same code (1.6, 3.1, 6.1, 6.15, 6.21) must keep the regression tests passing.

**What the three commits contain:**
- The fix commit: fixes for BUG-1, BUG-2, BUG-3, BUG-4, BUG-7 (empty sequence) and BUG-8.
- The second fix commit: the fix for BUG-10 (one event could advance one left tuple by two steps), with the four `bug10_*` tests in `SequencingReviewReproducerTest`. The invariant it establishes, and what each later section must do to keep it, is in 1.6.
- The third fix commit: the fix for BUG-11 (a delivery that begins inside another delivery to the same node lost events, advanced a tuple twice, or delivered to an adapter that had left its filter), with the six `bug11_*` tests, and twelve `defined_*` tests that pin behaviour which is defined and is not a defect (1.6, 2.2, 3.1, 3.10, 7.11). It replaces the second fix commit's mark with the design of 1.6. It also holds the fix for BUG-12 (after a walk went back over a filter's adapters, one that a nested delivery had reached received the outer event a second time), a fault of an earlier form of the same commit, with the tests `bug12_adapterReachedByANestedEventReceivesTheOuterEventOnce` and `bug12_adapterRegisteredAgainInsideADeliveryDoesNotEndTheWalk`.
- `SequencingReviewReproducerTest` (30 passing, 1 disabled: 19 `bug*` tests, of which one is the disabled test, and 12 `defined_*` tests), `SequencingReviewSessionResetTest` (2 passing), `SequencingReviewPathFlushTest` (4 passing).
- The one disabled test, `bug7_selfTriggeringStepIsRejectedBeforeItStarts`, is enabled by 7.10.

**Measured cost of the third fix commit** (the review's micro-benchmarks, before and after it, on a quiet machine): with 100 adapters on a filter, the loop in which every adapter receives measures 340 ns/op before and 339 to 347 ns/op after, and `betaFilterLinear` (the constraint rejects all but one) 191 to 199 ns/op before and 183 to 184 ns/op after; neither differs by more than the error terms. The walk adds no store and no branch per adapter: an adapter that leaves its filter during a delivery stays linked until the delivery ends, so the walk never has to recover its place (1.6). An earlier form of the commit, which wrote a mark into each adapter an event reached, measured 3.5 to 12 percent slower on these loops and was replaced for that reason. The baseline of 0.1 is taken with all three commits in place, so it includes this cost; the change 1.6 makes for BUG-12 removes the store.

**Still to bring across:** the benchmark directory, which is in the working folder beside `drools/` and not on the implementation branch: `sequencing-review-bench/` (`.gitignore`, `run.sh`, `src/seqbench/ReviewBenchmarks.java`, `src/seqbench/Support.java`). Chunk 0.3 copies it into `drools/`, where `run.sh` expects to be (it takes the directory above itself as the repository), and it is committed with that chunk.

**How the fixes relate to this plan:**

| Fix in the three commits | Later section that builds on it |
|---|---|
| `SequenceMemory.stepEpoch` / `runEpoch`, checked first in both timer actions | 1.5 is done. 2.2 adds `kind` to the same job context |
| `SequenceMemory.cancelDeadline(vr)`, called by `Sequencer.stop`, `Sequence.fail` and `TimeoutController` | 3.1 moves the calls into `Sequence.complete` / `abort`; 3.4 `arm()` uses it |
| `Sequence.start` clears data; constructor rejects zero steps; `clone()` uses a private constructor | 3.1 keeps these as they are |
| `SequencerMemory.isValid()` and the node memory generation | 3.1 keeps both and leaves `reset()` unchanged |
| Filters emptied during a delivery stay linked until it ends | 1.6 replaces the linked list with a mask; the deferred unlinking is removed with the list |
| Second fix commit: an adapter registered while an event is being delivered does not receive that event, through any filter or object type; `DynamicFilter.assertObject` and `addSignalAdapter` take the node's value as an argument and `DynamicFilter` has no mark of its own | The rule stands. The third fix commit replaced what the value is (next row) |
| Third fix commit: `SequenceNodeMemory.deliveryCount`, `deliveryEpoch`, `deliveryMark`, `lastEpoch`, `lastMark`; `beginDelivery(adapterIdx, epoch)` returns the event's mark and `endDelivery(adapterIdx, outerEpoch, outerMark)` restores the delivery it began inside; `delivering[]` is a depth count per alpha adapter; `SequencerMemory.getRegistrationStamp()` (in place of `getDeliveryEpoch()`); every registration takes its own stamp from the same count (`SequenceNodeMemory.nextRegistrationStamp()`); `SignalAdapter.registered(stamp)`, `unregistered()`, `isRegistered()`, `getRegistrationStamp()`, `UNREGISTERED`; an adapter that leaves its filter during a delivery to that object type stays linked, retired, until the outermost such delivery ends (`DynamicFilter.removeSignalAdapter`, `sweepRetired()`, `isEmpty()`; the filter shares the node memory's `delivering` and `pendingRemoval` arrays); `DynamicFilter.assertObject(handle, vr, deliveryMark)` visits every linked adapter and stores nothing in one | 1.6 keeps the count, epoch and mark fields and the depth count around the mask walk, and removes only the unlinking of filters. 6.1 keeps the stamp and the rule, and applies it to an array: a slot freed during a delivery is closed when the outermost delivery ends. 6.15 passes the mark to `assertObjectBeta`. 6.21 passes the stamp to `SignalAdapter.activate` |

## Phase 1: Foundational Performance

These are prerequisites — they fix performance issues in the PR base and restore metal-to-meta patterns before any capability work begins.

### 1.1 Restore unrolled switch in LogicGateOutputSignalProcessor

**Comparison:** Section 3.6 (Performance Regressions, item 1); Section 2.1 (LogicGateOutputSignalProcessor verdict: MIXED)
**Instructions:** P2 (minimum dispatch), P7 (common-case-first), P10 (no linked lists)

**File:** `drools-base/.../signalprocessors/LogicGateOutputSignalProcessor.java`

**What:** Bring back the 1-4 target fall-through switch dispatch with pre-extracted `gate1`/`index1` through `gate4`/`index4` fields. Keep the PR's `clearParentBit()` but extend it for multi-target dispatch (clear all parent gates' bits in the same unrolled pattern).

**Why:** The original pre-extracted fields avoid array indexing. The fall-through switch avoids loop overhead for 2-4 targets and lets one processor feed several parent gates.

**Design:**
```
Constructor: LogicGateOutputSignalProcessor(SignalIndex... signalIndexes)
  - Extract gate1/index1 through gate4/index4 from array
  - Store SignalIndex[] for fallback loop (5+ targets)
  
consume(memory, vr):
  switch (count) {
    case 4: gate4.consume(index4, memory, vr); // fall through
    case 3: gate3.consume(index3, memory, vr);
    case 2: gate2.consume(index2, memory, vr);
    case 1: gate1.consume(index1, memory, vr); break;
    default: for (int i = signalIndexes.length - 1; i >= 0; i--) signalIndexes[i].getGate().consume(signalIndexes[i].getBitIndex(), memory, vr);
  }

clearParentBit(memory, vr):
  switch (count) {
    case 4: gate4.clearInputBit(index4, memory, vr); // fall through
    case 3: gate3.clearInputBit(index3, memory, vr);
    case 2: gate2.clearInputBit(index2, memory, vr);
    case 1: gate1.clearInputBit(index1, memory, vr); break;
    default: for (int i = signalIndexes.length - 1; i >= 0; i--) signalIndexes[i].getGate().clearInputBit(signalIndexes[i].getBitIndex(), memory, vr);
  }
```

`clearParentBit` keeps the PR's `(SequenceMemory, ValueResolver)` signature: `clearInputBit` can propagate and needs the resolver. 

**Delivery order (decided).** Targets are delivered to last to first, in the reverse of the constructor's argument order, for every count: the fall-through switch does that for one to four targets, as the original did, and the loop for five or more runs from the last index down so that it agrees. `clearParentBit` uses the same order. The order is observable, because a delivery can make a parent match and propagate before the next parent is reached, so it is fixed and tested. The circuit builder (7.2) orders the constructor arguments so that the parent with the lowest gate index is delivered to first.

**Expected dispatch count (G3):** `consume` and `clearParentBit` each go from one call site to seven (four unrolled `LogicGate` calls, and in the 5-or-more loop `SignalIndex.getGate()`, `SignalIndex.getBitIndex()` and the `LogicGate` call); one of them executes for a one-target processor. The two `SignalIndex` accessor calls have no subclass and run only on the cold path (five or more targets).

**Performance gain:** Restores fan-out to 2-4 parents without extra processor objects. The one-target path must stay as cheap as today: the PR already calls its single target directly through two final fields, and the `outputDispatch` benchmark shows the switch neither gains nor costs anything measurable for one target (6.03 ns against 6.11 ns, error ±0.2; ACC-11). All `gateN`/`indexN` fields and `count` are final. Nothing builds a multi-target processor today; the circuit builder of 7.2 (fan-out) is the first user. Fan-out is a capability of the original and is kept: after 7.9 the builder is the only way to reach it.

**Tests:** a processor with two targets sets a bit in each parent and `clearParentBit` clears both; a processor with two targets and one with five each deliver to the last constructor argument first.

### 1.2 Cache ContextEntry in DynamicFilter for beta constraints

**Comparison:** Section 3.6 (Performance Regressions, item 2); Section 2.4 (DynamicFilter verdict: GENUINE HARDENING)
**Instructions:** P1 (zero allocation)

**File:** `drools-base/.../DynamicFilter.java`

**What:** The PR creates `betaConstraint.createContext()` on every `test()` call — object allocation in the hot path. Cache the `ContextEntry` as a field on DynamicFilter, created once when the constraint is set.

**Design:**
```
Field: private final boolean hasDeclarations;                    // constraint.getRequiredDeclarations().length > 0, computed once
Field: private final BetaConstraint<ContextEntry> betaConstraint;  // the constraint, cast once; null when !hasDeclarations
Field: private final ContextEntry betaContextEntry;               // null when !hasDeclarations

Constructor: if hasDeclarations → the constraint must be a BetaConstraint (else IllegalStateException, as test() throws today);
             betaConstraint = the cast constraint; betaContextEntry = betaConstraint.createContext();

beta path of assertObject, per adapter:
  if (betaConstraint.isAllowedLeft(betaContextEntry, anchorTuple, factHandle, valueResolver))
      current.receive(valueResolver, factHandle);
after the walk:
  betaContextEntry.resetTuple();     // the filter outlives every left tuple; don't keep the last one reachable
```

**`BetaConstraint.isAllowedLeft`:** A default method that fills the context from the tuple and calls `isAllowedCachedLeft`: one call per adapter replaces the two (`updateFromTuple` + `isAllowedCachedLeft`). `LambdaConstraint` overrides it and calls its evaluator with the tuple directly — no context store, no allocation — because filling the context costs two barriered reference stores per tuple into a long-lived object, while the per-call context of the PR was scalar-replaced by C2 and cost nothing. `CombinedConstraint` overrides it and passes the tuple to each child through the child's own `isAllowedLeft`, with the per-child contexts of `CombinedContextEntry`. `isAllowedCachedRight` is the opposite direction and `CombinedConstraint.isAllowedCachedRight` throws (DOC-1).

**`CombinedConstraint`:** A step with more than one constraint is wrapped in `CombinedConstraint` (`PhreakNodeFactory.buildSequenceNode`). Its `isAllowedCachedLeft` calls `createContext()` on every beta child on every evaluation, so caching the outer context alone leaves the allocation in place (ACC-10). `CombinedContextEntry` holds a `ContextEntry[]` parallel to the constraint array, with an entry at each beta child's position and null at each alpha child's, created in `CombinedConstraint.createContext()`; `isAllowedLeft` passes the tuple to each child through the child's own `isAllowedLeft`. The decision between the alpha and the beta path is `hasDeclarations`, not `instanceof`: a `CombinedConstraint` is always a `BetaConstraint`, including when every child is alpha. The private `DynamicFilter.test()` is deleted; its two calls are replaced by the single `isAllowedLeft` call in the beta loop, which 6.15 moves into its own method. The walk itself (every linked adapter, the stamp test; 1.6) is not changed here.

**Files (additional):** `drools-base/.../rule/constraint/BetaConstraint.java`, `drools-base/.../rule/constraint/CombinedConstraint.java`, `drools-model/.../constraints/LambdaConstraint.java`

**Check:** No `createContext()` call is reachable from `DynamicFilter.assertObject()`. The zero-allocation test (0.2) is extended with a beta-constrained step that has two constraints, and passes.

**Performance gain:** Eliminates one object allocation per beta-constrained signal per waiting left tuple, plus one per beta child for combined constraints. The `ContextEntry` is mutable evaluation state — it's designed to be reused. A `DynamicFilter` belongs to the node memory (one per session) and is shared by every left tuple, which is safe because evaluation is single-threaded per session and the context is updated immediately before each use.

**Additional optimisation:** The `hasDeclarations` field above replaces the call to `constraint.getRequiredDeclarations().length` that the current code makes on every `assertObject()`.

### 1.3 Restore NOR and NAND gates

**Comparison:** Section 3.2 (Capabilities Removed, item 7); Section 2.1 (Gates.java)
**Instructions:** P4 (bitmask arithmetic), P13 (capability completeness)

**File:** `drools-base/.../signalprocessors/Gates.java`

**What:** Add:
```java
public static boolean nor(long a, long b)  { return (a & b) == 0L; }   // no input matched
public static boolean nand(long a, long b) { return (a & b) != b; }    // not every input matched
```

These are not the original's lines. A gate calls `predicate.test(currentMatched, allMatched)` and `allMatched` is non-zero, so the original `nor`, `(a | b) == 0`, could never be true, and the original `nand`, `(a & b) == 0`, computed NOR (ACC-3). No original test exercised either, so G5 has no original behaviour to compare against; the truth tables below are the reference.

| Inputs matched (of 2) | `nor` | `nand` |
|---|---|---|
| none | true | true |
| one | false | true |
| both | false | false |

The same table as `(a, b)` argument pairs, for 1, 2 and 64 inputs (`a` is the matched bits, `b` is `allMatched`):

| Inputs | `a` | `b` | `nor` | `nand` |
|---|---|---|---|---|
| 1 | `0b0L` | `0b1L` | true | true |
| 1 | `0b1L` | `0b1L` | false | false |
| 2 | `0b00L` | `0b11L` | true | true |
| 2 | `0b01L` | `0b11L` | false | true |
| 2 | `0b10L` | `0b11L` | false | true |
| 2 | `0b11L` | `0b11L` | false | false |
| 64 | `0L` | `-1L` | true | true |
| 64 | `1L` (bit 0 only) | `-1L` | false | true |
| 64 | `Long.MIN_VALUE` (bit 63 only) | `-1L` | false | true |
| 64 | `-1L` | `-1L` | false | false |

**Activation:** Both are true on an empty gate. The PR evaluates the predicate at activation (`LogicGate.activate`), so a NOR or NAND gate matches at activation; a delay timer holds that match (2.2). On its own that means "the step completes immediately"; the useful forms are with `DelayFromActivatedTimer` ("none of these within T") or as an input of an AND with a positive sibling. Both gates are revertable: whatever constructs a NOR or NAND gate passes `statusCanRevert = true`, as is done for XOR and XNOR. Section 1.3 itself adds only the two functions and constructs no gate; `KiePackagesBuilder.buildStepGate` builds no NOR or NAND gate today (its `Condition.Type.NOR` is the absence guard). The first NOR gates are the hand-wired ones of the 2.2 tests (Breakdown chunk 2.2b), which pass `statusCanRevert = true` through the six-argument `LogicGate` constructor; the gate builder of 7.1 sets it for XOR, XNOR, NOR and NAND. 7.10 rejects a NOR or NAND gate that has neither a timer that holds the match nor a positive sibling (rule C4).

**Tests:** `GatesTest` gets the rows of the second table above.

**Why:** Needed for composite absence logic and count-based patterns. Two lines, zero performance cost.

### 1.4 Method-redirect audit result and comment trim

**Comparison:** Performance Principles (item 6); Section 3.5
**Instructions:** P9, P15

**Audit result:** The hot path was walked for methods whose only job is to forward. None was found.
- `Sequence.next()` → `controller.next()` is a dispatch to the controller, needed once `LoopController` exists. Keep.
- `Sequencer.start()` creates memory and calls `sequence.start()` — orchestration, not a redirect.
- `memory.getSequencerMemory().getSequencer()` is not called anywhere on the PR's signal path (an IDE search for `getSequencer()` finds only declarations and uses in `SequenceNode`), and the counter of 2.1 fails through `memory.getSequence().fail(...)`. No sequencer reference needs caching in `SequenceMemory`; do not add the field.

**What remains to do:** Trim the comment and Javadoc items listed in Comparison 3.5 (Hard Rule 3). The complete list; no other comment is touched and no code changes:
- `VetoSignalProcessor`: the class Javadoc becomes its first sentence only.
- `LogicGateOutputSignalProcessor.reset`: the three-line comment becomes `// stateless: each downstream gate resets itself`.
- `LogicGate.PropagationTimer`: the three one-line Javadocs on `activated`, `matched` and `failed`, which restate the method names, are deleted.
- `LogicGate.PropagationTimer.matched()`: the default body is empty and its comment says `// default: propagate immediately`, which is wrong. When a gate has a timer, `consume` calls `propagationTimer.matched(...)` instead of `propagate(...)`, so the timer's `matched` is what propagates: `TimeoutTimer.matched` cancels its job and calls `gate.propagate`, and the empty default would not propagate at all. Replace the comment with `// no default behaviour: an implementation must propagate, as TimeoutTimer.matched does`. 2.2 restructures this (timers stop holding their gate).

The `INSTANCE` → `MATCH` rename and the licence headers listed in Comparison 3.5 are left as they are.

### 1.5 Timer epochs: a queued timer action must not act on a later step or run

**Status:** Done on the PR by the commit named in 0.3. No work here. The section is kept as the description of the mechanism that 2.2, 3.1 and 3.4 build on.

**Comparison:** Section 3.7 (BUG-2); Section 2.1 (LogicGate, "What's improved")
**Instructions:** P1, P3, P13

**Files:** `drools-base/.../sequencing/Sequence.java` (`SequenceMemory`, `SequenceTimerJobContext`, `SequenceTimerAction`, `TimeoutController`), `drools-base/.../signalprocessors/LogicGate.java` (`LogicGateTimerJobContext`, `LogicGateTimerAction`)

**Defect:** A timer job does not act directly; it queues an action for the session thread (`ReteEvaluator.addTimerAction`). Cancelling the job afterwards does not remove an action already queued.
- *Per-step timeout.* The action for gate G is queued. Before it runs, an event matches G: the matched flag is set, the gate propagates, `resetPrior` clears the flag, and the step advances. The queued action finds the flag false and calls `Sequence.fail`. A sequence that met its deadline is dropped.
- *Whole-sequence deadline.* The action is queued. Before it runs, the sequence restarts and schedules a new deadline. The queued action nulls the new job handle and fails the new run.

Both are reproduced (`SequencingReviewReproducerTest.bug2_*`). The PR's own timer tests use the pseudo clock, where a cancelled job never queues an action, so they cannot reach it.

**Design:** Two counters on `SequenceMemory`; each job context remembers the value it was scheduled under.
```java
// SequenceMemory
private int stepEpoch;   // incremented in setStep() and incrementStep()
private int runEpoch;    // incremented whenever a whole-sequence deadline is armed or cancelled

// LogicGateTimerJobContext: final int stepEpoch, captured when the job is scheduled
// LogicGateTimerAction.execute, first line:
if (jobCtx.getStepEpoch() != sequenceMemory.getStepEpoch()) return;   // the step moved on since this job was scheduled

// SequenceTimerJobContext: final int runEpoch
// SequenceTimerAction.execute, first line:
if (jobCtx.getRunEpoch() != sequenceMemory.getRunEpoch()) return;     // this deadline belongs to an earlier run
```
Neither action clears a job handle before its check. After the check, the existing behaviour is unchanged (3.1 later removes the test of the step from `SequenceTimerAction`, which this check makes redundant). The `isLogicGateMatched` test in `LogicGateTimerAction` stays for the timeout case; it is no longer what protects against a stale action.

**Cost:** Two `int` fields, one increment per step transition, nothing per signal. The job context already exists per scheduled job, so nothing new is allocated.

**Acceptance:** Both `bug2_*` tests are already enabled by the fix commit and must keep passing. 2.2 builds the delay timers on `stepEpoch`.

### 1.6 Event delivery that survives filter removal

**Status:** The defect (BUG-1) is fixed on the PR by the commit named in 0.3, by leaving emptied filters linked until the delivery ends. What remains here is the performance work: the mask in place of the linked list (6.13 Tier 1). The adapter walk is not changed by this section. `bug1_eventReachesFilterListedAfterAnEmptiedFilter`, the four `bug10_*` tests, the six `bug11_*` tests and the `bug12_*` test (the invariant below) must pass before and after.

**Comparison:** Section 3.7 (BUG-1, BUG-10, BUG-11, BUG-12); Section 3.4 item 6
**Instructions:** P4, P10, P14

**Defect:** `AlphaAdapter.assertObject` walks a linked list of active filters and captures `next` before each delivery. When the delivery empties the *next* filter (a step transition removes the adapters of a composite step from two filters), that filter is unlinked and its own `next` is nulled; the loop visits it and stops. Filters after it are skipped, and another left tuple misses the event. Reproduced (`bug1_eventReachesFilterListedAfterAnEmptiedFilter`).

**Design:** 6.13 Tier 1 (active-filter bitmask per object type, re-read after each delivery) replaces the list and removes the defect. That section depends only on the filter structure, so its chunk is scheduled here, in Phase 1, ahead of the capability work. The adapter-level change of 6.1 stays in Phase 6.

**Acceptance:** `bug1_eventReachesFilterListedAfterAnEmptiedFilter` is already enabled by the fix commit and must keep passing.

**Invariant: One event advances one left tuple by at most one step.** This section owns event delivery, so the invariant is stated here once; 4.3, 6.1, 6.13 Tier 1, 6.15 and 6.21 refer to it.

*The defect it rules out (BUG-10, fixed by the second fix commit).* A delivery that completes a step registers the left tuple's adapters for the next step while the event is still being delivered. If a filter of the next step also accepts the event and is still to be visited — later in the same walk, or in the walk for another object type of the same event — the tuple receives the event a second time and advances again. A mark kept by each filter cannot prevent this: the adapter is registered on a different filter from the one that is delivering.

*The second defect it rules out (BUG-11, fixed by the third fix commit).* A delivery can begin while another delivery to the same node is in progress (item 4 below). The second fix commit kept one mark on the node memory and cleared it when a delivery ended, and unlinked emptied filters when a delivery ended. An inner delivery therefore cleared the outer one's mark and unlinked filters under the outer walk, and the outer walk of a filter's adapters went on to an adapter the inner delivery had removed. The outer event then missed filters, advanced a tuple twice, or was delivered to an adapter of a step its tuple had left.

*The mark.* The mark is a count kept by the node memory, not by a filter. This is the code of the third fix commit:
- `SequenceNodeMemory` has `long deliveryCount`, one sequence of numbers for the node. Each event the node begins to deliver takes the next number as its mark, and each adapter registration takes the next number as its stamp. No stamp equals a mark or another stamp.
- *The registration stamp.* `SequencerMemory.getRegistrationStamp()` returns a new stamp on every call (`SequenceNodeMemory.nextRegistrationStamp()`, which returns `++deliveryCount`), and `DynamicFilter.addSignalAdapter(adapter, registrationStamp)` calls `adapter.registered(registrationStamp)`, which stores it. `removeSignalAdapter` calls `adapter.unregistered()`, which sets the stamp to `SignalAdapter.UNREGISTERED` (`Long.MAX_VALUE`), above every stamp and every mark; an adapter that has never been registered holds the same value. `isRegistered()` is `registrationStamp != UNREGISTERED`; the adapter has no other field for this.
- *The event's mark.* `AlphaAdapter.assertObject` calls `long mark = memory.beginDelivery(adapterIndex, pctx.getPropagationNumber())` before it walks the active filters. For an event the node has not begun to deliver, `beginDelivery` increments `deliveryCount` and the new value is the mark. The node memory holds the event being delivered in `deliveryEpoch` (its propagation number, or `-1`, `NO_DELIVERY`, when none is) and `deliveryMark`.
- *The rule.* Each filter's delivery receives the mark as an argument: `DynamicFilter.assertObject(factHandle, valueResolver, deliveryMark)`. A filter delivers an event only to an adapter whose stamp is below the event's mark. No filter keeps a mark of its own.
- *The end.* `AlphaAdapter.assertObject` reads `getDeliveryEpoch()` and `getDeliveryMark()` into two locals before `beginDelivery` and, in a `finally`, calls `endDelivery(adapterIndex, outerEpoch, outerMark)`. `endDelivery` copies the ending delivery's epoch and mark to `lastEpoch` and `lastMark` and puts the two arguments back: the values of the delivery this one began inside, or `-1` when it began inside none.
- `SequenceNodeMemory.reset()` sets `deliveryEpoch` and `lastEpoch` to `-1` and every depth count (below) to zero; `deliveryCount` is not reset, because the generation check of 3.1 already discards every adapter stamped before the reset.

*Why a count and not the propagation number.* An adapter registered outside a delivery takes the next number, and the next event's mark is a later one, so the event reaches it. An adapter registered while an event is being delivered takes a number above that event's mark, so the event does not reach it. The same holds for every event whose delivery is in progress, however deeply deliveries are nested, because an inner event's mark is above the outer one's: an adapter registered by an inner delivery, or by the outer delivery after an inner one has ended, is stamped above both marks. One stamp compared for equality with one propagation number, which is what the second fix commit did, cannot express that for two events at once.

*What the propagation number is still for.* The session takes one number per insert (`NamedEntryPoint.insert`) and passes the same `PropagationContext` to every object type node the fact matches (`Insert.propagate`). An event whose class matches two object types of one sequence node is therefore delivered through two alpha adapters, in two walks, with the same number, and both walks must use one mark, or the second walk would reach the adapters the first one registered. `beginDelivery` recognises the second walk by the number alone: when the number equals `lastEpoch` it returns `lastMark` and does not increment the count. No other delivery has that number: the session never issues `-1`, and a handle that is inserted again gets a new number. `endDelivery` records `lastEpoch` at the end of an inner delivery as well, so an inner event of two object types is recognised in the same way, and the outer event's values, restored by the same call, are recorded in turn when the outer walk ends. This requires that the walks of one event at one node are not separated by the delivery of another event at the same nesting level, which holds wherever one thread delivers (7.11).

*Deliveries inside a delivery.* One rule keeps a walk correct when another delivery, or a timeout action (2.2), runs inside it: nothing a walk is following is unlinked while a delivery to that alpha adapter is in progress. It is applied to the filter list and to each filter's adapter list:
- *The depth count.* `SequenceNodeMemory.delivering` is an `int[]` with one entry per alpha adapter: the number of deliveries in progress to that adapter's active filters. `beginDelivery` increments it and `endDelivery` decrements it. `removeActiveFilter` leaves an emptied filter linked while the count is above zero and sets `pendingRemoval`; `endDelivery` unlinks the emptied filters when the count returns to zero. An outer walk of the filter list therefore never follows a link that an inner delivery has cleared. `endDelivery` does not take the count below zero, which a `reset()` from inside a delivery would otherwise cause.
- *No adapter is unlinked during a delivery.* The same rule holds one level down, for a filter's list of adapters, and uses the same count. A `DynamicFilter` created by the node memory is given the memory's `delivering` and `pendingRemoval` arrays (`DynamicFilter(proto, delivering, pendingRemoval)`; the one-argument constructor leaves them null, for a filter that no node owns). `removeSignalAdapter` calls `adapter.unregistered()` and decrements the filter's `int registered`. Then, while `delivering[adapterIndex]` is above zero, it leaves the adapter linked, chains it to the filter's `retired` list through a `nextRetired` link on the adapter (once, guarded by the adapter's `retired` flag) and sets `pendingRemoval[adapterIndex]`; otherwise it unlinks the adapter. A retired adapter is stamped `UNREGISTERED` and so receives nothing. `endDelivery`, when the count returns to zero and `pendingRemoval` is set, calls `sweepRetired()` on each active filter of that alpha adapter, which visits only the chained adapters, unlinks those that are not registered (one registered again since stays linked), and then unlinks the filter if it `isEmpty()`. The cost of the cleanup is proportional to the adapters that left during the delivery, not to the length of the filter's list.
- *An adapter registered again while it is retired keeps its place.* `addSignalAdapter` stores the new stamp, increments `registered`, and appends the adapter only if it is not linked. A filter's list is therefore not in order of stamp, and nothing relies on its order.
- *The walk.* `DynamicFilter.assertObject` visits every linked adapter: it reads the next adapter, and if the current adapter's stamp is below the mark it delivers to it (after the constraint, on a filter that tests the left tuple). There is one test and no early exit. Whatever a `receive` does, to the current adapter, to the next one or to any other, by itself or through a delivery or a timeout action inside it, the links the walk follows stay as they are until the outermost delivery to that alpha adapter ends; an adapter appended meanwhile is reached at the end of the list and passed over by its stamp. The walk keeps nothing but its place: no stamp of the last adapter visited, nothing recorded in an adapter. The two kinds of filter have separate loops, as in the second fix commit.
- *`isEmpty()`.* The list can hold retired adapters, so "no adapter is registered" is `registered == 0`: `DynamicFilter.isEmpty()`. `Sequence.SequenceMemory.deactivateSignalAdapter`, `SequenceNodeMemory.getActiveDynamicFilter`, `endDelivery` and the filter walk of `AlphaAdapter.assertObject` call it where they called `getSignalAdapters().isEmpty()`.

*What follows.* An adapter registered during the delivery of an event does not receive that event through any filter or any object type, and an adapter that has left its filter does not receive it at all. The order in which filters are visited therefore cannot cause a second advance: the fixed order of 6.13 Tier 1 (ascending bit position, so the filter of step 0 before the filter of step 1 of the same type) is safe because of the mark, and for no other reason.

*No early exit.* The second fix commit ended a filter's walk at the first adapter the event must not reach, because such adapters were the tail of the list. They are not always the tail now (an adapter registered again in its place), so the stamp test is made for each adapter and the walk goes to the end of the list. The adapters this adds to a walk are those registered on the filter since the delivery began, at one load and one compare each. The dense array of 6.1 has no order either and makes the same test for each slot.

*A third defect, in an earlier form of the third fix commit (BUG-12, fixed in it).* That form unlinked an adapter as soon as it left its filter, recorded on each adapter the mark of the last event to reach it, in one field, and, when a `receive` had unlinked the adapter the walk had read as next, went back to the first adapter and passed over those that carried the event's mark. An inner delivery writes its own mark into the field. When the outer walk went back after an inner delivery had reached an adapter the outer walk had already visited, the adapter no longer carried the outer mark, and it received the outer event a second time. With the gates of the PR the second `receive` set a bit that was already set and wrote the outer event's handle into the data slot over the inner one's; with a counter (2.1) it would have counted the event twice. The field also cost a store in every adapter an event reached. The third fix commit as it stands has no such field and never goes back: no adapter is unlinked under a walk, so a walk visits each adapter once.

*What the walk costs, against the second fix commit.* The rule of this engine is that a path pays only for what it uses, so nested delivery is paid for where an adapter leaves a filter, not where an event is delivered:
- *Per adapter visited, on either kind of filter:* the same work as before: one load of the stamp, one compare with the mark, one branch, one load of the next adapter. No store, no further load or branch, and no value kept across the `receive` beyond the next adapter, which the second fix commit kept too. A walk that kept the stamp of the last adapter visited in a local, so as to find its place again after an unlinking, was measured and cost about 0.2 ns per receiving adapter; that is why adapters are not unlinked under a walk.
- *Per walk and per event:* nothing beyond `beginDelivery` and `endDelivery`.
- *Per adapter registered on the filter since the delivery began:* one load and one compare, where the second fix commit ended the walk.
- *Per registration:* one increment of the node's count in place of a read of it, one increment of the filter's `registered`, and the test whether the adapter is linked. *Per removal:* one decrement, and a read of the node's depth count.
- *Per delivery during which an adapter left a filter of that object type:* one pass over that alpha adapter's active filters when the outermost delivery ends, and one pass over the adapters of each filter that has a retired one.
- The walk does not depend on stamps being unique or ordered. A caller of `DynamicFilter.addSignalAdapter`, such as a benchmark, may register every adapter with one constant stamp below its marks.

*Tests.* The tests of the second and third fix commits, all in `SequencingReviewReproducerTest`, must keep passing through every section that changes delivery (this one, 1.2, 6.1, 6.15, 6.21):
- `bug10_oneEventAdvancesATupleByOneStepOnly`: a multi-input step keeps the filter of step 0 ahead of the filter of step 1.
- `bug10_betaConstrainedStepDoesNotDoubleAdvance`: filters that test the left tuple, so that one tuple advances and another stays.
- `bug10_eventMatchingTwoObjectTypesAdvancesOneStepOnly`: step 0 on a type and step 1 on its subtype; the event is delivered once per type.
- `bug10_redeliveredEventIsNotSwallowedByAStaleStamp`: the same handle inserted again reaches every waiting adapter.
- `bug11_filterEmptiedBeforeANestedDeliveryStaysLinkedForTheOuterDelivery`: the outer walk goes on to the filters after one that was emptied before an inner delivery ended.
- `bug11_adapterRegisteredAfterANestedDeliveryDoesNotReceiveTheOuterEvent`: an adapter registered by the outer delivery after an inner one has ended; the inner event is of the same object type.
- `bug11_adapterRegisteredAfterANestedDeliveryOfAnotherObjectTypeDoesNotReceiveTheOuterEvent`: the same, with an inner event delivered through another alpha adapter.
- `bug11_adapterRegisteredByANestedDeliveryDoesNotReceiveTheOuterEvent`: a tuple the outer event advanced is advanced again by the inner event, onto a filter the outer walk has still to visit.
- `bug11_adapterRemovedByANestedDeliveryDoesNotReceiveTheOuterEvent`: the inner event advances the tuples the outer walk has still to visit on the same filter.
- `bug11_adapterRemovedByATimeoutInsideADeliveryDoesNotReceiveTheEvent`: a timeout action that runs inside the delivery fails the sequences the walk has still to visit.

- `bug12_adapterReachedByANestedEventReceivesTheOuterEventOnce`: three left tuples wait on one filter of a step `and(F0, F1)`; the second and third already hold the input of F1 and the first does not. The outer event passes F0 and completes the step of the second tuple, whose output inserts an event that also passes F0 and completes the step of the third. The gate of step 0 is a test subclass of `LogicGate` (`CountingGate`) that counts the calls of `consume(int, SequenceMemory, ValueResolver)` for each sequence memory. The first tuple's gate is called once for each event. Before the fix it was called twice for the outer event (expected 2, was 3).
- `bug12_adapterRegisteredAgainInsideADeliveryDoesNotEndTheWalk`: one step whose gate restarts the sequence (a `CountingGate` with a veto output, step 1 behind it); three left tuples wait on its filter. The event restarts the first tuple, whose adapter leaves the filter and is registered on it again while the walk is there. It now carries a stamp the event must not reach and is not the last adapter, so the walk must pass over it and go on to the other two: each tuple's gate receives the event once, every tuple is on step 0, and a later event reaches all three adapters again.

*Defined behaviour at the edges of the invariant.*
1. *One event may set several bits of one gate.* The invariant is about steps, not bits. A composite step such as `and(pattern on a supertype, pattern on its subtype)` is satisfied by one event of the subtype, as is `and(A, B)` when one event passes both filters: both filters belong to the step the tuple is in, both adapters were registered before the event arrived, and each receives it once. This is the behaviour of the PR, and it is kept. The original implementation behaved the same: its `AlphaAdapter.assertObject` walked every active filter and its `DynamicFilter.assertObject` called `receive` on every adapter, with no mark of any kind. Pinned by `defined_oneEventSatisfiesTwoInputsOfOneStep` (one type, overlapping constraints) and `defined_oneEventOfASubtypeSatisfiesSupertypeAndSubtypeInputsOfOneStep`.
2. *An update is not a delivery; a handle inserted again is a new one.* An update of an inserted event is not delivered (`AlphaAdapter.modifyObject` is empty); pinned by `defined_updateOfAnEventDoesNotDeliverItAgain`. The same handle reaches the node again only when it is inserted again: `InternalWorkingMemoryEntryPoint.insert(handle)`, which an update of a disconnected handle also calls (`NamedEntryPoint.update`). That insert has a new propagation number, the node keeps no record of earlier events, and the event is treated as a new occurrence: every waiting adapter receives it, including one that was registered during the handle's first delivery. Pinned by `defined_updateOfADisconnectedEventDeliversItAgain`.
3. *With KieBase mutability disabled, an event held only by sequence nodes is disconnected as soon as it has been delivered.* A sequence node keeps no tuple for an event. With `KieBaseMutabilityOption.DISABLED`, `Insert.propagate` treats a handle with no tuple as an orphan: it marks the handle disconnected, removes it from the object store and unschedules its expiration jobs. The sequence memory still holds the fact handle in its data slot, and a consequence still reads the object from it. An update of such a handle is therefore the second case of item 2, and the object is not returned by `getObjects()`. The same test pins this. No section of this plan changes it; a section that reads an event from a slot (3.7, 4.6) must not assume that the handle is in the object store.
4. *A delivery can begin inside a delivery, and whether it does depends on the session.* Code that runs during a delivery can insert an event that the node accepts. Today that code is a `SignalProcessor`; 3.5, 3.6, 3.3 and 3.9 add callbacks, action steps, loop conditions and failure handlers, all of which run inside a delivery or inside the activation of a step.
   - *In a session that is not thread-safe* (`ThreadSafeOption.NO`), `EntryPointNode.assertObject` executes the insert at once, so the event is delivered to the node before `insert` returns, ahead of the remainder of the outer delivery. It can advance the tuple the outer event has just advanced. Pinned by `defined_eventInsertedDuringADeliveryIsDeliveredBeforeTheInsertReturns` and, for an event of another object type of the node, `defined_eventOfAnotherObjectTypeInsertedDuringADeliveryIsDeliveredBeforeTheInsertReturns`.
   - *In a thread-safe session* the insert is appended to the propagation list and is delivered after the outer delivery has ended; nothing is delivered until the list is flushed. Pinned by `defined_threadSafeSession_eventInsertedDuringADeliveryIsQueuedBehindIt`.
   - *In both*, the invariant holds for every event: the outer event does not reach an adapter registered since its delivery began, whichever delivery registered it, and does not reach an adapter that has been removed. A tuple that the inner event advances off a filter before the outer walk reaches it does not receive the outer event on that filter: the inner event went first.
   - *A timeout action* (2.2) runs inside a delivery in the same way when the clock is advanced from inside one in a session that is not thread-safe, and is queued behind the delivery in a thread-safe session that is firing (2.2, "Order of a timer action and an insert").
5. *Every delivery carries a propagation context, and events are not replayed.* `AlphaAdapter.assertObject` reads the propagation number of its context without a null check. Its source is always an `ObjectTypeNode` (`PhreakNodeFactory.buildSequenceNode`), and every path into that node's sink propagator passes on a context created by the entry point, the session or the marshaller: `Insert.propagate`, the partitioned `Insert` of `CompositePartitionAwareObjectSinkAdapter`, and the compiled alpha network. The replays that follow the addition of a rule (`ObjectTypeNode.updateSink`, called for a left input adapter or the right input of a beta node) are not addressed to an alpha adapter of a sequence node, so an event inserted before a rule was added is not delivered to that rule's sequences. No section adds a null check.
6. *Every delivery needs its own number.* A test or benchmark that calls `AlphaAdapter.assertObject` directly supplies a propagation context whose number differs on every call and is never `-1`: two successive calls with one number are the two walks of one event, and the second would not reach an adapter the first registered. A test or benchmark that calls `DynamicFilter.assertObject` directly supplies a mark above the stamp of every adapter it expects the event to reach, and a new mark for each call. A test or benchmark that calls `DynamicFilter.addSignalAdapter` directly may give every adapter one constant stamp below its marks. A `DynamicFilter` built with the one-argument constructor has no depth count and unlinks an adapter at once, so such a test or benchmark does not remove an adapter during a delivery.

*What later sections can rely on, and must not assume.* Code that a later section runs inside a delivery or an activation (3.3, 3.5, 3.6, 3.9) may insert, update and delete facts and may advance a pseudo clock. It can rely on the invariant for the event being delivered and for every event it inserts. It must not assume that an event it inserts has been delivered when `insert` returns (it has not, in a thread-safe session), nor that it has not (it has, in any other). The engine's own code that runs after such a call must not assume that the sequence memory is as it left it: a timeout that ran inside the call can have stopped the sequence. 3.1 gives the rule ("A callback that inserts an event, or moves the clock") and each of those sections applies it at the call it adds.

---

## Phase 2: Signal Processing Capability Restoration

### 2.1 Restore ConditionalSignalCounter — REDESIGNED for zero-allocation

**Comparison:** Section 3.2 (Capabilities Removed, item 6); Section 2.1 (ConditionalSignalCounter verdict: CAPABILITY REMOVED)
**Instructions:** P1 (zero allocation), P3 (register-indexed primitives), P6 (final fields), P13 (capability completeness)

**Files:**
- `drools-base/.../signalprocessors/ConditionalSignalCounter.java` (restore)
- `drools-base/.../Sequence.java` — SequenceMemory (add `long[] counterMemories`, `long counterMatchedMask`); the `FailureCause` enum and the `cause` and `source` parameters of `fail` (3.9)
- `drools-base/.../signalprocessors/LogicGate.java` (`inputCounters`, `getOutput()`, reset wiring; the existing `fail` call in `LogicGateTimerAction` passes its cause and its gate)
- `drools-base/.../signalprocessors/LogicCircuit.java` (the 64-counter bound of 2.3)
- `drools-base/.../signalprocessors/TerminatingSignalProcessor.java` (`reset` becomes a no-op)
- `drools-core/.../sequencing/SequencerMemoryImpl.java` (counter memory sizing)

**What:** Bring back count-based signal gating ("fire after exactly N matches", "fire after at least N occurrences") but fix the original's per-event lambda allocation.

**Two positions.** A counter can wrap a gate input (count events) or a gate output (count how many times the whole gate matched). The original supported both (`consume(int, ...)` and `consume(SignalStatus, ...)`; its `testSingleOutputCounter` wires `gate1.setOutput(counter); counter.setOutput(TerminatingSignalProcessor.get())`). Both are restored (ACC-2).

**Original's flaw:** `consume()` created `(SignalStatus status) -> output.consume(signalBitIndex, status, memory, vr)` on every signal — a `Consumer<SignalStatus>` lambda allocation on the hot path.

**Class shape:**
```java
public class ConditionalSignalCounter extends SignalProcessor {
    private final int           counterIndex;   // unique within the sequence, 0..n-1: its slot in counterMemories
    private final long          matchedBit;     // 1L << its position among the counters of its step (2.3)
    private final LongPredicate constraint;
    private SignalProcessor     output;         // setOutput; not final (6.11: an input counter and its gate refer to each other)

    public ConditionalSignalCounter(int counterIndex, long matchedBit, LongPredicate constraint)

    public static final LongPredicate ANY = c -> true;
    public static LongPredicate atLeast(long n)   // c -> c >= n
    public static LongPredicate exactly(long n)   // c -> c == n
}
```
The original's constructor took a `signalIndex` that named the adapter the counter wrapped; it is replaced by the counter's position in the gate's `inputCounters` array (below). `atLeast` and `exactly` each allocate one capturing lambda, at build time.

**Redesigned — zero allocation, both positions share one helper:**
```java
// returns 0 = no change, 1 = became matched, 2 = stopped matching
private int count(SequenceMemory memory) {
    long newCount = ++memory.getCounterMemories()[counterIndex];
    boolean matched = constraint.test(newCount);
    boolean wasMatched = memory.isCounterMatched(this);
    if (matched == wasMatched) return 0;
    memory.setCounterMatched(this, matched);
    return matched ? 1 : 2;
}

public void consume(long signalBitMask, SequenceMemory memory, ValueResolver vr) {   // input counter
    int r = count(memory);
    if (r == 1) output.consume(signalBitMask, memory, vr);
    else if (r == 2) memory.getSequence().fail(memory, FailureCause.COUNTER, this, vr);
}

public void consume(SequenceMemory memory, ValueResolver vr) {                        // output counter
    int r = count(memory);
    if (r == 1) output.consume(memory, vr);
    else if (r == 2) memory.getSequence().fail(memory, FailureCause.COUNTER, this, vr);
}
```
The parameter is `long signalBitMask` because 6.5 is scheduled before Phase 2 (Implementation Order) and changes the `SignalProcessor` signature.

**The failure cause and its source arrive here.** The second argument of `fail` says which failure site is calling, and the third is the gate or counter that failed (3.9). This section writes the first new call site, so it also adds the nested enum to `Sequence` (`public enum FailureCause { DEADLINE, STEP_TIMEOUT, DELAY, COUNTER }`; the enum is asked for here, G6) and changes `Sequence.fail(SequenceMemory, ValueResolver)` to `fail(SequenceMemory m, FailureCause cause, SignalProcessor source, ValueResolver vr)`. The body reads neither `cause` nor `source` until 3.8 passes them to the step's failure handler. The two existing callers pass theirs: `SequenceTimerAction.execute` passes `FailureCause.DEADLINE` and a null source, and `LogicGateTimerAction.execute` passes `FailureCause.STEP_TIMEOUT` and its gate. In the code sketches a cause is written `FailureCause.X`, with `Sequence.FailureCause` imported.

**Key changes from original:**
- No `Consumer<SignalStatus>` wrapper — direct call to `output.consume()`
- No `SignalStatus` parameter — a matched bit per counter (2.3)
- Counter memory remains `long[]` register-indexed (preserved)
- `LongPredicate constraint` set once at construction (preserved)
- Static predicate `ANY` made `static final` (the original had it as an instance field). The original's `ONE` is not restored: it duplicated `exactly(1)` and nothing used it. `NONE` (`count == 0`) is not restored: a counter evaluates only after an increment, so it could never match, in the original either. Absence is expressed with an absence guard. What `NONE` appears to have been for is "no occurrence", for example within a window set by a timer; it cannot work as a counter predicate because a counter is evaluated only after an increment, when the count is already at least 1. Absence guards, and NOR with `DelayFromActivatedTimer` (2.2), express it today. Open possibility, not built: a zero-count check evaluated when a delay timer expires
- The `counterMemories` parameter of the `SequenceMemory` constructor, used today only for its length, becomes the real counter array
- A counter that stops matching fails the sequence through `Sequence.fail()`. In the original the same site called `Sequencer.fail`, which was empty

**SequenceMemory additions:**
```java
private final long[] counterMemories;   // the constructor parameter; null when the sequence has no counters
private long         counterMatchedMask;   // 1 bit per counter of the active step (2.3)

public long[]  getCounterMemories()
public boolean isCounterMatched(ConditionalSignalCounter c)              // (counterMatchedMask & c.getMatchedBit()) != 0
public void    setCounterMatched(ConditionalSignalCounter c, boolean m)
public void    resetCounterMemory(ConditionalSignalCounter c)            // counterMemories[c.getCounterIndex()] = 0; clear c's bit
```
The accessors take the counter, as the gate accessors of 2.3 take the gate: the count is indexed by `counterIndex` and the matched bit by `matchedBit`, and neither can be derived from the other.

Counter memory is sized as the original sized it: one slot per input counter plus one for each gate whose output is a counter. `SequencerMemoryImpl.getOrCreateSequenceMemory` counts them over `sequence.getGates()` (non-null elements of `getInputCounters()`, plus one where `getOutput()` is a `ConditionalSignalCounter`) and passes `null` when there are none. `LogicGate` gets `getOutput()` and `getInputCounters()` for this.

**Wiring (one design, replacing three partial ones; DES-11):**
- *Input position.* `LogicGate` holds `ConditionalSignalCounter[] inputCounters`: a shared empty array when the gate has no counter, otherwise one element per filter input, in `filterIndexes` order, null where that input has no counter. `setInputCounters` rejects any other length. The counter's `output` is the gate. `LogicGate.activate` hands `memory.activateSignalAdapter` the counter in place of itself for an input that has one, so the adapter's `output` is the counter; the `LogicGate gate` parameter of `activateSignalAdapter` becomes `SignalProcessor output`. The adapter passes its own bit, and the counter passes it on to the gate.
- *Output position.* The gate's `output` is the counter and the counter's `output` is whatever the gate would otherwise feed (`TerminatingSignalProcessor`, or a `LogicGateOutputSignalProcessor` into a parent gate).
- *Finality.* `inputCounters` is set by `setInputCounters` until 7.9 removes it; the gate builder of 7.1 passes it as a constructor argument (6.11, "Final from 7.9"). The counter's `output` stays non-final: an input counter's output is its gate and the gate's array holds the counter, so one side of the cycle is assigned after construction.
- *Bound.* `LogicCircuit`'s constructor counts the counters of its gates, in both positions, and throws `IllegalArgumentException` above 64 (2.3). A gate's output and counters are therefore set before its circuit is constructed.

**Reset:**
- `SequenceMemory.resetCounterMemory(counter)` zeroes the count and clears the matched bit.
- `LogicGate.resetPrior()` and `LogicGate.deactivate()` each call it for every non-null element of `inputCounters`.
- `LogicGate.deactivate()` also calls `output.reset(memory, vr)`, as its last line. `ConditionalSignalCounter.reset` calls `memory.resetCounterMemory(this)`. The other processors already implement `reset` as a no-op, except `TerminatingSignalProcessor.reset`, which throws today and becomes a no-op.

The original reset input counters when the gate propagated. Resetting on deactivation as well is new, and is what makes each loop pass start from zero. It also means an output counter reads 0 once its step has been deactivated, where the original's tests read the final count.

**Invariants:**
1. A counter is in the signal chain of the one input, or the one gate output, it was wired to; other inputs of the same gate are not counted.
2. A count starts from zero every time its step is activated: after a step advance, a loop pass, a veto restart and a left-tuple update.
3. A counter that stops matching fails the whole sequence with cause `FailureCause.COUNTER` and itself as the source (3.9); it never clears a bit in its gate (4.2).
4. `count` and both `consume` overloads allocate nothing.

**Tests:** Port the original's `PhreakSequencerSignalProcessorCounterTest`, all five tests including `testSingleOutputCounter` and `testCompositeInputAndOutputCounters`. New tests, one per invariant: a gate with a counter on one of two inputs; a restart in the middle of a count; `exactly(2)` failing the sequence on its third event; a beta-constrained input with a counter; a circuit with 65 counters. Extend the zero-allocation test (0.2) with an input counter.

**Performance vs original:** Better — same counter logic, zero per-event lambda allocation.
**Performance vs PR (no counters):** Identical hot path when counters are not configured — the counter is simply not in the signal chain, `deactivate`'s `inputCounters` loop runs on step transitions; `resetPrior`'s runs on every propagation of the gate, behind `if (inputCounters != EMPTY_INPUT_COUNTERS)` in a private `resetInputCounters(SequenceMemory)` (added after 2.1b, `1b57e5aefe2`), so a gate without counters pays one reference compare. The guard stays whatever is found next: a gate with no counters has no reason to enter the loop. Without it the empty loop measured about 0.3 ns per call (0.9 ns per `outputDispatch` operation, journal 2.G), far more than an empty loop should cost; 6.8 finds out why.

### 2.2 Restore delay timer strategies

**Comparison:** Section 3.2 (Capabilities Removed, items 8-9); Section 2.1 (LogicGate.java — DelayFromActivatedTimer/DelayFromMatchTimer removed)
**Instructions:** P1 (zero allocation on hot path — timers are cold path), P5 (lazy allocation), P13 (capability completeness)

**File:** `drools-base/.../signalprocessors/LogicGate.java`; `drools-base/.../Sequence.java` (`SequenceMemory.hasJobHandle` and `getJobHandle(int)`); `KiePackagesBuilder.java` (constructs `TimeoutTimer`)

**What:** Restore `DelayFromActivatedTimer` and `DelayFromMatchTimer` on the PR's `PropagationTimer` interface and `ValueResolver.TimerAction` pattern.

**The reference is this section, not the original.** The original's `DelayFromActivatedTimer.matched()` is empty with the propagate call commented out, and its job only fails an unmatched gate, so a gate that matched before the deadline never advanced (ACC-4). G5 step 1 does not apply to that class.

**Semantics:**

| Timer | On activation | On match | When the job fires |
|---|---|---|---|
| `TimeoutTimer` (PR, kept) | schedule | cancel the job, then propagate at once | fail the sequence |
| `DelayFromActivatedTimer` | schedule | while the job is pending: hold the match. After it has fired: propagate at once | matched: propagate. Not matched: fail |
| `DelayFromMatchTimer` | nothing | schedule, hold the match | matched: propagate. Not matched (the gate reverted during the delay and has not matched again, or was reset by its parent): nothing; the step waits, and a later match starts a new delay |

A `DelayFromMatchTimer` releases a match that has lasted the delay. A revertable gate that matches, reverts and has not matched again when the job fires is left as it is: nothing fails, the step waits as a step with no timer waits, and a later match schedules a new delay. That holds when the gate's reversion has nothing to undo. Reversion runs whether or not the match was released: `clearParentBit` on a parent bit that was never set changes nothing, but a gate whose reversion output is a veto (the XOR of `oneOf`) restarts the sequence when it reverts inside the delay, for a match the parent never received. No DSL rule reaches this yet; when the builders first give a revertable gate a `DelayFromMatchTimer`, 7.10 decides whether that pairing is rejected or a held match's reversion skips its output (found in the review of 2.2b); 7.10 accepts it, for both delay timers ("Known limitations"). A second match inside the delay replaces the job, and the delay runs from that match (Scheduling, below). The outcome therefore does not depend on whether the second match comes before or after the first job fires. A gate that never matches schedules nothing and has no deadline, and a gate that is no longer matched has none either. An earlier version of this section failed the sequence when the job fired on an unmatched gate; that made a match, a reversion and a second match survive when the second match came inside the first delay and fail when it came after it, at a time set by a match that no longer existed (DES-63). "The match must hold for T, or the sequence fails" is written as a following step: a NOR gate with a `DelayFromActivatedTimer`.

`DelayFromActivatedTimer` asks one question, once, at activation + T: is the gate true now? If it is, the step advances; if not, the sequence fails. It never advances earlier. This is what makes absence work ("none of these within T" is a NOR gate, true at activation, that must still be true at T), and it is the half of the original that exists: the original's job fails an unmatched gate at T, and its test `testDelayFromActivation` expects the job to stay scheduled after the gate has matched.

**An event at exactly T.** The question is asked when the timer action runs: an event the engine delivers before the action counts, and one delivered after it does not. With the pseudo clock the clock cannot reach activation + T without the job firing first, and the action runs at once unless the engine is firing rules, so an event inserted at that clock value comes after the action. With a real-time clock, or while rules are firing, the order is the engine's. No test depends on that order: tests place events strictly before or strictly after T.

**Order of a timer action and an insert.** A timer action and an event are ordered by when each is executed, not by the clock value at which the event was inserted. This is the engine's behaviour today, for the PR's timeout and for the timers of this section alike, and nothing here changes it:
- *A session that is not thread-safe* queues nothing. An insert is delivered before `insert` returns, and a timer action runs when its job fires (`ThreadUnsafePropagationList.addEntry`), which with the pseudo clock is inside `advanceTime`. The order is the order of the calls. An action can therefore run inside a delivery, when code run by the delivery advances the clock; 1.6 covers what the delivery then requires (`bug11_adapterRemovedByATimeoutInsideADeliveryDoesNotReceiveTheEvent`). Such a session has one thread, so it is not used with the real-time timer service, whose jobs run on their own thread (7.11).
- *A thread-safe session* appends an insert to the propagation list, where it waits for a flush (`fireAllRules`, or the loop of `fireUntilHalt`). A timer action is appended to the same list, in arrival order, only while the session is firing; otherwise it runs at once, ahead of every insert that is waiting (`SynchronizedPropagationList.addEntry`, `DefaultAgenda.executeTask`). **An event inserted before a deadline but not yet flushed when the deadline passes loses to the timeout:** the sequence fails, and the event is delivered afterwards to a sequence that is no longer waiting. Pinned by `defined_threadSafeSession_timeoutBeforeTheFlushFailsASequenceWhoseEventIsQueued`. An application that inserts events and calls `fireAllRules` at intervals must flush before a deadline can pass, or use `fireUntilHalt`.
- *An action queued behind a delivery in progress* finds, when it runs, whatever the delivery did. If the event reached the gate first, the gate has cancelled a job that had already fired, the step has changed, and the action does nothing (1.5 and the current-job check below). Pinned by `defined_threadSafeSession_timeoutQueuedDuringADeliveryIsStaleOnceTheGateHasMatched`.
- *Cancelling a job that has fired is harmless* on both timer services: `PseudoClockScheduler.removeJob` marks the handle cancelled and counts it towards its next purge; `JDKTimerService.removeJob` marks it cancelled and asks the executor to remove a task it no longer holds. Neither throws.
- *`scheduleJob` returns null only for a trigger with no fire time.* The duration timers of this section always produce a point-in-time trigger, and `cancelJobHandle` and `cancelDeadline` accept a null handle.

**Interface change.** Timers no longer hold their gate; the gate is passed in. This removes the gate/timer reference cycle, so both sides can be final (6.11), and one timer object can serve many gates. It applies to `TimeoutTimer` as well.
```java
public interface PropagationTimer {                         // no default bodies
    void activated(LogicGate gate, SequenceMemory memory, ValueResolver vr);
    boolean holdsMatch();                                   // false for TimeoutTimer
    void matched(LogicGate gate, SequenceMemory memory, ValueResolver vr);
    void failed(LogicGate gate, SequenceMemory memory, ValueResolver vr);   // the gate is deactivating: cancels the job
}

public static final int TIMEOUT = 0, DELAY = 1, DELAY_FROM_MATCH = 2;   // on LogicGate; the values of LogicGateTimerJobContext.kind.
                                                                        // DELAY is a delay from activation

public static class TimeoutTimer implements PropagationTimer {             // constructor TimeoutTimer(Timer)
    private final Timer timer;
    public void activated(LogicGate gate, SequenceMemory memory, ValueResolver vr) { gate.schedule(timer, TIMEOUT, memory, vr); }
    public boolean holdsMatch() { return false; }
    public void matched(LogicGate gate, SequenceMemory memory, ValueResolver vr) { memory.cancelJobHandle(gate.getGateIndex(), vr); }   // onMatched then propagates
    public void failed(LogicGate gate, SequenceMemory memory, ValueResolver vr)  { memory.cancelJobHandle(gate.getGateIndex(), vr); }
}

public static final class DelayFromActivatedTimer implements PropagationTimer {
    private final Timer timer;
    public void activated(LogicGate gate, SequenceMemory memory, ValueResolver vr) { gate.schedule(timer, DELAY, memory, vr); }
    public boolean holdsMatch() { return true; }
    public void matched(LogicGate gate, SequenceMemory memory, ValueResolver vr) { }          // nothing: onMatched holds the match while the job is pending
    public void failed(LogicGate gate, SequenceMemory memory, ValueResolver vr)  { memory.cancelJobHandle(gate.getGateIndex(), vr); }
}

public static final class DelayFromMatchTimer implements PropagationTimer {
    private final Timer timer;
    public void activated(LogicGate gate, SequenceMemory memory, ValueResolver vr) { }
    public boolean holdsMatch() { return true; }
    public void matched(LogicGate gate, SequenceMemory memory, ValueResolver vr) { gate.schedule(timer, DELAY_FROM_MATCH, memory, vr); }
    public void failed(LogicGate gate, SequenceMemory memory, ValueResolver vr)  { memory.cancelJobHandle(gate.getGateIndex(), vr); }
}
```
The delay timers have the constructor `(Timer)`, like `TimeoutTimer`. The `Timer` of all three is one-shot (`DurationTimer`): the timer service reschedules a repeating timer after each firing, when the action has already cleared the gate's handle, so its job could be neither cancelled nor seen by `hasJobHandle`.

**Scheduling.** `void schedule(Timer timer, int kind, SequenceMemory memory, ValueResolver vr)` on `LogicGate` (package-private) first calls `memory.cancelJobHandle(gateIndex, vr)` and then runs the PR's existing scheduling code from `TimeoutTimer.activated` (create the trigger, create the `LogicGateTimerJobContext`, schedule `LogicGateJob`, store the handle), and last calls `ctx.setJobHandle(handle)` with the handle it has just stored. The context's constructor becomes `(ValueResolver, LogicGate, SequenceMemory, int kind)`; it keeps capturing the current `stepEpoch` (1.5). Both are `final int` on the context, which already exists per scheduled job. The context's `jobHandle` field is the PR's (`JobContext.setJobHandle` and `getJobHandle`) and stays non-final: the handle does not exist until the job has been scheduled with its context. The default timer services set it as well; `schedule` sets it itself so that the check in the timer action does not depend on the timer service in use. The leading cancel is what keeps a gate to one job when a revertable gate with a `DelayFromMatchTimer` matches, reverts and matches again inside the delay.

**One place where a gate becomes matched.** `consume`, `activate` and `clearInputBit` each contain a copy of "the gate just matched" today, and `clearInputBit` propagates without consulting the timer (BUG-6). Factor them into one private method on `LogicGate`:
```java
private void onMatched(SequenceMemory memory, ValueResolver vr) {
    memory.setLogicGateMatched(this, true);
    if (propagationTimer == null) {
        propagate(memory, vr);
        return;
    }
    propagationTimer.matched(this, memory, vr);                  // TimeoutTimer: cancel. DelayFromMatch: schedule. DelayFromActivated: nothing
    if (!propagationTimer.holdsMatch() || !memory.hasJobHandle(gateIndex)) propagate(memory, vr);   // held only while a job is pending to release it
}
```
**A match is held only while the gate has a job pending.** `holdsMatch()` says what kind of timer it is; the job handle says whether anything is left to release the match. `SequenceMemory` gets `public boolean hasJobHandle(int gateIndex)`, which is `jobHandles != null && jobHandles[gateIndex] != null`; `cancelJobHandle` and `clearJobHandle` already null the slot. After `matched(...)` has run:

| Timer | Job pending? | Result |
|---|---|---|
| `TimeoutTimer` | no: `matched` cancelled it | propagate now (`holdsMatch()` is false in any case) |
| `DelayFromMatchTimer` | yes: `matched` scheduled it | hold |
| `DelayFromActivatedTimer`, before its job fires | yes | hold |
| `DelayFromActivatedTimer`, after its job has fired | no: the action cleared the handle | propagate now |

Without the second test a `DelayFromActivatedTimer` gate that matches after its job has fired would hold that match with nothing to release it. That happens whenever the release at T does not advance the step: a revertable child gate that is released, reverts and matches again; or a failure handler that keeps the sequence running after the job failed it (3.9).
`matched` is called for every timer, so a `TimeoutTimer`'s job is cancelled at the match and not only when the step is deactivated. That matters for a timed gate that feeds a parent gate: the step does not advance when it matches, `stepEpoch` does not change, and `resetPrior` clears the matched flag on propagation, so a job left scheduled would fail a sequence whose gate met its deadline.

**Activation order.** `LogicGate.activate()`, in this order: registers its adapters; calls `propagationTimer.activated(this, memory, vr)` when it has a timer; then evaluates the gate function and, when it is true and the gate is not already matched, calls `onMatched`. Today `activated` is called only when the gate is not already true, so a gate that is true at activation (NOR, NAND, XNOR) would never schedule its delay and "none of these within T" would hang (DES-9).

**Timer action (one for all three timers):**
```java
public void execute(ValueResolver vr) {
    LogicGate gate = jobCtx.getGate();
    SequenceMemory memory = jobCtx.getSequenceMemory();
    if (jobCtx.getStepEpoch() != memory.getStepEpoch() || !memory.getSequencerMemory().isValid()) return;   // stale (1.5), or the session was reset
    if (memory.getJobHandle(gate.getGateIndex()) != jobCtx.getJobHandle()) return;   // not the gate's current job: cancelled or replaced after it fired
    memory.clearJobHandle(gate.getGateIndex());                          // the job is firing, not being cancelled
    int kind = jobCtx.getKind();
    if (kind == TIMEOUT) {
        if (!memory.isLogicGateMatched(gate)) memory.getSequence().fail(memory, FailureCause.STEP_TIMEOUT, gate, vr);
        return;
    }
    if (memory.isLogicGateMatched(gate)) gate.propagate(memory, vr);     // delay elapsed, match held: release it
    else if (kind == DELAY) memory.getSequence().fail(memory, FailureCause.DELAY, gate, vr);   // delay from activation elapsed, no match
    // DELAY_FROM_MATCH and not matched: nothing. The step waits; a later match schedules a new delay
}
```
The epoch and validity check and the `clearJobHandle` line are the PR's and stay as they are; the current-job check goes between them. The matched flag stays set while a match is held, which is how the action knows to release it. A revertable gate that stops matching during the delay clears the flag through the normal reversion path, and the action then applies the rule of its kind: a `DELAY` job fails the sequence, and a `DELAY_FROM_MATCH` job does nothing.

**A timed gate reset by its parent.** A parent gate that propagates resets each of its input gates through `resetPrior`, and that reset does not cancel an input gate's job. It reaches a timed input gate whose job is still pending when the parent can match without that input (OR, XOR, NOR, NAND, a custom function) and the step does not end with the parent's propagation: the parent is not the step's root, or is a root whose output counter is not yet satisfied. The rule is one sentence: a held match is discarded by the reset, the job stays scheduled, and when it fires the action applies the rule of its kind to the gate as it then is.

| Kind | The gate when the job fires | Result |
|---|---|---|
| `TIMEOUT` | not matched since the reset | fail with `STEP_TIMEOUT`: the deadline is the gate's, from its activation, and the reset does not move it |
| `TIMEOUT` | matched again before the job fired | that match cancelled the job; nothing fires |
| `DELAY` | not matched | fail with `DELAY`: the gate is not true at T |
| `DELAY` | matched again, held | released at T |
| `DELAY_FROM_MATCH` | not matched | nothing: the job was for a match the reset discarded |
| `DELAY_FROM_MATCH` | matched again | that match replaced the job (`schedule`); the old action is not for the current job (invariant 7) |

Nothing is added to `resetPrior` for this: the action already reads the gate's state when it runs.

**The action acts only for the gate's current job.** A job that has fired has queued its action, and cancelling the job afterwards does not remove the action (1.5). `stepEpoch` makes such an action harmless when the step has changed. It does not when the job was cancelled or replaced inside the same step: a `TimeoutTimer` gate that is not the step's root matches, which cancels its job and does not advance the step; or a revertable `DelayFromMatchTimer` gate reverts and matches again, and `schedule` replaces its job. The queued action of the old job would then fail a sequence whose gate met its deadline, or clear the new job's handle and release the second match at once, leaving the new job scheduled with nothing able to cancel it. So the action compares handles: `SequenceMemory` gets `public JobHandle getJobHandle(int gateIndex)`, which is `jobHandles == null ? null : jobHandles[gateIndex]`, beside `hasJobHandle`, and the action returns unless that is the handle of its own context (set by `schedule`). The order of the three steps is fixed:
1. The epoch and validity check comes first. After a session reset the memory belongs to a discarded run and is not read further, and a context built by hand in a test (the `bug2_*` tests) has a null handle, which would equal an empty slot.
2. The current-job check comes second, before anything is written: an action that is not for the current job must not clear the slot, which may hold a newer job's handle.
3. `clearJobHandle` comes third; from there the action is the PR's, with the `kind` branch.

`cancelJobHandle` (from `matched`, `failed` and the leading cancel of `schedule`) nulls the slot, and `schedule` then stores a new handle, so a cancelled or replaced job never passes the check. The comparison is one array read and one field read in the timer action, off the signal path.

**Invariants:**
1. The matched flag is set in one place, `onMatched`.
2. A gate has at most one scheduled job, and none once it is deactivated (`failed`) or, for a `TimeoutTimer`, once it has matched.
3. A timer action acts only on the step it was scheduled in: one that runs after the step changed, or after a session reset, does nothing.
4. A held match is released exactly once, by the timer action; a restart or a failure in between discards it, and so does a reset of the gate by a parent that propagated without it. That reset leaves the job scheduled, and its action applies the rule of its kind to the gate as it then is ("A timed gate reset by its parent").
5. `activated` runs before the gate function is evaluated at activation.
6. A match is held only while the gate has a job pending. A gate with no job pending propagates its match at once, whatever its timer.
7. A timer action acts only for the gate's current job: one whose job was cancelled, or replaced by a later `schedule`, after it fired does nothing and leaves the gate's handle as it is.
8. A `DelayFromMatchTimer` never fails a sequence: its action releases a held match or does nothing. Cause `DELAY` (3.9) arises only from a `DelayFromActivatedTimer`.

**A timer and an output counter do not go on the same gate.** A held match keeps the gate's matched flag set, so further matches inside the delay are not new matches: three events inside the delay reach an output counter as one, when the job fires. A `TimeoutTimer` fails differently: `matched` cancels its job at the gate's first match, while the counter may still be waiting, and the step is left with no deadline (the DSL already refuses `within` around a count on a composite for this reason, 4.6). A count that must be met inside a window is an input counter, which counts before the gate. The circuit builder rejects a gate that has both (7.10, rule C6), whether the counter was given with `outputCounter(...)` or, for the main root, as the builder's `output`. Until 7.10 no hand-wired test builds one. Open possibility, not built: a `TimeoutTimer` with an output counter could mean "N matches within T" if the job were cancelled when the counter is satisfied instead of at the gate's first match, and the timeout action tested the counter's matched bit instead of the gate's.

**A `TimeoutTimer` may be on any gate.** Its meaning is the same wherever it is: the gate must match within T of its activation, which is the activation of its step. One job is scheduled at activation; the gate's first match cancels it; if it fires first, the sequence fails with `STEP_TIMEOUT`. The timer is not armed again inside the same activation. By the gate's place in its circuit:
- *The step's root.* The match advances the step. This is the only placement the DSL builds: `within` goes on the root, and `buildStepGate` rejects a nested `within` (4.6).
- *A child gate.* The match cancels the job and sets the parent's bit; the step does not advance. From then on the gate has no deadline: it met it. That stays so when a revertable child later reverts and clears its parent's bit: the step waits for the gate to match again, as a step with no timer waits, and a second match propagates at once. The timer is not re-armed on reversion: there is no one deadline to give it (a full T, or what was left of the first), and a reverted gate with no timer is in the same state. A deadline on the step as a whole is a `TimeoutTimer` on the step's root, or the sequence's deadline (3.4).
- *A gate of a veto tree.* The same. For the tree's root this reads: the vetoing match must come within T. When it does, the job is cancelled, the sequence restarts (4.1) and the new activation schedules a new job; when it does not, the sequence fails. The step therefore ends by T unless its main root matches first, which deactivates the step and cancels the job. On a veto root the timer behaves exactly as on the main root: in both placements the step is left by T, through its main root, through a veto and the restart that follows, or through the failure.

A `TimeoutTimer` on a gate that matches at activation (an XNOR gate over filters, or a NOR or NAND gate) is defined. `activated` schedules the job, the gate function is then true, and `matched` cancels the job inside the same `activate` call (Activation order, above): the step advances at once and the job never fires. That is the meaning of the timer, since the gate matches within T of its activation, and the circuit builder accepts it (7.10, rule C8 is withdrawn). The DSL form that produces it, `within(d, noneOrAll(a, b))`, has no effect, and `ViewPatternBuilder` rejects it (4.6, "`within` over a step that matches on activation").

Two things make the placements other than the step's root correct, where the match does not advance the step and `stepEpoch` does not change: the job is cancelled at the match (invariant 2), and an action that was already queued when the gate matched is not for the gate's current job and does nothing (invariant 7). An earlier version of this section had the second case open and restricted `TimeoutTimer` to the main root (rule C3 of 7.10); with invariant 7 the restriction has no defect left to prevent and is withdrawn (DES-46). The original allowed a timer on any gate.

**Tests:** For each delay timer: match before the delay releases at the delay; no match by the delay fails (activated) or never schedules (match). NOR gate with `DelayFromActivatedTimer`, built with `statusCanRevert = true` (1.3): no event within the delay advances the step; an event within the delay fails it. A revertable gate with a `DelayFromMatchTimer` that matches, reverts and does not match again: nothing fails, the step is still active and no job is scheduled once the delay has passed, and a later match is released one delay after it; the same with the second match inside the first delay, which is released one delay after the second match (invariant 8). A timed input gate reset by a parent that propagated without it, one test per job kind (the table of "A timed gate reset by its parent"): a `TimeoutTimer` input that has not matched fails the sequence at T; a `DelayFromActivatedTimer` input whose held match was discarded fails it at T; a `DelayFromMatchTimer` input whose held match was discarded does nothing at the delay and leaves the step active. A queued action that runs after the step has advanced does nothing (same shape as the `bug2_*` tests). One test per invariant: activation order (invariant 5), on a gate that is true at activation (an XNOR gate with no input matched) with a `TimeoutTimer`: the step advances at activation, no job is left scheduled, and advancing the clock past T fails nothing; a timed non-root gate leaves no job after it matches; a restart while a match is held; a gate that matches, reverts and matches again inside a `DelayFromMatchTimer` delay has one job; a revertable child gate with a `DelayFromActivatedTimer` that is released at the delay, reverts and matches again sets its parent's bit at that second match, with no job scheduled (invariant 6); for invariant 7, an action built on the gate's current handle and run after that job was cancelled (a `TimeoutTimer` child gate that matched) or replaced (a `DelayFromMatchTimer` gate that reverted and matched again) does nothing. A `TimeoutTimer` on a child gate, revertable and not, and on a veto root: match within T, no match by T, and, for the revertable child, match then reversion with no second match (the step waits; nothing fails). Port the original's `PhreakSequencerSignalProcessorTimerTest`; its `testTimeoutWithCountFailure` needs the counter of 2.1.

**Performance:** Timers are off the signal path. `holdsMatch()` is one call, and `hasJobHandle` one array read, on a path that already schedules or propagates; a gate with no timer reaches neither. The current-job check is in the timer action only.

### 2.3 Pack gate and counter matched state into bitmasks

**Comparison:** New improvement — extends Section 3.4 item 1 (SignalStatus → boolean[]) further to bitmask
**Instructions:** P3 (register-indexed primitives), P4 (bitmask arithmetic)

**Files:** `drools-base/.../Sequence.java` — SequenceMemory inner class; `drools-base/.../signalprocessors/LogicGate.java` (`matchedBit`); `drools-base/.../signalprocessors/LogicCircuit.java` (assigns the bits, enforces the bound); `sequencing-review-bench/src/seqbench/Support.java` and `ReviewBenchmarks.java` (the `PredicateGate` and `SwitchGate` prototypes use the index-taking accessors and have no matched bit: they are deleted with their two `gatePredicate` variants, `copy-4types` and `switch-4ops`)

**What:** Replace `boolean[] gateMatched` with `long matchedMask`, and keep counter matched state in `long counterMatchedMask`.

**The bound is per step (decided).** `gateIndex` counts gates across the whole sequence — one per pattern plus one per composite and per absence guard — and a sequence of 33 `or(a, b)` steps already has 99 gates. The `LogicGate` constructor's existing check limits the *inputs of one gate*, not the number of gates, so it does not bound the mask (DES-8). Only one step's gates are live at a time, so the mask is indexed by the gate's position in its step:

- `LogicGate` gets `private long matchedBit`, `public final long getMatchedBit()` (final: G3) and a package-private `void assignMatchedBit(long)`. The `LogicGate` constructors do not change: a gate does not know its position until its circuit is built, and 41 existing constructions (38 of them in hand-wired tests) would otherwise each have to compute it.
- `LogicCircuit`'s constructor is where the position is known. It throws `IllegalArgumentException("LogicCircuit: supports at most 64 gates; got " + gates.length)` when `gates.length > Long.SIZE`, and otherwise calls `gates[i].assignMatchedBit(1L << i)`. The message cannot name the step: a circuit does not know which step it will belong to. The field is assigned once and is not final (6.11).
- A gate belongs to one circuit, and every gate of a step is in its circuit's array, input gates included. A gate left out would keep bit 0 and never be seen as matched. `KiePackagesBuilder` and the hand-wired tests already build circuits that way.
- `gateMemory` stays indexed by `gateIndex` and is unbounded, as today.
- The same bound applies to counters. A `ConditionalSignalCounter` is new, so its bit is a constructor argument: `final long matchedBit`, `1L <<` its position among the step's counters (2.1). `LogicCircuit`'s constructor counts the counters of its gates and rejects more than 64 with the same exception (added with the counter wiring, 2.1).

Sequences of any length remain valid. The limit is 64 gates and 64 counters in one step.

**Current (PR):**
```java
private boolean[] gateMatched;     // 1 byte per gate, separate array object
// isLogicGateMatched(i): return gateMatched[i];
// setLogicGateMatched(i, v): gateMatched[i] = v;
// resetLogicGateMemory(i): gateMemory[i] = 0; gateMatched[i] = false;      — one gate; there is no reset-all
```

**Proposed:**
```java
private long matchedMask;           // 1 bit per gate of the active step
private long counterMatchedMask;    // 1 bit per counter of the active step
// isLogicGateMatched(LogicGate gate):          (matchedMask & gate.getMatchedBit()) != 0
// setLogicGateMatched(LogicGate gate, true):   matchedMask |= gate.getMatchedBit()
// setLogicGateMatched(LogicGate gate, false):  matchedMask &= ~gate.getMatchedBit()
// resetLogicGateMemory(LogicGate gate):        gateMemory[gate.getGateIndex()] = 0; matchedMask &= ~gate.getMatchedBit()   — that gate only
```
The accessors take the gate instead of the index. The fields stay private; `LogicGate` is in another package and reaches them through the accessors, which are inlined (6.6).

**Reset clears one gate, never all.** `resetLogicGateMemory` is called from `resetPrior` for each input gate while the parent's own bit must survive. Clearing the whole mask there would break reversion: in `and(oneOf(A, B), C)`, after A the XOR gate is matched; if its bit were cleared when it reset its inputs, the arrival of B would not be seen as a reversion and no veto would fire. The mask is zeroed as a whole in exactly one place, `SequenceMemory.setStep`/`incrementStep`, when the active step changes.

**Also remove** the `gateMemory.length + counterMemories.length` sizing of the matched array in the `SequenceMemory` constructor, and the `ValueResolver` parameter of `resetLogicGateMemory`, which is never read (one fewer argument on every `resetPrior`).

**Tests:** `and(oneOf(A, B), C)`: A, B, C restarts the sequence and does not advance. A circuit with 65 gates is rejected by the `LogicCircuit` constructor. A sequence with 100 gates over many steps runs. A gate matched in one step is not reported matched after the step advances.

**Why this is better:**
- **Eliminates the `boolean[]` array entirely** — one fewer object reference in SequenceMemory, one fewer cache line to load
- **No shift on the signal path** — the bit is a field of the gate, assigned once when its circuit is built
- **Naturally extends the bitmask philosophy** — `matchedMask` aligns with `gateMemory` (long[]) and `allMatched` (long). The `boolean[]` was the last non-bitmask state in the gate evaluation path

**Performance impact:** Eliminates an array allocation per SequenceMemory and an array access per gate evaluation. The bitmask operations (`|`, `&`, `~`) are single CPU instructions.

### 2.4 Patterns as direct gate inputs (no leaf gate per pattern)

**Comparison:** Section 3.6 (second list)
**Instructions:** P2, P9, P14

**File:** `drools-model/drools-model-compiler/.../KiePackagesBuilder.java` (`buildStepGate`)

**Defect:** For `and(A, B)` the builder creates a leaf AND gate for A, a leaf AND gate for B, and a parent gate fed by the two leaves through two `LogicGateOutputSignalProcessor` objects. Every signal then runs `LogicGate.consume` twice, `resetPrior` once and two extra virtual calls. The engine does not need the leaves: a gate takes any number of filters as inputs (`filterIndexes`), and the original's tests wire two patterns into one gate. Measured (`leafGates`): 8.31 ns per signal with a leaf per pattern, 2.98 ns with the patterns as direct inputs (PERF-2). The leaf layer also uses up gate positions, which matters for the 64-per-step bound of 2.3.

**Design:** In `buildStepGate`, when a composite's child is a plain pattern, add the pattern's filter index and adapter index to the composite's own `filterIndexes` and `signalAdapterIndexes` and create no leaf. A child gate is created only for a nested composite. That is the only other kind of child `buildStepGate` accepts: it rejects a nested `within(...)` at its first line, so no pattern inside a composite carries a timer, and absence guards are built by `buildSequenceElement`, not as composite children. A counted pattern (4.6) needs no child gate either: its counter sits on the composite's own input (2.1). Bit positions within the composite: direct filters first, in child order, which `LogicGate.activate` numbers 1 to `d`; then child gates in child order, wired with `SignalIndex.of(parent, d + k + 1)`. The composite's `nbrOfInputGates` is the number of child gates. A step that is a single pattern keeps its one gate.

**Checks:** The existing `PatternDSLSequenceCompositeTest`, `PatternDSLSequenceOneOfStepTest`, `PatternDSLSequenceNoneOrAllStepTest`, `PatternDSLSequenceAbsentStepTest` and `PatternDSLSequenceWithinTest` pass unchanged. Gate-count assertions: `and(A, B)` builds one gate; `and(oneOf(A, B), C)` builds two. The end-to-end `signalThroughput` benchmark (0.1) is not worse than its baseline; `leafGates` stays as the record of the measurement above and is not re-pointed at the DSL.

**Consequence for 6.8:** That section's premise becomes "a multi-input gate usually does not match on a given signal". Before this change it is false, because a single-input leaf matches on every signal.

---

## Phase 3: State Machine Capability Restoration

Sections 3.1 to 3.5 are one design. It was traced against the PR code for a root loop, one and two levels of sub-sequence, a composite of loop and timeout, a veto inside a composite, a timeout expiring inside a sub-sequence, and a left-tuple delete with a sub-sequence active (review findings DES-1 to DES-7). It allocates nothing, adds one interface dispatch only when a composite controller is installed, and keeps the PR's rule that the controller owns `start`, `next` and `restart`.

Three rules hold throughout:

1. **One place advances a step:** `DefaultController.next()`, which is `final`.
2. **One place completes a sequence:** `Sequence.complete()`. It decides between "pop and advance the parent" and "fire the rule". Controllers call it; none tests the stack depth.
3. **Every other exit goes through `Sequence.abort()`:** restart of a parent, failure (through the failing step's failure handler, whose default stops the stack; 3.9), left-tuple delete and update. `abort` cancels the deadline and deactivates the current step, and a `SequenceStep` aborts its child first. A session reset is the one exception: it discards the memories wholesale and needs no abort (3.1, "Session reset").

### 3.1 Sub-sequence stack and lifecycle exits

**Status:** BUG-3, BUG-4, BUG-7 (empty sequence) and BUG-8 are fixed on the PR by the commit named in 0.3; `cancelDeadline`, the constructor check and `clearData()` in `start` already exist. What remains here is the stack and the `complete` / `abort` structure. The regression tests must pass before and after.

**Comparison:** Section 3.2 (Capabilities Removed, item 1); Section 2.2 (Sequencer/SequencerMemory — stack removed); Section 3.7 (BUG-3, BUG-4, BUG-7, BUG-8)
**Instructions:** P1, P5 (lazy allocation), P10 (array, not a collection), P12 (root vs sub-sequence), P13 (capability completeness), P14 (preserve per-filter-slot data model)

**Files:**
- `drools-base/.../SequencerMemory.java` (interface)
- `drools-core/.../SequencerMemoryImpl.java` (implementation)
- `drools-base/.../sequencing/Sequence.java` (`complete`, `abort`, `start`, `fail`, constructor, `SequenceTimerAction.execute`)
- `drools-base/.../sequencing/Sequencer.java` (`start`, `stop`)
- `drools-core/.../SequenceNode.java` (the two `stop` call sites)
- `sequencing-review-bench/src/seqbench/Support.java` (`StubSequencerMemory` implements the interface: it loses the two removed methods and gets the six stack methods as stubs, `getParentSequence` among them, returning null. The stubs do nothing and are correct for that reason only: no benchmark that uses the stub starts, advances or completes a sequence, so `complete` and `SequenceStep` never read the stack through it; 0.1)

**Interface:**
```java
interface SequencerMemory {
    // added
    void pushSequence(SequenceMemory sm);
    SequenceMemory popSequence();
    SequenceMemory getCurrentSequence();
    int getStackDepth();
    void clearStack();
    SequenceMemory getParentSequence(SequenceMemory child);   // the entry below child on the stack; null for the root and for a memory not on the stack

    // removed: getChildSequenceMemory(), setChildSequenceMemory(SequenceMemory)

    // every other method of the PR's interface stays as it is, among them:
    SequenceMemory getOrCreateSequenceMemory(Sequence seq, CircularArrayList<Object> data);
    SequenceMemory getSequenceMemory(Sequence seq);
    Sequencer getSequencer();
    CircularArrayList<Object> getData();
    boolean isValid();
    void match(ValueResolver vr);  // PR's full segment notification
}
```

**SequencerMemoryImpl — an array stack, not an `ArrayList` (P10, Hard Rule 2):**
```java
private final SequenceMemory[] stack;      // allocated in the constructor, after this.sequencer is assigned: new SequenceMemory[sequencer.getSequences().length]
private int depth;

public void pushSequence(SequenceMemory m) { stack[depth++] = m; }
public SequenceMemory popSequence()        { SequenceMemory m = stack[--depth]; stack[depth] = null; return m; }
public SequenceMemory getCurrentSequence() { return depth == 0 ? null : stack[depth - 1]; }
public int getStackDepth()                 { return depth; }
public void clearStack()                   { java.util.Arrays.fill(stack, 0, depth, null); depth = 0; }
public SequenceMemory getParentSequence(SequenceMemory child) {
    for (int i = depth - 1; i > 0; i--) if (stack[i] == child) return stack[i - 1];
    return null;
}
```
`getParentSequence` is for a step failure handler that hands a child's failure to its parent (3.9): the handler is given the child's memory, and nothing else leads from a child to the sequence that contains it (`Step.getParentSequence()` is not restored, 3.8). It is called on the failure path only. The stack can never be deeper than the number of sequences of the node, so the array never grows. It is allocated in the constructor body and not in a field initialiser: an initialiser runs before the constructor assigns `sequencer` and would read null. `getCurrentSequence()` returns null at depth 0, the state after every `stop` and every default `fail`, as the original's did; it is called on step transitions and from tests, never per signal. `popSequence()` is never called at depth 0 (invariant 5) and has no test for it. `match()` is unchanged. The PR's single `childSequenceMemory` field goes, with its getter and setter: `pushSequence` replaces the setter, and the root is read with `getSequenceMemory(getSequencer().getSequence())`, which returns it whether or not it is on the stack. The getter's one reader is the test helper `AbstractPhreakSequencerSubsequenceTest.getCurrentStep`, which would get null from `stack[0]` after every `stop` and `fail`; it changes to the call above. That helper reports the root's step, which is what the PR's single-sequence tests assert; the tests ported from the original for sub-sequences assert the step of the sequence on top of the stack and use a second helper (3.2, "Porting the original's sub-sequence tests"). The consequence reads slots through `getData()` and is not affected.

**Completion, abort, start and fail on `Sequence`:**
```java
// the single completion point (P12); package-private, called by the controllers nested in Sequence
static void complete(SequenceMemory m, ValueResolver vr) {
    m.cancelDeadline(vr);
    SequencerMemory sm = m.getSequencerMemory();
    if (sm.getStackDepth() > 1) {
        sm.popSequence();
        SequenceMemory parent = sm.getCurrentSequence();
        parent.getSequence().next(parent, vr);
    } else {
        sm.match(vr);                          // the root stays on the stack at step == steps.length
    }
}

// deactivate without completing; public, because SequenceStep (package steps) calls it
public void abort(SequenceMemory m, ValueResolver vr) {
    m.cancelDeadline(vr);
    int step = m.getStep();
    if (step < steps.length) {
        steps[step].deactivate(m, vr);         // a SequenceStep aborts its child first (3.2)
        m.setStep(steps.length);
    }
}

// entry from Sequencer.start and SequenceStep.activate
public void start(SequenceMemory m, ValueResolver vr) {
    m.setCount(0);
    m.clearData();                             // a restart after a left-tuple update must not see old facts (BUG-4)
    if (onStart != null) {                     // once per attempt: here and in a veto restart; not on a loop pass (3.3, 3.5)
        int stepEpoch = m.getStepEpoch(), runEpoch = m.getRunEpoch();
        onStart.accept(m);
        if (m.getStepEpoch() != stepEpoch || m.getRunEpoch() != runEpoch) return;   // stopped from inside the callback (below)
    }
    controller.start(m, vr);
}

// a failure anywhere fails the whole stack; this is the body until 3.8
public void fail(SequenceMemory m, FailureCause cause, SignalProcessor source, ValueResolver vr) {   // cause and source: 2.1, 3.9; not read until 3.8
    SequencerMemory sm = m.getSequencerMemory();
    sm.getSequencer().stop(sm, vr);
}
```
`fail` has this body only until the step failure handler exists. 3.8 moves the two lines into the default handler, `FailStackFailureHandler`, and `fail` becomes the dispatch to the current step's handler (3.9). With the default handler the behaviour is the one described here, and everything this section says about `fail` holds for it.
`m.cancelDeadline(vr)` cancels the whole-sequence job if one is scheduled, clears the handle and increments `runEpoch` (1.5). It is a no-op for a sequence with no deadline.
3.7 adds one line to `complete` and one to `abort`, `m.clearHistory()`, directly after `m.cancelDeadline(vr)`; it is a no-op for a sequence that does not record.

**`Sequencer`:**
```java
public void start(SequencerMemory sm, ValueResolver vr) {
    SequenceMemory root = sm.getOrCreateSequenceMemory(sequence, sm.getData());
    sm.pushSequence(root);
    sequence.start(root, vr);
}

public void stop(SequencerMemory sm, ValueResolver vr) {   // takes SequencerMemory, as the original did
    SequenceMemory root = sm.getSequenceMemory(sequence);
    if (root != null) sequence.abort(root, vr);
    sm.clearStack();
}
```
`stop` aborts from the root down: each `SequenceStep.deactivate` aborts and pops its child before the parent's step is deactivated, so no adapter of any level stays registered. The two call sites in `SequenceNode` (`doLeftDeletes`, `doLeftUpdates`) pass the sequencer memory and no longer look up the sequence memory themselves.

**Order of operations (each is the order of the sketch, and none may be reordered):**
- `Sequencer.start`: get or create the root memory; push it; `sequence.start`. It runs only at depth 0, that is, on a new sequencer memory or after `stop`. `doLeftUpdates` calls `stop` and then `start`.
- `Sequence.start`: reset the count (3.3); clear the owned slots; set the step to 0 (7.13); `onStart` (3.5); `controller.start`.
- `Sequence.complete`: cancel the deadline; then either pop and call `next` on the parent, or `match`. The pop comes before the parent's `next`, because that `next` deactivates the parent's `SequenceStep`, which tests whether the child is still on the stack (3.2).
- `Sequence.abort`: cancel the deadline; deactivate the current step; set the step to `steps.length`. The step is deactivated first; `setStep` then zeroes the matched masks (2.3) and advances `stepEpoch`, which turns a timer action that is already queued into a no-op (1.5).
- `Sequencer.stop`: abort the root; clear the stack. The stack is cleared last, because the abort walks it.
- `Sequence.fail`: `Sequencer.stop`, from whatever level it is called on (from 3.8, through the failing step's handler, whose default does exactly this; 3.9).

**Invariants:**
1. While a sequencer runs, `stack[0 .. depth)` is the root followed by each active child in order, and `getCurrentSequence()` is the sequence whose step is waiting for events.
2. After a root completes, it stays on the stack at `step == steps.length` (depth 1), with no adapter registered and no job scheduled. `match` is called once.
3. After `stop`, or `fail` with the default failure handler (3.9): depth is 0, every sequence memory of the sequencer is at `step == steps.length`, no adapter is registered and no job is scheduled. The memories stay reachable through `getSequenceMemory`.
4. `abort` and `stop` are idempotent: on a memory already at `steps.length` they cancel nothing, deactivate nothing and do not throw.
5. `match` is called from `Sequence.complete` only. A sequence is popped by `Sequence.complete` (it completed) or by `SequenceStep.deactivate` (it was aborted) and nowhere else. `clearStack` is called from `Sequencer.stop` only.
6. `cancelDeadline` is called from `complete`, `abort` and the code that arms a deadline (`TimeoutController.start` today, `arm` from 3.4) and nowhere else.

**A callback that throws.** `onStart`, `onEnd` (3.5), a loop predicate (3.3), an action (3.6) and a failure handler (3.8) are caller code. An exception from any of them propagates to the caller, and nothing in the engine catches it. The sequencer memory is then unspecified (for example a child at `steps.length` that is still on the stack with its deadline scheduled) until `Sequencer.stop` runs, on a left-tuple delete or update. `stop` is safe in every such state: `abort` cancels a deadline whatever the step is, `SequenceStep.deactivate` aborts and pops whatever is above its parent, and `clearStack` removes the rest. There is no other recovery.

**A callback that inserts an event, or moves the clock.** The same caller code can insert an event the node accepts, and in a session that is not thread-safe the event is delivered before the callback returns (1.6, item 4 of "Defined behaviour"). At each of these call sites the calling sequence has no adapter registered (its step is not yet active, or is already deactivated, or is an action step), so the event reaches the sequences of other left tuples and not the caller's. In a thread-safe session the event is delivered after the current delivery, and by then the calling sequence may have adapters registered again: the next pass of a loop after `onEnd`, or the next step after an action. There it can receive its own event. A looping sequence whose callback inserts an event it waits for therefore behaves differently in the two kinds of session; that is the session's delivery order (1.6), not a fault of the sequence (found in the review of 3.5). A pseudo clock advanced from a callback is different: it runs timeout actions at once (2.2), and the deadline of the calling sequence, or of a sequence below it on the stack, then stops the whole stack while the callback is still running. The delivery layer keeps its invariant by itself. The lifecycle code keeps its own by one rule: **after a call to caller code, the engine continues only if the sequence memory is still in the step and the run it was in before the call.** The two epochs of 1.5 are that test: the code reads `stepEpoch` and `runEpoch` before the call and returns when either differs afterwards. `stepEpoch` changes on every step transition, start and restart (`setStep`, `incrementStep`); `runEpoch` changes on every completion and every abort, including the abort of a memory that is already at `steps.length` or has not started (`cancelDeadline` increments it unconditionally, and `complete` and `abort` both call it first). Between them, nothing that `next`, `start`, `restart`, `complete`, `abort`, `Sequencer.stop` or `fail` does to a sequence memory leaves both unchanged. Both fields are already there, so the rule costs two reads and two compares per callback, off the signal path. Each section that calls caller code applies it at the call it adds: `onStart` and `onEnd` (3.5), the loop predicate (3.3) and the action of an action step (3.6). A failure handler (3.9) is the last thing `Sequence.fail` does, and a failure site does nothing more with the sequence memory after `fail` returns, so no check follows it. The rule is applied in every session: in a thread-safe one an inserted event is delivered after the outer delivery has ended and the check never fails for that reason, and the code does not ask which kind of session it is in.

*Tests* (one per call site, all in a session that is not thread-safe; in each the caller code advances the pseudo clock past a whole-sequence deadline that is armed at that moment): after the call returns, invariant 3 holds (depth 0, every memory at `steps.length`, no adapter registered, no job scheduled) and the rule does not fire. The deadline that is armed differs by call site, and so does the section that can write the test:
- `onEnd`, and `onStart` in a veto restart: a root sequence under a `TimeoutController` (3.5).
- the action of an action step: a root sequence under a `TimeoutController` with the action step in the middle (3.6).
- the loop predicate: a root sequence under a `CompositeController` of a loop and a timeout (3.4, which is the first section where a looping sequence has a deadline).
- `onStart` in `Sequence.start`: the sequence's own deadline is not armed yet, so the test uses a child sequence whose `onStart` passes the deadline of its parent (3.2).

A second test for `onEnd` and for the action inserts, from the caller code, an event that the node accepts for another left tuple, and asserts that the other tuple advanced one step and the calling sequence continued as if nothing had been inserted.

**A deadline that expires at the end of a pass (decided).** `DefaultController.next` advances the step to `steps.length` before it calls `onEnd` and `end`, and `LoopController.end` calls its predicate there (3.3). For that stretch the memory reads `steps.length` although the sequence has neither completed nor been aborted: it is on the stack, its deadline is armed, and under a loop another pass may follow. The fix commit's `SequenceTimerAction.execute` calls `fail` only when the step is below `steps.length`. A deadline that expires in that stretch, because the caller code moved a pseudo clock, would therefore be dropped with its job gone and both epochs unchanged: the check after the call passes, a sequence that does not loop completes and fires, and a looping one makes its remaining passes with no deadline. Two of the tests above (`onEnd`, and the loop predicate) cannot pass on that code (DES-72).

The test on the step is removed from `SequenceTimerAction.execute`. After its stale check and the line that clears the handle, the action calls `fail(m, FailureCause.DEADLINE, null, vr)` and nothing else. The stale check is enough by itself: `complete` and `abort` both begin with `cancelDeadline`, which advances `runEpoch`, so an action that passes the check belongs to a sequence that has not finished, whatever its step reads. The test on the step was the PR's protection before `runEpoch` existed; since the fix commit it can be false only in this stretch, where it is wrong. `fail` then stops the stack: `Sequencer.stop` aborts the root, and `abort` on a memory at `steps.length` deactivates nothing but advances `runEpoch` through `cancelDeadline`, so the check after the caller code returns. From 3.8 the failure goes through the handler of the step that ended the pass (3.9, "At the end of a pass the handler is the last step's"). The change is made with `complete` and `abort`, which are what make the stale check sufficient. Nothing else can reach a sequence in this stretch: its step is deactivated, so it has no adapter, no gate job and no counter that can signal.

**Completion evaluates the path at once, and can do so inside an evaluation.** `SequencerMemoryImpl.match` creates the child tuple, stages it on the node memory, marks the node dirty in its segment and calls `RuleNetworkEvaluator.forceFlushLeftTuple` for the first path of the segment, then `forceFlushWhenSubnetwork`. This is unchanged by this section, which only makes `Sequence.complete` its one caller. Where it is reached from decides what it runs inside:
- *From a delivery* (an event completes the last step): the evaluation starts from the insert, outside any evaluation of the network, as the stream-mode flush of a left input adapter does. When the insert was made by a rule's consequence, the path is evaluated while that rule is firing, which the engine already allows for events.
- *From a timer action:* no timer action completes a sequence in the PR; both call `Sequence.fail`. The delay timers of 2.2 release a held match from an action, and a release that completes the last step reaches `match` from wherever the action runs (2.2, "Order of a timer action and an insert"): inside `advanceTime` in a session that is not thread-safe, and from the propagation list or `executeTask` in a thread-safe one. None of those is inside an evaluation of the network.
- *From `Sequencer.start`* (every step of the sequence is complete when it is activated): `start` runs inside `PhreakSequenceNode.doNode`, which runs inside the evaluation of the path. `match` then starts a second evaluation of the same path inside the first. This is safe as the code stands: the evaluator keeps its state in a cursor and a stack that are local to each evaluation; the inner one skips the nodes of the segment that are not dirty and begins at the sequence node, moves the staged child tuple on and evaluates the rest of the path; the outer one puts back what it saved of the next segment's staged tuples and finds nothing more to do. Pinned by `defined_sequenceCompleteAtActivationMatchesOncePerTuple`: one match for each left tuple, one new match and no old one after an update of the left tuple, none after its delete.

Two properties of this follow for later sections. On a left-tuple update, `doLeftUpdates` stops the sequence, which stages the delete of the old child tuple in the outer evaluation, and starts it again; if the new run completes at activation, the insert of the new child is evaluated before that delete is. The node below sees the insert first, and the result after the outer evaluation is one match. And each completion allocates the child tuple, an empty tuple set, a cursor and a stack: completion is not on the per-event path (P1). The signal loop of the zero-allocation test does not complete a sequence, and its second case holds a completion to the per-completion budget of 5.1 (6.14).

**`Sequence` constructor:** the public constructor throws `IllegalArgumentException` for zero steps; `clone()` uses a private constructor that skips the check (BUG-7, first half). Each later section that adds a field to `Sequence` (3.5, 3.7, 4.5) also carries it through that private constructor or through `clone()`.

**Session reset.** `SequenceNodeMemory.reset()` is not changed. It implements `Memory.reset()`, which takes no argument, and `ConcurrentNodeMemories.resetAllMemories()` calls it with none, so it has no `ValueResolver` with which to cancel a job or deactivate a step. It does not need one. The fix commit made a reset safe without stopping anything: the reset increments `generation`, so every timer action queued before it finds `isValid()` false and returns (BUG-8); `StatefulKnowledgeSessionImpl.reset()` resets the timer service after the node memories, which drops every scheduled job; and the reset clears the left-tuple memory and the filter array, which discards every sequencer memory and every registered adapter with them. This holds unchanged with sub-sequences, whose memories and adapters live in the same structures.

**Rule removal from a live KieBase is out of scope.** Removing a rule while a session holds partial matches of its sequence does not go through `Sequencer.stop`: the code that removes a rule's nodes has no case for a `SequenceNode`. This is the PR's behaviour; nothing in this plan changes it or depends on it, and no chunk tests it.

**Data model:** All sequences of a node share the one slot list owned by `SequencerMemoryImpl`, indexed by node-wide filter index. Sub-sequences do not get their own list (4.5).

**What this fixes in the PR as it stands** (each test is in `SequencingReviewReproducerTest` or `SequencingReviewSessionResetTest`; all four are already enabled by the fix commit and must keep passing):

| Defect | Fixed by | Test |
|---|---|---|
| BUG-3: stop or fail leaves the deadline job scheduled | `abort` cancels it; `stop` and `fail` go through `abort` | `bug3_deletingTheLeftTupleCancelsTheDeadline` |
| BUG-4: left-tuple update keeps the old run's facts | `start` calls `clearData` | `bug4_leftTupleUpdateClearsMatchedFacts` |
| BUG-7: empty sequence fails at start | constructor check | `bug7_emptySequenceIsRejectedBeforeItStarts`, changed to assert the constructor throws |
| BUG-8: queued action after a session reset throws | `isValid()` and the node memory generation (fix commit); `reset()` itself is unchanged | `bug8_deadlineActionQueuedBeforeAResetIsHarmless` |

**Order of work:** the stack and `Sequencer.start`/`stop` come first and are testable on the PR's single-sequence rules (depth is always 1); `complete`, `abort` and the reworked `start` and `fail` follow; 3.2 then adds the first thing that pushes a second level.

### 3.2 Restore SequenceStep

**Comparison:** Section 3.2 (Capabilities Removed, item 1); Section 2.3 (SequenceStep — REMOVED)
**Instructions:** P1 (zero allocation), P12 (root vs sub-sequence), P13 (capability completeness)

**Files:** `drools-base/.../steps/SequenceStep.java`; `drools-base/.../steps/Step.java` (factory case and `Step.of(Sequence)`); `drools-base/.../sequencing/Sequencer.java` (`populateSequences`, 4.4); `drools-base/.../sequencing/Sequence.java` (`populateLogicGates`: the child's `ownedSlots`, 4.5)

```java
public class SequenceStep extends AbstractStep {
    private final Sequence childSequence;

    public SequenceStep(Sequence childSequence, StepFailureHandler failureHandler)   // the handler goes to AbstractStep (3.8); no parent sequence: AbstractStep holds none
    public Sequence getChildSequence()               // read by Sequencer.populateSequences (4.4) and Sequence.populateLogicGates (4.5)

    public void activate(SequenceMemory parent, ValueResolver vr) {
        SequencerMemory sm = parent.getSequencerMemory();
        SequenceMemory child = sm.getOrCreateSequenceMemory(childSequence, sm.getData());   // the shared slot list
        sm.pushSequence(child);
        childSequence.start(child, vr);
    }

    public void deactivate(SequenceMemory parent, ValueResolver vr) {
        SequencerMemory sm = parent.getSequencerMemory();
        if (sm.getCurrentSequence() != parent) {   // the child did not complete: the parent is restarting, failing or stopping
            childSequence.abort(sm.getSequenceMemory(childSequence), vr);
            sm.popSequence();
        }
        // after normal completion the child is already popped and this is a no-op
    }
}
```

`activate` contains no `new`. `getOrCreateSequenceMemory` creates the child's `SequenceMemory` on first activation and returns the same object afterwards; `Sequence.start` clears the child's slots on every activation (3.1, 4.5), so a 100-pass loop over a sub-sequence allocates once.

**Why `deactivate` checks the stack:** on normal completion `Sequence.complete` has already popped the child before it calls `parent.next`, which deactivates this step. Popping again would remove the parent. When the parent is leaving for any other reason the child is still above it and must be aborted, or its adapters stay registered on the node's filters and keep receiving events for a sequence that is gone.

**Order of operations.** `activate`: get or create the child memory, push it, start the child; the push comes before the start because the child's first step can complete synchronously, and `Sequence.complete` decides by stack depth. `deactivate`: abort the child, then pop it; the abort comes first because it walks down through the child's own `SequenceStep`, which aborts and pops a grandchild while the child is still below it on the stack.

**Sequence indexes and gates.** Each sequence of a node has a distinct `sequenceIndex` in `0..n-1`, the root 0: `SequencerMemoryImpl` indexes its `SequenceMemory[]` by it and sizes that array and the stack by `sequencer.getSequences().length` (4.4). A parent's `gates` array holds its own gates only; the child's gates belong to the child's memory. Only `ownedSlots` crosses the boundary (4.5).

**Invariants:**
1. A child is on the stack exactly while it is active: pushed by `SequenceStep.activate`, popped by `Sequence.complete` or by `SequenceStep.deactivate`, never by both.
2. When a parent leaves a `SequenceStep` for any reason other than the child's completion (restart, failure, left-tuple delete or update), every sequence above it on the stack is aborted and popped, innermost first, and none of their adapters or jobs remains.
3. A child that completes advances its parent exactly once, whatever its own controller did (loop passes, veto restarts).
4. A child can be activated again after being aborted or completed; its memory is reused, not reallocated.

**Tests:** One and two levels of nesting complete and fire the rule once. One test per invariant: delete the left tuple while a child, and while a grandchild, is active, then insert an event the innermost was waiting for (nothing fires, no adapter is registered); `fail` from inside a child; a restart of the parent while the child is active, after which the child is activated again; a looping child advancing its parent once. Port the original's `PhreakSequencerSubsequenceTest` and `PhreakSequencerSubsequenceLoopTest`. Extend the zero-allocation test (0.2) with a sub-sequence inside a loop.

**Porting the original's sub-sequence tests.** The original's tests read an `ArrayList` stack (`getSequenceStack()`) and `sequencerMemory.getCurrentStep()`, which was the step of the sequence on top of the stack and -1 once the stack was empty; neither exists here. The ports of `PhreakSequencerSubsequenceTest`, `PhreakSequencerSubsequenceLoopTest` and `PhreakSequencerSubsequenceTimerTest` (3.9) translate them one way:

| Original | Port |
|---|---|
| `sequencerMemory.getCurrentStep()` | `getCurrentSequenceStep(sequencerMemory)`, a helper added to `AbstractPhreakSequencerSubsequenceTest`: -1 when `getStackDepth() == 0` or the current sequence is at `steps.length`, otherwise `getCurrentSequence().getStep()` |
| `stack.size()` | `getStackDepth()` |
| `stack.get(stack.size() - 1)`, and `stack.get(1)` at depth 2 | `getCurrentSequence()`, with `getStackDepth()` asserted equal to the original's stack size at that point |
| `stack.get(0)` at depth d | the entry at the bottom of the stack: `getParentSequence` applied d - 1 times to `getCurrentSequence()` (at depth 1, `getCurrentSequence()` itself), with `getStackDepth() == d` |
| `stack.isEmpty()` after the root completed | `getStackDepth() == 1`, with the root at `steps.length` (3.1, invariant 2) |
| `stack.isEmpty()` after a failure | `getStackDepth() == 0` (3.1, invariant 3) |

The existing `getCurrentStep(sequencerMemory)` helper keeps reporting the root's step (3.1) and is not used by the ports. `getCount()` assertions are unchanged (3.3). `getSequenceMemory(getSequencer().getSequence())` is not a translation of `stack.get(0)`: it looks the root up by its sequence and returns it whatever the stack holds, so an assertion on it cannot fail (found in the review of 3.2). Every assertion that read a stack position in the original also asserts the depth, because the original's `get(i)` failed when the stack was shorter.

**Performance vs original:** Better — no `addEmpty()` / `resetHeadByOffset()`, no allocation per activation.

### 3.3 Restore LoopController

**Comparison:** Section 3.2 (Capabilities Removed, item 2); Section 2.2 (Sequence.java — LoopController removed); Section 3.7 (empty `next()` default)
**Instructions:** P11 (structural/modifier separation), P12, P13 (capability completeness), P14 (item 3: structural controllers extend `DefaultController`)

**File:** `drools-base/.../sequencing/Sequence.java`

**The controller interface has no default bodies.** Today `SequenceController.next()` has an empty default, so a controller that omits it compiles and never advances.
```java
public interface SequenceController {
    void start(SequenceMemory m, ValueResolver vr);
    void next(SequenceMemory m, ValueResolver vr);
    void end(SequenceMemory m, ValueResolver vr);
    void restart(SequenceMemory m, ValueResolver vr);
}
```

**`DefaultController` — the only step-advance code:**
```java
public static class DefaultController implements SequenceController {
    protected DefaultController() {}           // was private; subclasses need it

    public void start(SequenceMemory m, ValueResolver vr) {
        m.setStep(0);
        m.getSequence().steps[0].activate(m, vr);
    }

    public final void next(SequenceMemory m, ValueResolver vr) {
        Sequence s = m.getSequence();
        s.steps[m.getStep()].deactivate(m, vr);
        int step = m.incrementStep();
        if (step < s.steps.length) {
            s.steps[step].activate(m, vr);
            return;
        }
        if (s.onEnd != null) {                                     // once per pass, before any clearData (3.5)
            int stepEpoch = m.getStepEpoch(), runEpoch = m.getRunEpoch();
            s.onEnd.accept(m);
            if (m.getStepEpoch() != stepEpoch || m.getRunEpoch() != runEpoch) return;   // stopped from inside the callback (3.1)
        }
        end(m, vr);                                                // virtual on this
    }

    public void end(SequenceMemory m, ValueResolver vr) {
        Sequence.complete(m, vr);
    }

    public void restart(SequenceMemory m, ValueResolver vr) {      // veto: abandon this attempt, every pass of it, and begin a new one
        Sequence s = m.getSequence();
        int step = m.getStep();
        if (step < s.steps.length) s.steps[step].deactivate(m, vr);
        m.setCount(0);                                             // the passes already completed are discarded with the rest
        m.clearData();
        if (s.outputSlot >= 0) m.setOutput(null);                  // added by 3.7: no result of a discarded pass can be read
        if (s.onStart != null) {                                   // added by 3.5: once per attempt, after the output is cleared
            int stepEpoch = m.getStepEpoch(), runEpoch = m.getRunEpoch();
            s.onStart.accept(m);
            if (m.getStepEpoch() != stepEpoch || m.getRunEpoch() != runEpoch) return;   // stopped from inside the callback (3.1)
        }
        start(m, vr);                                              // virtual on this
    }
}
```

**`LoopController` extends it and overrides `end` only:**
```java
public static class LoopController extends DefaultController {
    private final Predicate<SequenceMemory> predicate;

    @Override
    public void end(SequenceMemory m, ValueResolver vr) {
        int stepEpoch = m.getStepEpoch(), runEpoch = m.getRunEpoch();
        boolean again = predicate.test(m);     // test, then increment: the original's order
        if (m.getStepEpoch() != stepEpoch || m.getRunEpoch() != runEpoch) return;   // stopped from inside the predicate (3.1)
        m.setCount(m.getCount() + 1);
        if (again) {
            m.clearData();                     // the last step is already deactivated; do not call restart()
            start(m, vr);
        } else {
            Sequence.complete(m, vr);
        }
    }
}
```

**Why it is built this way** (each point is a failure of the earlier sketch, which implemented the interface directly and delegated `next` to a `DefaultController` instance):
- Delegating `next` to another object made that object's `end` run, so the loop's own `end` was never reached and the sequence never looped (DES-1). Because `next` is inherited and calls `end` on `this`, `LoopController.end` runs.
- Looping by calling `restart()` deactivated `steps[step]` with `step == steps.length`, one past the array (DES-2). The last step is already deactivated when `end` runs, so the loop clears and starts.
- The count is reset in `Sequence.start` and in `DefaultController.restart`, which between them run once per attempt (below), not in the controller's `start`, which runs on every pass. Resetting the count at all is a deviation from the original, which never reset it: there a looping sub-sequence activated a second time, inside a looping parent, began with the count its first activation ended on, and made one pass. The original has no test that activates a looping sequence twice.
- The predicate is tested before the increment, so it sees the number of passes completed before the one that has just ended: `count < 2` gives three passes, as in the original's tests, and `count < 3` gives four.

**Activation, attempt, pass.** Three terms, used with these meanings in 3.3 to 3.7 and 4.1:
- An *activation* of a sequence runs from `Sequence.start` (for the root, from `Sequencer.start`; for a child, from the `SequenceStep.activate` that pushes it) until the sequence completes or is aborted. It is the time the sequence is on the stack and not finished.
- An *attempt* runs from `Sequence.start`, or from a veto restart, until the next veto restart or the end of the activation. An activation is one attempt, plus one more for each veto restart.
- A *pass* is one run through the steps from step 0. An attempt is one pass, or one per iteration under a `LoopController`.

What belongs to each: the place on the stack belongs to the activation. The count, the output slot, the whole-sequence deadline and `onStart` belong to the attempt: each is reset, armed or called when an attempt begins. The owned slots, the event history and `onEnd` belong to the pass.

**What `getCount()` returns.** `count` is the number of passes of the current attempt that have ended, and it is incremented in one place, `LoopController.end`, after the predicate.

| Read from | Value, in pass *k* (the first pass is 1) |
|---|---|
| `onStart` | 0: it runs when an attempt begins, before its first pass |
| a step or an action during the pass | *k* - 1 |
| `onEnd` of the pass | *k* - 1 (`onEnd` runs before `end`) |
| the loop predicate at the end of the pass | *k* - 1; returning true asks for pass *k* + 1 |
| after the predicate returned false (the loop has ended) | *k*, the number of passes made; it stays until the sequence is activated again |
| after a veto restart | 0 |
| a sequence without a `LoopController` | 0 throughout |

A loop that is to make *n* passes is therefore `m -> m.getCount() < n - 1`. This is the engine's value, on `SequenceMemory`, and the original's; the DSL does not show it to a rule author, who reads the 1-based number of the current pass (`SequenceContext.getPass()`, 4.6).

**A veto discards the whole attempt (decided).** `DefaultController.restart` sets the count to 0 before it clears the data, clears the sequence's own output slot when it has one (3.7), sets the step to 0 (7.13), calls `onStart` (3.5) and then starts the first pass. A veto in pass three of a loop therefore starts the loop again at pass one: the passes already made are part of the attempt the veto invalidates, as the earlier steps of one pass are. A loop then behaves as the same steps written out one pass after another would, where a veto returns to step 0. Everything that belongs to the attempt returns to its state at the start of the activation: the count, the data, the history, the output and the deadline, which a restart arms afresh (3.4). `onStart` is called for the same reason: it is where a sequence sets up what an attempt needs, for example the object its `onEnd` adds to, and without the call a restarted attempt would begin with the output cleared and nothing to set it up again (DES-59). The activation is the same one: the sequence keeps its place on the stack, and its parent is not told. `Sequence.restart` called by a failure handler (3.9) or directly has the same effect.

Two things follow for a rule author. A veto that is to discard only the pass it arrives in is written with the guarded steps in a sub-sequence of the looping sequence: the child is its own restart scope (4.1), and one activation of it is one pass of its parent. Inside an aggregate that form loses the child's events from the aggregate's history (3.7), so "retry this pass and keep the history" is not expressible. Open possibility, not built: a second processor beside `VetoSignalProcessor` that restarts the current pass and keeps the count, the output and the deadline.

**`Sequence.restart` on a finished memory is not supported.** The test on the step in `DefaultController.restart` guards the array read only: on a memory at `steps.length` it skips the deactivation and then starts the sequence. For a child that has completed or been aborted, that activates a sequence that is not on the stack, and its next completion would pop another sequence. Nothing in the engine does this: a veto gate is registered only while its step is current, and no failure site calls `Sequence.fail` on a memory that has completed or been aborted (3.9). A memory at the end of a pass also reads `steps.length`, but it is still on the stack, and a restart of it, by a failure handler given the deadline there (3.9), is sound: the deactivation is skipped and step 0 is activated. A caller from outside the event path, such as a test that invokes `restart` directly (4.1), checks `getStep() < steps.length` first. No check is added to the engine.

**Constructor:** `LoopController(Predicate<SequenceMemory> predicate)`.

**SequenceMemory additions:** `int count` with `getCount()` and `setCount(int)`.

**Tests:** Port the original's `PhreakSequencerSequenceLoopTest`. A root loop of three passes (`count < 2`) fires the rule once, after the third. One test of the table above: a looping sequence records `getCount()` from the predicate in each pass and after the loop has ended; the `onEnd` row is asserted by the callbacks test of 3.5. A veto during pass two of a three-pass loop sets the count to 0, and the rule fires after three further passes. A looping step with a `DelayFromMatchTimer` releases each pass at its own delay (2.2). A looping sub-sequence advances its parent once; that test is written with `SequenceStep` (3.2), which also ports `PhreakSequencerSubsequenceLoopTest`.

**Performance:** The `Predicate<SequenceMemory>` is a final field set at build time (Hard Rule 7 lists it as an allowed exception). `test()` is one call per completed pass, not per event.

**A predicate that stops the sequence.** The predicate is caller code. `LoopController.end` reads the two epochs before it and returns when either has changed (3.1, "A callback that inserts an event, or moves the clock"); it then neither increments the count nor starts a pass nor completes. Test: the one 3.1 lists for this call site; it needs a looping sequence with a deadline and is written with 3.4.

### 3.4 Restore CompositeController

**Comparison:** Section 3.2 (Capabilities Removed, item 5); Section 2.2 (Sequence.java — CompositeController removed); Section 3.4 item 3
**Instructions:** P2 (minimum dispatch), P11 (structural/modifier separation), P13 (capability completeness), P14

**File:** `drools-base/.../sequencing/Sequence.java`

**What:** Compose one structural controller with modifier controllers (Loop + Timeout).

**`TimeoutController` stays a subclass of `DefaultController` and gains `arm()`:**
```java
public static class TimeoutController extends DefaultController {
    private final Timer timer;

    void arm(SequenceMemory m, ValueResolver vr) {   // package-private: cancel a superseded deadline, schedule a new one
        m.cancelDeadline(vr);                        // first: it advances runEpoch, which the new job context then captures
        // the scheduling lines of TimeoutController.start today: trigger, SequenceTimerJobContext, scheduleJob, m.setJobHandle (1.5)
    }

    @Override
    public void start(SequenceMemory m, ValueResolver vr) {
        arm(m, vr);                            // before activation: step 0 can complete synchronously
        super.start(m, vr);
    }
    // no end() override: Sequence.complete() cancels the deadline
}
```
Used alone it behaves as in the PR. Used as a modifier, only `arm()` is called; its inherited `start` and `next` are not, so step 0 is never activated twice.

**`CompositeController`:**
```java
public static class CompositeController implements SequenceController {
    private final DefaultController primary;         // DefaultController or LoopController
    private final TimeoutController[] modifiers;

    public CompositeController(DefaultController primary, TimeoutController[] modifiers)   // IllegalArgumentException unless modifiers.length == 1 and primary is not a TimeoutController

    public void start(SequenceMemory m, ValueResolver vr) {
        for (int i = 0; i < modifiers.length; i++) modifiers[i].arm(m, vr);
        primary.start(m, vr);
    }
    public void next(SequenceMemory m, ValueResolver vr)    { primary.next(m, vr); }   // statically bound: next is final
    public void end(SequenceMemory m, ValueResolver vr)     { primary.end(m, vr); }
    public void restart(SequenceMemory m, ValueResolver vr) {
        for (int i = 0; i < modifiers.length; i++) modifiers[i].arm(m, vr);
        primary.restart(m, vr);
    }
}
```

**Structural vs modifier:**

| Role | Who | Advances steps | Decides what completion does | Examples |
|------|-----|--------------|-------------|----------|
| **Primary (structural)** | Exactly one | YES — the inherited `DefaultController.next()` | YES — its `end()` loops or calls `Sequence.complete()` | `DefaultController`, `LoopController` |
| **Modifier** | Exactly one, for now | NO | NO — its one duty is `arm()` | `TimeoutController` |

**One modifier, and a primary that is not a `TimeoutController`.** A sequence memory has one whole-sequence job handle, and `arm()` begins by cancelling it. With two modifiers the second would cancel the job of the first, and a `TimeoutController` as primary would arm again in its own `start` and cancel the modifier's job; in both cases one deadline would be dropped without a sign. The constructor therefore throws `IllegalArgumentException` unless `modifiers.length == 1` and `!(primary instanceof TimeoutController)`. The parameter stays an array, the original's shape, so that a later modifier kind with its own state can be added without changing the signature. A sequence with a deadline and no loop uses `TimeoutController` alone.

**Order:** Modifiers arm before the primary activates step 0, in both `start` and `restart`, because activation can complete the sequence synchronously (an `ActionStep` first, or a gate that is true when empty) and the deadline must already exist to be cancelled.

**A deadline on a looping sequence covers the whole loop, not one pass (decided).** `LoopController.end` starts the next pass through `start(m, vr)` on itself, which does not re-arm; only `CompositeController.start` and `restart` arm. The deadline is cancelled in `Sequence.complete` and `Sequence.abort`. The deadline belongs to the attempt (3.3): a veto discards the whole attempt, `restart` arms a new, full deadline and the primary's `restart` sets the count to 0, in whichever pass the veto arrives, so the new deadline again covers a whole loop.

**Why the earlier composite could not work:** the primary's `next` called the primary's own `end`, so `CompositeController.end()` was never reached and modifier cleanup never ran (DES-3); and a `TimeoutController` used as a full controller activated step 0 a second time, which throws in `activateSignalAdapter`, and called `match()` from its inherited `end` (DES-4). Cleanup now lives in `complete`/`abort`, which every exit passes through.

**Tests:** Composite(Loop, Timeout): three passes inside the deadline fire once and leave no job scheduled; a loop pass does not re-arm; the deadline expiring during pass two fails the sequence and leaves no adapter registered; a veto during pass one re-arms; a veto during pass two leaves the count at 0 and one job, due one full deadline after the veto, and the rule fires after three further passes. The constructor throws for no modifier, for two modifiers and for a `TimeoutController` as primary. The original's `PhreakSequencerSequenceTimerTest` is not ported: its two tests (deadline expires; sequence under a deadline) are the PR's `PhreakSequencerTimeoutTest.globalDeadlineExpiresSequenceFails` and `sequenceCompletesBeforeGlobalDeadlineTerminates`. The original's `PhreakSequencerSubsequenceTimerTest` needs `SequenceStep` and is ported with the failure tests of 3.9.

**Performance:** `primary.next` is a direct call to a final method. The modifier loop is indexed and runs on start and restart only. No allocation.

### 3.5 Restore onStart/onEnd callbacks on Sequence

**Comparison:** Section 3.2 (Capabilities Removed, item 10); Section 2.2 (Sequence.java — onStart/onEnd removed)
**Instructions:** P1 (lifecycle exception — not per-event), P6 (final fields), P13 (capability completeness)

**File:** `drools-base/.../sequencing/Sequence.java`

```java
private final Consumer<SequenceMemory> onStart;  // null by default — no overhead when unused
private final Consumer<SequenceMemory> onEnd;
```
Both are final and passed through the constructor (and the builder of 7.3). There is no setter.

**Constructors.** `public Sequence(int sequenceIndex, Consumer<SequenceMemory> onStart, Consumer<SequenceMemory> onEnd, StepFactory... stepFactories)` is added; the existing `Sequence(int, StepFactory...)` delegates to it with two nulls. 3.7 adds a third, longer one the same way. The private constructor that `clone()` uses takes the same values, and `clone()` passes its own.

**Where they fire** (the original's semantics; the terms are those of 3.3):
- `onStart`: once per attempt. In `Sequence.start()`, and in `DefaultController.restart` on a veto restart, after the count, the data and the output slot have been cleared and the step set to 0 (7.13, as in the original: `onStart` sees a sequence that is starting, whatever ran on its memory before), and before the first step is activated. Not on a loop pass. The original called it in `Sequence.start` only and had no veto; the second call site is new, and keeps `onStart` true to what it is for: whatever an attempt needs set up is set up again when a veto has discarded the attempt before it (3.3). This section adds the line to `restart`.
- `onEnd`: in `DefaultController.next()`, at the end of every pass, immediately before `end()` and therefore before a loop clears the data and before `Sequence.complete` clears the event history (3.7). Because `next` is inherited, this holds for `LoopController` and inside a composite.

**Tests:** A looping sequence with both callbacks, three passes: `onStart` once, `onEnd` three times, each `onEnd` seeing that pass's data and a `getCount()` of 0, 1 and 2 (3.3); a veto restart calls `onStart` once more, with a `getCount()` of 0, and does not call `onEnd`. The test is written twice: on a root sequence with this section, and on a looping sub-sequence with `SequenceStep` (3.2). One more, on a root sequence under a `TimeoutController`: an `onEnd` that throws; after the exception, deleting the driving fact leaves stack depth 0, no adapter registered and no job scheduled (3.1, "A callback that throws"). The original has no test of the callbacks, so G5 has nothing to port.

**A callback that stops the sequence.** Both call sites of `onStart` and the call site of `onEnd` read the two epochs before the call and return when either has changed (3.1, "A callback that inserts an event, or moves the clock"). A callback may insert, update and delete facts and may advance a pseudo clock; an event it inserts is delivered before `insert` returns in a session that is not thread-safe and after the current delivery in a thread-safe one (1.6). Tests: those 3.1 lists for `onEnd` and for `onStart` in a veto restart, and the second test for `onEnd`; the one for `onStart` in `Sequence.start` needs a child sequence and is written with 3.2.

**Performance:** Null check + one call per attempt or pass, and two reads and two compares around the call. Not on the per-event path.

### 3.6 Restore ActionStep

**Comparison:** Section 3.2 (Capabilities Removed, item 3); Section 2.3 (ActionStep — REMOVED)
**Instructions:** P1 (lifecycle exception — Consumer set at construction), P6 (final fields), P13 (capability completeness)

**Files:** `drools-base/.../steps/ActionStep.java`; `drools-base/.../steps/Step.java` (factory case and `Step.of(Consumer<SequenceMemory>)`)

```java
public class ActionStep extends AbstractStep {
    private final Consumer<SequenceMemory> action;  // set once at construction

    public ActionStep(Consumer<SequenceMemory> action, StepFailureHandler failureHandler)   // the handler goes to AbstractStep (3.8)

    public void activate(SequenceMemory memory, ValueResolver vr) {
        int stepEpoch = memory.getStepEpoch(), runEpoch = memory.getRunEpoch();
        action.accept(memory);
        if (memory.getStepEpoch() != stepEpoch || memory.getRunEpoch() != runEpoch) return;   // stopped from inside the action (3.1)
        memory.getSequence().next(memory, vr);  // auto-advance
    }

    public void deactivate(SequenceMemory memory, ValueResolver vr) { }
}
```

**Constraint:** An action step completes without an event. A looping sequence made only of action steps, or a sequence whose every step can complete without an event and whose completion restarts it, recurses until the stack overflows. 7.10 rejects such a sequence at build time (BUG-7, second half).

**An action that stops the sequence.** The action is caller code and runs inside the activation of its step, which is inside a delivery when an event completed the step before it. `activate` reads the two epochs before the action and does not advance when either has changed (3.1, "A callback that inserts an event, or moves the clock"). What an action may do, and when an event it inserts is delivered, is as for a callback (3.5, 1.6). Tests: the two 3.1 lists for this call site.

**Performance:** The Consumer is a construction-time reference, not per-event. ActionStep runs once each time its step is activated (once per pass). Not on the signal hot path.

### 3.7 Restore AggregatorStep, with an event history and an output slot

**Comparison:** Section 3.2 (Capabilities Removed, items 4 and 11); Section 3.4 item 5
**Instructions:** P1, P3, P5 (lazy allocation), P6, P13 (capability completeness), P14 (slots stay as they are)

**Files:** `drools-base/.../sequencing/Sequence.java` (`recordsEvents`, `outputSlot`; `SequenceMemory.history`; one line in `complete`, one in `abort` and one in `DefaultController.restart`), `drools-base/.../sequencing/Sequencer.java` (the root has no output slot), `drools-base/.../SignalAdapter.java`, `drools-base/.../signalprocessors/SignalProcessor.java`, `LogicGate.java`, `ConditionalSignalCounter.java` and `LogicCircuit.java` (`isVetoInput()`), `drools-base/.../steps/AggregatorStep.java`, `drools-base/.../steps/Step.java` (factory case and `Step.aggregate(Sequence)`), `drools-core/.../sequencing/SequencerMemoryImpl.java` (slot list sizing), `sequencing-review-bench/src/seqbench/Support.java` (its `memory(...)` helper passes a null sequence today, which the adapter's constructor now reads: it passes a real non-recording `Sequence`)

**What the original's aggregation needs.** The original appended every matched fact, in arrival order, to one stream; a sub-sequence reserved `outputSize` slots in the parent's stream for its result; and the aggregator's `onEnd` read every event of the pass and wrote the result into the reserved slot. Its test reads `b1, b2`, then `b1..b4`, then `b1..b6` over three loop passes and leaves `[b0, recorder, b7]` for the parent. The PR's slots keep one fact per filter: a filter that matches twice overwrites its slot, there is no arrival order, and there is nowhere to put the result (ACC-1). Setting `onEnd` on the child, as the earlier sketch did, gave the callback nothing to aggregate over.

**Design: hybrid (decided).** Slots stay exactly as they are for the consequence. A sequence that asks for it also records every event of the current pass, in arrival order, and has one reserved slot for its result.

- *Opt-in at build time.* `Sequence` gets `private final boolean recordsEvents` and `private final int outputSlot`, with `isRecordsEvents()` and `getOutputSlot()`. `outputSlot` is -1, or a slot index in the node-wide slot numbering that no filter uses: the hand-wired caller chooses it, and the DSL builder reserves it (4.6). The root sequence of a node has no output slot: an output slot is cleared by the parent's `clearData` (below), the root has no parent, and a value written in one run would be read by the next. `Sequencer`'s constructor throws `IllegalArgumentException` when `sequence.getOutputSlot() >= 0`. A root may record. Both are arguments of a third public constructor, `Sequence(int sequenceIndex, Consumer<SequenceMemory> onStart, Consumer<SequenceMemory> onEnd, boolean recordsEvents, int outputSlot, StepFactory... stepFactories)`; the two shorter ones delegate with `false` and `-1`, and the private constructor used by `clone()` carries both. A sequence that does not record pays one branch per signal and nothing else. The history, the output value and the count are not marshalled (3.10).
- *Storage.* `SequenceMemory` gets `private Object[] history` and `private int historySize`, with `getHistory()` and `getHistorySize()`. The array is null until the first recorded event (P5). The history belongs to the recording sequence's own memory, so a child's events never enter a parent's history; the parent sees only the output slot, as in the original. That holds for a recording parent as well: the events matched inside a child of a recording sequence are not in that sequence's history, whether or not the child records.
- *Write.* `SignalAdapter` gets `private final boolean records`, set in the adapter's constructor to `memory.getSequence().isRecordsEvents() && !output.isVetoInput()`; the constructor's arguments do not change.
  ```java
  public void receive(ValueResolver vr, FactHandle handle) {
      memory.setData(filterIndex, handle);
      if (records) memory.record(handle);
      output.consume(signalBitMask, memory, vr);
  }
  ```
  The append happens before any counter, so `atLeast(3)` leaves three events in the history. `record(Object)` allocates `new Object[8]` on first use and doubles the array when it is full, which happens only when a pass exceeds every earlier pass. That is the one permitted allocation; the zero-allocation test warms to the peak first. The array grows to the longest pass seen for that left tuple and is never shrunk.
- *Inputs of a veto tree are not recorded.* The history is the events of the match. An event on an input of a veto tree (7.2) is evidence against the match, not part of it. Until a veto input could have a counter this made no difference, because every such event restarted the sequence and emptied the history; with `absent(count(atLeast(3), x))` (4.6) the first two `x` events restart nothing, and recorded they would reach the aggregate's `onEnd` among the events of the pass (DES-61). So an adapter whose output is in a veto tree does not record, and the decision is made once, when the adapter is created, by the final `records` flag above: `receive()` is the same code with the same one branch. `SignalProcessor` gets `public boolean isVetoInput() { return false; }`. `LogicGate` overrides it to return a field, `private boolean vetoInput`, which `LogicCircuit`'s constructor sets through the package-private `assignVetoInput(boolean)`: it marks every gate whose output, or whose output counter's output, is `VetoSignalProcessor.get()`, and the input gates of each marked gate, and then clears the mark on every gate reachable through `inputGates` from a root whose output is not the veto processor, so that a gate feeding both a veto tree and the main tree (fan-out, 7.2) records. `LogicCircuit` reads `inputGates` through `LogicGate`'s public `getInputGates()`. `ConditionalSignalCounter` overrides it to return `output.isVetoInput()`, which for an input counter is its gate's answer. The method is called from the adapter's constructor only. A gate whose `reversionOutput` is the veto processor (the DSL's `oneOf`) is not a veto input: its inputs are events of the match. The slot of a veto input is still written by `receive()`; no variable is bound to it (4.6).
- *Read and result.* `onEnd` fires at the end of every pass, before data is cleared (3.5). The callback reads `getHistory()[0 .. getHistorySize())` and the slots. It reads and writes its result through two methods on `SequenceMemory`: `Object getOutput()`, which is `data.getOrNull(outputSlot)`, and `void setOutput(Object)`, which is `data.put(outputSlot, o)`. `setData(int, FactHandle)` cannot be used, because the result is not a fact handle, and the write is `put`, not `set`, because `getOrNull` returns null for an index at or above the list's head and only `put` advances the head. Both methods throw `IllegalStateException` on a sequence with no output slot. The history is valid during a pass only: it is read from `onEnd` and from the loop predicate, which both run after the pass's last event and before anything is cleared, and an action step of the same sequence sees the events of the pass so far. Outside a pass it is empty.
- *Clear.* `SequenceMemory` gets `public void clearHistory()`: `if (historySize != 0) { null history[0 .. historySize); historySize = 0; }`. The test on `historySize` comes first because `history` is null on a sequence that has recorded nothing; the array is kept. Three callers: `clearData()`, after the owned slots, so each pass starts empty; `Sequence.complete`, as its second line, after `m.cancelDeadline(vr)`; and `Sequence.abort`, as its second line, after `m.cancelDeadline(vr)` and outside the test on the step. After the last `onEnd` nothing reads the history, so a completed, failed or stopped sequence holds no event through it; without the two calls the last pass's handles would stay for as long as the left tuple does. The output slot belongs to the *parent's* owned slots (4.5), so a child's pass does not clear it and the result accumulates across passes. A veto restart of the child is the one other place that clears it: `DefaultController.restart` calls `m.setOutput(null)` on a sequence that has an output slot, after `clearData()` (3.3), because the veto discards every pass of the attempt and the slot holds their result. `onStart` runs next (3.5), so a sequence that creates its result object there has a new one for the new attempt.
- *State kept outside the output slot.* Aggregation state lives in the output slot. State that an `onEnd` keeps anywhere else (a field of the callback's object, a collection it captured) is not rolled back by a veto: the passes the veto discards have already run their `onEnd`. A callback that must keep such state resets it in `onStart`, which runs when each attempt begins.
- *Slot list size.* `SequencerMemoryImpl` sizes the shared slot list from the root's filter count today. `CircularArrayList` indexes with `& mask`, so an output slot at or beyond the capacity would silently alias a filter's slot. The size becomes the largest of 4, the root's filter count and `1 +` the largest `outputSlot` among `sequencer.getSequences()`.
- *Consequence.* The consequence casts a slot to `FactHandle` today. An output slot holds the aggregator's own object, so 4.6 binds an aggregator variable to the slot's object directly.

**`AggregatorStep`.** The child sequence carries everything: it is constructed with `recordsEvents = true`, an `outputSlot`, and the aggregation callback as its `onEnd`. The step class adds no state; it exists to reject a child that was not built that way.
```java
public class AggregatorStep extends SequenceStep {
    public AggregatorStep(Sequence childSequence, StepFailureHandler failureHandler) {
        super(childSequence, failureHandler);
        // IllegalArgumentException unless childSequence.isRecordsEvents() && childSequence.getOutputSlot() >= 0
    }
}
```
The factory method is `Step.aggregate(Sequence child)`. The original's `Step.of(Sequence, Consumer<SequenceMemory>)` is not restored: it installed the callback on an existing sequence, and `onEnd` is final here (3.5).

**Invariants:**
1. A sequence that does not record never allocates a history and never calls `record`.
2. The history holds one entry per `SignalAdapter.receive` call, since the pass began and in call order, on an adapter of its own sequence that is not an input of a veto tree: repeated matches of one filter, an event once per filter of the active step it passes, and events whose gate later reverted. An event on an input of a veto tree is never in it, whether or not it restarted the sequence. A veto restart empties it. It is empty at the start of every pass.
3. An output slot is cleared by its parent's `clearData` and by any restart of its own sequence (`DefaultController.restart`: a veto, or a failure handler that restarts, 3.9), and by nothing else: it survives the child's passes, and is null when the parent starts again and when the child's `onStart` runs after a restart. The child's `count` is set to 0 by the same restart (3.3), so the two agree: after a restart there is no pass and no result. A handler that restarts a child on `STEP_TIMEOUT` therefore discards the results of its earlier passes.
4. An output slot never aliases a filter's slot, and no two sequences share one. The `Sequencer` constructor checks it beside the index check of 4.4: an `outputSlot` other than -1 that is below the root's filter count, or that another sequence of the node also uses, is rejected with `IllegalArgumentException` (added after the review of 3.7a; without it a hand-wired slot of 1 overwrites filter 1's fact handle, and the consequence throws `ClassCastException` when it fires).
5. The root sequence of a node has no output slot.
6. Outside a pass the history is empty: after `Sequence.complete` and after `Sequence.abort`, `getHistorySize()` is 0 and the array holds no handle.

**Tests:** One per invariant (the history of a non-recording sequence stays null; three matches of one filter under an `atLeast(3)` counter; one event that passes two filters of an AND step, recorded twice; a step with a veto gate whose input has an `atLeast(3)` counter, in a recording sequence: two events on the veto filter and then the step's positive event leave one entry in the history, the positive event; a gate that feeds both a veto tree and the main tree records; a veto restart of a child in its second pass, after which the history is empty, the output is null and the count is 0, and an `onStart` that sets the output to a new list has run again, so that the next `onEnd` finds a list holding nothing from the discarded passes; a recording child under a non-recording parent, and a non-recording child under a recording parent; a result written in pass one, read in pass two and cleared by a restart of the parent; four filters with output slot 4; a `Sequencer` over a root with an output slot throws; the history is empty after the sequence completes and after it is aborted in the middle of a pass). Every assertion on the contents of a history is made inside `onEnd`, by a callback that copies what it reads: after the callback returns the pass is over. Port the original's `PhreakSequencerAggregatorTest`: the recorder holds the child's events of pass one, of passes one and two, then of all three; the parent ends with the first fact, the recorder and the last fact. The original used filter 0 for every step and read one stream; with a slot per filter the port gives the parent's first step, the child's steps and the parent's last step a filter each (`BEvent`, `CEvent`, `DEvent`) and the result slot 3. A non-recording sequence allocates nothing (0.2). A recording sequence allocates nothing after warm-up.

**Performance:** One predictable branch on a final field in `receive()` for non-recording sequences; measure it with the signal-throughput benchmark of 0.1 before and after.

### 3.8 Step interface and StepFactory

**Comparison:** Section 3.2 (Capabilities Removed, items 1, 3, 4, 12); Section 2.3 (Step interface — 3 of 4 step types removed; AbstractStep — failure handling removed)
**Instructions:** P6 (final fields), P13 (capability completeness), P15 (hardware-style — switch factory, no reflection)

**Files:** `drools-base/.../steps/Step.java`, `AbstractStep.java`, `LogicCircuitStep.java`; `drools-base/.../sequencing/Sequence.java` (the `createStep()` call, and `fail`)

A `Sequence` builds its steps from `StepFactory` objects, so a step type can only be tested once its factory case exists. This section adds the `StepFactoryType` enum (the enum is asked for here; G6 allows it) and a `createStep()` switch with the `LOGIC_CIRCUIT` case and a throwing default. Sections 3.2, 3.6 and 3.7 each add their own enum constant, `case` and factory method together with the step class and its test. No reflection, no service loader.

```java
public interface Step {
    void activate(SequenceMemory memory, ValueResolver vr);
    void deactivate(SequenceMemory memory, ValueResolver vr);
    void onFail(FailureCause cause, SignalProcessor source, SequenceMemory memory, ValueResolver vr);   // the step's failure policy (3.9); called by Sequence.fail only

    static StepFactory of(LogicCircuit circuit)                 // LOGIC_CIRCUIT (this section)
    static StepFactory of(Sequence child)                       // SEQUENCE      (3.2)
    static StepFactory of(Consumer<SequenceMemory> action)      // ACTION        (3.6)
    static StepFactory aggregate(Sequence child)                // AGGREGATOR    (3.7)

    enum StepFactoryType { LOGIC_CIRCUIT, SEQUENCE, ACTION, AGGREGATOR }

    class StepFactory {
        private final StepFactoryType          type;
        private final LogicCircuit             circuit;    // LOGIC_CIRCUIT, else null
        private final Sequence                 sequence;   // SEQUENCE and AGGREGATOR, else null
        private final Consumer<SequenceMemory> action;     // ACTION, else null
        private final StepFailureHandler       failureHandler;   // never null; FailStackFailureHandler.getInstance() unless onFail(...) was called

        StepFactory(StepFactoryType type, LogicCircuit circuit, Sequence sequence, Consumer<SequenceMemory> action, StepFailureHandler failureHandler)

        public StepFactory onFail(StepFailureHandler handler)   // a new factory with that handler; this one is not changed. IllegalArgumentException for null

        public Step createStep() {
            switch (type) {
                case LOGIC_CIRCUIT: return new LogicCircuitStep(circuit, failureHandler);
                case SEQUENCE:      return new SequenceStep(sequence, failureHandler);
                case ACTION:        return new ActionStep(action, failureHandler);
                case AGGREGATOR:    return new AggregatorStep(sequence, failureHandler);
                default: throw new IllegalArgumentException("Unsupported step type: " + type);
            }
        }
    }
}

public abstract class AbstractStep implements Step {
    public interface StepFailureHandler {                    // nested in AbstractStep, as in the original
        void onFail(Step step, FailureCause cause, SignalProcessor source, SequenceMemory memory, ValueResolver vr);   // cause: Sequence.FailureCause; source: the gate or
                                                                                                                      // counter that failed, null for DEADLINE (3.9)
    }

    public static final class FailStackFailureHandler implements StepFailureHandler {   // stateless singleton, the default policy
        public static FailStackFailureHandler getInstance()
        public void onFail(Step step, FailureCause cause, SignalProcessor source, SequenceMemory memory, ValueResolver vr) {   // the same policy for every cause
            SequencerMemory sm = memory.getSequencerMemory();
            sm.getSequencer().stop(sm, vr);                  // abort from the root down, clear the stack (3.1)
        }
    }

    protected final StepFailureHandler failureHandler;

    protected AbstractStep(StepFailureHandler failureHandler)

    public void onFail(FailureCause cause, SignalProcessor source, SequenceMemory memory, ValueResolver vr) { failureHandler.onFail(this, cause, source, memory, vr); }
}
```
The sketch shows the state after 3.7; this section creates the enum with `LOGIC_CIRCUIT` only, the five fields, the constructor, `onFail(handler)` and the first `case`, and all of the `AbstractStep` part. Each `Step.of(...)` and `Step.aggregate(...)` passes `FailStackFailureHandler.getInstance()` as the fifth constructor argument. It is the original's shape with these differences. The factory's fields are final and set by one constructor, in place of the original's setters (P6); the PR's `setCircuit` goes. `createStep()` takes no argument: the original passed the step's index and its parent sequence, and no step reads either. The aggregator's callback is not a factory argument (3.7). The failure handler is a constructor argument of every step class, installed through the factory; the original initialised the field to the singleton and had no way to set it. `Step.onFail` and `StepFailureHandler.onFail` take the failure cause, a `Sequence.FailureCause`, and the source of the failure, neither of which the original had (3.9).

**The step failure handler is restored (decided).** `Step.onFail`, `AbstractStep.StepFailureHandler` and `AbstractStep.FailStackFailureHandler` are the original's extension point for a per-step failure policy, and are kept. The interface and the class are asked for here (G6 step 4). This section adds them and changes `Sequence.fail` to dispatch to the current step's handler; 3.9 specifies the routing, the invariants and the tests. The handler is failure-path code: no method on the hot-method list of 6.15 is touched, so G2 and G3 have nothing to check.

**`Step.getParentSequence()` is not restored (decided).** The handler receives the sequence memory, which reaches the sequence (`getSequence()`), the sequencer memory and the stack; a second route to the same sequence would be a field on every step that nothing else reads. The sequence that contains a child is reached through the stack, with `SequencerMemory.getParentSequence(childMemory)` (3.1).

`AbstractStep.sequence` is assigned and never read today, and `SequenceStep`, `ActionStep` and `AggregatorStep` do not need it either, so it is removed with the constructor parameter that sets it; `LogicCircuitStep`'s constructor becomes `LogicCircuitStep(LogicCircuit, StepFailureHandler)`. `AbstractStep` stays as the common superclass of the four step classes, with `failureHandler` as its one field.

### 3.9 Failure handling

**Comparison:** Section 2.3 (AbstractStep — failure handling chain removed); Section 3.2 (Capabilities Removed, item 12)
**Instructions:** P13, P15

**Files:** `drools-base/.../steps/Step.java`, `AbstractStep.java` and `drools-base/.../sequencing/Sequence.java` (`fail`), changed with 3.8; the call sites are in `Sequence.java`, `LogicGate.java` and `ConditionalSignalCounter.java`, written by 3.1, 2.2 and 2.1; the tests named below

**Decided: the step failure handler is restored.** The original gave every step a `StepFailureHandler`, defaulting to `FailStackFailureHandler`, and `Sequence.fail` called `step.onFail()`. It is an extension point of the original and is kept; that only the default existed and no test referred to it is not a reason to drop it. The classes are specified in 3.8.

**One funnel, then the step's handler.** All four failure sites call `Sequence.fail(memory, cause, source, vr)` on the sequence of the memory that failed, each with its own cause and with the object that failed as the source:

| Site | Caller | Cause | Source |
|---|---|---|---|
| the whole-sequence deadline | `SequenceTimerAction.execute` | `FailureCause.DEADLINE` | null |
| a per-step timeout | `LogicGateTimerAction.execute`, kind `TIMEOUT` (2.2) | `FailureCause.STEP_TIMEOUT` | the `LogicGate` whose job fired |
| a delay from activation that elapses with no match | `LogicGateTimerAction.execute`, kind `DELAY` (2.2) | `FailureCause.DELAY` | the `LogicGate` whose job fired |
| a counter that stops matching | both `ConditionalSignalCounter.consume` overloads (2.1) | `FailureCause.COUNTER` | the `ConditionalSignalCounter` |

A `DelayFromMatchTimer` is not a failure site: its job, kind `DELAY_FROM_MATCH`, releases a held match or does nothing (2.2, invariant 8), so cause `DELAY` arises only from a `DelayFromActivatedTimer`.

```java
public enum FailureCause { DEADLINE, STEP_TIMEOUT, DELAY, COUNTER }   // nested in Sequence; added by 2.1

public void fail(SequenceMemory m, FailureCause cause, SignalProcessor source, ValueResolver vr) {
    int step = m.getStep();
    if (step == steps.length) step--;          // at the end of a pass: the step that ended it (below)
    steps[step].onFail(cause, source, m, vr);  // AbstractStep.onFail -> failureHandler.onFail(step, cause, source, m, vr)
}
```
**At the end of a pass the handler is the last step's (decided).** `fail` is reached with the step at `steps.length` in one situation: the sequence's own deadline expires while its `onEnd` or its loop predicate is running (3.1, "A deadline that expires at the end of a pass"). No step is current then. The handler that runs is that of the last step, which has just been deactivated, with cause `DEADLINE`, a null source and a memory whose step is `steps.length`. Its three possible outcomes are those of invariant 3. The default stops the stack. A handler that restarts begins a new attempt: `DefaultController.restart` skips the deactivation at `steps.length`, and the memory is still on the stack. A handler that does nothing lets the pass end as if no deadline had been set, and a loop continues without one. The epoch check after the caller code tells them apart with no further state: a stop or a restart changes an epoch and the engine returns; a handler that did nothing changes neither and the engine continues. An earlier version returned from `fail` when the step was `steps.length`, as "already finished"; with the test in `SequenceTimerAction` that 3.1 removes, it dropped this deadline (DES-72). No return is needed for a memory that has finished: no failure site reaches `fail` on one. A timer action for it is stale by its epoch (1.5: completion and `abort` both advance `stepEpoch` and `runEpoch`), and a counter of it has no adapter registered. The step alone cannot tell "finished" from "at the end of a pass", so `fail` does not ask.
The job kinds of 2.2 (`LogicGate.TIMEOUT`, `DELAY` and `DELAY_FROM_MATCH`, the `int` values of `LogicGateTimerJobContext.kind`) and the failure causes are different types, so one cannot be passed for the other.

The step whose handler runs is the current step of the sequence that failed, with that sequence's memory. For a failure inside a child sequence that is the innermost one: the child's current step and the child's memory, not the parent's `SequenceStep`. A whole-sequence deadline on a parent that expires while a child is active reaches the parent's current step, which is the `SequenceStep`.

**The handler is told the cause (decided).** A whole-sequence deadline reaches the handler of whichever step is current when it expires, so a handler installed on a step for that step's own timeout also receives the sequence's deadline, with the same step and the same memory. Without the cause it could not tell them apart, and a handler that restarts on a step timeout would restart on the deadline too; a restart arms a new deadline (3.4), so the deadline would never end the sequence. The cause is an enum nested in `Sequence`, asked for by 2.1 (G6). An earlier version passed an `int` constant: beside the job kinds of 2.2 that gave two `DELAY` constants with different values in one subsystem, and a `public static final int` is copied into every handler compiled against it, so the values could never be renumbered. The failure path is cold and the enum costs nothing there (DES-64).

**The handler is told the source (decided).** A step's circuit can hold several timed gates, on its main tree and its veto trees (2.2), and several counters. The cause alone does not say which of them failed, and the memory cannot answer for a counter: its matched bit is clear both when it has not matched yet and when it has stopped matching. Each site already holds the object, so it passes it: the `LogicGate` for `STEP_TIMEOUT` and `DELAY`, the `ConditionalSignalCounter` for `COUNTER`, and null for `DEADLINE`, which belongs to the sequence and not to a gate. The parameter type is `SignalProcessor`, the common superclass of the two.

**Handing a failure to the parent.** A handler on a `SequenceStep` is reached by its own sequence's deadline only, because a `SequenceStep` has no timer and no counter; a failure inside the child goes to the child's step. A child's handler that wants the parent's policy to decide gets the parent's memory from the stack and fails the parent, passing on the cause and the source it was given:
```java
SequenceMemory parent = memory.getSequencerMemory().getParentSequence(memory);   // 3.1; null when memory is the root's
if (parent != null) parent.getSequence().fail(parent, cause, source, vr);
```
The parent's current step is its `SequenceStep`, whose handler then runs with the parent's memory. The rule for what it then sees: a failure handed on carries the child's source, and `DEADLINE` with a null source is the receiving sequence's own deadline. A gate timeout, a delay or a counter failure handed on from a child therefore arrives with a gate or counter that is not one of the parent's, which a `SequenceStep` never receives otherwise. The one failure of a child that has no source is the child's own deadline; handed on unchanged it reads as the parent's. A policy that must tell those two apart decides in the child's handler, which knows whose deadline it was given.

**The default policy is unchanged behaviour.** `FailStackFailureHandler.onFail` calls `sequencer.stop(sequencerMemory, vr)`: abort from the root down and clear the stack, which is what `Sequence.fail` did directly in 3.1. A sequence built without `onFail(...)` behaves exactly as 3.1 describes.

**Installing a handler.** `Step.of(...).onFail(handler)` returns a new factory carrying the handler (3.8); the sequence builder takes it with `step(factory)` or `step(label, factory)` (7.3, 7.6). The DSL does not expose it (4.6).

**Differences from the original:**
- All four failure sites reach the handler. In the original only the whole-sequence timeout did; the per-step timeout, the delay timer and the counter called `Sequencer.fail`, which was empty.
- A handler can be installed. In the original the field was initialised to the singleton and had no setter, no constructor parameter and no subclass that assigned it.
- The handler is called with the memory of the sequence that failed. `Step.getParentSequence()` is not restored (3.8).
- The handler is called with the cause of the failure and its source. The original's `onFail(Step, SequenceMemory, ValueResolver)` had neither, and needed neither while one site reached it.
- The handler reaches the parent of a child sequence through `SequencerMemory.getParentSequence`. The original's step held its parent sequence.

**Order of work.** 3.1 gives `fail` the stop-the-stack body, because the stack and `abort` are needed before any step type exists. 3.8 adds the handler types, moves that body into `FailStackFailureHandler` and gives `fail` the body above. This section's own work is the routing check and the tests, which need a sub-sequence (3.2).

**Invariants:**
1. With the default handler, a failure at any of the four sites, at any stack depth, stops the whole stack: depth 0, every sequence memory at `steps.length`, no adapter registered, no job scheduled.
2. A handler installed on a step is called exactly once per failure of that step's sequence while the step is current (and, for the last step, once for a deadline that expires at the end of a pass, when no step is current), with that step, the cause and the source of the site that failed and that sequence's memory, from each of the four sites. The source is the gate whose job fired, the counter that stopped matching, or null for the deadline.
3. The policy is the handler's and nothing else's: a handler that does nothing leaves the sequence where it was, with the step still active. `Sequence.fail` stops nothing itself. A handler therefore owns what happens next, and has two ways to act: stop the stack (`Sequencer.stop`, what the default does) or restart the sequence (`Sequence.restart`, which arms a new deadline and reschedules the step's timers through activation). There is no call that re-arms one timer and leaves the step as it is: `TimeoutController.arm` and `LogicGate.schedule` are package-private. What a handler that does neither leaves behind, by cause:
   - `DEADLINE`: the job is gone and the handle is null; the sequence continues with no deadline, through every later loop pass.
   - `STEP_TIMEOUT`: the job is gone; the step waits with no timeout, and a later match propagates at once.
   - `DELAY`: the job is gone; a later match of that gate is not held (2.2, invariant 6). The gate has a `DelayFromActivatedTimer`: no other timer raises this cause.
   - `COUNTER`: the counter is no longer matched and does not signal again until its step is activated again, but the bit it set in its gate stays set (4.2), so the gate still counts that input as satisfied. A handler that keeps the sequence running after a counter failure must restart it; otherwise the step can complete on a count the counter has rejected.
4. `Step.onFail` is called from `Sequence.fail` only. `Sequencer.stop` is called from `FailStackFailureHandler` and from `SequenceNode` only.
5. `getParentSequence(m)` is the memory directly below `m` on the stack, and null when `m` is the root's or is not on the stack. A child's handler that fails its parent with it reaches the handler of the parent's `SequenceStep`, with the parent's memory and the cause and source it passed.

This is failure-path code. No method on the hot-method list of 6.15 changes, so G2 and G3 have nothing to check.

**The call sites need no change.** Each is written to call `Sequence.fail(memory, cause, source, vr)` with its own cause and source by the section that creates or reworks it (2.1, 2.2); 2.1 gives the two sites that exist today theirs. That is confirmed by search; a site found doing anything else, or passing another site's cause, is changed to the one call.

**Tests:** For each of the four sites, inside a sub-sequence, one test per invariant: with the default handler the whole stack is stopped (depth 0, every sequence memory at `steps.length`), no adapter remains registered, no job remains scheduled; a recording handler installed on the child's step is called once, with that step, the cause and the source of that site (the gate whose job fired, the counter, or null for the deadline) and the child's memory; a handler that does nothing leaves the child at the same step with its adapters registered and the stack depth at 2. Seven more: a step with two timed gates, one on its main tree and one on a veto tree, gives the handler the gate whose job fired; a `DelayFromMatchTimer` gate that reverts and is not matched when its job fires calls no handler (2.2, invariant 8); a child's handler that fails its parent through `getParentSequence` calls the handler of the parent's `SequenceStep` once, with the parent's memory and the child's cause and source, and `getParentSequence` of the root's memory is null (invariant 5); a parent's deadline that expires while a child is active calls the handler of the parent's `SequenceStep` with `DEADLINE` and a null source, and not the handler of the child's step; a recording handler that does nothing, on a step with a `TimeoutTimer` in a sequence under a `TimeoutController` with a later deadline, is called first with `STEP_TIMEOUT` and then with `DEADLINE`, for the same step; for the counter site with a handler that does nothing, the gate still holds the counter's bit and a fourth event does not call the handler again; and, for the delay site with a handler that does nothing, on a gate with a `DelayFromActivatedTimer`, no job is scheduled after the failure and a later match advances the step at once (2.2, invariant 6). One for the end of a pass: a two-step root under a `TimeoutController` whose `onEnd` advances the pseudo clock past the deadline, with a recording handler that does nothing on the last step; the handler is called once, with the last step, `DEADLINE`, a null source and a memory at `steps.length`, and the rule then fires with no job scheduled. `onFail(null)` is rejected, and `onFail(handler)` leaves the factory it was called on unchanged. Port the original's `PhreakSequencerSubsequenceTimerTest` with the translation table of 3.2. Its two failure tests assert that everything has finished and the stack is empty after a child's deadline; that is the default handler's policy here as well (the original's `FailStackFailureHandler` also stopped the sequencer), and those assertions do not change. The one assertion that changes is the last of `testSubSequenceComplete`: the stack is not empty after the root completes; its depth is 1 (3.1, invariant 2).

**A handler that inserts an event, or moves the clock.** A failure handler is caller code and may do what a callback may do (3.5). It is the last thing `Sequence.fail` does, and each failure site returns to its caller after `fail` without reading the sequence memory again, so no epoch check follows the handler (3.1). A failure site that a later section adds keeps to that: `fail` is its last use of the memory.

### 3.10 Session marshalling

**Comparison:** none: the comparison does not cover marshalling
**Instructions:** none: documentation only

**Session marshalling is not supported for sequence state, and this plan does not add it.** This section states what is not done, so that no section has to decide it. It has no file and no chunk.

**What happens today.**
- `ProtobufOutputMarshaller.writeNodeMemories` switches on the node type with one case, `QueryElementNode`; it writes nothing for a `SequenceNode`. `SequenceNodeMemory.writeExternal`/`readExternal` and `Sequence.writeExternal`/`readExternal` throw `UnsupportedOperationException`, and nothing calls them. `SequencerMemoryImpl` and `SequenceMemory` are neither `Serializable` nor `Externalizable`.
- A session with no sequence timer pending marshals without error and its sequence progress is lost. The session read back inserts each stored fact again (`ProtobufInputMarshaller.assertHandleIntoOTN`), before any sequence has started, because a sequence starts when its left tuple is evaluated and not when its fact is inserted. The stored events are therefore delivered to a node with no active filter and match nothing, and every sequence then starts at step 0. An event that had advanced a sequence is still in the object store and does not advance it again. Pinned by `defined_marshalledSessionLosesSequenceProgress`.
- A session with a pending whole-sequence deadline or gate timer cannot be marshalled: `writeTimers` looks up a `TimersOutputMarshaller` by the class of the job context, the write context registers three classes, and neither `SequenceTimerJobContext` nor `LogicGateTimerJobContext` is one of them, so the lookup returns null and the call on it throws `NullPointerException`. Once the timer has been cancelled the same session marshals. Pinned by `defined_marshallingFailsWhileASequenceTimeoutIsScheduled`.
- A rule that holds a sequence cannot be written with Java serialization: `RuleImpl.writeExternal` writes its condition tree, which contains the `Sequence`, whose `writeExternal` throws.

**What this plan adds is transient in the same way.** Nothing added per left tuple is written or restored: the sub-sequence stack (3.1), the counters and the matched masks (2.1, 2.3), the event history, the output slot and the count (3.3, 3.7), and `SequenceMemory.context` (4.6). Therefore:
- None of `SequenceMemory`, `SequencerMemoryImpl`, `ConditionalSignalCounter`, `SequenceContextImpl`, the controllers and the step classes implements `Serializable` or `Externalizable`.
- The object a callback passes to `setOutput` need not be serializable.
- No chunk touches `drools-serialization-protobuf`. The job context of 2.2 is not registered with `ProtobufMarshallerWriteContext.writersByClass`.
- After unmarshalling, a sequence has no progress and its output slot is empty.

**Not done here, and why.** A `SequenceNode` case in `writeNodeMemories` that throws `UnsupportedOperationException` would replace the silent loss and the `NullPointerException` with one clear error. It changes the behaviour of sessions that marshal today with no timer pending and belongs to a module this plan does not touch; it is a separate piece of work.

**Tests:** the two `defined_*` tests named above, in `SequencingReviewReproducerTest` (third fix commit). They use an identity marshalling strategy, because the test facts are not serializable, and `drools-serialization-protobuf` is already a dependency of `test-compiler-integration`. They pin what happens today. A section that adds state to a sequence memory adds no marshalling test; the piece of work described under "Not done here" would change both tests.

---

## Phase 4: Architectural Alignment

These items ensure restored capabilities work with PR's new additions without tension.

### 4.1 VetoSignalProcessor + sub-sequences

**Comparison:** Section 3.4 item 9 (VetoSignalProcessor — KEEP) + Section 3.2 item 1 (sub-sequences — restore)
**Instructions:** P13 (capability completeness), P14 (preserve superior PR designs)

**Current PR:** VetoSignalProcessor calls `memory.getSequence().restart()` — restarts the current sequence.

**With sub-sequences:** `memory.getSequence()` is the sequence the veto gate belongs to, so a veto inside a sub-sequence restarts only that sub-sequence: it ends the child's attempt and begins a new one inside the same activation of the child (the terms are those of 3.3), with the child's count, data, history, output slot and deadline reset and its `onStart` called again, and the parent is not told. A veto in a *parent* while a child is active restarts the parent: `DefaultController.restart` deactivates the parent's current step, which is the `SequenceStep`, and its `deactivate` aborts and pops the child first (3.2). Without that, the child's adapters would still be registered and its next activation would throw. No change to `VetoSignalProcessor`; the behaviour comes from 3.1 and 3.2.

**How each veto is reached.** A veto gate belongs to a `LogicCircuitStep`, and its adapters are registered only while that step is the current step of its sequence. A veto inside a child is therefore reached by an event. A veto in the parent while a child is active cannot be: the parent's current step is the `SequenceStep`, which has no gates. That case is `Sequence.restart` on the parent (what `VetoSignalProcessor.consume(parentMemory, vr)` calls) arriving from outside the event path, and the test invokes `VetoSignalProcessor.get().consume(parentMemory, session)` directly, as `VetoSignalProcessorTest` does.

**Tests:** Veto inside a child, driven by an event: the child is back at its step 0 with a count of 0 (3.3), its `onStart` has been called a second time, the parent's step has not changed, the parent's `onStart` has been called once, and the stack depth is 2. Veto in the parent with the child active, invoked directly: the child is aborted and popped, the parent restarts at step 0 with its `onStart` called a second time, and the child activates again, a new activation with its own `onStart` call, when the parent reaches it.

### 4.2 Gate reversion + counters

**Comparison:** Section 3.4 item 8 (gate reversion — KEEP) + Section 3.2 item 6 (counters — restore)
**Instructions:** P13 (capability completeness), P14 (preserve superior PR designs)

**Question:** If a revertable gate (XOR) has a counter, should the counter decrement on reversion?

**Decision:** Counters are monotonic. The counter counts how many times a signal was received, not how many times it's currently active. Gate reversion clears the gate bit but does not decrement the counter. This is simpler, faster, and semantically cleaner — "this event happened 3 times" is a fact regardless of gate state.

**Implementation:** `ConditionalSignalCounter` does not implement `clearInputBit()`. A counter that stops matching (for example `exactly(2)` on its third event) fails the sequence through `Sequence.fail(memory, FailureCause.COUNTER, this, vr)` (2.1); the bit it set in the gate is not cleared, because the default failure handler ends the sequence first. With a handler that keeps the sequence running the bit stays set, and that handler must restart the sequence (3.9, invariant 3). Nothing else clears that bit: `clearInputBit` is called only from `LogicGateOutputSignalProcessor.clearParentBit`.

**When the third event can arrive.** `LogicGate.resetPrior()` zeroes the gate's input counters whenever the gate propagates (2.1). A counter therefore reaches its third event only when its second did not make the gate propagate: the gate was already matched through another input and the counter's bit made it revert. The test is built that way.

**Test:** One step, `and(xor(A, B), C)` hand-wired: a revertable XOR gate over filters A and B with an `exactly(2)` counter on input A, feeding an AND gate whose other input is filter C. Events B, A, A, A. After B the XOR gate is matched and its bit is set in the AND gate. After the second A the counter matches, the XOR gate has two bits and reverts, the AND gate's bit is cleared, and the count is 2 (reversion did not decrement it). The third A fails the sequence: the step is `steps.length` and no adapter is registered.

### 4.3 Epoch guard + sub-sequence push

**Comparison:** Section 3.4 item 4 (epoch guard — KEEP) + Section 3.2 item 1 (sub-sequences — restore)
**Instructions:** P13 (capability completeness), P14 (preserve superior PR designs)

**Question:** When a gate match triggers a step transition that pushes a sub-sequence (SequenceStep), and the sub-sequence's first step registers new SignalAdapters on the same DynamicFilter — does the epoch guard correctly prevent the triggering event from re-firing into the new adapters?

**Answer:** Yes. The mark is the node's delivery count at the moment the delivery of the event began, held on the node memory for the duration of the delivery (1.6). An adapter registered during the delivery is stamped by `addSignalAdapter` with a count that is not below it, and every filter's walk passes over an adapter whose stamp is not below the mark it was given (6.1). The mark is per event and per node, not per filter, so it holds at any stack depth, and it holds when the sub-sequence's first step uses a different filter from the parent step, or a filter of another object type that the same event matches.

**Tests:** A parent step and the first step of the child sequence it leads into use the same filter: one event advances the parent and is not consumed by the child. The same with two filters that the one event both passes, the parent's filter at the lower position.

### 4.4 Sequencer.populateSequences() — restore recursive walk

**Comparison:** Section 2.2 (Sequencer.java — populateSequences flattened to root only)
**Instructions:** P13 (capability completeness)

**File:** `drools-base/.../Sequencer.java`

The original recursively walked `SequenceStep` children to collect all sub-sequences for memory pre-allocation. Restore this in the PR's existing list-returning method — it is needed so `SequencerMemoryImpl` can size its `SequenceMemory[]` and its stack (3.1) for every sequence of the node.

```java
public static List<Sequence> populateSequences(Sequence sequence, List<Sequence> list) {
    list.add(sequence);
    for (Step step : sequence.getSteps()) {
        if (step instanceof SequenceStep) {
            populateSequences(((SequenceStep) step).getChildSequence(), list);
        }
    }
    return list;
}
```
`SequenceStep` gets `getChildSequence()`. This change is made together with 3.2, which cannot run without it.

**The sequences are checked when they are collected** (added after 3.2). `SequencerMemoryImpl` keeps one `SequenceMemory` per sequence index for each left tuple, so the index is a sequence's identity within its node: two sequences with one index, or one `Sequence` object at two places in the tree, would share a memory and corrupt each other without an error. Neither the original nor the PR checks this; the original could not meet the case, because only its tests built sequences. The `Sequencer` constructor, the one place that sees every sequence of a node, checks after `populateSequences`:
```java
for (int i = 0; i < sequences.length; i++) {
    for (int j = 0; j < i; j++) {
        if (sequences[j] == sequences[i]) throw new IllegalArgumentException("Sequence " + sequences[i].getSequenceIndex() + " appears more than once in the sequence tree");
    }
}
boolean[] seen = new boolean[sequences.length];
for (Sequence s : sequences) {
    int k = s.getSequenceIndex();
    if (k < 0 || k >= seen.length || seen[k]) throw new IllegalArgumentException("Sequence indexes of a node must be 0.." + (seen.length - 1) + ", each once; got " + k);
    seen[k] = true;
}
```
plus `sequences[0].getSequenceIndex() == 0` (the root). Build time only; the quadratic identity loop is over the node's sequences, a handful. A rule built from the DSL never fails it, because the builder of 4.6a gives indexes from `SequenceNodeBuild.nextSequenceIndex`; it guards hand-wired sequences (`Sequence.builder(int)`, tests). Do not use `SequenceScope.open()` as a sequence index: it counts the sequence nodes of a rule, not the sequences of a node. Tests: two sequences with one index, an index of n, a root not at 0, and one child at two steps each throw; the sub-sequence tests of 3.2 build without error.

**Performance:** Runs once at build time, not per-event. `instanceof` + cast on a small array is fine here.

### 4.5 Per-filter data model across sub-sequence boundaries

**Comparison:** Section 3.4 item 5 (per-filter-slot data — KEEP) + Section 3.2 item 1 (sub-sequences — restore)
**Instructions:** P14 (preserve superior PR designs)

**Design:** All sequences of a node share one slot list, the one `SequencerMemoryImpl` already owns, indexed by node-wide filter index. A sequence clears only its own slots and those of its descendants.

Filter indexes are assigned per pattern across the whole node (`PhreakNodeFactory.buildSequenceNode`), so every pattern at every nesting level already has a distinct slot. The consequence reads `sequencerMemory.getData().getOrNull(filterIndex)` and that path does not change: a fact matched inside a sub-sequence is visible to the consequence because it is in the same list.

A separate list per sub-sequence does not work (DES-7): it would be allocated on activation, a list sized for the child's own filter count would be indexed with node-wide values and alias slots, and the consequence, which reads the root list when only the root is on the stack, would see null for every sub-sequence variable.

**Isolation is a rule about clearing:**
- `Sequence` gets `private int[] ownedSlots` with `getOwnedSlots()`, computed once, at the end of `populateLogicGates()`: the filter indexes of its gates, plus the `ownedSlots` of each child sequence (each step that is a `SequenceStep`, which includes `AggregatorStep`), plus the `outputSlot` of each child that has one (3.7). An index may appear more than once; clearing a slot twice is harmless. Restore `LogicGate.getFilterIndexes()`, which the original had. `gates` is not extended with the child's gates.
- `clone()` does not run `populateLogicGates()`; it copies the `ownedSlots` reference as it copies `gates`. A clone without it would throw in `clearData()` on its first start.
- `SequenceMemory.clearData()` becomes `for (int i = 0; i < owned.length; i++) data.set(owned[i], null);` followed by `clearHistory()` (3.7). It no longer calls `clearSlots()`, which clears the whole shared list.

The three contributions arrive in three steps: the sequence's own filter indexes with this section, the children's `ownedSlots` with `SequenceStep` (3.2), the children's output slots with the output slot (3.7).

A child's own `outputSlot` is not in the child's `ownedSlots` — it is in the parent's — so the result a child writes survives the child's next pass and is cleared when the parent restarts. A veto restart of the child clears it too, by its own line in `DefaultController.restart` (3.3, 3.7).

A filter used by both a parent and a child is one slot, owned by both: the child's start clears what the parent's step wrote there. The DSL never produces this, because it gives every pattern its own filter; a hand-wired node can (the test of 4.3 does).

**Tests:** A clone has its original's `ownedSlots`. A child loop pass clears the child's slots and leaves a parent slot written before the child started (written with `SequenceStep`, 3.2). A consequence binds a variable matched two levels down (written with the DSL, 4.6).

### 4.6 DSL layer extensions for restored capabilities

**Comparison:** Section 3.3 item 10 (DSL/model layer — KEEP + extend); Section 2.5 (DSL is genuine new contribution)
**Instructions:** P13 (capability completeness), P14 (preserve superior PR designs — backward compatible)

**Backward compatibility:** The PR's DSL API is already in use. Everything here is an ADDITION, with one exception; no existing signature changes. The exception is a form that is accepted today and has no effect: `within(d, step)` around a step that matches on activation is rejected when the rule is built ("`within` over a step that matches on activation is rejected", below; invariant 14), and the one existing test that builds it is rewritten. The existing surface, which must continue to compile and, apart from that form, behave identically:

- `sequence(SequenceStep... steps)` — no name argument
- `or(...)`, `and(...)`, `absent(...)`, `oneOf(...)`, `noneOrAll(...)` as steps
- `within(Duration, SequenceStep)` — per-step timeout
- `sequence(...).completeWithin(Duration)` — whole-sequence deadline

**Files:**
- `drools-model/drools-canonical-model`: `PatternDSL`, `SequenceContext` (new), `view/SubsequenceViewItem`, `view/CountViewItem`, `view/ActionViewItem`, `view/AggregateViewItem` (new), `patterns/SequenceConditionImpl`, `patterns/CountConditionImpl`, `patterns/ActionConditionImpl`, `patterns/AggregateConditionImpl` (new), `impl/ViewPatternBuilder`
- `drools-model/drools-model-compiler`: `KiePackagesBuilder`, `SequenceContextImpl` (new), `SequenceScope`, `consequence/LambdaConsequence`
- `drools-base`: `sequencing/Sequence.java` (`SequenceMemory.context`, the one engine change of this section)

**Additions:**

| DSL (static methods of `PatternDSL` unless noted) | Returns | Builds | Section |
|---|---|---|---|
| `subsequence(SequenceStep... steps)` | `SubsequenceViewItem` | `SequenceStep` over a child `Sequence` | 3.2 |
| `.loop(Predicate<SequenceContext>)` on `SequenceViewItem`, `SubsequenceViewItem` and `AggregateViewItem` | the item itself | `LoopController`; with `completeWithin`, a `CompositeController` | 3.3, 3.4 |
| `.completeWithin(Duration)` on `SubsequenceViewItem` and `AggregateViewItem` | the item itself | `TimeoutController` on the child sequence; with `loop`, a `CompositeController` | 3.4, 3.9 |
| `count(LongPredicate constraint, SequenceStep step)` | `CountViewItem` | `ConditionalSignalCounter`: on the input when `step` is a pattern, on the gate's output when `step` is a composite; inside `absent(...)`, on the input of the veto gate | 2.1 |
| `atLeast(long n)`, `exactly(long n)` | `java.util.function.LongPredicate` (`c >= n`, `c == n`) | the `constraint` argument of `count` | 2.1 |
| `action(Consumer<SequenceContext> action)` | `ActionViewItem` | `ActionStep` | 3.6 |
| `aggregate(Variable<R> result, Consumer<SequenceContext> onEnd, SequenceStep... steps)` | `AggregateViewItem` | `AggregatorStep` over a child built with `recordsEvents`, an `outputSlot` and `onEnd` | 3.7 |

**`SequenceContext` — what a DSL callback sees.** `drools-canonical-model` has no dependency on `drools-base`, so `PatternDSL` cannot name `Sequence.SequenceMemory`. The callbacks take a small interface in `org.drools.model`:
```java
public interface SequenceContext {
    int    getPass();                  // the number of the current pass, counted from 1. It is 1 in the first pass and in a sequence that
                                       // does not loop, and the same value in an action, in onEnd and in the loop predicate of one pass.
                                       // A loop of n passes is c -> c.getPass() < n
    <T> T  get(Variable<T> variable);  // for a pattern variable of this sequence(...), at any nesting level: the most recent event that
                                       // passed the pattern's filter since its sequence last cleared its slots (start, loop pass, veto
                                       // restart), whether or not its gate or counter has matched; null if none. For an aggregate's
                                       // result variable: the result, null if not set. For a variable of a nested sequence: that
                                       // sequence's last pass within the caller's current pass
    int    getHistorySize();           // events recorded in the current pass; 0 for a sequence that does not record, and outside a pass (3.7)
    Object getHistoryEvent(int index); // the fact object of the index-th recorded event, in arrival order; the events of this
                                       // sequence's own steps only, not those matched inside a subsequence or aggregate nested in it
    Object getOutput();                // the aggregation result so far (3.7)
    void   setOutput(Object value);
}
```
`getPass()` and `get` arrive with `loop`; the other four arrive with `aggregate`.

**`getPass()`, not the engine's count.** `SequenceContextImpl.getPass()` returns `memory.getCount() + 1`. The engine's count is the number of passes that have ended and is incremented after the loop predicate (3.3), so read in a predicate it is one less than the number of the pass that has just ended, and `getCount() < 2` makes three passes. That is the original's order and stays as it is on `SequenceMemory`, for hand-wired sequences and the ported tests. Shown to a rule author it would be an off-by-one in a new public API: `.loop(c -> c.getCount() < 3)` reads as three passes and makes four (DES-66). The number of the current pass has no such trap, and it is one value at every point a callback can read it: in pass *k* the count is *k* - 1 in an action, in `onEnd` and in the predicate (3.3), so `getPass()` is *k* in all three, and `.loop(c -> c.getPass() < n)` makes *n* passes. Because the value does not depend on which callback asks, the one context object per sequence (below) needs no state for it. After a veto restart it is 1 again. The name also keeps the pass number apart from `count(constraint, step)`, which counts occurrences. `SequenceContext` has no `getCount()`. Open possibility, not built: a declarative `times(n)` on the three items that have `loop`, for a fixed number of passes with no predicate.

`org.drools.modelcompiler.SequenceContextImpl` (package-private, `final`) implements the interface over the engine's memory, with three final fields: `SequenceMemory memory`, `Map<Variable<?>, int[]> bindings` and `Class<?> outputType`.
- `getHistoryEvent(i)` throws `IndexOutOfBoundsException` when `i < 0 || i >= getHistorySize()`, tested before the array is read (the array is null until the first recorded event, 3.7); otherwise it is `((FactHandle) memory.getHistory()[i]).getObject()`.
- `getOutput` and `setOutput` are the memory's and throw `IllegalStateException` outside an `aggregate`. `setOutput(value)` also checks the value against the type of the aggregate's result variable (`Variable` extends `Argument`, which has `Class<T> getType()`). `outputType` is `result.getType()` for the callbacks of an aggregate and null for every other sequence. With a null `outputType` the call goes straight to the memory, which throws the `IllegalStateException`; otherwise it throws `IllegalArgumentException` unless `value == null || outputType.isInstance(value)`, and then calls the memory. Without the check a value of the wrong type surfaces later, as a `ClassCastException` in the consequence.
- `get(variable)` looks the variable up in `bindings`, whose values are `{slot, kind}` with the `kind` of `variableRef` (below). No entry: `IllegalArgumentException` naming the variable. Otherwise `Object o = memory.getSequencerMemory().getData().getOrNull(slot)`; the result is null when `o` is null, `o` itself for `kind` 1 (an aggregate's result) and `((FactHandle) o).getObject()` for `kind` 0. It reads the node's shared slot list (4.5), so a callback of a child sequence sees the facts its parents have matched, a parent's callback sees what a completed child matched in its last pass, and a callback after an aggregate step, or the callback of an enclosing aggregate, reads the inner aggregate's result through its variable. A slot that its sequence has cleared (a new pass, a restart) reads null.
  - *What the value is.* `SignalAdapter.receive` writes the slot before any counter or gate sees the event, and a later event on the same filter overwrites it. So `get` returns the most recent event that passed the pattern's filter since the pattern's sequence last cleared its slots, whether or not the gate or counter it feeds has matched: after one `a` under `count(atLeast(3), a)` it is that `a`; in `and(a, b)` after `a1, a2, b` it is `a2`; for the branch of an `or` that did not match it is null. This is the value the consequence is given.
  - *Across levels.* "Cleared" is by the sequence that owns the slot (4.5). A callback reads its own sequence's current pass; a parent reads what a child matched in the child's last pass within the parent's current pass; a child reads its parents' current passes.
  - *What cannot be read.* A variable bound outside this `sequence(...)` (by an ordinary pattern of the rule, or by another `sequence(...)` of it) and the variable of a pattern inside `absent(...)`, which is bound to no slot, are not readable in this version: `get` throws `IllegalArgumentException` for them, as for any variable not in `bindings`. Callers must not rely on that exception: it marks what is not built, not a contract. Open possibility, not built: a variable bound outside the sequence read through the left tuple (`SequencerMemory.getLeftTuple()` and the variable's `Declaration`), which would let a loop bound or an aggregation threshold come from the driving fact; `get` would then return a value where it throws today, which no correct caller can observe as a change.
  - *When a wrong variable is found.* The body of a callback is opaque to the builder, so a variable the sequence does not bind cannot be rejected when the rule is built. It fails at the first event that runs the callback, with the `IllegalArgumentException` thrown into that event's `insert` (3.1, "A callback that throws").

`bindings` is one map per `sequence(...)`: the field `final Map<Variable<?>, int[]> bindings = new HashMap<>()` of `SequenceNodeBuild` (below). `KiePackagesBuilder` puts `{slot, 0}` into it at the place that calls `ctx.sequences().bindVariable(...)` and `{slot, 1}` at the place that calls `bindOutput(...)`, for every sequence of the node. It is complete when `buildSequenceElement` returns and is not modified afterwards; callbacks read it only at run time, so a callback may name a variable that is bound by a later step than its own.

`KiePackagesBuilder` adapts each DSL callback to the engine's type once, at build time: `m -> predicate.test(SequenceContextImpl.of(m, bindings, outputType))` for a loop and `m -> callback.accept(SequenceContextImpl.of(m, bindings, outputType))` for an action or an aggregate. `bindings` is the node's map and `outputType` the value for the sequence being built; both are captured by the lambda, so every adapted callback of one sequence passes the same two values.

**Callback types and model equality.** The callbacks are `java.util.function.Predicate<SequenceContext>`, `Consumer<SequenceContext>` and `LongPredicate`, not `org.drools.model.functions.*`. They are held in plain final fields and are never passed to `LambdaPrinter.print`, `IntrospectableLambda` or a `Predicate1.Impl`/`Block1.Impl` wrapper: `LambdaIntrospector` casts its argument to `Serializable`, and a `java.util.function` lambda would throw `ClassCastException` there. `SubsequenceViewItem`, `CountViewItem`, `ActionViewItem`, `AggregateViewItem`, `CountConditionImpl`, `ActionConditionImpl` and `AggregateConditionImpl` implement neither `ModelComponent` nor `equals`/`hashCode`, exactly as `SequenceConditionImpl`, `TimedConditionImpl`, `SequenceViewItem` and `TimedExprViewItem` do not today. The model interfaces would add nothing: their `test` and `execute` declare `throws Exception`, there is no model `LongPredicate`, and their one benefit, a fingerprint for model comparison, has no reader for a sequence item. The consequence is the PR's and does not change: `ModelComponent.areEqualInModel` falls back to `equals`, so a rule that contains `sequence(...)` never compares equal to its counterpart in another model, and an incremental `KieContainer` update always removes and re-adds it and discards its partial matches. That is the safe outcome for a condition that holds a lambda: a changed callback body is never taken for "unchanged". There is no DRL syntax and no executable-model code generation for any sequence form, and `Sequence.writeExternal` throws; this plan adds none of the three (3.10).

**When a callback runs.** A callback runs inside the propagation of the event that ends the pass or reaches the step, or of the left tuple's insert for an action that is the first step of a root; it does not run on the agenda. It is given no session, and must not insert, update or delete facts. An exception from a callback, a `get` of a variable the sequence does not bind included, therefore reaches the caller of that `insert`, at the first event that runs the callback and not when the rule is built.

**One context object per left tuple and sequence.** A callback runs per pass or per activation, and a pass of a one-step loop (`aggregate(r, f, a).loop(...)`) ends on every signal, so a wrapper allocated per call would be an allocation per signal (P1). The wrapper is created once and kept on the engine's memory:
- `SequenceMemory` gets `private Object context` with `public Object getContext()` and `public void setContext(Object context)`. It is null until set. The engine never reads it, never sets it and never clears it: `clearData`, `setStep`, `complete`, `abort` and a restart leave it. It is typed `Object` because `drools-base` does not know the DSL's types. It goes with its `SequenceMemory`, which is created once per left tuple and sequence (3.2) and discarded with the left tuple or by a session reset. It is not marshalled (3.10).
- `SequenceContextImpl` has a private constructor and `static SequenceContextImpl of(SequenceMemory m, Map<Variable<?>, int[]> bindings, Class<?> outputType)`: `Object c = m.getContext(); if (c == null) { c = new SequenceContextImpl(m, bindings, outputType); m.setContext(c); } return (SequenceContextImpl) c;`. That method is the only writer of the field and the only caller of the constructor. The object holds the memory and the two build-time values, which are the same for every callback of its sequence, so whichever callback creates it gives it the right ones and there is nothing in it to reset between passes or runs.
The loop predicate, the `onEnd` callback and every action of one sequence get the same object for one left tuple. The one allocation is at the first callback of a sequence for a left tuple.

**View items** (`org.drools.model.view`). Each new item implements `ViewItem` and `SequenceStep`, because the sequence code casts a step to `ViewItem` (`within`, `oneOf`, `ViewPatternBuilder`). None extends `AbstractExprViewItem`: `ruleItem2Condition` would turn it into an `EvalImpl`.

| Class | State (all `final` except where set by a fluent method) | `getVariables()` |
|---|---|---|
| `SubsequenceViewItem` | `SequenceStep[] steps`; `Predicate<SequenceContext> loopPredicate` (null until `loop`); `long deadlineMillis` (0 until `completeWithin`) | the variables of its steps |
| `CountViewItem` | `LongPredicate constraint`; `ViewItem step` | the wrapped step's |
| `ActionViewItem` | `Consumer<SequenceContext> action` | an empty array |
| `AggregateViewItem` | `Variable<?> result`; `Consumer<SequenceContext> onEnd`; `SequenceStep[] steps`; `Predicate<SequenceContext> loopPredicate`; `long deadlineMillis` | `result`, then the variables of its steps |

`ActionViewItem` overrides `getFirstVariable()` to return null. The default in `ViewItem` is `getVariables()[0]`, and the constructors of `CombinedExprViewItem` and `ExistentialExprViewItem` call it on every expression: without the override `and(a, action(f))`, `oneOf(a, action(f))` and `absent(action(f))` throw `ArrayIndexOutOfBoundsException` at the DSL call, before any validation can reject them with its own message. `SubsequenceViewItem` overrides it the same way, returning null when it has no variables and its first variable otherwise: a sub-sequence whose steps are all actions has an empty array, and it too must reach the validation that rejects it. `CountViewItem` and `AggregateViewItem` keep the default; an aggregate's array always begins with `result`.

**What reads a view item's variables.** No code in either module dereferences the first variable of an arbitrary view item: the constructors of `CombinedExprViewItem`, `ExistentialExprViewItem`, `TimedExprViewItem` and `AccumulateExprViewItem` store it or compare it by identity, and `getVariables()` is only concatenated. The calls that do dereference it are made on a `PatternDefImpl` or `ExchangeDefImpl` after an `instanceof` test, and `KiePackagesBuilder` reads the variables of constraints, not of view items. `result` as the first variable of an aggregate, and a null first variable, are therefore safe. `getVariables()` must never return null: `CombinedExprViewItem.getVariables()` streams it.

`SequenceViewItem` (a nested class of `PatternDSL`, not a file of `view`) gets the same `loopPredicate` field with `loop(...)` and `getLoopPredicate()`. `loop` throws `IllegalArgumentException` for a null predicate and `IllegalStateException` when called twice, as `completeWithin` does. `subsequence` and `aggregate` throw `IllegalArgumentException` for no steps; `count` and `action` for a null argument; `aggregate` for a null `result` or a null `onEnd` (both are required: the result variable is how the consequence and `SequenceContext.get` name the slot).

**Accessors and messages.** The getters, one per field of the tables in this section and no others: `SubsequenceViewItem.getSteps()`, `getLoopPredicate()`, `getDeadlineMillis()`; `CountViewItem.getConstraint()`, `getStep()` (as `TimedExprViewItem.getStep()`); `ActionViewItem.getAction()`; `AggregateViewItem.getResult()`, `getOnEnd()`, `getSteps()`, `getLoopPredicate()`, `getDeadlineMillis()`; `ActionConditionImpl.getAction()`; `AggregateConditionImpl.getResult()`, `getOnEnd()`; `CountConditionImpl.getInner()`, `getConstraint()`. No setters. The messages of the exceptions thrown at a DSL call, in the style of the existing `"sequence() requires at least one step"` and `"completeWithin(...) was already set on this sequence"`:

| Call | Condition | Exception and message |
|---|---|---|
| `subsequence(...)` | null or no steps | `IllegalArgumentException("subsequence() requires at least one step")` |
| `aggregate(...)` | null or no steps | `IllegalArgumentException("aggregate() requires at least one step")` |
| `aggregate(...)` | null `result` | `IllegalArgumentException("aggregate(...) requires a non-null result variable")` |
| `aggregate(...)` | null `onEnd` | `IllegalArgumentException("aggregate(...) requires a non-null onEnd callback")` |
| `aggregate(...)` | `!result.isFact()` | `IllegalArgumentException("aggregate(...) requires a result variable created with declarationOf(...), got: " + result)` |
| `loop(...)` | null predicate | `IllegalArgumentException("loop(...) requires a non-null predicate")` |
| `loop(...)` | called twice | `IllegalStateException("loop(...) was already set on this sequence")` |
| `completeWithin(...)` on a sub-sequence or aggregate | as on `SequenceViewItem` | the two messages of `SequenceViewItem.completeWithin`, unchanged |
| `count(...)` | null constraint or null step | `IllegalArgumentException("count(...) requires a non-null constraint and a non-null step")` |
| `count(...)` | step not accepted | `IllegalArgumentException("count(...) requires a pattern or an and()/or() composite as its step")` |
| `action(...)` | null | `IllegalArgumentException("action(...) requires a non-null action")` |
| `within(...)` | step is an `ActionViewItem` | `IllegalArgumentException("within(...) cannot wrap action(...)")` |
| `within(...)` | step is a `CountViewItem` over a composite | `IllegalArgumentException("within(...) cannot wrap count(...) over a composite; put within(...) around a step that contains the count")` |
| `SequenceContext.get` | variable not in `bindings` | `IllegalArgumentException("variable is not bound by a pattern or aggregate of this sequence(...): " + variable)` |
| `SequenceContext.setOutput` | value of the wrong type | `IllegalArgumentException("setOutput(...) requires a " + outputType.getName() + ", got: " + value.getClass().getName())` |

The messages of the checks made when the rule is built are given where each check is described. Tests assert the exception type, and the text only where a chunk says so.

**The result variable of an aggregate.** It is created with `declarationOf(type)` and is bound to an output slot, not to a pattern. `aggregate(...)` throws `IllegalArgumentException` when `!result.isFact()`: a global would be given to the consequence as the global, not as the slot's object. `SequenceScope.bindOutput` throws `IllegalArgumentException` when the variable already has a filter position or an output binding, and `SequenceScope.bindVariable` when the variable has an output binding; without the checks a result used by two aggregates, or one that is also a pattern's variable, silently takes whichever binding was written last. The variable has no `Declaration`. That is the state of a step variable today: the canonical model does not check a consequence's variables when a rule is built, `RuleContext.getDeclaration` returns null for it, `RuleTerminalNode.initDeclarations` stores that null without reading it, and `LambdaConsequence` never reads the declaration of a variable that has a sequence entry. The result can therefore be read by a consequence and by `SequenceContext.get`, and by nothing else: it cannot be used in a pattern constraint, an eval, a conditional named consequence, an accumulate, a `from`, or a dynamic salience or enabled attribute, each of which dereferences the missing declaration when the KieBase is built or when the rule fires. A step variable has the same limits today.

**A deadline on a child sequence.** `SubsequenceViewItem` and `AggregateViewItem` get `completeWithin(Duration)` and `getDeadlineMillis()`, with the body and the two exceptions of `SequenceViewItem.completeWithin`. The engine has always supported it: the child is built with a `TimeoutController`, or a `CompositeController` when it also loops (7.3). The deadline belongs to the child's attempt (3.3): it is armed each time the child is activated, armed afresh by a veto restart of the child, and covers the child's whole loop (3.4). The parent's own deadline, if it has one, is not touched by either. When the child's deadline expires, `Sequence.fail` is called on the child with cause `FailureCause.DEADLINE` and a null source, and reaches the handler of the child's current step, which is the child's own `SequenceStep` when a sequence nested in the child is active; with the default handler, the only one the DSL installs, the whole stack is stopped (3.9, invariant 1), so the rule does not fire for that left tuple until it is inserted or updated again. `within(d, subsequence(...))` stays rejected: `within` is a timeout on one gate, and a sub-sequence has none.

**Where each form may appear:**

| Form | Top-level step of `sequence`, `subsequence`, `aggregate` | Directly after a guard (`absent`, `oneOf`, `noneOrAll`) | Inside `and`/`or`/`oneOf`/`noneOrAll`, at any depth | Directly inside `within(...)` | Directly inside `count(...)` | Inside `absent(...)` | Outside `sequence(...)` |
|---|---|---|---|---|---|---|---|
| `subsequence`, `aggregate`, `action` | yes | no | no | no | no | no | no |
| `count` over a pattern | yes | yes | yes | yes | no | yes | no |
| `count` over a composite | yes | yes | yes, unless the composite is, or contains, `oneOf` or `noneOrAll` (no anywhere) | no | no | no | no |

"Directly inside" is the argument of the call itself. A count nested deeper, inside a composite that is the argument, follows the `and`/`or` column: `within(d, and(a, count(exactly(2), and(b, c))))` and `count(exactly(2), and(count(atLeast(3), a), b))` are accepted, because rule C6 (7.10) is per gate and a gate may have input counters and an output counter (2.1). The table is of the four new forms. What `within` may wrap among the existing forms is one rule, stated below: a step that matches on activation is rejected directly inside `within`.

A "no" is rejected with `IllegalArgumentException`, by the first of these that sees it:
- `within(...)`, at the call, when its step is a `SubsequenceViewItem`, an `AggregateViewItem`, an `ActionViewItem`, or a `CountViewItem` whose step is not a pattern. For a sub-sequence or an aggregate the message is `"within(...) cannot wrap subsequence(...) or aggregate(...); use .completeWithin(...) on it"`. `within` does not combine with a count on a composite because the timer would be cancelled by the gate's first match while the counter still waits (rule C6).
- `count(...)`, at the call, unless its step is a `PatternDef` or a `CombinedExprViewItem` whose type is not `NOR`. That is a list of what is accepted, so it rejects a `within`, an `absent` (one-argument and several-argument) and each of the four new items whichever of them exist when the check is written.
- `sequenceSteps` (below), for the three structural rules: a form beneath a gate or an `absent`, a form directly after a guard, and a count over a revertible composite.
- `toCondition` (below), for a form used outside `sequence(...)`.

`KiePackagesBuilder.buildStepGate` keeps a defensive `UnsupportedOperationException` for a sub-sequence, aggregate or action condition nested in a gate, as it has today for a nested `within`; no DSL input reaches it.

**`within` over a step that matches on activation is rejected (decided).** `ViewPatternBuilder` rejects `within(d, step)` when `matchesOnActivation` (the existing helper, applied to the wrapped step) is true, with `IllegalArgumentException` and the message `"within(...) around a step that matches on activation has no effect: the timeout can never fire and the step is not applied as a guard. Write within(d, and(guard, step)) to bound the guard and the step that follows it."`. The same branch then calls the existing `validateActivationMatching` on the wrapped step, which today is applied only to a step that is not wrapped, so that `within` cannot hide a step from a check it would otherwise meet: `within(d, oneOf(noneOrAll(a, b), noneOrAll(c, e)))`, for which `matchesOnActivation` is false because two children match, is rejected by that check with its existing message, as the same `oneOf` is without `within`. The check is a third rule of the structural checks on the steps as written (step 1 of the order of work in `sequenceSteps`, below): it is made for a step that is a `TimedExprViewItem`, before `flattenNonPositiveAndSteps` and `rewriteRevertingGateSteps`, with the other structural checks. The reasons:
1. In the engine a `TimeoutTimer` on a gate that is already true when its step activates advances the step at once and its job never fires (2.2, "Activation order"). That is defined behaviour and consistent with what the timer means, so the circuit builder accepts it (7.10, rule C8 is withdrawn).
2. In the DSL a bare `noneOrAll(a, b)` step is a guard: `rewriteRevertingGateSteps` folds it into the next positive step as `and(noneOrAll(a, b), next)`. `hasPositiveTrigger` does not look inside a `TimedExprViewItem` and returns true for it, so `within(d, noneOrAll(a, b))` is not folded: it becomes a step of its own that completes when it activates. The timeout can never fire and the guard is not applied (an `a` alone, followed by the next step's event, still advances). The form has no effect, while the same step without `within` is a guard.
3. The one existing test that builds it, `PatternDSLSequenceWithinTest.withinStepMatchesImmediatelyOnActivation`, inserts only the next step's event and asserts the rule fired. It would pass unchanged if the step were removed, so it does not test the form it says it tests. 4.6c renames it `withinAroundAStepThatMatchesOnActivationIsRejected` and has it expect the rejection.

Rejected: `within(d, noneOrAll(a, b))` and `within(d, or(noneOrAll(a, b), c))`, where `matchesOnActivation` is true (an XNOR over steps that do not match matches, and an `or` matches when one branch does). Accepted: `within(d, and(a, noneOrAll(b, c)))`, where an `and` matches only when every child does and `a` does not, and `within(d, oneOf(a, b))`, which does not match at activation: its timeout fires. `within(d, oneOf(noneOrAll(a, b), c))` is rejected: `matchesOnActivation` is true for an XOR with exactly one child that matches at activation, and here that is the `noneOrAll` child. `validateActivationMatching` does not reject it, because it rejects a `oneOf` only when two or more children match at activation and this one has one. Until 4.6 is applied the form is accepted and has no effect, as before. The tests are in chunk 4.6c.

**`count` over a revertible composite is rejected.** A gate that is, or contains, a `oneOf` or `noneOrAll` gate is revertable (`statusCanRevert`, 7.2), and `LogicGate.resetPrior` does not clear a revertable gate when it propagates: its matched flag and its input bits stay. It propagates again only after it has stopped being true and become true again, so an output counter on it counts false-to-true transitions, not occurrences of the composite, and no constraint gives "the composite occurred N times":
- `and(noneOrAll(a, b), c)` under `exactly(2)` completes on `c, a, b`. The gate matches on `c`, stops matching on `a`, and matches again on `b` with the bit of the one `c` still set. One `c` has been counted twice.
- `noneOrAll(a, b)` itself counts 1 at activation (none) and 2 when both have arrived (all), and can never count 3. `exactly(2)` is `and(a, b)`, and `exactly(1)` fails the sequence when both arrive.
- `oneOf(a, b)` over patterns counts 1 and then can only restart: its one reversion is the over-match, which is a veto. A composite whose only revertable part is such a `oneOf` never reaches 2, and waits without an error.
- `oneOf(noneOrAll(a, b), c)` does count 2 without a restart: a child's reversion reaches the `oneOf` gate through `clearInputBit`, which does not take the veto path.

An earlier version of this paragraph said that such a gate matches once per activation and that the counted step never completes; the first two cases show otherwise (DES-62). The rejection stands, for the reason above. At engine level an output counter on a revertable gate counts those transitions, and that stays available to hand-built circuits on the root of a tree, where the counter's output ends the step or restarts the sequence. On a child gate it is rejected by the circuit builder (7.10, rule C7): a counter does not pass a reversion on (4.7), so the parent would keep the bit of a gate that is no longer true.

**`absent(count(c, pattern))` is supported.** It is a veto that tolerates occurrences: `absent(count(atLeast(3), x))` restarts the sequence on the third `x` of the guarded window and ignores the first two. The engine builds it as an input counter on the veto gate (7.2: `vetoGate(InputSpec)`, `InputSpec.counter`), and the restart deactivates the step, which resets the counter (2.1, invariant 2). Inside `absent`, the veto fires at the first count for which the constraint is true, and the count then starts again; `exactly(n)` and `atLeast(n)` are equivalent there, and a constraint that is true at 1 (for example `c -> c <= n`) is a plain `absent`. The counter never fails the sequence in this position: the veto gate has one input and propagates the moment its counter matches, which resets the counter, so the counter is never left matched for a later event to end. The count runs over one activation of the guarded step: it starts from zero when the step is activated, after a step advance, a loop pass or a restart. The occurrences the guard lets through are not events of the match: they are not in an aggregate's history (3.7), and the absent pattern's variable is not readable (above). A count over a composite inside `absent` stays rejected, as every non-pattern child of `absent` is today.

**What the forms mean to a rule author** (each follows from the engine sections cited, and is stated here because the DSL is where it is met):
- A sub-sequence, and an aggregate, is a restart scope. A veto (`absent`) or a `oneOf` over-match inside it restarts the child at its own first step and leaves the parent where it is (4.1); the same steps written flat in the parent restart the parent.
- A veto inside a looping sequence discards every pass of the attempt, not only the pass it arrives in, and the loop begins again at its first pass with a new deadline (3.3). To discard one pass only, put the guarded steps in a `subsequence` of the looping sequence.
- A loop predicate reads the number of the pass that has just ended: `.loop(c -> c.getPass() < 3)` makes three passes.
- A count that stops matching fails the sequence; it does not restart it. In `and(count(exactly(2), a), b)` a third `a` before `b` calls `Sequence.fail` with cause `FailureCause.COUNTER` (2.1, 3.9), and with the default handler the stack is stopped for that left tuple. A `oneOf` over-match, by contrast, restarts.
- A deadline, a per-step timeout or a counter failure inside a child stops the whole stack (3.9), not the child alone.

**Conditions** (`org.drools.model.patterns`):
- `SequenceConditionImpl` gets a third constructor argument, `Predicate<SequenceContext> loopPredicate` (null for none), with `getLoopPredicate()`; the two-argument constructor delegates with null. A sub-sequence is a `SequenceConditionImpl` that appears in the step list of another; its `deadlineMillis` is the item's, 0 for none.
- `AggregateConditionImpl extends SequenceConditionImpl`, adding `Variable<?> result` and `Consumer<SequenceContext> onEnd` with getters; its constructor is `(List<Condition> steps, long deadlineMillis, Predicate<SequenceContext> loopPredicate, Variable<?> result, Consumer<SequenceContext> onEnd)`.
- `CountConditionImpl` wraps one inner `Condition` with a `LongPredicate`, in the shape of `TimedConditionImpl`: `getInner()` and `getConstraint()`; `getType()` returns `inner.getType()`, `getSubConditions()` returns `Collections.singletonList(inner)` and `getBoundVariables()` returns `inner.getBoundVariables()`, each as `TimedConditionImpl`'s does (its `getSubConditions()` returns the inner condition in a list, not the inner condition's own sub-conditions).
- `ActionConditionImpl` holds the `Consumer<SequenceContext>`; `getType()` returns `Condition.Type.SEQUENCE`, `getSubConditions()` an empty list, `getBoundVariables()` an empty array. No constant is added to `Condition.Type`: `KiePackagesBuilder` tests the class of a step before its type, as it does for `TimedConditionImpl`, and an action never leaves a sequence's step list, which `toCondition` (below) enforces.

**Why the type is reused, and what makes that safe.** Every reader of `Condition.Type` in the two modules is in `KiePackagesBuilder`. Inside a step list the comparisons with `NOT`, `NOR` and `PATTERN` are false for an action and it is routed by its class. The one reader that would misbehave is `conditionToElement`: its `case SEQUENCE` casts to `SequenceConditionImpl`, so an `ActionConditionImpl` reaching it throws `ClassCastException`. It is reached by every condition outside a sequence: a top-level rule item, a child of a rule-level `and`/`or`, and the operand of `not`/`exists`. The new items are `ViewItem`s, so `rule(..).build(action(f), ...)` compiles. The other three forms leak the same way: a `CountConditionImpl` over a pattern has the delegated type `PATTERN` and fails the cast of `case PATTERN`; a `subsequence(...)` would be built as a root sequence; an `aggregate(...)` would be built as a plain sequence, without its history, output slot or callback. A new constant would turn the action's `ClassCastException` into the `UnsupportedOperationException` at the end of that method and fix none of the other three. The conversion rule below closes all four.

**`ViewPatternBuilder`.** The body of the `SequenceViewItem` branch of `ruleItem2Condition` (flatten, rewrite, validate, convert) becomes `private static List<Condition> sequenceSteps(SequenceStep[] steps)`, and the sequence, sub-sequence and aggregate branches all call it, so a child's steps are validated by the same rules as a root's.

*Conversion only inside a sequence.* The body of `ruleItem2Condition` moves to `private static Condition toCondition(RuleItem item, boolean inSequence)`, and the public `ruleItem2Condition(RuleItem)` returns `toCondition(item, false)`. Every recursive call inside `toCondition` passes its own `inSequence` on; `sequenceSteps` converts its steps with `true`. The four new items are converted before the generic `ExprViewItem` branch, and each of the four branches begins `if (!inSequence) throw new IllegalArgumentException("<form>(...) is only valid as a step of sequence(...)")`, with `subsequence`, `count`, `action` or `aggregate` for `<form>`.

*Order of work in `sequenceSteps`:* (1) the structural checks on the steps as written; (2) `flattenNonPositiveAndSteps`; (3) the guard-placement check on the flattened steps; (4) `rewriteRevertingGateSteps`; (5) the trailing, leading-absence and activation checks of today; (6) conversion with `toCondition(step, true)`.

*Structural checks on the steps as written (new, step 1).* For each step, walk its view tree: the expressions of a `CombinedExprViewItem`, the expression of an `ExistentialExprViewItem`, the step of a `TimedExprViewItem` and the step of a `CountViewItem`. The steps of a `SubsequenceViewItem` or `AggregateViewItem` are not walked; their own `sequenceSteps` call checks them. Three rules, each an `IllegalArgumentException`:
- A `SubsequenceViewItem`, `AggregateViewItem` or `ActionViewItem` found anywhere beneath one of those four items: `"sequence(): subsequence(), aggregate() and action() are steps of a sequence; they cannot be nested in and(), or(), oneOf(), noneOrAll(), absent(), within() or count()."`. A gate input is a filter or another gate, and the engine runs one sequence of a node at a time (3.1), so a child sequence cannot be an input that runs beside its siblings.
- A `CountViewItem` whose step is a `CombinedExprViewItem` that is of type `XOR` or `XNOR`, or has one anywhere beneath it through `CombinedExprViewItem` expressions: `"sequence(): count() cannot wrap a composite that is, or contains, oneOf() or noneOrAll(): on such a gate a count is not a count of occurrences."`.
- A step that is a `TimedExprViewItem` whose wrapped step satisfies `matchesOnActivation`, with the message of "`within` over a step that matches on activation is rejected" (above). It is made on the step itself and not in the walk: a `within` beneath a gate is refused by `buildStepGate`.

These run before the flatten because the flatten hides the first case. `and(action(f), action(g))` has no positive trigger, so `flattenNonPositiveAndSteps` replaces it with its two children as top-level steps; a check made afterwards finds two action steps and accepts what the placement table rejects. On the steps as written the `and` is still there.

The validation rules, extended:
- `hasPositiveTrigger`: false for an `ActionViewItem`; for a `SubsequenceViewItem` or `AggregateViewItem`, true when any of its steps has a positive trigger; for a `CountViewItem`, that of the step it wraps.
- `isNonPositiveGuardStep`: false for an `ActionViewItem`, a `SubsequenceViewItem` and an `AggregateViewItem`. Without this an action, being neither positive nor an absence, would be taken for a guard and folded by `rewriteRevertingGateSteps` into `and(action, nextStep)`.
- Trailing check: the last step *that is not an action* must have a positive trigger, and a sequence must contain at least one step with a positive trigger. `sequence(a, action(f))` is accepted; `sequence(action(f), action(g))` and a `subsequence` of guards only are rejected with `IllegalArgumentException`.
- Leading-absence check: unchanged. An action before the first positive step does not count as a preceding positive step.
- `matchesOnActivation`: false for an action, a sub-sequence, an aggregate and a `CountViewItem`. A counted pattern needs an event. A counted composite contains no `oneOf` or `noneOrAll` (step 1), and an `and` or `or` over patterns and counts does not match without an event. For the same reason `validateActivationMatching` has nothing to check beneath a count and does not descend into one.
- `isAbsenceStep` is unchanged: `absent(count(c, pattern))` is an `ExistentialExprViewItem` of type `NOT` and is an absence step like any other.
- Guard placement (new, step 3): a guard step, one for which `isAbsenceStep` or `isNonPositiveGuardStep` is true (`absent`, `oneOf`, `noneOrAll`), whose next step is a `SubsequenceViewItem`, an `AggregateViewItem` or an `ActionViewItem` is rejected with `IllegalArgumentException("sequence(): absent()/oneOf()/noneOrAll() must be followed by a pattern or gate step, not by subsequence(), aggregate() or action(); put the guard inside the sub-sequence.")`. `sequenceSteps` makes the check on the flattened steps, before `rewriteRevertingGateSteps`: after the flatten, because a guard written as `and(absent(x), oneOf(y, z))` becomes two guard steps there and what is adjacent in the flattened list is what is built; before the rewrite, because the rewrite would fold the guard and the item into one `and(...)`. (The structural checks of step 1 are made before the flatten, for the reason given there; the two orders do not conflict.) A guard is built into the circuit of the step that follows it, and these three have no circuit: without the check `rewriteRevertingGateSteps` folds `oneOf(...)` and the item into one `and(...)`, and the absence loop of `KiePackagesBuilder` passes the item to `buildStepGate`, which fails with a message about nesting in a gate. A guard cannot hold while a child sequence runs either (4.1). `sequence(a, action(f), absent(x), b)` is not affected: there the guard is followed by `b`. One thing is then not expressible: "no `x` between `a` and the start of a sub-sequence". Written in the parent, the guard has no step to be built into; written as the child's first step, it is a leading absence, whose veto restarts the child at the step it is already on. Opening it needs engine work: a veto gate in the child's first step whose output restarts the parent (`VetoSignalProcessor` restarts the sequence of the memory it is given, 4.1), or a guard carried by `SequenceStep` itself. Neither is in this plan.

**`KiePackagesBuilder`.** The node-wide numbering is the slot numbering only; gate, adapter and counter indexes are per sequence, because each `SequenceMemory` has its own arrays.
- `buildSequenceElement` keeps the two things that happen once per `sequence(...)`: `ctx.sequences().open()` and `ctx.getRule().addSequence(root)`. Everything else moves to `private Sequence buildSequence(RuleContext ctx, GroupElement group, SequenceConditionImpl condition, int seqIdx, SequenceNodeBuild node)`, which builds one `Sequence` through `Sequence.builder` (7.3) and calls itself for a sub-sequence or aggregate step. Calling `buildSequenceElement` for a child would count the child as a second sequence node of the rule and shift every `variableRef`.
- `SequenceNodeBuild` is a private static nested class holding what is shared by every sequence of the node: `final List<Pattern> filters` (a pattern's index in it is its slot), `int nextSequenceIndex` (the root takes 0; a child takes the next value when its step is reached, before its own children), `int nextOutputSlot`, and `final Map<Variable<?>, int[]> bindings` (variable to `{slot, kind}`, for `SequenceContext.get`, above). `nextOutputSlot` starts at the number of `PatternImpl` instances reachable from the root condition through `getSubConditions()`, children included, counted before anything is built, so that no output slot is a filter's slot (3.7). The count is of `PatternImpl` objects and not of conditions whose `getType()` is `PATTERN`: a `TimedConditionImpl` or `CountConditionImpl` over a pattern reports `PATTERN` itself and would be counted with its pattern. Each such pattern becomes one filter, including the patterns of `absent`.
- Per step, in this order of tests: `AggregateConditionImpl` → child built with `.recordsEvents()`, `.outputSlot(node.nextOutputSlot++)`, `.onEnd(adapted callback)` and its loop, added with `.aggregate(child)`; any other `SequenceConditionImpl` → child added with `.step(child)`; `ActionConditionImpl` → `.action(adapted callback)`; otherwise the circuit path of today, on `LogicCircuit.builder` (7.2).
- A loop predicate becomes `.loop(adapted predicate)`. A sequence at any level whose condition has `getDeadlineMillis() > 0` gets `.completeWithin(new DurationTimer(deadlineMillis))`. Only the root gets `.filters(...)`.
- A variable bound by a pattern inside a child is bound with the root's `seqIdx` and the pattern's slot, exactly as in the root: `SequenceScope` does not change for sub-sequences.
- `count`: a `CountConditionImpl` over a pattern becomes `filter(i).counter(constraint)` on the gate that takes that pattern as an input (the step's single gate, or the enclosing composite); over a composite it becomes `.outputCounter(constraint)` on that composite's gate (7.2).
- `absent(count(c, pattern))`: in the absence loop a child of the `NOT`/`NOR` condition is unwrapped before it is tested. A `CountConditionImpl` whose inner condition is a `PatternImpl` is built as that pattern (a filter and a slot as for any absence pattern, and, as for any absence pattern, no variable binding) and added with `.vetoGate(filter(i).counter(constraint))`; a plain pattern stays `.vetoGate(filter(i))`. Without the unwrapping the counted child passes today's test, because its type is the pattern's, and fails the cast to `PatternImpl` that follows. Any other child, a count over a composite included, is rejected as today.
- `aggregate` result: when `buildSequence` assigns an aggregate's output slot it calls `ctx.sequences().bindOutput(aggregate.getResult(), seqIdx, slot)` and puts `{slot, 1}` into `node.bindings`. `SequenceScope` gets `void bindOutput(Variable variable, int sequence, int slot)`, `hasVariables()` is true when a filter position or an output is bound (a consequence that takes only the result must still be given its `variableRef`), and `variableRef` returns three elements, `{skip, slot, kind}`, with `kind` 0 for a fact-handle slot and 1 for an output slot. `LambdaConsequence` changes in three places: it adds the constant `SEQ_ENTRY_KIND_IDX = 2` beside the two existing entry indexes; `initConsequence` passes `entry[SEQ_ENTRY_KIND_IDX]` to a new `int kind` constructor argument and final field of `SequencerFactSupplier`; and the two places that read a slot, `declarationsToFacts` and `SequencerFactSupplier.resolveAndStore`, assign `getOrNull(slot)` to an `Object` and, for a `kind` of 1, pass that object as the argument, with no cast to `FactHandle`, no `getOriginalFactHandle` and no fact-handle lookup entry. Nothing else on the consequence path changes ("The result variable of an aggregate", above).

**Invariants:**
1. Every existing `PatternDSLSequence*Test` passes unchanged, except `PatternDSLSequenceWithinTest.withinStepMatchesImmediatelyOnActivation`, which 4.6c renames and rewrites to expect the rejection of invariant 14. No existing signature changes, and no behaviour other than that rejection.
2. One `sequence(...)` is one sequence node and one `SequenceScope` entry, however many sub-sequences it contains.
3. Every pattern of a node has a distinct slot, and no output slot is a pattern's slot.
4. An action is never folded into a gate and never counts as a positive trigger.
5. A DSL callback is adapted once at build time; nothing in `drools-canonical-model` refers to `drools-base`.
6. A guard step is never directly followed by a sub-sequence, an aggregate or an action.
7. One `SequenceContext` object exists per left tuple and sequence; a callback allocates nothing after the first call for that pair.
8. None of the four new items is converted outside a sequence's step list: a `subsequence`, `count`, `action` or `aggregate` used as a rule item, or beneath a rule-level `and`, `or`, `not` or `exists`, is rejected with `IllegalArgumentException`.
9. A `subsequence`, `aggregate` or `action` is never beneath a gate, an `absent`, a `within` or a `count`, and a counted composite contains no `oneOf` or `noneOrAll`.
10. For a variable in `bindings`, `SequenceContext.get` returns what the rule's consequence would be given for it at that moment. For any other variable it throws, including variables the consequence can read: those bound outside this `sequence(...)`.11. No sequence view item or condition implements `ModelComponent` or overrides `equals` or `hashCode`, and no DSL callback reaches `LambdaPrinter`.
12. A variable has at most one binding in a `SequenceScope`: one filter position or one output slot.
13. `SequenceContext.getPass()` is `memory.getCount() + 1` wherever it is read, and `SequenceContext` has no method that returns the engine's count.
14. A `within` that is a step of a sequence never wraps a step that matches on activation: `within(d, noneOrAll(a, b))`, `within(d, or(noneOrAll(a, b), c))` and `within(d, oneOf(noneOrAll(a, b), c))` are rejected with `IllegalArgumentException`.

**Tests:** one class per form (`PatternDSLSequenceSubsequenceTest`, `...LoopTest`, `...CountTest`, `...ActionTest`, `...AggregateTest`), driven through `session.insert`, with one test per cell of the placement table that says "no" and one per invariant that the form can break.

**Engine-API only, no DSL surface in this plan:** NOR and NAND as named gates (`absent(a, b)` is `Condition.Type.NOR`, built as veto gates, not as a NOR `LogicGate`; `predicateFor` in `KiePackagesBuilder` maps four gate types), the two delay timers, a `TimeoutTimer` on a gate other than a step's root (2.2), `onStart`/`onEnd` other than through `aggregate`, a step failure handler (`StepFactory.onFail`), an output counter on a revertable gate (on the root of a tree only; 7.10, rule C7), a guard that holds until a sub-sequence starts, and fan-out of one gate to several parents. They are restored and tested at the engine level (1.3, 2.2, 3.4, 3.5, 3.9, 7.2). DSL forms for them are a later decision.

### 4.7 Move clearParentBit to SignalProcessor base class

**Comparison:** Section 3.4 item 8 (gate reversion — KEEP); eliminates instanceof from reversion path
**Instructions:** P2 (minimum dispatch — polymorphic over instanceof)

**File:** `drools-base/.../signalprocessors/SignalProcessor.java`, `LogicGateOutputSignalProcessor.java`, `LogicGate.java`

**What:** The PR's `LogicGate.consume()` uses `instanceof LogicGateOutputSignalProcessor` to check whether the output supports `clearParentBit()`. This is type-unsafe dispatch that should be polymorphic.

**Change:** Add `public void clearParentBit(SequenceMemory memory, ValueResolver vr) { }`, a concrete no-op, to `SignalProcessor`. `LogicGateOutputSignalProcessor`'s existing public method becomes its override. Remove both `instanceof` checks in `LogicGate` (in `consume` and in `clearInputBit`) and call `output.clearParentBit(memory, vr)` in their place. `ConditionalSignalCounter` does not override it: a reverting gate whose output is a counter clears nothing, as today (4.2). That is right where the counter's output is the end of the step or a veto, and wrong where it is a parent gate: the counter has set the parent's bit, the gate under it reverts, and the bit stays. A revertable XNOR gate with an `atLeast(1)` output counter under an AND gate lets the AND complete while the XNOR gate is in its partial state. A counter that forwarded the call would not repair it, because the count is monotonic (4.2): the counter stays matched, so it would not set the bit again when the gate next matched. The placement is therefore rejected when the circuit is built: an output counter on a revertable gate is allowed only on the root of a tree (7.10, rule C7; DES-62).

**Why:** Eliminates `instanceof` + cast on the reversion path. Cleaner dispatch — the same polymorphic mechanism used for `consume()` now handles `clearParentBit()`. `SignalProcessor` is an abstract class, so this is a concrete no-op method on it, not an interface default. The call is on the reversion path only (a revertable gate that was matched and no longer is), not on the per-signal path.

**Expected dispatch count (G3):** the reversion branch of `LogicGate.consume` goes from one `instanceof` plus one call to one virtual call.

---

## Phase 5: Performance Validation

### 5.1 Hot path object creation audit

**Comparison:** Section 3.1 (Metal-to-Meta Fidelity — all patterns); Hard Rule 1
**Instructions:** P1, P2

Walk every method on the signal dispatch path and verify what allocates:

```
AlphaAdapter.assertObject(factHandle, context, reteEvaluator)
  ├→ SequenceNodeMemory.beginDelivery(adapterIdx, epoch)                  — returns the event's mark (1.6), a long; no alloc
  └→ DynamicFilter.assertObject(factHandle, valueResolver, deliveryMark)    — per active filter; the mark is an argument
       ├→ constraint.isAllowed(factHandle, valueResolver)      — alpha: no alloc
       │  OR betaConstraint.isAllowedCachedLeft(ctx, handle)   — beta: cached ContextEntry (1.2), once per waiting tuple
       └→ SignalAdapter.receive(valueResolver, factHandle)
            ├→ memory.setData(filterIndex, handle)   — array write, no alloc
            ├→ [memory.record(handle)]               — recording sequences only (3.7); grows by doubling to the peak, then no alloc
            └→ output.consume(signalBitMask, memory, vr)
                 ├→ [ConditionalSignalCounter.consume] — counter increment + predicate test, no alloc
                 └→ LogicGate.consume(signalBitMask, memory, vr)
                      ├→ bitmask OR on long[]          — primitive, no alloc
                      ├→ gate function (switch on op, 6.20) — no alloc
                      └→ output.consume(memory, vr)                         — only when the gate matches
                           ├→ [LogicGateOutputSignalProcessor] — unrolled switch, no alloc
                           └→ TerminatingSignalProcessor.consume(memory, vr)
                                └→ sequence.next(memory, vr)
                                     └→ controller.next(memory, vr)         — step transition
                                          ├→ steps[i].deactivate()
                                          └→ steps[i+1].activate()
```

**Per signal, zero allocation:** every node from `AlphaAdapter.assertObject` down to `LogicGate.consume` when the gate does not complete its step. This is what P1, G2 and the zero-allocation test (0.2) enforce. The bookkeeping of 1.6 on this path is reads and stores of primitive fields and allocates nothing: per event, `beginDelivery` and `endDelivery` on the node memory (concrete calls on a class with no subclass, so they add nothing to the table of 5.2); per adapter, one read of its stamp and no store; per walk of a filter, nothing (1.6, "What the walk costs"). That holds in 6.1 as well.

**A step transition** allocates on first use only: a `SignalAdapter` the first time each adapter slot is activated for a left tuple, a `DynamicFilter` the first time a filter is used on the node, and the `JobHandle[]`. A transition that schedules a timer allocates the job context and trigger each time. After warm-up, a transition without a timer allocates nothing.

**A completed root sequence** allocates: the child tuple, a `TupleSetsImpl`, and inside `forceFlushLeftTuple` a segment cursor and a tuple set per node evaluated. This is the cost of firing a rule and is the same for every node type. It is a stated per-completion budget, not a violation; the zero-allocation test measures signals that do not complete a sequence, and separately asserts that the per-completion figure does not grow.

### 5.2 Virtual dispatch count on hot path

**Instructions:** P2, P9

This is the one dispatch table; Performance Principle 2 and Instructions P2 refer to it. "Shared site" means every instance executes the same call instruction, so the JIT profiles all of them together (6.9).

| Call | Type | Receiver classes seen | Avoidable? |
|------|------|------|-----------|
| `filter.assertObject()` in `AlphaAdapter` | Concrete | 1 | N/A |
| `constraint.isAllowed()` / `isAllowedCachedLeft()` in `DynamicFilter` | Interface, shared site | one per constraint class in the rule base | No — the constraint varies. An index that would reduce how often it runs is future work (6.13 Tier 2) |
| `SignalAdapter.receive()` | Concrete | 1 | N/A |
| `output.consume(long, ...)` in `SignalAdapter` | Virtual, shared site | `LogicGate`; plus `ConditionalSignalCounter` when counters are used | No |
| `constraint.test()` on a counter | Interface (`LongPredicate`) | one per counter predicate class | No — counters only |
| `output.consume(long, ...)` in `ConditionalSignalCounter` | Virtual, shared site | `LogicGate` | No — counters only, and only when the counter becomes matched |
| gate function in `LogicGate.consume` | Interface (`LongBiPredicate`), shared site | 4 today, 6 with NOR/NAND | **Yes — 6.20 replaces it with a switch** |
| `output.consume(...)` in `LogicGate.propagate` | Virtual, shared site | `LogicGateOutputSignalProcessor`, `TerminatingSignalProcessor`, `VetoSignalProcessor`, counter | No — only when a gate matches |
| `controller.next()` | Interface | `DefaultController` and subclasses, `CompositeController` | No — per step transition |
| `Step.deactivate()` / `activate()` | Interface | `LogicCircuitStep`; plus the restored step types | No — per step transition |

**Per signal that does not complete a step:** 3 dispatches (`constraint`, `output.consume` in the adapter, the gate function), 2 after 6.20. An input counter adds its predicate test on every signal and its own `output.consume` on the signal that makes it match. **Per step transition:** 3 more (`output.consume`, `controller.next`, the two step calls counted as one site each).

### 5.3 Memory layout verification

**Instructions:** P3, P10

| Structure | Type | Cache-friendly? |
|-----------|------|----------------|
| Gate memory | `long[]` contiguous | Yes |
| Gate matched flags | `long matchedMask` (single register) | Yes — fits in CPU register |
| Counter memory | `long[]` contiguous (or null) | Yes |
| Counter matched flags | `long counterMatchedMask` (single register, or 0L when no counters) | Yes — fits in CPU register |
| Signal adapters | `SignalAdapter[]` contiguous refs | Yes (refs contiguous, objects may scatter) |
| Job handles | `JobHandle[]` contiguous refs (lazy) | Yes |
| CircularArrayList backing | `Object[]` with `& mask` | Yes |

### 5.4 Comparison vs original performance characteristics

**Instructions:** P1, P2, P3, P4

| Metric | Original | Restored Plan | Delta |
|--------|----------|--------------|-------|
| Allocs per signal (no counter) | 0 | 0 | Same |
| Allocs per signal (with counter) | 1 (Consumer lambda) | 0 | **Better** |
| Virtual dispatches per signal (no counter) | 3 | 2 (6.20 removes the gate-function call; table in 5.2) | **Better** |
| Virtual dispatches per signal (with an input counter) | 4 + lambda dispatch | 3, and a fourth on the signal that makes the counter match | **Better** |
| Gate status storage | SignalStatus[] (enum refs, 4+ bytes each) | `long matchedMask` (1 bit each, fits CPU register — Phase 2.3) | **Better** |
| CircularArrayList modulo | `%` operator | `& mask` (power-of-2) | **Better** |
| LogicGateOutputSignalProcessor | Unrolled switch 1-4 | Unrolled switch 1-4 | Same |
| Beta constraint eval | N/A (alpha only) | Cached ContextEntry | N/A (new capability) |
| Sub-sequence data | Shared stream + bookmarking | One shared slot list, node-wide indexes, per-sequence clearing (4.5) | **Better** |
| Event history for aggregation | Always on (the stream) | Opt-in per sequence (3.7) | **Better** when unused, same when used |
| Gate function call | Interface call, shared site | `switch` on a final `op` (6.20) | **Better** |
| Gates per signal for `and(A, B)` | 1 (hand-wired) | 1 (2.4; the PR's DSL builds 3) | Same |
| Beta-constrained step, N waiting tuples | N/A | One constraint evaluation per waiting tuple, as in the PR; a keyed table is future work (6.13 Tier 4) | N/A (new capability) |
| Debug I/O on hot path | System.out.println in multiple places | None | **Better** |
| `populateLogicGates()` | `Arrays.stream().forEach()` | for-loop | **Better** |

**Net result: no row is worse than the original.** The rows are design properties; the benchmark of 5.5 is what confirms them.

### 5.5 Throughput and latency benchmarks

**Instructions:** P1, P2

**What:** Zero-allocation validation (5.1) proves the absence of allocation, but doesn't prove throughput. Add JMH microbenchmarks measuring:

- **Signal throughput:** events/second through the full path (AlphaAdapter.assertObject → sequence completion). Measure on a 3-step AND sequence with 3 filters.
- **Step transition latency:** nanoseconds per step advancement (deactivate old + activate new). Measure on a 5-step sequence.
- **Sub-sequence overhead:** throughput delta with 1-level and 2-level sub-sequences vs flat sequence.
- **Loop overhead:** throughput of a 100-iteration loop vs 100 sequential steps.
- **Counter overhead:** throughput delta with ConditionalSignalCounter in the signal path vs without.

**Baseline:** Measured on the PR codebase before any change, by 0.1, and recorded in `sequencing-review-bench/baseline.txt`. No benchmark may be worse than its baseline by the rule of G10 (lower throughput for the end-to-end benchmarks, higher time per operation for the micro-benchmarks, beyond the two error terms). Regressions block the phase.

**Where:** `sequencing-review-bench/` (0.1). It is a plain JMH source directory with a `run.sh` that compiles against the module output, so it adds no Maven module and nothing to the build.

**This section is the final run.** After the DSL work (Implementation Order), run all benchmarks and append the result table to `baseline.txt` under the heading `final`. The audit of 5.1 to 5.4 is reported in `docs/sequencing-final-audit.md` on the implementation branch: the allocation walk of 5.1, the dispatch count of 5.2, the declared type of each structure of 5.3, and, for the 5.4 rows that have a benchmark (gate function call: `gatePredicate`; gates per signal for `and(A, B)`: `signalThroughput`; beta-constrained step: `stepCorrelation`), the measured figure beside the baseline. This document is not on the implementation branch and is not edited by that work.

---

## Phase 6: Beyond the Original — CPU, Cache, JIT, and Object Layout Improvements

These are improvements over BOTH implementations. New optimisations that push the metal-to-meta philosophy further — not just cache, but JIT compilation behaviour, branch prediction, inlining depth, and constant folding.

### 6.1 Replace DynamicFilter's linked-list adapter iteration with dense-array dispatch

**Comparison:** New improvement — Section 3.1 notes linked-list adapter chain is "Preserved" but should be improved
**Instructions:** P10 (no linked lists). P4 does not apply: the set of adapters has no bound, so it cannot be a bitmask (below)

**Current (both implementations):** DynamicFilter iterates active SignalAdapters via a linked list (`AbstractLinkedListNode<SignalAdapter>`). Each `getNext()` chases a pointer to a potentially distant memory location.

**What a filter's adapters are.** A `DynamicFilter` belongs to the node memory, so each session has its own, and it is shared by every left tuple of that node in the session (`SequenceNodeMemory.getActiveDynamicFilter`; `reset()` drops it). Each left tuple that is waiting in a step registers its own adapter on the step's filters. The number of adapters on a filter is therefore the number of left tuples currently in that step, which has no bound. A `long` bitmask of adapters cannot represent that (DES-12), so the design is a dense array, not a mask.

**Proposed: dense array; positions are fixed while a delivery is in progress, and swap-remove otherwise.**
```java
private SignalAdapter[] adapters = new SignalAdapter[4];
private int size;                 // slots in use; while a delivery is in progress this includes the slots freed during it
private int registered;           // adapters registered: size less the freed slots (the count of 1.6)
private final int[] delivering;           // the node memory's depth count per alpha adapter, and its flag (1.6); null when no node owns the filter
private final boolean[] pendingRemoval;
private int lowestFreed = -1;     // the lowest slot freed during the deliveries in progress, or -1

void addSignalAdapter(SignalAdapter a, long registrationStamp) {   // cold: step activation; the caller takes the stamp from the node (1.6)
    if (size == adapters.length) adapters = Arrays.copyOf(adapters, size << 1);
    a.registered(registrationStamp);
    a.slot = size;
    adapters[size++] = a;                     // always appended: beyond the end of every walk in progress
    registered++;
}

void removeSignalAdapter(SignalAdapter a) {
    a.unregistered();
    registered--;
    int slot = a.slot;
    if (delivering != null && delivering[adapterIndex] > 0) {   // a walk may hold positions: free the slot and move nothing
        adapters[slot] = null;
        if (lowestFreed < 0 || slot < lowestFreed) lowestFreed = slot;
        pendingRemoval[adapterIndex] = true;  // endDelivery calls sweepRetired() when the outermost delivery ends (1.6)
        return;
    }
    SignalAdapter last = adapters[--size];    // no delivery in progress: swap-remove, O(1)
    adapters[size] = null;
    if (last != a) { adapters[slot] = last; last.slot = slot; }
}

// deliveryMark: the mark of the event, passed by AlphaAdapter.assertObject (1.6). The filter has no mark of its own.
public void assertObject(FactHandle factHandle, ValueResolver valueResolver, long deliveryMark) {
    if (!hasDeclarations) {
        if (!constraint.isAllowed(factHandle, valueResolver)) return;
        int end = size;                                      // an adapter added from here on lies beyond it
        for (int i = 0; i < end; i++) {
            SignalAdapter a = adapters[i];
            if (a == null || a.getRegistrationStamp() >= deliveryMark) continue;   // freed during a delivery, or registered since the delivery of the event began: no early exit
            a.receive(valueResolver, factHandle);
        }
    } else {
        int end = size;                                      // the same walk; 6.15 moves this branch into assertObjectBeta
        for (int i = 0; i < end; i++) {
            SignalAdapter a = adapters[i];
            if (a == null || a.getRegistrationStamp() >= deliveryMark) continue;
            if (betaConstraint.isAllowedLeft(betaContextEntry, a.getAnchorTuple(), factHandle, valueResolver)) a.receive(valueResolver, factHandle);
        }
        betaContextEntry.resetTuple();                       // the filter outlives every left tuple (1.2)
    }
}

public void sweepRetired() {                  // cold: called by endDelivery when the outermost delivery ends and an adapter left a filter during it (1.6)
    if (lowestFreed < 0) return;
    int i = lowestFreed;
    lowestFreed = -1;
    while (i < size) {
        if (adapters[i] != null) { i++; continue; }
        SignalAdapter last = adapters[--size];               // fill the freed slot from the end
        adapters[size] = null;
        if (last != null) { adapters[i] = last; last.slot = i; i++; }   // when the last slot was itself freed, the loop tries again
    }
}

public boolean isEmpty() { return registered == 0; }         // as in 1.6; getSignalAdapters() is removed
```

**The rule of 1.6, for an array.** The list of 1.6 unlinks no adapter while a delivery to the filter's alpha adapter is in progress. The array keeps the rule in this form: **while a delivery to the filter's alpha adapter is in progress, no adapter of the filter changes position.**
- *A retired adapter becomes a freed slot.* An adapter removed during such a delivery leaves a null in its slot. Nothing moves, so a walk visits no adapter twice and misses none; it passes over the null. The walk stores nothing in an adapter and keeps nothing but its index, as in 1.6.
- *An adapter registered during the delivery is appended* at `size`, which is at or beyond the `end` a walk read when it began, so that walk does not reach it. An adapter registered again does not return to its old slot: it is appended like any other. The stamp check is for an adapter that the same event registered before this walk began: on an earlier filter, through another object type, or in an outer or inner delivery. It is made for every adapter (`continue`, no early exit), as in 1.6.
- *The depth count is the node memory's.* The filter reads `delivering[adapterIndex]`, the count that `beginDelivery` and `endDelivery` keep per alpha adapter (1.6), and has no count of its own: a walk pays nothing for it. The freed slots are closed, from `lowestFreed` up and by moving adapters down from the end, by `sweepRetired()`, which `endDelivery` calls for the filters of that alpha adapter when the count returns to zero and `pendingRemoval` is set. An outer walk's positions therefore outlive every inner delivery.
- *Outside a delivery to that alpha adapter* (a left tuple deleted or updated, a timeout action that is not inside a delivery, a `Sequencer.stop`, a delivery of another object type) removal is the swap-remove, and leaves no freed slot.

**Why this is correct.** A delivery can remove the delivering adapter (the step advances), remove other adapters, add new ones, and contain another delivery or a timeout action that does the same (1.6).
- An adapter registered since the delivery of the event began carries a stamp that is not below the event's mark and is passed over, on this filter and on every other filter the event is still to be delivered to, of this object type or another (1.6).
- An adapter removed during the walk is a null in a slot the walk has visited or has still to visit; either way it receives nothing more.
- An inner walk of the same filter reads its own `end`, which is not below the outer one, and has its own mark, which is above the outer one. It reaches adapters the outer walk has still to visit; an adapter it advances leaves a null, and the outer event does not reach that tuple on this filter, because the inner event went first (1.6, item 4).

With this, no left tuple advances twice on one event, no adapter receives one event twice, and no removed adapter receives it at all. The cost per adapter is one null check and one compare, with no store; per walk, a small fixed cost ("Measured", below); and, after a delivery in which an adapter left the filter, one pass from the lowest freed slot to the end, which makes no call.

**The adapter caches its anchor tuple.** The beta walk reads the left tuple of every waiting adapter. `SignalAdapter` reads it once, in its constructor, into a final field, and `getAnchorTuple()` returns the field:
```java
private final BaseTuple anchorTuple;      // = memory.getSequencerMemory().getLeftTuple()
```
The tuple cannot change while the adapter exists: `SequenceMemory.sequencerMemory` and `SequencerMemoryImpl.lt` are both final. Without the field each adapter costs three dependent loads (sequence memory, sequencer memory, left tuple) on every event, to reach a value that never changes. The field is one reference per adapter, keeps nothing reachable that the adapter did not already reach through its memory, and adds nothing to activation or deactivation.

**`isEmpty` during a delivery.** While a delivery is in progress `size` counts freed slots, so it does not say whether an adapter is registered. The filter keeps the `int registered` of 1.6, incremented in `addSignalAdapter` and decremented in `removeSignalAdapter`, and `isEmpty()` reads it. The active-filter bit (6.13 Tier 1, 6.21) is set and cleared on that count, not on `size`.

**The one permitted allocation.** The array grows by doubling, and only when a step holds more left tuples than it ever has. That is on step activation, not on the signal path. The zero-allocation test warms to the peak tuple count first.

**Scope.** This section changes adapters only: the linked-list base class is removed from `SignalAdapter`, which gets `int slot` and `final BaseTuple anchorTuple` and keeps `registered(stamp)`, `unregistered()`, `isRegistered()`, `getRegistrationStamp()` and `UNREGISTERED` as they are. The retired chain of 1.6 is removed with the list: `DynamicFilter.retired` (the head of the chain) and the test whether an adapter is linked in `addSignalAdapter`, and, on `SignalAdapter`, `retired`, `nextRetired`, `isRetired()`, `retire(SignalAdapter)` and `clearRetired()`. In `DynamicFilter`, `registered`, `isEmpty()`, the two shared arrays, both constructors and `sweepRetired()` stay, the last with the body above. The node memory's count, epoch and mark, `SequencerMemory.getRegistrationStamp()` and the mark and stamp arguments of `assertObject` and `addSignalAdapter` (1.6) do not change. `DynamicFilter` lost its own linked-list base class in 1.6 (6.13 Tier 1), which is applied before this section.

**Why this is better:**
- **Fewer dependent loads.** The walk takes the next adapter from a contiguous block of references, not from the adapter before it, and reads the tuple from the adapter. It still loads each adapter, for its stamp and its tuple.
- **No linked-list node overhead.** Each `AbstractLinkedListNode` adds `prev`/`next` fields to every SignalAdapter.
- **Add and remove are O(1)** with two or three stores.
- **No bound.** Any number of left tuples can wait in one step.

**Measured** (JDK 21.0.12, Apple M2; journal 6.1 and commit `c25d7fc4612`):

| Benchmark | PR baseline | List, before 6.1 | Array | Array and cached tuple |
|---|---|---|---|---|
| `stepCorrelation` 10,000 (ops/s, higher is better) | 11,113 ± 310 | 10,613 / 10,687 | 8,094 / 8,108 | 11,223 |
| `betaFilterLinear` 10,000 (ns) | 69,449 ± 3,707 | 67,782 / 68,425 | 33,787 / 34,274 | 24,076 |
| `betaFilterLinear` 100 (ns) | 245.6 ± 6.2 | 238.9 / 235.9 | 227.7 / 227.0 | 181.4 |
| `betaFilterLinear` 1 (ns) | 8.52 ± 0.34 | 8.72 / 8.71 | 9.91 / 9.87 | 9.89 ± 0.10 |

The array without the cached tuple is slower than the list in a session, although the micro-benchmark halves: the loads from each adapter to its tuple dominate there. The two are equal under Epsilon GC, which moves no object; that the default collector had placed the list's objects in walk order is inferred from this, not observed.

**The cost at one waiting tuple is accepted.** The array adds about 1.2 ns to a walk and saves about 0.6 ns for each waiting tuple, so by these figures it breaks even at about three. A special case for one tuple would put a branch on every walk to save about 1 ns. The row `betaFilterLinear` 1 therefore has a recorded exception, with its limit, in Breakdown 6a.G. About half of the fixed cost is C2's safepoint handling of the counted loop, which a list walk does not have: 9.20 ns with `-XX:-UseCountedLoopSafepoints` and 9.48 with `-XX:LoopStripMiningIter=0`, against 9.87 (one fork each; journal, 6a.G). The other half is not explained (`SEQUENCING-RETURN-TO.md`).

**Rejected: parallel `stamps` and `anchors` arrays in the filter** (prototype S, journal 6.1). They spare the walk the load of each adapter, which pays only when the adapters do not fit in cache. Against the cached tuple, S is faster at 10,000 tuples (18,709 to 18,798 ns) and slower at 100 (200.3 to 201.9 ns) and at 1 (10.44 to 10.52 ns), and it made `stepTransitionPr` 31% slower than the list, measured before 6.21. At the counts where it wins, the linear walk is itself the cost (6.13 Tier 4).

**Tests:** 100 left tuples in one step all receive an event; a hand-wired circuit where two gates of one step share a filter advances one step per event, not two; an adapter added by a restart to the same step does not receive the event that restarted it; no early exit: one step with two single-input gates on the same filter, each with `VetoSignalProcessor` as its output, and two left tuples, so the filter holds four adapters; one event restarts each tuple exactly once (`getStepEpoch()` of each sequence memory advances by one). The re-registered adapters of the tuple that was restarted first lie beyond the end of the walk, and the adapters of the other tuple are still in their slots. The four `bug10_*` tests, the six `bug11_*` tests and the two `bug12_*` tests keep passing (1.6). Three more for the fixed positions, in `SequencingReviewReproducerTest`, each reading the filter through two public accessors that replace `getSignalAdapters()`, `slotsInUse()` (`size`) and `adapterAt(int slot)`: `bug11_slotFreedDuringADeliveryIsClosedWhenTheDeliveryEnds` (three left tuples on one filter; the event advances the second; after the delivery the filter holds two adapters in slots 0 and 1, each adapter's `slot` is its index, and a second event reaches both); `bug11_slotsFreedByANestedDeliveryStayFreedUntilTheOuterDeliveryEnds` (the scenario of `bug11_adapterRemovedByANestedDeliveryDoesNotReceiveTheOuterEvent`, with an assertion made from inside the outer delivery, after the inner one has returned, that `size` is still three and every slot is null, and after the outer delivery that `size` is zero); `bug11_adapterRemovedOutsideADeliveryLeavesNoFreedSlot` (delete the driving fact of the first of three left tuples and fire; `size` is two and no slot is null).

### 6.2 Hot-field ordering on LogicGate

**Instructions:** P6, P15

Java lays out object fields by type (longs first, then ints, then references, then booleans). Within the same type, the JVM picks an order. We can't control exact layout, but we can influence it by keeping hot fields in the same type group.

**What is read, and how often** (measured in 6.2: a copy of `LogicGate` that counted every field read, over the 12 `EndToEndBenchmarks` rows and three DSL topologies; journal 6.2). An earlier version of this section listed hot and cold fields from a reading of the code, and was wrong on four of them.
- Every signal: `gateIndex`, `op`, `allMatched`; and `statusCanRevert` when the gate does not match.
- Every match: `statusCanRevert`, `propagationTimer`, `output`, `inputGates`, `inputCounters` (`onMatched`, `propagate`, `resetPrior`).
- Every step transition: `filterIndexes`, `signalAdapterIndexes`, `matchedBit` (in `activate` and `deactivate`; on the match path only for a gate that is timed or can revert).
- Never at run time: `reversionOutput` (a reversion only), `predicate` (`CUSTOM` gates only), `vetoInput` (read when adapters are built).

**What declaration order can do.** HotSpot lays fields out by size (longs, then ints, then references, then booleans), in declaration order within a size. A `LogicGate` is about 72 bytes with compressed oops, more than one 64-byte line, and objects are aligned to 8 bytes, not to a line, so which fields share a line with the header depends on where the object lies, not on the order alone. The per-signal fields are 17 bytes. Declaring them first within their size can only raise the chance that they share a line; the gain, if any, is below what the benchmarks resolve. The order 6.2 committed stands. Whether another order is faster is settled only by a benchmark (`SEQUENCING-RETURN-TO.md` item 10), with the offsets checked by JOL or `-XX:+PrintFieldLayout` before each variant is run.

### 6.3 Make SignalAdapter.receive() and DynamicFilter fields final

**Instructions:** P6

The JIT inlines `final` methods aggressively and hoists `final` field reads out of loops. All fields on SignalAdapter that are set at construction should be `final`:

```java
public class SignalAdapter {
    private final SignalProcessor output;    // final
    private final long signalBitMask;        // final (6.5); since 6.21 there is no signalBitIndex field: the constructor parameter computes the mask
    private final int filterIndex;           // final
    private final SequenceMemory memory;     // final
    private final boolean records;           // final (3.7)
    private final DynamicFilter filter;      // final (6.21)
    private final BaseTuple anchorTuple;     // final (6.1)
    int slot;                                // position in the filter's adapter array (6.1) — changes when a slot is filled from the end
    private long registrationStamp;          // the node's count when the adapter was registered on its filter (1.6)
    private boolean active;                  // registered on its filter (6.21; until then the stamp says so, 1.6)
}
```

`slot`, `registrationStamp` and `active` (6.21) are not final; everything else is set at construction. The full list of fields that must be final, and the short list that cannot be, is in 6.11.

### 6.4 Struct-of-arrays for SequenceMemory register files

**Instructions:** P3, P10 (analysis only)

**Post-Phase 2.3 layout:** After Phase 2.3 packs gate/counter matched state into bitmasks, SequenceMemory's register files are:
```java
long[] gateMemory;        // gate bitmask state — one long per gate
long matchedMask;         // gate matched flags — one bit per gate (was boolean[])
long[] counterMemories;   // counter values (when present)
long counterMatchedMask;  // counter matched flags — one bit per counter (when present)
```

The `matchedMask` and `counterMatchedMask` are single longs that fit in CPU registers. The only remaining array accesses are `gateMemory[gateIndex]` and `counterMemories[counterIndex]`. These are accessed one element at a time (one gate per signal, not striding), so the struct-of-arrays vs array-of-structs tradeoff doesn't apply.

If we packed `{long gateMemory, long matchedMask}` into a struct, we'd read both from the same cache line — but `matchedMask` is already a register-width value that the JIT keeps in a register. And Java doesn't have value types that inline into arrays (until Valhalla). A `GateState[]` would be an array of heap pointers — worse than primitive arrays + register longs.

**Verdict:** Keep the current layout. `long[]` for per-gate state, `long` scalars for matched masks. This is optimal for Java's memory model.

### 6.5 Pre-compute signalBitMask to avoid shift on every signal

**Instructions:** P1, P2, P4, P6

**⚠ Signature change — this section modifies the `SignalProcessor` abstract method and every implementation that exists when it is applied. It is scheduled in Phase 6a, after Phase 1 and before Phase 2 (Implementation Order). Phase 1 code (1.1) is written against `int signalBitIndex` and is converted here. Phase 2 and later are written against `long signalBitMask` from the start.**

**Current:** Every `consume()` computes `1L << (signalBitIndex - 1)` — a subtract + variable shift.

**Proposed:** Pre-compute the bitmask at construction time in `SignalAdapter`:

```java
public class SignalAdapter {
    private final int signalBitIndex;    // kept for identity, diagnostics, and clearInputBit
    private final long signalBitMask;    // = 1L << (signalBitIndex - 1), used on the hot path
}
```

`signalBitMask` is assigned in the constructor, after `signalBitIndex`. A field initializer would run before the constructor body and compute the mask from an index of zero.

A caller that passes an `int` literal to `consume` still compiles after the change, by widening, and then passes a mask where it meant an index. `VetoSignalProcessorTest` passes `1`, which is the same value either way.

Then change the `SignalProcessor` abstract method signature:

```java
// Before (the PR and Phase 1):
public abstract void consume(int signalBitIndex, SequenceMemory memory, ValueResolver vr);

// After (this section, and everything from Phase 2 on):
public abstract void consume(long signalBitMask, SequenceMemory memory, ValueResolver vr);
```

In `SignalAdapter.receive()`, pass the pre-computed mask:
```java
output.consume(signalBitMask, memory, vr);  // was: output.consume(signalBitIndex, memory, vr)
```

In `LogicGate.consume()`:
```java
// Before: long currentMatched = gateMemory[gateIndex] | (1L << (signalBitIndex - 1));
// After:  long currentMatched = gateMemory[gateIndex] | signalBitMask;
```

**Affected classes (all must be updated when this section is applied; `ConditionalSignalCounter` does not exist yet and is written against the mask in 2.1):**

| Class | Change |
|-------|--------|
| `SignalProcessor` (base) | Abstract method signature: `int` → `long` |
| `LogicGate` | `consume()`: use mask directly instead of computing shift |
| `LogicGateOutputSignalProcessor` | `consume()`: parameter type change in unrolled switch — each `gate.consume(indexN, ...)` becomes `gate.consume(maskN, ...)` where `maskN` is pre-computed from `SignalIndex` |
| `TerminatingSignalProcessor` | `consume()`: parameter type change (parameter unused — just signature alignment) |
| `VetoSignalProcessor` | `consume()`: parameter type change (parameter unused — just signature alignment) |
| `LogicGateOutputSignalProcessor` fields | Add `final long mask1`-`mask4` (`1L << (indexN - 1)`) for `consume`. `index1`-`index4` stay `int` for `clearParentBit`. The loop for five or more targets passes `1L << (signalIndexes[i].getBitIndex() - 1)`. `SignalIndex` does not change |
| Benchmark sources (`sequencing-review-bench/src/seqbench/`) | The `SignalProcessor` subclasses in `Support.java` and the `consume` callers take the new signature |

**Note on `clearInputBit()`:** The `clearInputBit()` method and `clearParentBit()` on `LogicGateOutputSignalProcessor` still need the bit INDEX (not mask) to clear a specific bit via `~(1L << (bitIndex - 1))`. Keep the bit index in `SignalIndex` for these paths. The mask is for the forward (set-bit) hot path only. (`SignalAdapter` kept a `signalBitIndex` field until 6.21 removed it: nothing read it after 6.5.)

**Expected dispatch count (G3):** unchanged; this is a parameter type change.

**Impact:** Eliminates one subtract + variable shift per signal. The variable shift (`<<` with a non-constant operand) is 1-3 cycles on x86 (uses the barrel shifter). The OR with a pre-computed constant is free — it merges with the load. This is micro-optimisation, but it's on the hottest path in the system and costs nothing in memory (the `long signalBitMask` adds 8 bytes per adapter alongside the existing `int signalBitIndex`).

### 6.6 Eliminate per-signal SequenceMemory.getLogicGateMemory() calls

**Instructions:** P8, P9

**Current pattern in `LogicGate.consume()`:**
```java
long currentMatched = memory.getLogicGateMemory()[gateIndex] | (1L << (signalBitIndex - 1));
memory.getLogicGateMemory()[gateIndex] = currentMatched;
```
The getter is called twice.

**Change:** Read `memory.getLogicGateMemory()` once into a local `long[]` in `consume()` and in `clearInputBit()`. Keep the fields private.

**What is not done, and why.** Making `gateMemory` package-private and reading it directly from `LogicGate` cannot compile: `SequenceMemory` is nested in `org.drools.base.reteoo.sequencing.Sequence` and `LogicGate` is in `...sequencing.signalprocessors`. It would also gain nothing. `-XX:+PrintInlining` on the `gatePredicate` benchmark reports `Sequence$SequenceMemory::getLogicGateMemory (5 bytes) accessor` and `isLogicGateMatched (7 bytes) inline (hot)` inside `LogicGate::consume`: a one-line getter on a concrete class is inlined and leaves nothing behind (DES-10). Wherever later sections of this plan show `memory.gateMatched[...]` or `memory.matchedMask` read directly, use the accessor.

**Check:** One `getLogicGateMemory()` call per method.

### 6.7 Avoid activeFilters array re-read in SequenceNode.AlphaAdapter

**Instructions:** P10, P15

**Current (PR):**
```java
public void assertObject(InternalFactHandle handle, PropagationContext ctx, ReteEvaluator re) {
    // For each memory that has this adapter active...
    // iterates nodeMemory's left tuple memory, then for each tuple's sequence memory,
    // calls filter.assertObject
}
```

If the AlphaAdapter serves multiple SequenceMemory instances (multiple left tuples), it iterates the left tuple memory. Each iteration accesses the DynamicFilter chain. The `activeFilters` array on SequenceNodeMemory is read per tuple.

**Recommendation:** Cache the `activeFilters` reference in a local variable before the tuple loop:
```java
DynamicFilter[] filters = nodeMemory.getActiveFilters(adapterIndex);
// ... iterate tuples, using `filters` reference
```

This avoids re-reading the array reference from the memory object on each iteration. Minor, but on the right path.

**Superseded:** 6.13 Tier 1 replaces `activeFilters` with a mask and rewrites this loop, and it is scheduled in Phase 1 (1.6). There is no separate work for this section; it is kept as the record of the observation.

### 6.8 JIT-friendly branching — common case first, early return

**Instructions:** P7, P8, P14 (reversion and timers kept)

**Current (PR) `LogicGate.consume()`,** in outline: set the bit; evaluate the gate function; if it is true and the gate was not matched, mark it and propagate (through the timer if there is one); otherwise, if it is false and the gate is revertable and was matched, run the reversion. The full code is quoted in Comparison 3.4 item 8.

**Premise.** After 2.4, a multi-input gate usually does not match on a given signal. (Before 2.4 the premise is false, because the DSL's single-input leaf gates match on every signal.) The no-match outcome should therefore be the early return.

**Proposed — the same behaviour, reordered, with the cold paths in their own methods:**
```java
public void consume(long signalBitMask, SequenceMemory memory, ValueResolver vr) {
    long[] mem = memory.getLogicGateMemory();
    long current = mem[gateIndex] | signalBitMask;
    mem[gateIndex] = current;

    if (!matches(current)) {                          // 6.20; predicate.test(current, allMatched) before it
        if (statusCanRevert) revert(memory, vr);      // cold, separate method
        return;
    }
    onMatched(memory, vr);                            // 2.2 as changed below: returns when already matched, sets the flag only where it is read
}

private void revert(SequenceMemory memory, ValueResolver vr) {
    if (!memory.isLogicGateMatched(this)) return;
    memory.setLogicGateMatched(this, false);
    if (reversionOutput != null) reversionOutput.consume(memory, vr);
    else output.clearParentBit(memory, vr);           // 4.7
}
```

**Order of operations in `consume`,** which the restructuring must keep: (1) read the gate memory array once (6.6); (2) OR the signal bit into the gate's word and store it; (3) evaluate the gate function on the new word (6.20); (4) when it is false: for a revertable gate call `revert`, then return; (5) when it is true, call `onMatched`, which returns at once when the gate is already matched (below). `consume` contains no other statement: no timer test, no `propagate` call, no `resetPrior` call, no `reversionOutput` or `clearParentBit` call.

**Invariants** (an earlier version of this section returned on no-match and called `output.consume` directly on match, which dropped the first three; DES-13):
1. *Reversion.* A revertable gate that was matched and whose function becomes false on a signal clears its matched flag and then fires `reversionOutput` when it has one, otherwise `output.clearParentBit`. A gate that is not revertable, or was not matched, does neither.
2. *The timer.* A new match goes through `onMatched`, which consults `propagationTimer`. `consume` never propagates directly.
3. *`resetPrior`.* `onMatched` reaches `propagate`, which resets the input gates and counters before forwarding.
4. *A matched gate matches once.* A signal that leaves a matched gate's function true changes nothing but the stored bit: `onMatched` returns before it reaches the timer, so a held match (2.2) is not rescheduled.
5. *`clearInputBit` is not changed by this section.* It keeps its own two branches. When a child's reversion clears a bit and the gate thereby stops matching, it clears its flag and calls `output.clearParentBit` only; it does not fire `reversionOutput`, in the PR and here. `revert()` is therefore called from `consume` alone and is not shared with `clearInputBit`: sharing it would make a gate with a `reversionOutput` (the DSL's `oneOf`, whose reversion output is the veto) restart the sequence when one of its children reverts, which the PR does not do.

**The matched bit only where it is read** (added after the Phase 2 gate, from the 2.G proposal "V5"). Every reader of a gate's matched bit is the gate itself: `consume` through `onMatched`, `clearInputBit`, `activate` and `LogicGateTimerAction.execute`. For a gate with no timer that cannot revert, `onMatched` sets the bit and `resetPrior` clears it before `output.consume` runs, so nothing can read it, and setting and clearing it is wasted work on every match. Such a gate does not touch the mask. `onMatched` (2.2) becomes:
```java
void onMatched(SequenceMemory memory, ValueResolver vr) {       // visibility as built
    if (propagationTimer == null && !statusCanRevert) {         // nothing reads the bit: never set it
        propagate(memory, vr);
        return;
    }
    if (memory.isLogicGateMatched(this)) return;                // invariant 4
    memory.setLogicGateMatched(this, true);
    if (propagationTimer == null) {
        propagate(memory, vr);
        return;
    }
    propagationTimer.matched(this, memory, vr);                 // then as 2.2
    if (!propagationTimer.holdsMatch() || !memory.hasJobHandle(gateIndex)) propagate(memory, vr);
}
```
and in `resetPrior` (2.3), `if (!statusCanRevert) memory.resetLogicGateMemory(this);` becomes: for a gate with no timer, `memory.getLogicGateMemory()[gateIndex] = 0` (its bit was never set); otherwise `resetLogicGateMemory` as before. `clearInputBit`, `activate`, `deactivate` and the timer action do not change. Plan 2.2 invariant 1 (the flag is set in one place, `onMatched`) holds. Measured at 2.G on a version with the shortcut in `consume` (journal 2.G, table 3): `outputDispatch` pr-single 10.2 to 8.65 ns, `leafGates` leaf-per-pattern 12.7 to 11.9, `gatePredicate` real-4ops 3.3 to 2.57, `betaFilterIndexed` 100 10.5 to 9.8. Placing it in `onMatched` keeps `consume` as this section has it; whether that keeps the gain is measured.

**Why an empty loop cost 0.3 ns** (required, whatever G10 shows). The guard of 2.1 removed the cost of `resetPrior`'s counter loop for gates without counters, but did not explain it. If the cause is the fixed cost of entering a counted loop (the safepoint handling that is half of `betaFilterLinear` 1's cost, 6.1), other loops on the hot path that are usually empty pay it too. The first candidate is `resetPrior`'s `for (LogicGate gate : inputGates)`: since 2.4 most gates take patterns directly and have no child gates. Measure: (1) at `863acd71fea` (no guard), `outputDispatch` pr-single and `leafGates` leaf-per-pattern with `-XX:-UseCountedLoopSafepoints`, then with `-XX:LoopStripMiningIter=0`, beside the same at the guard: does the gap close? (2) A guard of the same kind before the `inputGates` loop, with `leafGates` (both rows), `outputDispatch` and `stepTransition`. Keep it when a row improves by more than its error; otherwise remove it and report the figures. If (1) confirms the loop-entry cost, the learned notes get the rule: a loop on the hot path that is usually empty gets a guard.

**Check:** One test per invariant. 1: `PatternDSLSequenceOneOfStepTest` (veto on over-match) and `PatternDSLSequenceNoneOrAllStepTest` (parent bit cleared). 2: `PhreakSequencerTimeoutTest` and the delay-timer tests of 2.2. 3: the `and(oneOf(A, B), C)` test of 2.3. 4: a two-input OR gate holding a match under a `DelayFromMatchTimer` receives an event on its other input: one job is scheduled, with its original due time. 5: a gate with a `reversionOutput` that loses its match through `clearInputBit` does not fire it. `VetoSignalProcessorTest` and `PhreakSequencerAbsentOneOfNoneOrAllStepTest` pass. `javap -c` size of `consume` is at most 325 bytes.

**Why:** HotSpot's C2 compiler profiles branch taken/not-taken ratios and lays out the common outcome as fall-through. Moving reversion out of line keeps `consume` small enough to inline into `SignalAdapter.receive`.

### 6.9 Monomorphic call site preservation — document and enforce

**Instructions:** P2

The JIT aggressively inlines monomorphic call sites (where only one type is ever seen). Bimorphic sites (2 types) get a type-check + inline for the common type. Megamorphic sites (3+ types) fall back to vtable dispatch — no inlining.

**How HotSpot profiles a call site.** The type profile belongs to the call instruction — a bytecode position in a method — not to the object that owns the field being called through. Every `LogicGate` executes the same `output.consume(...)` instruction and the same gate-function call, so each of those sites sees the receiver classes of *all* gates in the rule base. "Each gate instance always uses the same predicate" does not make the site monomorphic. `TypeProfileWidth` is 2: a site that has seen three or more receiver classes is compiled as a virtual or interface call and is not inlined.

**Call site analysis on the signal hot path:** the table is in 5.2. The sites shared by all instances are:

| Call site | Receiver classes | JIT behaviour | Action |
|-----------|-----------|---------------|--------|
| `constraint.isAllowed()` in `DynamicFilter` | one per constraint class in the rule base | usually megamorphic | accept: the constraint varies. An index that would reduce how often it runs is future work (6.13 Tier 2) |
| `output.consume(long, ...)` in `SignalAdapter` | `LogicGate`, plus `ConditionalSignalCounter` when used | monomorphic or bimorphic — inlined | none |
| gate function in `LogicGate.consume` | `Gates::and`, `::or`, `::xor`, `::xnor` are four classes; six with NOR and NAND | megamorphic as soon as three are in use — **not inlined** | **6.20 replaces it with a switch** |
| `output.consume(...)` in `LogicGate.propagate` | `LogicGateOutputSignalProcessor`, `TerminatingSignalProcessor`, `VetoSignalProcessor`, counter | megamorphic | accept: it runs only when a gate matches |
| `controller.next()` in `Sequence` | `DefaultController` and subclasses, `CompositeController` | varies | accept: per step transition |

Measured for the gate function (`gatePredicate` benchmark, ns per gate evaluation): 2.24 with one predicate class, 2.83 with two, 4.52 with four; `-XX:+PrintInlining` with four reports `LogicCircuit$LongBiPredicate::test (0 bytes) failed to inline: virtual call` (PERF-1).

**The singleton check is `TerminatingSignalProcessor.get()`,** not a field: the singleton fields are private. A fast path of the form `if (output == TerminatingSignalProcessor.get()) ... else ...` would give `propagate` two separately profiled call sites. It is not applied: the site runs once per gate match, not per signal.

**Where this is recorded:** `docs/sequencing-call-sites.md` holds the table, with a one-line pointer in `LogicGate`. Adding a `SignalProcessor` subtype, a constraint class or a gate function is a change to that table.

### 6.10 Inlining depth budget — stay within JIT limits

**Controllers (added after the review of 3.4).** `Sequence.next` calls `controller.next` on the interface `SequenceController`. Until 3.4 `DefaultController` was its only direct implementor, so the call could be bound to the final `DefaultController.next` whatever the mix of controllers. `CompositeController` is a second direct implementor: in a rule base that uses three or more controller classes the site is megamorphic, and `DefaultController.next` is no longer inlined at it for any sequence. The alternative is `CompositeController extends DefaultController`, inheriting the final `next` and overriding `start`, `restart` and `end`, which keeps one direct implementor and one call level fewer. 6.10 records the site's receivers; the change is made if a benchmark with mixed controllers shows the cost (`SEQUENCING-RETURN-TO.md` item 9).

**Instructions:** P9, P11

HotSpot's `MaxInlineLevel` is 15 on JDK 14 and later (it was 9 before). Confirmed on the review machine with `java -XX:+PrintFlagsFinal -version` (Corretto 22.0.2): `MaxInlineLevel = 15`, `FreqInlineSize = 325`, `MaxInlineSize = 35`, `TypeProfileWidth = 2`. The signal path call depth:

```
1. AlphaAdapter.assertObject
2.   DynamicFilter.assertObject
3.     SignalAdapter.receive
4.       [ConditionalSignalCounter.consume]  — optional, adds 1 level
5.       LogicGate.consume
6.         LogicGate.onMatched → propagate
7.           output.consume (TerminatingSignalProcessor)
8.             Sequence.next
9.               controller.next (DefaultController.next)
10.                step.deactivate / step.activate
```

**The path is 9-10 levels, inside the limit of 15.** Depth is not what stops inlining here. Two other limits bind first:
- a megamorphic call site is not inlined at any depth (6.9, 6.20);
- a hot callee larger than `FreqInlineSize` (325 bytecodes) is not inlined, which is why 6.8 and 6.15 move cold code out of the hot methods.

**Actions:**
- Do not add a method whose only job is to forward (1.4 found none).
- `CompositeController.next` is one direct call to a final method (3.4); it adds a level only for sequences that use a composite.
- Record the depth from `-XX:+PrintInlining` output for the signal-throughput benchmark, not from a hand count, in `docs/sequencing-call-sites.md`. The command is `bash sequencing-review-bench/run.sh signalThroughput -f 1 -jvmArgsAppend "-XX:+UnlockDiagnosticVMOptions -XX:+PrintInlining"`, with its output redirected to a file.
- The one-line pointer in `LogicGate`, above the class declaration, is `// Call sites and inlining record: docs/sequencing-call-sites.md`.

### 6.11 final fields everywhere — enable constant folding and hoisting

**Instructions:** P6

Every field set once at construction time must be `final`. This is not just defensive programming — it has three concrete JIT effects:

1. **Constant folding:** The JIT treats `final` fields on objects reached through a chain of `final` references as constants. `gate.allMatched` where `gate` is a `final` field → the JIT can embed the constant value directly in generated machine code, eliminating the memory read entirely.

2. **Loop-invariant code motion:** The JIT can prove that a `final` field doesn't change between loop iterations, so it hoists the read above the loop. For the gate activation loop in LogicCircuitStep, `gates[i].gateIndex` read once and hoisted → one memory access instead of N.

3. **Memory barrier elimination:** On weakly-ordered architectures (ARM, RISC-V), `final` fields in constructors get a `StoreStore` barrier guarantee (JLS §17.5). The JIT can eliminate subsequent barriers for reads of these fields.

**Two steps.** A field that a setter assigns cannot be final while the setter exists, and the hand-wired tests construct every gate and sequence through those setters until they are migrated to the builders. So the fields become final in two steps: this section makes final every field that no setter assigns, and 7.9 makes the rest final when it removes the setters. G11 step 2 checks against the three tables below.

**Final from this section (6.11):**

| Class | Fields |
|-------|--------|
| LogicGate | `gateIndex`, `allMatched`, `op`, `predicate`, `filterIndexes`, `signalAdapterIndexes`, `statusCanRevert` |
| SignalAdapter | `output`, `signalBitMask`, `filterIndex`, `memory`, `records`, `filter` (6.21), `anchorTuple` (6.1) |
| SequencerMemoryImpl | `sequencer`, `nodeMemory` (made final by 6.11; each is assigned once in the constructor) |
| SequenceNode.SequenceNodeMemory | `leftTupleMemory`, `stagedChildTuples`, `filters`, `node` (made final by 6.11, as above) |
| ConditionalSignalCounter | `counterIndex`, `matchedBit`, `constraint` |
| TerminatingSignalProcessor | (singleton) |
| VetoSignalProcessor | (singleton) |
| LogicGateOutputSignalProcessor | `gate1`-`gate4`, `index1`-`index4`, `mask1`-`mask4` (6.5), `signalIndexes`, `count` |
| DynamicFilter | `constraint`, `adapterIndex`, `hasDeclarations`, `betaConstraint`, `betaContextEntry` (1.2), `activeBit` (1.6), `activeMask` (6.21) |
| Sequence | `sequenceIndex`, `steps`, `onStart`, `onEnd`, `recordsEvents`, `outputSlot` |
| LogicCircuit | `gates` |
| Step subtypes | `failureHandler` (AbstractStep, 3.8), `childSequence` (SequenceStep), `action` (ActionStep), `circuit` (LogicCircuitStep) |
| Step.StepFactory | `type`, `circuit`, `sequence`, `action`, `failureHandler` (3.8) |

What this section changes in the code is small, because most of these fields were declared final by the section that added them. Not yet final when this section is applied, and made final by it: `LogicGate.allMatched`, `signalAdapterIndexes` and `statusCanRevert`; `SignalAdapter.output`, `filterIndex` and `memory`; `DynamicFilter.constraint` and `adapterIndex`; `Sequence.steps`; the six fields of `SequencerMemoryImpl` and `SequenceNodeMemory` above. `statusCanRevert` is assigned after a `this(...)` call before this section. A constructor that starts with `this(...)` cannot assign a final field, so the private constructor of 6.20 takes `boolean statusCanRevert` and is the only constructor that assigns it; the public constructors without the argument pass `false` (Drools' own pattern, as in `Pattern` and `Declaration`). The visibility of `allMatched` does not change. No constructor signature changes and no method is added.

**Final from 7.9 (each has a setter until then):**

| Class | Fields | Setter removed by 7.9 |
|---|---|---|
| LogicGate | `output`, `reversionOutput`, `propagationTimer`, `inputCounters` | `setOutput`, `setReversionOutput`, `setPropagationTimer`, `setInputCounters` |
| Sequence | `controller`, `filters` | `setController`, `setFilters` |
| Sequence | `label`, `stepLabels`, `completesWithoutEvent` | none: added final by 7.3, 7.6 and 7.10 |
| LogicCircuit | `completesAtActivation` | none: added final by 7.10 |

**Fields that cannot be final, and why (the complete list):**

| Class | Field | Reason |
|---|---|---|
| LogicGate | `inputGates` | A child's `output` refers to its parent and the parent's `inputGates` refers to its children — a cycle, so one side is assigned after construction. Assigned by `setInputGates` until 7.2 adds the package-private `wireInputs(LogicGate[])`, which assigns it once; 7.9 removes `setInputGates` |
| LogicGate | `matchedBit` | The gate's position in its circuit, known only when the circuit is built. Assigned once by `LogicCircuit`'s constructor through the package-private `assignMatchedBit(long)` (2.3) |
| LogicGate | `vetoInput` | Whether the gate feeds only veto trees, known only when the circuit is built. Assigned once by `LogicCircuit`'s constructor through the package-private `assignVetoInput(boolean)` (3.7) |
| ConditionalSignalCounter | `output` | An input counter's `output` is its gate and the gate's `inputCounters` holds the counter — a cycle. Assigned once by `setOutput` (2.1), which 7.9 makes package-private |
| SignalAdapter | `slot`, `registrationStamp` | Runtime position (6.1) and the stamp of the current registration, or `UNREGISTERED` (1.6). The adapter has no other delivery state |
| SignalAdapter | `active` | Whether the adapter is registered on its filter (6.21); until then `isRegistered()` reads the stamp |
| DynamicFilter | `adapters`, `size`, `registered`, `lowestFreed` | Runtime state (6.1): the array, its slots in use, the adapters registered and the lowest slot freed during the deliveries in progress. The references to the node memory's `delivering` and `pendingRemoval` arrays are final (1.6). The filter has no mark and no depth count of its own |
| SequenceMemory | `step`, `stepEpoch`, `runEpoch`, `data`, `jobHandle`, `jobHandles`, and the per-run state that Phases 2 and 3 add (`matchedMask`, `counterMatchedMask`, `count`, `history`, `historySize`), and `context`, which is set once and kept (4.6) | Per-run state of one sequence for one left tuple |
| SequencerMemoryImpl | `childSequenceMemory` until 3.1 removes it; `depth` from 3.1 (the `stack` array reference itself is final) | Per-run state of one left tuple |
| SequenceNodeMemory | `memory` (the segment memory, set after construction), `nodePosMaskBit`, `generation`, `deliveryCount`, `deliveryEpoch`, `deliveryMark`, `lastEpoch`, `lastMark` | Set by the network after construction; `generation` changes on `reset()`; the count rises with each event and each registration, and the other four are set by `beginDelivery` and `endDelivery` around each delivery (1.6). `delivering` and `pendingRemoval` are final array references whose elements change; they serve the adapter lists and are kept through 6.13 Tier 1 |
| Sequence | `gates`, `ownedSlots` | Computed once in `populateLogicGates()` after the steps exist |

**Build order that lets `output` and `inputCounters` be final.** There are two reference cycles, and each is broken on one named side:

| Cycle | Constructed first | Constructor argument | Assigned after construction |
|---|---|---|---|
| parent gate ↔ child gate | the parent | the child's `output`, a `LogicGateOutputSignalProcessor` on the parent | the parent's `inputGates`, by `wireInputs` |
| gate ↔ its input counter | the counter, with no output | the gate's `inputCounters` array | the counter's `output`, by `setOutput(gate)` |

In full, for one circuit: (1) number everything first (gate indexes, adapter indexes, counter indexes; 7.2 gives the numbering); (2) construct gates parent before child, each with its `output`, `reversionOutput`, `propagationTimer` and `inputCounters` as constructor arguments, creating a gate's input counters immediately before the gate and calling `counter.setOutput(gate)` immediately after; an output counter is created before its gate, with its own output set, and is the gate's `output` argument; (3) call `parent.wireInputs(children)` once for each gate that has child gates; (4) construct the `LogicCircuit`, which assigns the matched bits (2.3). Timers do not hold their gate (2.2), so `propagationTimer` is in no cycle.

This order is implemented once, by the builders: 7.1 for a single gate and its counters, 7.2 for a circuit. `KiePackagesBuilder` keeps its present order (children first, outputs by setter) until 7.2 moves it onto the circuit builder; changing it here would be written and then replaced. The fields the order makes final are the ones in the "Final from 7.9" table.

**Invariants:**
1. Every field in the first table is declared `final` after this section, and every field in the second after 7.9.
2. No behaviour changes: the suite passes with the same test count before and after.
3. No field is made final by removing a capability: every setter that exists before this section still exists after it.

### 6.12 Avoid accidental autoboxing on the hot path

**Instructions:** P1

Java silently boxes primitives when they're assigned to Object or passed to generic methods. Common traps:

- `CircularArrayList<Object>.put(index, factHandle)` — if factHandle is a primitive wrapper... no, `InternalFactHandle` is an interface. No boxing.
- `LongBiPredicate.test(long, long)` — primitive parameters. If this were `BiPredicate<Long, Long>`, every call would box two longs. The original correctly used a custom `LongBiPredicate` functional interface. **Keep this — do not replace with `BiPredicate`.**
- `LongPredicate.test(long)` on ConditionalSignalCounter — `java.util.function.LongPredicate`. Primitive specialised. Good.
- Counter memory: `long[] counterMemories` — primitive array. If this were `List<Long>`, every access would box/unbox. Keep as `long[]`.

**Rule:** No `java.util.function.Predicate<Long>`, `Function<Long, Long>`, or `Consumer<Long>` anywhere in the signal path. Use primitive-specialised variants (`LongPredicate`, `LongUnaryOperator`, custom `LongBiPredicate`).

### 6.13 Constraint evaluation: eliminate linear scan with tiered bitmask dispatch

**Comparison:** New improvement — addresses the linear scan through DynamicFilter chains identified during analysis
**Instructions:** P1, P4, P5, P6, P10

**The problem — two layers of linked-list pointer chasing:**

When an event arrives at an AlphaAdapter, there are two linear scans before it reaches the signal processing pipeline:

```
Layer 1: AlphaAdapter → iterate LinkedList<DynamicFilter> per adapter
  For each DynamicFilter:
    Layer 2: evaluate constraint.isAllowed(handle, vr)
      If matched → iterate LinkedList<SignalAdapter> per filter
        For each SignalAdapter: fire signal
```

Both layers use `AbstractLinkedListNode` with `getNext()` pointer chasing. Each `getNext()` is a potential L1 cache miss (~3-5ns on modern CPUs). With 5 active filters on one adapter, that's 5 pointer chases at Layer 1 alone — 15-25ns of pure memory latency before any constraint is even evaluated.

Phase 6.1 replaces the SignalAdapter linked list (Layer 2) with a dense array. This section addresses Layer 1 — the DynamicFilter chain — AND the constraint evaluation cost.

**Scheduling:** Tier 1 fixes a correctness defect in the PR (BUG-1, section 1.6) and is done in Phase 1. Tiers 2, 3 and 4 are not part of this work. They are kept below as analysis for future work; each says what must be measured first and what its design still lacks. No chunk implements them.

**Design principle: zero overhead at the small end, indexed dispatch at the large end.**

#### Tier 1: Replace DynamicFilter linked list with bitmask-indexed flat array

**Current:**
```java
// SequenceNodeMemory — per adapter, a linked list:
LinkedList<DynamicFilter>[] activeFilters;  // indexed by adapterIndex
```

**Proposed:**
```java
// SequenceNode — built once, in setDynamicFilters, and shared by every memory of the node:
int[][] adapterFilterIndexes;     // per adapterIndex: which filterIndexes this adapter owns, in filter order
int[] filterPosition;             // per filterIndex: its position in its adapter's row above

// SequenceNodeMemory(SequenceNode node, DynamicFilter[] filters) — per adapter, a bitmask + flat array:
DynamicFilter[] filters;          // flat array, indexed by filterIndex (already exists)
long[] activeFilterMask;          // per adapterIndex: bit p is set when the filter at position p of that adapter is active
int[][] adapterFilterIndexes;     // the node's table

// DynamicFilter(DynamicFilterProto proto, int[] delivering, boolean[] pendingRemoval, long activeBit), and
// DynamicFilter(DynamicFilterProto proto, long activeBit) for a filter that no node owns (the two arrays are null, 1.6):
final long activeBit;             // 1L << filterPosition[filterIndex], passed by SequenceNodeMemory.getActiveDynamicFilter
```

`SequenceNodeMemory.getActiveFilterMask()` replaces `getActiveFilters()`; the tests that asserted on the lists assert on the mask.

**Iteration becomes** (in `AlphaAdapter.assertObject`):
```java
long active = mem.activeFilterMask[adapterIndex];
if (active == 0L) return;
int[] filterIndexes = mem.adapterFilterIndexes[adapterIndex];
long outerEpoch = mem.getDeliveryEpoch();           // the delivery this one begins inside, or -1 (1.6)
long outerMark = mem.getDeliveryMark();
long mark = mem.beginDelivery(adapterIndex, pctx.getPropagationNumber());   // one mark for every object type this event is delivered to (1.6)
try {
    while (active != 0L) {
        int pos = Long.numberOfTrailingZeros(active);
        mem.filters[filterIndexes[pos]].assertObject(factHandle, reteEvaluator, mark);
        active &= active - 1;
        active &= mem.activeFilterMask[adapterIndex];   // a filter emptied by that delivery, or by one inside it, must not be visited
    }
} finally {
    mem.endDelivery(adapterIndex, outerEpoch, outerMark);
}
```
`deliveryCount`, `deliveryEpoch`, `deliveryMark`, `lastEpoch` and `lastMark` are the third fix commit's and stay on `SequenceNodeMemory`, with the rule of 1.6 for the event's mark, and so do `beginDelivery`, `endDelivery`, `delivering[]` and `pendingRemoval[]` with their signatures: the adapter lists of the filters still depend on the depth count (1.6), until and after 6.1. What goes is their use for the filter list. `removeActiveFilter` clears the filter's bit at once and no longer reads `delivering` or sets `pendingRemoval`. `endDelivery`, when the count of the alpha adapter returns to zero and `pendingRemoval` is set, calls `sweepRetired()` on each filter of that alpha adapter that exists (`filters[i]` for each `i` of `adapterFilterIndexes[adapterIdx]`, skipping null) and unlinks no filter. `isLinked` is deleted.

**A delivery inside this walk.** The walk keeps what it has still to visit in the local `active`, and each walk, outer or inner, has its own. The only shared state is the live mask, which is changed by registration and removal and by nothing else. So the mask needs no deferred removal, and the rule is the re-read that is already there:
- A filter emptied by an inner delivery has its bit cleared, and the outer walk drops it at its next re-read.
- A filter activated by an inner delivery was not in the outer walk's `active` and is not visited by it. It holds only adapters registered since the outer delivery began.
- A filter that an inner delivery empties and then activates again, or adds an adapter to, is visited by the outer walk if it was still to be visited. Every adapter the outer event must not reach there is stamped at or above the outer mark and is passed over by the filter (1.6).
- The inner walk is over the mask of its own alpha adapter, which is the same `long` when the inner event is of the same object type and another element of the array otherwise. Either way it finishes before the outer walk reads the mask again.

**The order of the walk is fixed, and the mark is what makes that safe.** The loop visits filters in ascending bit position, which is the order of their filter indexes within the object type: the filter of an earlier step is visited before the filter of a later step of the same type, on every event. The linked list visited filters in the order they had last become active, which usually put the later step first and hid BUG-10 in the common case. With the mask, a left tuple that advances from step 0 during a delivery has its step 1 adapter registered on a filter that is always still to be visited when that filter is already active for another left tuple. The registration stamp (1.6) is what prevents the second advance: the adapter is stamped with a count that is not below the event's mark, and the filter passes over it. A per-filter mark with this order would make the double advance happen for any two left tuples one step apart.

**The re-read is the fix for BUG-1.** A delivery can empty other filters (a step transition removes the adapters of a composite step from several filters at once). The linked list loses its place when that happens. With the mask, the remaining candidates are intersected with the live mask after every delivery: a filter that was emptied is dropped, a filter that is still active is still visited, and a filter activated during the delivery is not in `active` (it was not set when the snapshot was taken) and so does not see the event that activated it. The snapshot covers only a filter that was inactive. A filter that was already active when an adapter is added to it during the delivery is still visited, and so is a filter of another object type that the same event is delivered to afterwards; the registration stamp covers those (1.6).

**Bound:** the filters of one alpha adapter (one object type) are fixed at build time. `PhreakNodeFactory.buildSequenceNode` throws `IllegalArgumentException` when one object type has more than 64 filters in a sequence node, naming the type.

**`DynamicFilter` loses its linked-list base class here,** and `SequenceNodeMemory.activeFilters` (`LinkedList<DynamicFilter>[]`) is deleted. A filter is active when it has at least one adapter. The bit is set and cleared where the filter is added to and removed from the list today: in `SequenceNodeMemory.getActiveDynamicFilter(filterIndex)` and `SequenceNodeMemory.removeActiveFilter(filter)`, which `SequenceMemory.activateSignalAdapter`/`deactivateSignalAdapter` reach through `SequencerMemory`. Those callers do not change here; 6.21 moves the two operations into `DynamicFilter`.

**Acceptance:** `bug1_eventReachesFilterListedAfterAnEmptiedFilter`, already enabled by the fix commit, keeps passing (1.6), and so do the four `bug10_*` tests of the second fix commit and the six `bug11_*` tests of the third; `bug11_filterEmptiedBeforeANestedDeliveryStaysLinkedForTheOuterDelivery` keeps its name, and what it asserts, that the outer event reaches the filter after the emptied one, holds for the mask. `bug12_adapterReachedByANestedEventReceivesTheOuterEventOnce` and `bug12_adapterRegisteredAgainInsideADeliveryDoesNotEndTheWalk` (1.6) keep passing as well. A new test for the mask under a delivery inside a delivery, `bug11_nestedDeliveryChangesTheActiveFiltersUnderTheOuterWalk` in `SequencingReviewReproducerTest`: four single-filter steps on one type, F0 to F3, the outer event passing F0, F2 and F3 and the inner event passing F1 and F2; one left tuple is on step 0 and its step-0 output inserts the inner event after it advances, a second is on step 2, and no tuple is on step 3, so F3 is inactive when the outer walk begins. The first tuple advances to step 1 on the outer event and to step 2 on the inner one; the second advances to step 3 on the inner event, which leaves F2 holding the first tuple's new adapter in place of the second's, empties F1 and activates F3. After the outer delivery the first tuple is on step 2 and the second on step 3: the outer event visited F2, reached no adapter there, and did not visit F3. A new test, `bug10_fixedWalkOrderDoesNotDoubleAdvance` in the same class, covers the case the fixed order creates: single-filter steps on one type, both filters passing one event; the first left tuple is on step 1 and the second on step 0; the event advances each by one step. On the PR base that case is not a defect, because the list visits the filter of step 1 first.

**Activate/deactivate:**
```java
// in SequenceNodeMemory.getActiveDynamicFilter(filterIndex), after the filter is found or created:
activeFilterMask[filter.getAdapterIndex()] |= filter.getActiveBit();    // O(1) bitmask set

// SequenceNodeMemory.removeActiveFilter(filter):
activeFilterMask[filter.getAdapterIndex()] &= ~filter.getActiveBit();   // O(1) bitmask clear
```

**Cost at small scale (1-3 filters):**
- 1 `Long.numberOfTrailingZeros` intrinsic per filter (~1 cycle)
- 1 array access per filter (contiguous, prefetcher handles it)
- 1 `active &= active - 1` per filter (~1 cycle)
- Total overhead vs current linked list: ~2 cycles per filter SAVED (no pointer chase)

**Cost at large scale (20 filters):**
- Same per-filter cost but filters are contiguous in `filters[]` array
- No pointer chasing = no cache misses between filters
- 20 filters × ~5ns pointer-chase saved = ~100ns saving per event

**Maintenance cost: ZERO.** Activate/deactivate are single bitmask operations. No linked-list insert/remove (which also dirty the prev/next pointer cache lines of adjacent nodes). `adapterFilterIndexes[]` is static — built once at construction time, never modified.

#### Tier 2: Hash-indexed constraint pre-screening (future work)

**Not part of this work.** The text below is analysis, not a specification.

*Measure first.* No benchmark exists for the case this tier serves. Add an end-to-end benchmark with many equality-constrained filters on one object type (for example 3 and 20 filters, 2 of them matching each event) and compare the per-event cost at the two sizes. The figures quoted below (10 ns per constraint evaluation, a break-even at 4 to 5 filters) are estimates and were not measured. The tier is worth building only if the cost at 20 filters is a multiple of the cost at 3.

*The design is incomplete.* Before it can be implemented it needs:
- a common type for the two index classes (the usage sketch calls it `ConstraintIndex`; it is not defined), and a decision on the call site it creates in `AlphaAdapter.assertObject`, which would see two receiver classes;
- the indexed-filter mask (`getIndexedFilterMask()` in the sketch; neither class has the field);
- the live-mask re-read of Tier 1 in the candidate loop. The usage sketch omits it, and without it the loop reintroduces BUG-1;
- the real signatures: the sketch calls `lookup(handle)` and `filter.assertObject(handle, memory, vr)`, where the classes declare `lookup(FactHandle, ValueResolver)` and the filter's method is `assertObject(FactHandle, ValueResolver, long deliveryMark)` (1.6);
- a rule for recognising an equality-to-constant constraint and obtaining its `ReadAccessor` and constant, for each constraint class the executable model and DRL produce;
- an exact filter-count threshold below which no index is built;
- a zero-allocation case with a primitive-keyed index.

For adapters with many filters (5+), most constraint evaluations return false — the event only matches 1-2 filters out of 20. Can we avoid evaluating the other 18?

**Only for equality constraints on constant values** (the common CEP pattern: `event.type == "payment"`, `event.category == "fraud"`). Range constraints are not indexable this way; beta constraints are handled in Tier 4.

**Static hash index built at construction time.** Two table shapes, chosen by the field's type, because reading a primitive field through `getValue` boxes it on every event (an allocation outside the small-integer cache, against P1; PERF-5):
```java
// reference-typed fields (String, enums)
final class ObjectConstraintIndex {
    private final Object[] keys;        // indexed field values
    private final long[] masks;         // filter bitmask for each value
    private final int tableMask;        // power-of-2 mask for slot addressing
    private final ReadAccessor fieldExtractor;

    long lookup(FactHandle handle, ValueResolver vr) {
        Object value = fieldExtractor.getValue(vr, handle.getObject());
        if (value == null) return 0L;                       // null matches no constant
        int slot = (value.hashCode() & 0x7FFFFFFF) & tableMask;
        while (keys[slot] != null) {
            if (keys[slot].equals(value)) return masks[slot];
            slot = (slot + 1) & tableMask;
        }
        return 0L;  // no match — skip ALL indexed filters
    }
}

// primitive fields (int, long, short, byte, char, boolean): keyed by long, read through the primitive getter
final class LongConstraintIndex {
    private final long[] keys;
    private final long[] masks;
    private final boolean[] used;
    private final int tableMask;
    private final ReadAccessor fieldExtractor;

    long lookup(FactHandle handle, ValueResolver vr) {
        long value = fieldExtractor.getLongValue(vr, handle.getObject());
        int slot = (int) (value * 0x9E3779B97F4A7C15L >>> 40) & tableMask;
        while (used[slot]) {
            if (keys[slot] == value) return masks[slot];
            slot = (slot + 1) & tableMask;
        }
        return 0L;
    }
}
```

**Combined constraints.** A step with more than one constraint is a `CombinedConstraint`. The builder indexes on its first equality-to-constant child; `DynamicFilter` still evaluates the full constraint for the candidates the index returns.

**Check:** the zero-allocation test (0.2) passes with an `int`-keyed index.

**Usage in assertObject:**
```java
void assertObject(InternalFactHandle handle, int adapterIndex, SequenceNodeMemory mem) {
    long active = mem.activeFilterMask[adapterIndex];
    
    // Pre-screen with hash index if available
    ConstraintIndex index = mem.constraintIndex[adapterIndex];
    if (index != null) {
        long candidates = index.lookup(handle);
        long indexed = index.getIndexedFilterMask();  // which filters are covered by the index
        long nonIndexed = active & ~indexed;          // filters NOT covered by index (must eval)
        active = (candidates & indexed & active) | nonIndexed;  // merge: indexed matches + non-indexed
    }
    
    // Evaluate remaining candidates
    int[] filterIndexes = mem.adapterFilterIndexes[adapterIndex];
    while (active != 0L) {
        int pos = Long.numberOfTrailingZeros(active);
        DynamicFilter filter = mem.filters[filterIndexes[pos]];
        filter.assertObject(handle, memory, vr);
        active &= active - 1;
    }
}
```

**Cost at small scale (1-3 filters):**
- `index` is null → one null check (~0 cycles with branch prediction) → skip entirely
- Falls through to Tier 1 bitmask iteration
- **Total overhead: one null-check. Near-zero.**

**Cost at large scale (20 filters, 15 indexable):**
- 1 field extraction (~5ns)
- 1 hash computation (~2ns)
- 1-2 probes in hash table (~10ns with potential cache miss on first probe, then sequential)
- 3 bitmask operations (AND, AND, OR) (~3ns)
- Result: 5 candidate filters instead of 20 → 15 constraint evaluations eliminated
- **At 10ns per constraint evaluation: ~150ns saved per event, minus ~20ns index cost = ~130ns net win**

**Cost at medium scale (5 filters):**
- Same hash lookup cost (~20ns)
- Saves 3-4 constraint evaluations (~30-40ns)
- **Net win: ~10-20ns.** Marginal but positive.

**Break-even point: ~4-5 indexable filters.** Below that, the hash lookup cost exceeds the savings. This is why the index is null for small filter counts — the threshold is set at construction time.

**Maintenance cost: ZERO.** The hash table is static (constraint values are constants). The `activeFilterMask` bitmask handles activation/deactivation. The AND with `active` automatically prunes inactive filters from the index result. No rebuild on step transitions.

#### Tier 3: What about range constraints?

Range constraints (`event.amount > 100`, `event.timestamp > cutoff`) are not equality-indexable. Options:

**Option A: Don't index them.** They fall into the `nonIndexed` bitmask and get evaluated linearly. For small counts of range constraints, this is fine.

**Option B: Sorted-threshold binary search.** If multiple filters constrain the same field with different thresholds, pre-sort the thresholds. Binary search gives O(log N) instead of O(N). Result is a bitmask of filters whose range includes the event's value.

```java
class RangeIndex {
    private final long[] thresholds;     // sorted threshold values
    private final long[] aboveMasks;     // cumulative bitmask: filters matching value >= threshold[i]
    
    long lookup(long value) {
        int pos = Arrays.binarySearch(thresholds, value);
        if (pos < 0) pos = -pos - 1;    // insertion point
        return pos < thresholds.length ? aboveMasks[pos] : 0L;
    }
}
```

**Recommendation: Start with Option A.** Range constraints are less common than equality constraints in CEP sequencing. Add Option B if profiling shows range constraints dominating a specific workload. The architecture supports it — just add another index type to the pre-screening step.

#### Tier 4: Beta constraints — a keyed table of waiting tuples (future work)

**Not part of this work.** The text below is analysis, not a specification.

*Measure first.* The `stepCorrelation` benchmark of 0.1 (1, 100 and 10,000 waiting left tuples) is recorded in `baseline.txt` and re-run by 5.5; it is the baseline for this future work. Compare the figure at 100 and at 10,000 tuples with the figure at 1. The micro-benchmark figures in the table below show the linear scan 34 times slower at 100 tuples and the keyed prototype 4 times slower at 10,000, so any agreed threshold between those separates the two.

*The design is incomplete.* Before it can be implemented it needs:
- the table itself: fields, probe and insert code. Only prose is given below;
- a choice between tombstones and backward-shift deletion, with the proof that a delivery which removes adapters does not break a probe in progress;
- a rule for finding the event-field-equals-tuple-value constraint inside a `BetaConstraint` or `CombinedConstraint`, and for extracting both sides;
- where the per-adapter key lives. It would be a new field of `SignalAdapter`, assigned at registration, and must be added to the tables of 6.11;
- how the per-delivery mark of 6.1 applies to a bucket;
- the agreed threshold and the tuple counts it is judged at.

Beta constraints reference tuple bindings (`event.customerId == $c.id`). The comparison value differs per left tuple, so the table cannot be built at construction time. It can be maintained, which is how beta-node memories are indexed elsewhere in the engine.

**The cost today.** For a beta-constrained step, each event runs the constraint once for every left tuple waiting in that step. This is the standard correlation pattern, and it is linear in the number of waiting tuples. Measured with the cheapest possible constraint (`betaFilterLinear` against `betaFilterIndexed`, ns per event, one matching tuple):

| Waiting tuples | Linear (PR) | Keyed table |
|---|---|---|
| 1 | 5.5 | 5.0 |
| 100 | 189 | 6.2 |
| 10,000 | 76,462 | 19.8 |

Dimension 10 asks for cost proportional to matches, not candidates (PERF-4).

**Design.** For a filter whose constraint is, or contains, an equality between an event field and a tuple value, keep its adapters in an open-addressing table keyed by the tuple-side value.
- The key is computed when the adapter is registered (step activation, cold) and stored on the adapter.
- An event extracts its field once, probes, and delivers to that bucket only. Remaining constraints are checked per delivered adapter.
- Removal is by key and adapter identity; use tombstones or backward-shift deletion so that a delivery that removes adapters does not break a probe in progress, and apply the same per-delivery mark as 6.1.
- Keys are `long` for primitive fields and `Object` for reference fields, as in Tier 2.
- Filters without such a constraint keep the dense array of 6.1.

The table costs nothing per event at one tuple and is decisive at thousands.

**Large counts call for this table, not for more work on the layout of the walk.** With the array and the cached tuple of 6.1 the walk takes 24,076 ns per event at 10,000 tuples, and the best layout measured (prototype S, 6.1) about 18,750; the keyed prototype takes 21.5 (`betaFilterIndexed`, `baseline.txt`, same machine). A layout makes each test cheaper; the table avoids the tests that cannot match. The prototype covers equality only and its figure leaves out the cost of keeping the table. If thousands of tuples waiting in one step is a normal load, this section is to be specified and scheduled after Phase 6a.

#### Summary: scaling behaviour

| Active filters | Strategy | Per-event cost |
|---------------|----------|---------------|
| 1-3 | Bitmask iteration only (Tier 1) | 1-3 constraint evals + ~6ns bitmask ops |
| 4-8 | Bitmask + hash pre-screen (Tier 2, future work) | 1 hash lookup + 1-3 constraint evals |
| 9-64 | Bitmask + hash pre-screen + range index (Tiers 2 and 3, future work) | 1 hash + 1 binary search + 1-3 constraint evals |

These rows are per object type, for alpha constraints. **What this work delivers is the first row's strategy at every size:** Tier 1 only, one constraint evaluation per active filter of the event's type. For a beta-constrained step the cost is one evaluation per waiting left tuple.

**The property the future tiers aim at:** cost proportional to the number of MATCHING filters, not the number of ACTIVE filters. For 20 active filters where only 2 match, ~2 constraint evals + ~20ns index overhead, not 20 constraint evals.

### 6.14 GC pressure — validate zero-allocation invariant

**Instructions:** P1

Even with zero allocation on the hot path, GC behaviour matters:

**Young gen allocation rate during signal bursts:** If the signal path is truly allocation-free, the young generation allocation rate drops to zero during peak throughput. This means no minor GC pauses during event processing — the GC only triggers from other activity (rule consequences, timer scheduling, etc.). This is a measurable property.

**Card marking for generational barrier:** Every reference write (`obj.field = ref`) triggers a card table write if `obj` is in old gen and `ref` is in young gen. On the signal path, the writes are:
- `gateMemory[gateIndex] = currentMatched` — primitive long, **no card mark**
- `matchedMask |= gate.matchedBit` — primitive long, **no card mark**
- `data.put(filterIndex, factHandle)` — Object[] write, **card mark if array is tenured**

The `data.put()` is the only reference write on the hot path. The `CircularArrayList`'s backing `Object[]` will tenure if the SequenceMemory is long-lived. Each `put()` will trigger a card dirty. This is a single write barrier per signal — acceptable, but worth knowing.

**Validation test:** This is the `ZeroAllocationTest` of 0.2, written at the start and extended by the sections that add a path. It extends `AbstractPhreakSequencerSubsequenceTest` and hand-wires its sequences. Signals enter at `AlphaAdapter.assertObject` with a fact handle created beforehand, because 5.1 bounds the zero-allocation claim to that method and below; `session.insert` allocates a fact handle per call and cannot be the entry point. The method reads the propagation number of its `PropagationContext` (1.6), so the test passes one, created once before the measurement and never `null`: a subclass of `PhreakPropagationContext` whose `getPropagationNumber()` returns the next value of a `long` counter that starts at 1. Every call is then a delivery with its own number, as 1.6 requires, and the context allocates nothing. The adapter is found among the sinks of the event type's `ObjectTypeNode`. It:
1. Warms up the JIT (500,000 signals) and warms every growable structure to its peak (the adapter arrays of 6.1 to the peak tuple count; a recording sequence's history to its longest pass)
2. Forces a full GC
3. Records `com.sun.management.ThreadMXBean.getCurrentThreadAllocatedBytes()` before
4. Processes 100,000 signals that do not complete a sequence
5. Records allocated bytes after
6. Asserts delta is zero

A second case completes sequences: a one-step sequence completed by `session.insert` and restarted by `session.update` of the driving fact. It asserts that the bytes per insert-and-complete do not exceed the figure recorded on the PR base (the per-completion budget of 5.1, plus the insert).

This section's remaining work is the final run in Phase 5, after the DSL work (Implementation Order), with every path included: alpha, beta with a combined constraint, counter, sub-sequence in a loop, recording sequence.

### 6.15 Instruction cache — keep hot methods small, factor cold paths

**Instructions:** P8, P9

The L1 instruction cache on modern x86 is 32-64KB. The JIT-compiled signal path methods need to fit in I-cache for the CPU to avoid I-cache misses (which stall the pipeline ~10 cycles each).

**Hot methods that must stay small:**
- `DynamicFilter.assertObject()` — the entry point
- `SignalAdapter.receive()`
- `ConditionalSignalCounter.consume()`
- `LogicGate.consume()`
- `LogicGateOutputSignalProcessor.consume()`
- `TerminatingSignalProcessor.consume()`
- `Sequence.next()` / `DefaultController.next()`
- `AlphaAdapter.assertObject()`

This is the hot-method list that G2 and G11 refer to. Each must be at most 325 bytecodes (`javap -c`), HotSpot's `FreqInlineSize`.

**Cold code that should be factored out:**
- Timer scheduling — `LogicGate.schedule(...)`, introduced in 2.2
- Error handling and bounds-check exceptions — the JIT naturally moves throw-paths to cold code regions
- Reversion — `LogicGate.revert(...)`, introduced in 6.8
- Reset/cleanup logic in `deactivate()` — already its own method, called once per step transition
- Beta constraint evaluation path in `DynamicFilter` — only taken when declarations exist. Factored into `assertObjectBeta` (below); 1.2 already removed the separate `test()` method

**Principle:** Each method on the common (alpha-only, no-counter, gate-not-yet-matched) path stays under 325 bytecodes, so that it can be inlined into its caller. Compiled code size cannot be checked statically; bytecode size can. Cold paths (timers, beta, counters, reversion) can spill to L2 — they're infrequent.

**Specific application — DynamicFilter.assertObject():** This method has two full iteration loops (alpha path and beta path) that share no code. Only one executes per filter. The cold one wastes I-cache space. Factor the beta path into a separate `private void assertObjectBeta(FactHandle factHandle, long deliveryMark, ValueResolver valueResolver)` method. That is the one piece of work in this section; the other cold paths are factored by the sections named above. The JIT is less likely to inline the separate method into the alpha hot path, keeping the alpha path's compiled code smaller.

The method after the change (the alpha loop is 6.1's, unchanged):
```java
public void assertObject(FactHandle factHandle, ValueResolver valueResolver, long deliveryMark) {   // the node's mark for this event (1.6)
    if (!hasDeclarations) {
        // the alpha test and walk of 6.1, unchanged
    } else {
        assertObjectBeta(factHandle, deliveryMark, valueResolver);   // cold: the else branch is this one call
    }
}
```
`assertObjectBeta` is the beta branch exactly as 6.1 and 1.2 left it, moved and not rewritten: the same walk as the alpha branch (its own `end`, read before the loop), and for each slot that is not null and whose adapter's stamp is below the mark, `betaConstraint.isAllowedLeft(betaContextEntry, adapter.getAnchorTuple(), factHandle, valueResolver)`, then `receive` when it is true; after the walk, `betaContextEntry.resetTuple()`.

**Invariants:**
1. `DynamicFilter` has no mark of its own. `assertObject` receives the event's mark as an argument (1.6) and passes it unchanged to `assertObjectBeta`.
2. No adapter changes position while a delivery to the filter's alpha adapter is in progress, so none is evaluated twice in either method (6.1); neither method keeps a count or has a `finally`. An adapter registered since the delivery of the event began, through this filter or another, is not evaluated at all: its stamp is not below the mark. The check is made for every adapter; neither loop ends early (6.1), and neither stores anything in an adapter.
3. The cached context is updated from the adapter's own anchor tuple immediately before each evaluation: an event is tested against every waiting left tuple separately.
4. The alpha path reads neither `betaConstraint` nor `betaContextEntry`.
5. Neither method allocates.

**Check:** `javap -c` size of `DynamicFilter.assertObject` and of every other method on the list above that exists. One test per invariant: 1 and 2, a beta-constrained step that restarts to itself does not receive the restarting event, and with two waiting tuples of which the event advances one, the other is evaluated once; 3, `PatternDSLSequenceEdgeCaseTest.betaExprInSequenceStepOnlyMatchesOwnAnchor` and `PatternDSLSequenceAbsentStepTest.betaAbsenceVetoesOnlyTheCorrelatedAnchor`; 4, by search; 5, the beta case of `ZeroAllocationTest`.

### 6.16 Branchless gate bit-set — eliminate branch on status check

**Instructions:** P7 (analysis only)

**Matched-status check in LogicGate.consume(), after Phase 2.3:**
```java
if (memory.isLogicGateMatched(this)) return;  // (matchedMask & matchedBit) != 0 — branch: was this gate already matched?
```

This branch is taken rarely (gates are matched once per step). But the branch predictor learns from the whole program, not just this site. If other code has similar-looking branches with different taken rates, the predictor can pollute.

**Branchless alternative using bitwise OR of the matched-status check into the propagation decision:**

Actually, the branch here is already well-predicted (almost always not-taken) and the early return keeps the method small. Branchless would add complexity without measurable gain. **Keep the branch** — the JIT handles this well.

**Where branchless DOES help:** The `active &= active - 1` pattern in the filter mask iteration of 6.13 Tier 1 is inherently branchless for clearing bits. The `Long.numberOfTrailingZeros()` intrinsic is a single instruction. This is already the optimal pattern.

### 6.17 Object identity for singleton dispatch — avoid vtable

**Instructions:** P2 (analysis only)

Singleton processors (`TerminatingSignalProcessor.get()`, `VetoSignalProcessor.get()`; the singleton fields are private) are identity-comparable. When we know the output is a singleton, we can use `==` comparison instead of virtual dispatch:

```java
// In Sequence (called from TerminatingSignalProcessor):
// The controller.next() call is already the right level of dispatch.
// No additional optimisation needed here.
```

Singletons are reached via `output.consume()`, a virtual call at a site shared by all gates (6.9). It is devirtualised only in a rule base where every gate has the same kind of output. No manual `==` check is added, because the site runs once per gate match, not per signal.

**Where this DOES help: LogicGateOutputSignalProcessor dispatch.** If we restore the unrolled switch (Phase 1.1), the extracted `gate1`/`gate2` etc. fields are typed `LogicGate`, a concrete class, so `gate1.consume()` is a direct call whatever the profile says.

### 6.18 False sharing prevention (future-proofing)

**Instructions:** none: documentation only

If the sequencing engine ever processes events from multiple threads (each thread handling a different left tuple / SequenceMemory), two SequenceMemory instances whose `gateMemory` arrays are adjacent in memory could false-share on the same cache line (64 bytes).

**Current risk: low.** SequenceMemory instances are created lazily per-tuple. The JVM allocates them on the TLAB (Thread-Local Allocation Buffer), so instances from the same thread are sequential but instances from different threads are on different TLABs — no false sharing.

**Future-proofing:** If multi-threaded event processing is added, consider `@Contended` annotation (JDK internal) on SequenceMemory or manual padding. For now: document the assumption that SequenceMemory is single-threaded per instance.

### 6.19 Cloning efficiency — flat arrays enable fast clone

**Instructions:** P3, P14 (analysis only)

The PR added `Sequence.clone()` (original returned null). With the flat-array register model, cloning a Sequence is efficient:

- `long[] gateMemory` → `System.arraycopy` (memcpy — single instruction for small arrays)
- `long matchedMask` → primitive copy
- `Step[]` → array clone (references only, Steps are immutable)
- `LogicGate[]` → array clone (references only, LogicGates are immutable after build)

No deep-copy of object graphs needed. The register model makes cloning O(array-size) with no recursion. This is a hidden benefit of the metal-to-meta approach — data layout designed for hardware operations (memcpy, bitmask) also makes lifecycle operations (clone, reset, serialise) trivial.

### 6.20 Gate function as an opcode switch

**Comparison:** Section 3.6 item 3
**Instructions:** P2, P3, P9, P15

**File:** `drools-base/.../signalprocessors/LogicGate.java`; `KiePackagesBuilder.java` (`predicateFor` and the two leaf-gate constructions); `GatesTest.java`; `sequencing-review-bench/src/seqbench/ReviewBenchmarks.java`. `Gates.java` does not change

**Defect:** Every gate evaluates its function through one call instruction, `predicate.test(currentMatched, allMatched)`. The built-in functions are four classes today and six with NOR and NAND, and the DSL uses AND for every plain step, so a rule base that also uses `or` and one more gate type makes the site megamorphic: an interface call on every signal, not inlined (6.9). Measured: 2.24 ns per gate evaluation with one class at the site, 4.52 ns with four; the switch below with four gate types, 2.24 ns (PERF-1).

**Design:** `LogicGate` gets `final int op`. The built-in functions are evaluated in a `switch`; the `LongBiPredicate` field remains for a `CUSTOM` op only.
```java
public static final int AND = 0, OR = 1, XOR = 2, XNOR = 3, NOR = 4, NAND = 5, CUSTOM = 6;

public final boolean matches(long current) {      // public: GatesTest is in another package; final: G3, Plan 5.2
    switch (op) {
        case AND:  return current == allMatched;
        case OR:   return current != 0L;
        case XOR:  return current != 0L && (current & (current - 1)) == 0L;
        case XNOR: return current == 0L || current == allMatched;
        case NOR:  return current == 0L;
        case NAND: return current != allMatched;
        default:   return predicate.test(current, allMatched);
    }
}
```
`current` is always a subset of `allMatched`, so the `& b` in the `Gates` functions is not needed here. The `Gates` static methods stay as the reference definitions and for `CUSTOM`; `GatesTest` gains a case that checks `matches` against each of them for every input combination of a 3-input gate.

**Construction:** `LogicGate` constructors and the builder of 7.1 take the op: `LogicGate(int op, int gateIndex, int[] filterIndexes, int[] signalAdapterIndexes, int nbrOfInputGates)` and the same with a trailing `boolean statusCanRevert`. They leave `predicate` null and throw `IllegalArgumentException` when `op` is `CUSTOM` or out of range. The existing constructors that take a `LongBiPredicate` remain and set `CUSTOM`, so hand-wired tests keep compiling; a gate built that way still calls its predicate. `KiePackagesBuilder.predicateFor` returns the op (an `int`) instead of a method reference, and the two places in `KiePackagesBuilder` that construct a leaf gate with `Gates::and` directly (the absence leaf and the pattern leaf) pass `LogicGate.AND`; after this section `KiePackagesBuilder` contains no `Gates::`.

**Expected dispatch count (G3):** `LogicGate.consume` loses one interface call site.

**Check:** `gatePredicate` benchmark: a new variant, `real-4ops`, built like `real-4types` but with the op constructor, reports the single-type figure. `real-4types` passes a `LongBiPredicate`, is therefore `CUSTOM`, and does not change. `-XX:+PrintInlining` shows no `LongBiPredicate::test ... virtual call` under `LogicGate::consume` for a rule base that uses only built-in gates.

### 6.21 The adapter holds its filter

**Comparison:** New improvement
**Instructions:** P2, P3, P6, P15

**Files:** `drools-base/.../SignalAdapter.java`, `drools-base/.../sequencing/Sequence.java` (`SequenceMemory`), `drools-base/.../DynamicFilter.java`, `drools-base/.../sequencing/SequencerMemory.java`, `drools-core/.../SequenceNode.java` (`SequenceNodeMemory`), `drools-core/.../sequencing/SequencerMemoryImpl.java`; `drools-base/.../signalprocessors/LogicGate.java` (`deactivate` loses the `filterIndex` argument it passed); the tests that read `getActiveSignalAdapters()`; the benchmark sources

**Current:** `SequenceMemory.activateSignalAdapter` and `deactivateSignalAdapter` each call `sequencerMemory.getActiveDynamicFilter(filterIndex)` — an interface call that forwards to the node memory — for every adapter on every step transition. A second array, `activeSignalAdapters`, duplicates `signalAdapters` to record one bit of state per adapter. `SequenceMemory` is thereby both the register file and 35 lines of adapter wiring that reach through `SequencerMemory` into `SequenceNodeMemory`.

**Design:** `SignalAdapter` gets `final DynamicFilter filter`, set when the adapter is first created, and `boolean active` in place of the second array. Activation and deactivation become two short methods on the adapter:
```java
public void activate(long registrationStamp) { if (active) throw new IllegalStateException("signal adapter is already active"); active = true; this.registrationStamp = registrationStamp; filter.addSignalAdapter(this); }
public void deactivate()                 { if (!active) return;                                                             active = false; filter.removeSignalAdapter(this); }
public boolean isActive() { return active; }
```
`activate` takes the registration stamp (1.6): `SequenceMemory.activateSignalAdapter` calls `adapter.activate(sequencerMemory.getRegistrationStamp())`, as it passes the same value to `addSignalAdapter` today. The adapter holds its filter but not the node memory, and the count is the node's, so a new stamp is taken at each registration and nothing is cached on the filter. Until this section the adapter has no flag: `isRegistered()` compares the stamp with `UNREGISTERED` (1.6), which the list walk needed in order to pass over an adapter that was retired and still linked. Since 6.1 a removed adapter is in no slot, and nothing reads the stamp of an adapter that is on no filter. `registered(stamp)`, `unregistered()`, `isRegistered()` and `UNREGISTERED` are therefore replaced by `activate(stamp)`, `deactivate()`, `isActive()` and the `active` field; `DynamicFilter.addSignalAdapter` loses its stamp argument and its call of `registered`, and `removeSignalAdapter` its call of `unregistered`. Nothing reads `active` on the delivery path. This is the one `SequencerMemory` call that remains on activation; deactivation makes none.

The methods are public because `SequenceMemory` is in another package. `filter` is the last constructor argument of `SignalAdapter`. `SequenceMemory` keeps the `signalAdapters` array and the lazy creation of adapters: `activateSignalAdapter` creates the adapter on first use, fetching its filter once through `sequencerMemory.getActiveDynamicFilter(filterIndex)`; `deactivateSignalAdapter` returns when the slot is null. `activeSignalAdapters` and `getActiveSignalAdapters()` are removed; tests read `getSignalAdapters()[i].isActive()`.

The rule "the last adapter left, so the filter is no longer active" moves into `DynamicFilter`, next to the array it concerns. `DynamicFilter` is in `drools-base` and the mask is in `SequenceNodeMemory` in `drools-core`, so the filter is given the array itself: beside the `activeBit` of 6.13 Tier 1 it gets `final long[] activeMask`, and its constructors become `DynamicFilter(DynamicFilterProto proto, int[] delivering, boolean[] pendingRemoval, long[] activeMask, long activeBit)`, with `SequenceNodeMemory.getActiveDynamicFilter` passing its `activeFilterMask`, and `DynamicFilter(DynamicFilterProto proto, long[] activeMask, long activeBit)` for a filter that no node owns.
```java
// DynamicFilter.addSignalAdapter, before the append:
if (registered == 0) activeMask[adapterIndex] |= activeBit;
// DynamicFilter.removeSignalAdapter, after the count is decremented, whether the slot was freed or filled:
if (registered == 0) activeMask[adapterIndex] &= ~activeBit;
```
`SequenceNodeMemory.getActiveDynamicFilter` then only finds or creates the filter, and `removeActiveFilter` is deleted from `SequencerMemory`, `SequencerMemoryImpl` and `SequenceNodeMemory`. In the benchmark sources the `FilterAdapter` prototype and `stepTransitionAdapterHoldsFilter` are deleted; `stepTransitionPr` then measures the real classes and is compared with the `stepTransitionAdapterHoldsFilter` figure in `baseline.txt`.

**Measured** (`stepTransitionPr` against `stepTransitionAdapterHoldsFilter`, activate and deactivate a two-adapter step): 8.8 to 9.6 ns against 5.5 to 5.8 ns. The benchmark's memory stub is cheaper than `SequencerMemoryImpl`, so the real gain is at least this (PERF-8). The figures were measured before the second and third fix commits. The prototype registers its adapters with a constant stamp, and the real classes take one through `SequencerMemory.getRegistrationStamp()` on each activation; with the benchmark's stub that call returns a constant. The chunk's comparison against the baseline is unchanged and is the check that this call does not cost what the section saves.

**The invariant of 1.6 is kept:** the four `bug10_*` tests, the six `bug11_*` tests and the two `bug12_*` tests pass before and after, and no activation path registers an adapter without a stamp taken from the node at that moment. The bit of the active-filter mask follows `registered`, not `size`: a filter whose last adapter leaves during a delivery is inactive at once, although its slots are closed only when the outermost delivery ends (6.1), and the mask walk of 6.13 Tier 1 drops it at its next re-read. A test for that, `bug11_filterEmptiedDuringADeliveryIsInactiveBeforeItsSlotsAreClosed` in `SequencingReviewReproducerTest`: one left tuple on a single-filter step whose output reads `getActiveFilterMask()` after it advances; the bit of the filter it left is clear at that point.

**Depends on:** 6.1 (adapter array) and 6.13 Tier 1 (filter mask).

---

## Phase 7: API, UX, and Design Improvements

Performance-neutral improvements to readability, maintainability, and the developer experience of configuring and using the sequencing engine.

**Dead code removed with this section** (at the project lead's decision; code that only tests use is kept): the `filterIndex` parameter of `SequenceMemory.deactivateSignalAdapter`; `DynamicFilter.getAdapterIndex()`; `SignalAdapter.signalBitIndex` as a field (the constructor parameter stays: it computes the mask); the return value of `activateSignalAdapter`, now `void`; `SequenceNodeMemory.setFilters(DynamicFilter[])`; the benchmark's `@Param variant` of `StepTransition` and its field `sequencerMemory`.

### 7.1 LogicGate builder — replace error-prone constructor

**Comparison:** New improvement — not a comparison finding
**Instructions:** P6 (final fields — builder produces immutable object), P15 (hardware-style — builder is construction-time only)

**Current construction** (as in the PR's hand-wired tests):
```java
LogicGate gate = new LogicGate(Gates::and, 0,       // function, gateIndex
                               new int[]{0, 1},     // filterIndexes
                               new int[]{0, 1},     // signalAdapterIndexes
                               0);                  // number of input gates
gate.setOutput(TerminatingSignalProcessor.get());
gate.setPropagationTimer(new TimeoutTimer(gate, new DurationTimer(5_000L)));
```

Two parallel `int[]` arrays that are easy to swap, a count that must agree with a later `setInputGates` call, and three setters that leave the gate half-built and its fields non-final.

**Proposed builder:**
```java
LogicGate gate = LogicGate.builder(0)                 // gateIndex
    .function(LogicGate.AND)                          // op (6.20); .function(LongBiPredicate) for a custom gate
    .output(TerminatingSignalProcessor.get())
    .filterBinding(0, 0)                              // filterIndex → signalAdapterIndex
    .filterBinding(1, 1)
    .timer(new TimeoutTimer(new DurationTimer(5_000L)))   // timers do not hold the gate (2.2)
    .counter(0, 0, 1L, ConditionalSignalCounter.atLeast(3))   // on input 0: counterIndex 0, matched bit 1L (2.1)
    .reversionOutput(VetoSignalProcessor.get())
    .build();
```

**API.** `LogicGate.Builder` is a `public static final` nested class of `LogicGate`. Every method but `build` returns the builder.
```java
public static Builder builder(int gateIndex)

public Builder function(int op)                       // AND, OR, XOR, XNOR, NOR or NAND (6.20)
public Builder function(LongBiPredicate custom)       // op becomes CUSTOM
public Builder filterBinding(int filterIndex, int signalAdapterIndex)   // one direct input per call; bit order is call order
public Builder inputGates(int count)                  // number of child gates; their bits follow the filter bits (2.4). Default 0
public Builder output(SignalProcessor output)
public Builder reversionOutput(SignalProcessor reversionOutput)         // default null
public Builder timer(PropagationTimer timer)                           // default null
public Builder counter(int input, int counterIndex, long matchedBit, LongPredicate constraint)   // an input counter (2.1)
public Builder revertable()                           // forces statusCanRevert to true
public LogicGate build()
```
- `counter`: `input` is the 0-based position of a `filterBinding` call; `counterIndex` and `matchedBit` are the counter's constructor arguments (2.1). The single-gate builder does not know the sequence's other counters, so the caller supplies both; the circuit builder (7.2) derives them.
- There is no `matchedBit` method: a gate's matched bit is assigned by its circuit (2.3).
- `statusCanRevert` is true when the op is XOR, XNOR, NOR or NAND (1.3), or when `revertable()` was called; otherwise false. `revertable()` is for a custom function and for a gate with a revertable child gate, which the circuit builder detects (7.2).
- `allMatched` is the low `filterBinding count + inputGates count` bits.
- The six accessors that the validation of 7.10 and the tests need are added with the builder: `getOp()`, `getPredicate()`, `getReversionOutput()`, `getPropagationTimer()`, `getInputGates()` and `getAllMatched()`. `getOutput()`, `getInputCounters()`, `getFilterIndexes()`, `getSignalAdapterIndexes()`, `isStatusCanRevert()` and `getMatchedBit()` exist already.

**What `build()` does, in this order** (the gate half of the build order of 6.11):
1. Validates (below).
2. Creates the input counters: `new ConditionalSignalCounter(counterIndex, matchedBit, constraint)` for each `counter` call, with no output, in an array with one element per filter binding and null where an input has none; the shared empty array when there is no `counter` call.
3. Constructs the gate through one private constructor that takes every field: `LogicGate(int op, LongBiPredicate predicate, int gateIndex, int[] filterIndexes, int[] signalAdapterIndexes, int nbrOfInputGates, boolean statusCanRevert, SignalProcessor output, SignalProcessor reversionOutput, PropagationTimer propagationTimer, ConditionalSignalCounter[] inputCounters)`. The existing public constructors delegate to it with null, null, null and the empty array.
4. Calls `counter.setOutput(gate)` for each counter it created, and returns the gate.

A gate whose output is counted is built with the counter as its `output`: the caller creates the counter, sets the counter's own output, and passes it to `output(...)`.

**Validation in `build()`** (each failure is an `IllegalArgumentException`; messages in 7.8): a function was given, and a custom one is not null; `output` is not null; `gateIndex`, every filter index and every adapter index are at least 0; there is at least one input and at most 64, counting filter bindings and input gates; each `counter` call names an existing input, at most once per input, with a non-null constraint. The rules that need the rest of the circuit are in the circuit builder (7.10).

**Invariants:**
1. A gate from the builder has the same field values as the same gate built with the public constructor and the setters.
2. Each input counter's `output` is its gate, and `getInputCounters()` has one element per filter input.
3. No gate leaves `build()` without an output.

The builder is asked for by this section (G6 step 4). It exposes everything the earlier phases added to the gate: op, counters, the three timers, reversion output.

**Performance impact:** None. The builder runs at construction time.

### 7.2 LogicCircuit builder — tree-structured composition

**Instructions:** P1, P6, P15

**Current wiring of composite gates** (as `KiePackagesBuilder.buildStepGate` does it): create a leaf gate per pattern, create the parent with the number of input gates, call `parent.setInputGates(...)`, and give each child `new LogicGateOutputSignalProcessor(SignalIndex.of(parent, bit))` as its output. Gate indexes, bit positions and adapter indexes are all assigned by hand. This is the most error-prone part of the API.

**Proposed circuit builder** (`gate` and `filter` are static methods of `LogicCircuit`, statically imported):
```java
LogicCircuit circuit = LogicCircuit.builder()
    .vetoGate(filter(3))                        // absence guard: an event on filter 3 restarts the sequence
    .root(gate(LogicGate.AND)                   // the gate whose match completes the step
        .input(filter(0))                       // root bit 1: directly from filter 0 (2.4)
        .input(gate(LogicGate.OR)               // root bit 2: sub-gate
            .input(filter(1))
            .input(filter(2).counter(ConditionalSignalCounter.atLeast(3))))
        .timer(new TimeoutTimer(new DurationTimer(5_000L))))
    .build();
```
**Tree input reads like the logical expression:** `and(filter0, or(filter1, filter2))`. The wiring is derived, not manually specified.

**What a circuit is.** One main tree of gates whose root feeds the step's output, plus any number of veto trees: side trees whose root's output is `VetoSignalProcessor`, and which are not inputs of the main tree. Every circuit the DSL and the hand-wired tests build today is that shape with veto trees of one single-filter gate (the absence guards). In the engine a veto is any gate whose output is `VetoSignalProcessor`, so the builder takes a gate spec as a veto as well as a single filter: from 7.9 the builder is the only way to build a circuit, and a veto over several filters ("restart once A and B have both been seen") must stay expressible. Any gate of the tree may carry a reversion output and either a timer or an output counter, not both (7.10, rule C6); any filter input may carry an input counter. A leaf gate per pattern, which some hand-wired tests use, is `gate(LogicGate.AND).input(filter(n))` as a child.

**API.** Three `public static final` nested classes of `LogicCircuit`: `Builder`, `GateSpec` (one gate of the tree, not yet built) and `InputSpec` (one direct filter input). Every method but `build` and the two `next...` getters returns its receiver.
```java
// LogicCircuit
public static Builder   builder()                                              // builder(0, 0, 0)
public static Builder   builder(int firstGateIndex, int firstAdapterIndex, int firstCounterIndex)
public static GateSpec  gate(int op)
public static GateSpec  gate(LongBiPredicate custom)
public static InputSpec filter(int filterIndex)

// InputSpec
public InputSpec counter(LongPredicate constraint)            // an input counter on this filter input (2.1)

// GateSpec
public GateSpec input(InputSpec filter)
public GateSpec input(GateSpec child)
public GateSpec timer(PropagationTimer timer)
public GateSpec reversionOutput(SignalProcessor reversionOutput)
public GateSpec outputCounter(LongPredicate constraint)       // a counter between this gate and what it feeds (2.1); on a revertable gate, a tree root only (7.10, C7)
public GateSpec revertable()                                  // for a custom function

// Builder
public Builder root(GateSpec root)                            // required, exactly once
public Builder output(SignalProcessor rootOutput)             // what the root feeds; default TerminatingSignalProcessor.get()
public Builder vetoGate(GateSpec vetoRoot)                    // a veto tree: the root's output is VetoSignalProcessor.get(); any number of calls
public Builder vetoGate(InputSpec filter)                     // vetoGate(gate(LogicGate.AND).input(filter))
public LogicCircuit build()                                   // build(first...) with the values given to builder(...)
public LogicCircuit build(int firstGateIndex, int firstAdapterIndex, int firstCounterIndex)   // for a caller that knows the start only now: Sequence.Builder (7.3)
public int nextGateIndex()                                    // after build(): the first index not used, for the next step's circuit; before build(): the first... value
public int nextAdapterIndex()
public int nextCounterIndex()
```
Gate, adapter and counter indexes are numbered across a whole sequence, because each indexes an array of the sequence's memory. The three `first...` arguments say where this circuit's numbering starts and the three `next...` getters where it ended; a caller building several steps passes one circuit's `next...` values to the next circuit's `builder(...)`. That threading is for a caller that numbers by hand. A sequence built with `Sequence.Builder` gives it the circuit *builders*, through `step(LogicCircuit.Builder)`, and the sequence builder does the numbering (7.3); rule S4 (7.10) rejects a sequence whose indexes overlap or leave a gap, however its circuits were numbered. A hand-assigned index is what this builder exists to remove, so the common path has none.

**Built once.** `build` (either form) may be called once on a `Builder`; a second call throws `IllegalStateException`. A `GateSpec` or `InputSpec` belongs to the one `build` that used it: `build` marks each spec it reaches as built, and a builder that reaches a spec already built rejects it (rule C1). The computed indexes may therefore be kept on the specs. An `InputSpec` is used in one place only. A `GateSpec` object may be passed to `input(...)` of more than one gate: that is fan-out, one gate feeding several parents, which the unrolled `LogicGateOutputSignalProcessor` of 1.1 exists for. The gate is built once, and its output is one `LogicGateOutputSignalProcessor` over all of its parents' bits. Fan-out is a capability of the original (its processor took `SignalIndex...`), restored by 1.1, and after 7.9 this builder is the only way to use it; the DSL does not produce it.

**Fan-out delivery order (decided).** The processor delivers to its constructor arguments last to first, for any number of targets (1.1). The builder passes the `SignalIndex` arguments in descending order of the parents' gate indexes, so a match, and a reversion through `clearParentBit`, reaches the parents in ascending gate-index order: the order of the circuit's gate array, in which a parent that is itself below another parent comes first.

**Numbering and ordering rules.** They reproduce what `KiePackagesBuilder` produces today, so that moving it onto the builder changes no index:

| What | Rule |
|---|---|
| Bit order within a gate | direct filter inputs first, in `input` call order (bits 1 to `d`); then child gates, in `input` call order (2.4). For a built-in function the order of `input(filter)` and `input(gate)` calls relative to each other does not matter. A custom function reads the bits, so for a gate created with `gate(LongBiPredicate)` the calls must already be in bit order: `input(InputSpec)` after `input(GateSpec)` on such a gate throws `IllegalStateException` at that call, and the builder never reorders the inputs of a custom gate |
| Adapter indexes | one per filter input, starting at `firstAdapterIndex`: the veto trees in `vetoGate` call order, then the main tree; each tree depth-first in `input` call order as written (a child gate's filters are numbered where the child appears) |
| Gate indexes | starting at `firstGateIndex`: the veto trees in call order, then the main tree; each tree in post-order (a gate after all of its child gates; child gates in `input` call order). A veto over a single filter is a tree of one gate, so today's circuits keep today's numbers. A gate with several parents, in one tree or in two, is numbered where it is first reached, and its filters take their adapter indexes there |
| Gate array of the circuit | in gate-index order. This is the activation order of the step (`LogicCircuitStep.activate`) and the order in which `LogicCircuit`'s constructor assigns matched bits (2.3): veto trees first, children before parents, the main root last |
| Counter indexes | starting at `firstCounterIndex`, in gate-array order; within a gate, its input counters in filter-bit order, then its output counter |
| Counter matched bits | `1L <<` the counter's position in that same order, counted from 0 within the circuit (2.3) |
| `statusCanRevert` | true when the op is XOR, XNOR, NOR or NAND, when `revertable()` was called, or when any child gate of the gate is revertable; otherwise false. The third case is `KiePackagesBuilder`'s rule today |

**What `build()` does, in this order** (the circuit half of the build order of 6.11):
1. Validates (7.10) and computes every index and every `statusCanRevert` by the rules above. Nothing is constructed yet.
2. Constructs every gate of the circuit, the veto trees' and the main tree's, in one pass in descending gate-index order, which is every parent before its children, including a child with several parents in one tree or in two (decided at 7.2: constructing the veto trees first could not build a gate shared by two trees).
3. Gives each gate its output as it is constructed. The main root's `output` is the builder's `output`; the root of a veto tree's is `VetoSignalProcessor.get()`; a child's is `new LogicGateOutputSignalProcessor(SignalIndex.of(parent, d + k + 1))` for the `k`-th child gate (0-based) of a parent with `d` filter inputs, with one `SignalIndex` per parent, in descending order of the parents' gate indexes; one `GateSpec` given twice to one parent gets its two targets in descending bit order. When a gate has an output counter, the counter is created first with that processor as its output, and the counter is the gate's `output`. Each gate is built with `LogicGate.builder` (7.1), which creates the gate's input counters.
4. Calls the package-private `wireInputs(LogicGate[])` on each gate that has child gates, with the children in `input` call order. `wireInputs` is added to `LogicGate` by this section; it assigns `inputGates` and throws `IllegalStateException` on a second call.
5. Constructs the `LogicCircuit` from the gate array, which enforces the bounds of 64 gates and 64 counters and assigns the matched bits (2.3).

**`KiePackagesBuilder` moves onto the builder.** `buildStepGate` returns a `LogicCircuit.GateSpec` and constructs no gate: a pattern child becomes `filter(filterIndex)`, a composite becomes `gate(op)` with its children as inputs, and an XOR composite gets `.reversionOutput(VetoSignalProcessor.get())`. It still builds each pattern, adds it to `filters` and binds its variable, in the same traversal order as today, so slots do not change. `buildSequenceElement` holds the sequence's three running indexes, and for each step creates `LogicCircuit.builder(nextGate, nextAdapter, nextCounter)`, adds `.vetoGate(filter(i))` for each absence pattern, calls `.root(spec)` after adding `.timer(new TimeoutTimer(...))` to the spec of a `within` step, builds, and reads the three `next...` values back. From 7.3 it gives the circuit builders to the sequence builder and holds no index. The `gateCounter` and `signalAdapterCounter` arrays, `setInputGates`, `setOutput`, `setReversionOutput` and `setPropagationTimer` are no longer used by `KiePackagesBuilder`.

**Invariants:**
1. For every sequence the DSL can express today, the gates, their indexes, their bit positions, their order in the circuit and their adapter indexes are the same before and after `KiePackagesBuilder` moves onto the builder.
2. A child gate's `output` routes to the bit of its parent that the bit-order rule gives it.
3. `inputGates` of a gate holds its child gates and nothing else, and is assigned once.
4. A second circuit built from the first one's `next...` values shares no gate, adapter or counter index with it.
5. The root of a veto tree is not an input of any gate, and its output is `VetoSignalProcessor.get()`. `vetoGate(filter(n))` builds the same gate, with the same indexes, as `vetoGate(gate(LogicGate.AND).input(filter(n)))`.
6. A gate given as an input to several parents is one gate with one output processor; its match sets its bit in every parent, its reversion clears the bit in every parent, and both reach the parents in ascending gate-index order.
7. The inputs of a gate with a custom function have the bits their `input` calls were written in.
8. A builder builds once, and a spec is built once.

**Tests:** one per invariant. For 5: a veto tree of an AND gate over two filters restarts the sequence after an event on each and not after an event on one. For 7: on a custom gate, `input(filter)` after `input(gate)` throws at the call. For 8: a second `build()` throws; a second builder given a spec the first one built throws. For 6: a revertable sub-gate that is an input of two parent gates; after it matches, both parents hold its bit; after it reverts, neither does; the processor's targets are in descending order of the parents' gate indexes.

### 7.3 Sequence builder — fluent step composition

**Instructions:** P6, P11, P15

**Current construction:**
```java
Sequence seq = new Sequence(0, Step.of(circuit1), Step.of(circuit2));
seq.setFilters(new Pattern[]{bpattern, cpattern});
seq.setController(new TimeoutController(new DurationTimer(10_000L)));
```

**Proposed builder:**
```java
Sequence seq = Sequence.builder(0)                   // sequence index
    .label("payment-flow")                           // optional, diagnostics only (7.6)
    .step(circuit1)                                  // step 0: logic circuit
    .step(circuit2)                                  // step 1: logic circuit
    .step(subSequence)                               // step 2: sub-sequence
    .action(sm -> recordMetric(sm))                  // step 3: action (auto-advances)
    .onStart(sm -> initState(sm))                    // lifecycle callback (3.5)
    .onEnd(sm -> finalise(sm))                       // lifecycle callback, once per pass
    .loop(sm -> sm.getCount() < 2)                   // three passes: the predicate sees the passes already ended (3.3)
    .completeWithin(new DurationTimer(30_000L))      // whole-sequence deadline; covers the whole loop (3.4)
    .filters(bpattern, cpattern)
    .build();
```

**API.** `Sequence.Builder` is a `public static final` nested class of `Sequence`. Every method but `build` returns the builder. Steps are added in call order.
```java
public static Builder builder(int sequenceIndex)

public Builder label(String label)                          // diagnostics only; default null
public Builder step(LogicCircuit.Builder circuit)           // built by build(), numbered after the steps before it → LogicCircuitStep
public Builder step(LogicCircuit circuit)                   // Step.of(circuit)        → LogicCircuitStep; the caller numbered it (7.2)
public Builder step(Sequence child)                         // Step.of(child)          → SequenceStep (3.2)
public Builder step(StepFactory factory)                    // any step; the way to add one with its own failure handler: step(Step.of(circuit).onFail(handler)) (3.8, 3.9)
public Builder action(Consumer<SequenceMemory> action)      // Step.of(action)         → ActionStep (3.6)
public Builder aggregate(Sequence child)                    // Step.aggregate(child)   → AggregatorStep (3.7)
public Builder onStart(Consumer<SequenceMemory> onStart)    // 3.5
public Builder onEnd(Consumer<SequenceMemory> onEnd)        // 3.5; for an aggregated child, the aggregation callback
public Builder recordsEvents()                              // 3.7
public Builder outputSlot(int slot)                         // 3.7; default -1
public Builder loop(Predicate<SequenceMemory> predicate)    // 3.3
public Builder completeWithin(Timer timer)                  // 3.4
public Builder filters(Pattern... filters)                  // the root only: every pattern of the node, in slot order
public Sequence build()
```
- A child that is aggregated is built first, with `.recordsEvents()`, `.outputSlot(n)` and its aggregation callback as `.onEnd(...)`; the parent adds it with `.aggregate(child)`. `AggregatorStep`'s constructor rejects a child built without the first two (3.7).
- A child sequence is built without `filters(...)`: the slot list belongs to the node and only the root lists the patterns (4.5).
- Controller composition, decided in `build()`: neither `loop` nor `completeWithin` → `DefaultController.getInstance()`; `loop` only → `new LoopController(predicate)`; `completeWithin` only → `new TimeoutController(timer)`; both → `new CompositeController(new LoopController(predicate), new TimeoutController[]{ new TimeoutController(timer) })`.
- `build()` validates (7.10) and then calls one private constructor that takes every field: `Sequence(int sequenceIndex, String label, Pattern[] filters, SequenceController controller, Consumer<SequenceMemory> onStart, Consumer<SequenceMemory> onEnd, boolean recordsEvents, int outputSlot, StepFactory[] stepFactories)`. The existing public constructors delegate to it. The private constructor used by `clone()` carries `label` as well. 7.6 adds `String[] stepLabels` and 7.10 adds `boolean completesWithoutEvent` as further arguments of this constructor and of the one `clone()` uses; from 7.9 the `clone()` constructor also takes `controller` and `filters`, which `clone()` assigns after construction until then.
- `step(LogicCircuit)`, `step(Sequence)`, `action(...)` and `aggregate(...)` are shorthand for `step(Step.of(...))` and `step(Step.aggregate(...))`, with the default failure handler. There is no builder method for the handler itself: it belongs to the factory (3.8). `StepFactory` gets the public getters `getType()`, `getCircuit()` and `getSequence()`, so that the validation of 7.10 treats a step given as a factory like one given directly.
- `Sequence` gets `getController()` and `getLabel()`, for tests and messages.
- **The sequence builder numbers its circuits.** `build()` takes the steps in order with three running indexes, for gates, adapters and counters, all starting at 0. A step given as a `LogicCircuit.Builder` is built there with `circuitBuilder.build(gate, adapter, counter)`. After every circuit step, built there or given built (directly or inside a `StepFactory`), each running index advances by what that circuit holds: its number of gates, of adapter indexes and of counters (counted as 2.1 sizes the counter memory). A child sequence has its own memory and its own numbering and does not advance them. Rule S4 (7.10) then checks the result. `Sequence.Builder.build()` may be called once; a second call throws `IllegalStateException`.
- A circuit step that needs its own failure handler is given built, as `step(Step.of(circuit).onFail(handler))`, and is numbered by its caller with `LogicCircuit.builder(first...)`; S4 checks it like any other.

`KiePackagesBuilder.buildSequenceElement` builds its sequence through this builder: `.step(circuitBuilder)` per step, dropping the three running indexes it held since 7.2, `.completeWithin(new DurationTimer(deadlineMillis))` when the sequence has a deadline, `.filters(...)`. It no longer calls `setFilters` or `setController`.

**Invariants:**
1. Steps are in call order, whatever their kinds.
2. The controller is exactly the one the composition table gives.
3. A sequence from the builder behaves as the same sequence built with the public constructor and the setters.
4. Circuits given as builders get the indexes they would get from hand threading with `builder(first...)` and the `next...` getters: no index of `KiePackagesBuilder`'s sequences changes when it moves from one to the other.

The name `completeWithin` matches the DSL (4.6). There is no `.then()` alias: one name per operation.

### 7.4 State machine lifecycle — explicit state documentation

**Instructions:** P15

The state machine has two states, encoded as `int step` relative to `steps.length`:

| State | Encoding | Reached by |
|---|---|---|
| ACTIVE | `0 <= step < steps.length` | `start`; `next` to a further step; a loop pass or a veto restart back to step 0 |
| FINISHED | `step == steps.length` | completion (`Sequence.complete`), and every `abort`: failure (with the default failure handler, 3.9), stop, left-tuple delete or update. A session reset discards the memories without an abort (3.1, "Session reset") |

"Finished" is tested in several places as an unnamed comparison. Add one named method, `public boolean isFinished() { return step == sequence.steps.length; }` on `SequenceMemory`, and use it at the two places that ask the question after Phase 3: `Sequence.abort` and `DefaultController.restart` (each deactivates the current step only when the memory is not finished). `DefaultController.next` keeps its comparison: it tests the step it has just advanced to, not whether the sequence had finished. `Sequence.fail` keeps its comparison too: there `steps.length` means the end of a pass, not a finished sequence (3.9). `SequenceTimerAction.execute` has none since 3.1. The encoding has two overlaps. (1) From the moment `next` advances past the last step until `complete`, or a loop's next pass, the step reads `steps.length` while the sequence is still on the stack with its deadline armed, and `isFinished()` is true inside `onEnd` and a loop predicate. (2) `Sequence.start` calls `onStart` before `controller.start` sets the step to 0, so on a memory that has run before (a left-tuple update, or a parent that activates the same child again) the step reads `steps.length` and `isFinished()` is true while `onStart` runs (found in 7.4; the original set the step to 0 first). Chunk 7.13 restores the original order (decision of 2026-12-30), which removes the second; it deletes the second from the lifecycle document, which states both until then. No enum is introduced: the `int` is the register.

**Where the diagram lives:** `docs/sequencing-lifecycle.md` holds the two-state table above and one line per transition with the method that performs it: start (`Sequence.start`, then `controller.start`), next step (`DefaultController.next`), loop pass (`LoopController.end`), veto restart (`DefaultController.restart`), completion (`Sequence.complete`), failure (`Sequence.fail`, then the current step's failure handler, whose default calls `Sequencer.stop`), and abort (`Sequence.abort`, reached from `Sequencer.stop` and `SequenceStep.deactivate`). `Sequence.java` gets a one-line pointer above the class declaration, `// Lifecycle: docs/sequencing-lifecycle.md`. Hard Rule 3 keeps multi-line diagrams out of the source.

### 7.5 Consistent naming — resolve original/PR inconsistencies

**Instructions:** P14 and Hard Rule 4

| Current | Decision | Why |
|---------|----------|-----|
| `TerminatingSignalProcessor.MATCH` (PR, private field) | Keep | The field is private and reached only through `get()`. Renaming it changes nothing a caller can see (Hard Rule 4) |
| `VetoSignalProcessor.INSTANCE` (PR, private field) | Keep | Same |
| `consume()` on SignalProcessor | Keep | PR renamed from `propagate` — `consume` is better because the signal is consumed (processed and not passed through unchanged) |
| `isLogicGateMatched` / `setLogicGateMatched` | Keep | The array they wrapped is gone after 2.3; the accessors keep their names so that every later section of this plan stays valid |
| `getData()` / `setData()` (PR) in SequenceMemory | Keep | The PR's slot-indexed model |
| `clearData()` (PR) | Keep | Needed for restart; clears owned slots only after 4.5 |
| `TimeoutController`'s DSL name | `completeWithin` everywhere (DSL and builder) | One name for the whole-sequence deadline; `within` is the per-step form |

This section therefore has no renames to perform. It is kept as the record of the decisions.

### 7.6 Step naming in DSL — human-readable step labels

**Instructions:** P1, P6

**Current:** Steps are anonymous positional array elements.

**Proposed:** Optional step labels for diagnostics and debugging:
```java
Sequence.builder(0).label("payment-flow")
    .step("await-payment", circuitBuilder1)        // LogicCircuit.Builder, unbuilt: the sequence builder numbers it (7.3)
    .step("validate", circuitBuilder2)
    .step("confirm", circuitBuilder3)
    .build();
```

Labels stored as `private final String[] stepLabels` on Sequence (one element per step, null for a step added without a label), with `getStepLabels()` — not on Step (Step is per-class, Sequence is per-instance). The builder gets `step(String label, LogicCircuit.Builder circuit)`, `step(String label, LogicCircuit circuit)`, `step(String label, Sequence child)` and `step(String label, StepFactory factory)`; the first is numbered by the sequence builder exactly as `step(LogicCircuit.Builder)` is (7.3). `stepLabels` is a further argument of the private constructors of 7.3. Used in `Sequence.toString()` and in the sequence builder's error messages (7.8). No runtime cost on the signal path — labels are never read during signal processing.

### 7.7 Filter naming — connect filters to event types

**Instructions:** P1, P6

**Current:** Filters are referenced by integer index. When debugging a gate with `filterIndexes = {0, 2, 5}`, you need to mentally map indices to event types.

**Proposed:** `DynamicFilterProto` stores `private final String label` with `getLabel()`, set by a second constructor that takes it as a third argument; the existing two-argument constructor passes null. `PhreakNodeFactory.buildSequenceNode`, the one place that creates a proto, passes the class name of the pattern's object type (`patterns[i].getObjectType().getClassName()`). `DynamicFilter` gets a `toString()` that returns `"DynamicFilter{" + label + "}"`, reading the label from a `final String label` field copied from its proto. That is the label's one use: the builders run before any proto exists, so their messages name a filter by its index. Not accessed during signal processing.

### 7.8 Error messages in builders — fail fast with context

**Instructions:** P15

All builders validate at `build()` time and throw `IllegalArgumentException`. A message names what the throwing builder knows, and no more: a gate builder knows its gate index; a circuit builder knows its gates; only the sequence builder knows the sequence and the step. Each message starts with one of three prefixes:

| Builder | Prefix | Example |
|---|---|---|
| `LogicGate.Builder` | `"LogicGate[" + gateIndex + "]: "` | `LogicGate[0]: no inputs` |
| `LogicCircuit.Builder` | `"LogicCircuit: gate[" + gateIndex + "] "`, or `"LogicCircuit: "` for a rule about the whole circuit | `LogicCircuit: gate[2] has both a timer and an output counter` |
| `Sequence.Builder` | `"Sequence " + name + ": "`, or `"Sequence " + name + ", step " + i + ": "` for a rule about one step | `Sequence 'payment-flow', step 2 ('validate'): gate[5] reads filter 9 but the node has 4 filters` |

`name` is the label in single quotes, or the sequence index when there is no label. A step is named by its index, followed by its label in parentheses and single quotes when it has one (7.6). An exception thrown by a gate or circuit builder is not caught and re-worded by the sequence builder, including for a circuit the sequence builder builds itself: the circuit builder's message already names the gate. A builder used wrongly rather than given a wrong topology (a second `build()`, or a filter input after a gate input on a custom gate) throws `IllegalStateException`, with the same prefix.

S4 (7.10) names the step where the bad index is found; S2's checks of a child sequence name the root's step that holds the child. C2's messages, thrown by `LogicCircuit`'s constructor, count as the circuit builder's and carry its prefix (`"LogicCircuit: supports at most 64 gates; got " + n`, likewise counters): from 7.9 the constructor is reached only through the builder. `AggregatorStep`'s constructor message, which `Sequence.Builder.build` lets through, is a step constructor's rule and is not prefixed.

This makes misconfiguration diagnosable at build time, not at runtime as a silent wrong result.

### 7.9 Immutable gate topology — freeze after build

**Instructions:** P6

Once a Sequence is built, its entire gate topology (gates, circuits, steps, controllers) should be immutable, and the builders should be the only way to build one.

**Removed:** `setOutput`, `setPropagationTimer`, `setInputGates`, `setReversionOutput` and `setInputCounters` on `LogicGate`; `setController` and `setFilters` on `Sequence`. `ConditionalSignalCounter.setOutput` stays, because the counter cycle needs it (6.11), and becomes package-private: the two builders that call it are in its package.

**Made final:** the six fields of the "Final from 7.9" table of 6.11 that had setters.

**Constructors.** The public constructors of `LogicGate`, `LogicCircuit` and `Sequence` that nothing calls once the callers are migrated are removed (a private constructor nothing calls is dead code); only those the builders and `clone()` call remain, and they are private. With the setters gone they could only build a gate with no output, or a sequence the validation of 7.10 has not seen; the self-triggering sequence of BUG-7 is rejected only if a sequence cannot be built around the builders. `Step.of(...)`, `Step.aggregate(...)` and the constructors of the step, controller, timer and counter classes stay public: the builders' callers pass timers and predicates, and the sequence builder is in another package from the steps.

**Callers.** `KiePackagesBuilder` is on the builders since 7.2 and 7.3. The hand-wired tests (`PhreakSequencer*Test`, `SequencingReview*Test`, `GatesTest`, `VetoSignalProcessorTest`, `SequenceCloneTest`, `TestMemories`, `ZeroAllocationTest`) and the benchmark sources construct gates, circuits and sequences directly, and are migrated to the builders as part of this section. A migrated test keeps its assertions: it expects the same results, though the form of an assertion may change; where it asserted a gate or adapter index that the circuit builder now assigns differently (7.2 numbers veto gates first and the tree in post-order), the assertion follows the builder's numbering.

The migration makes `real-4ops` and any other hand-built XOR, XNOR, NOR or NAND op gate revertable: the circuit builder sets `statusCanRevert` for those ops (7.2) and has no non-revertable form of them. The engine API installs only the controllers that `loop` and `completeWithin` compose (7.3); a test that needs a custom controller installs it by reflection on the final field (`replaceController`).

**Every test is migrated; none is deleted.** That includes the 2.2 tests of a `TimeoutTimer` on a gate that feeds a parent gate and on a veto gate: the circuit builder accepts those placements (2.2, "A `TimeoutTimer` may be on any gate"; rule C3 of 7.10 is withdrawn). No test written by an earlier section builds a circuit that rule C7 rejects: none puts an output counter on a revertable child gate. The activation-order test of 2.2 puts a `TimeoutTimer` on a gate that matches at activation, which the circuit builder accepts (rule C8 is withdrawn).

The fields that cannot be final are listed in 6.11.

This is both a correctness guarantee (no accidental mutation during signal processing) and a JIT enabler (the JIT can treat the topology as constant).

### 7.10 Topology validation at build time

**Instructions:** P1, P15

**Files:** Builders from Phases 7.1-7.3

**What:** The builders (LogicGate, LogicCircuit, Sequence) validate structural invariants at `build()` time. Each rule throws `IllegalArgumentException` with the message prefix of its builder (7.8). Each rule is checked by the one builder that has the information for it.

**Two definitions,** computed by the circuit builder from its specs, child gates first:
- A gate *matches at activation* when its function is true of the bits its inputs set at activation. A direct filter input sets no bit at activation. A child gate sets its bit when it *propagates at activation*. So: AND, never when it has a direct filter input, otherwise when every child propagates; OR, when any child propagates; XOR, when exactly one child propagates; XNOR, when no child or every input propagates; NOR, when no child propagates; NAND, unless every input propagates; a custom function, its predicate applied to those bits.
- A gate *propagates at activation* when it matches at activation and has no timer that holds the match (`holdsMatch()`, 2.2). A match held by a delay timer is released after time has passed, which is not at activation.

**Rules of `LogicGate.Builder`** (7.1 lists them with the builder): a function, an output, non-negative indexes, at least one input, at most 64 inputs, well-formed counters. "No gate has zero inputs" and "at most 64 inputs per gate" are these.

**Rules of `LogicCircuit.Builder`:**

| # | Rule | Why |
|---|---|---|
| C1 | `root` is called exactly once; the main root and the root of every veto tree are not inputs of any gate, and no spec is the root of two trees; no `InputSpec` object is used twice; no `GateSpec` is reachable from itself through `input(...)`; and no spec was built by an earlier `build` | the circuit is one main tree plus veto trees, with fan-out allowed (7.2), and a spec is built once. Specs are mutable until `build()`, so a cycle can be written (`a.input(b); b.input(a)`); as gates it would propagate without end |
| C2 | At most 64 gates and 64 counters | the matched masks (2.3). `LogicCircuit`'s constructor throws; the builder does not repeat the check |
| C3 | Withdrawn: a `TimeoutTimer` may be on any gate (2.2). The number is kept so that the later rules keep theirs | the rule restricted `TimeoutTimer` to the main root because a timeout action already queued when another timed gate matched would fail a sequence whose gate met its deadline. The timer action now acts only for the gate's current job (2.2, invariant 7), so no placement has that defect (DES-46) |
| C4 | A NOR or NAND gate has a timer that holds the match (`holdsMatch()`: `DelayFromActivatedTimer` or `DelayFromMatchTimer`), or is a child of an AND gate that has another input which is a direct filter or a child gate that does not match at activation (the "positive sibling" of 1.3) | alone it completes its step at once (1.3) |
| C5 | A gate whose output is `VetoSignalProcessor` does not propagate at activation: the root of every veto tree, and the main root when the builder's `output` is `VetoSignalProcessor` | the gate would restart the sequence from inside its own activation, without bound (BUG-7, second half). A `reversionOutput` of `VetoSignalProcessor` is not restricted: a reversion needs an event, and the DSL's `oneOf` over a `noneOrAll` child is a gate that matches at activation with that reversion output |
| C6 | A gate has a timer or an output counter, not both. The main root's output counter is the one given with `outputCounter(...)` or a `ConditionalSignalCounter` given as the builder's `output` | a delay timer holds the match, so matches inside the delay reach the counter as one; a `TimeoutTimer` is cancelled at the gate's first match while the counter still waits (2.2, "A timer and an output counter do not go on the same gate"). An input counter with a timer is accepted |
| C7 | An output counter on a revertable gate (`statusCanRevert`) is allowed only on the root of a tree: the main root or the root of a veto tree | on a child gate the counter stands between the gate and its parent, and a counter does not pass a reversion on (4.7): once the counter has set the parent's bit, the gate can revert and the parent keeps the bit of a gate that is no longer true. On a root the counter's output ends the step or restarts the sequence, and there is no bit to clear. What the counter counts there is the gate's false-to-true transitions (4.6, "`count` over a revertible composite is rejected"; DES-62) |
| C8 | Withdrawn: a `TimeoutTimer` may be on a gate that matches at activation; the step advances at once and the job never fires (2.2). The DSL rejects the form that produces it (4.6) | the job is scheduled and cancelled inside the same `activate` call (2.2, "Activation order"), which is defined and agrees with the timer's meaning: the gate matches within T of its activation. What has no effect is the DSL's `within(d, noneOrAll(a, b))`, where the guard is not applied either, and 4.6 refuses that form (DES-71). The number is kept so that no other rule moves, as for C3 |

The circuit builder also records, as `private final boolean completesAtActivation` on `LogicCircuit` with `isCompletesAtActivation()`, whether the root gate propagates at activation. The sequence builder needs it and cannot recompute it from built gates.

**Rules of `Sequence.Builder`:**

| # | Rule | Why |
|---|---|---|
| S1 | At least one step | BUG-7, first half; the constructor's existing check |
| S2 | When `filters(...)` was called (the root): every filter index of every gate of this sequence and of every sequence below it is less than the number of filters; every `outputSlot` below it is at least the number of filters; no two sequences below it have the same `outputSlot`; and the root itself has none (3.7). A sequence built without `filters(...)` is checked by the root that contains it | a slot index beyond the list aliases another slot (3.7); a child does not know the node's filters |
| S4 | Over this sequence's own circuit steps, the gate indexes are exactly 0 to n-1 with none repeated; likewise the adapter indexes; likewise the counter indexes. A child sequence is checked by its own builder | each indexes an array of the sequence's memory (7.2). Two steps that share an adapter index reuse an adapter bound to another filter, and nothing fails at run time. Circuits numbered by the sequence builder pass by construction; the rule is for circuits given built |
| S3 | A sequence with `loop(...)`, and a sequence one of whose own gates has `VetoSignalProcessor` as `output` or `reversionOutput`, has at least one step that does not complete without an event | otherwise the sequence returns to the same step with no event in between and recurses until the stack overflows |

A step *completes without an event* when it is an `ActionStep`; or a `LogicCircuitStep` whose circuit `isCompletesAtActivation()`; or a `SequenceStep` or `AggregatorStep` whose child sequence has every step completing without an event. The sequence builder records the last as `private final boolean completesWithoutEvent` on `Sequence`, with `isCompletesWithoutEvent()`, so that a parent reads its child's value.

**Not checked, and why:**
- *A sequence that contains itself* cannot be built: a step's child sequence is a constructor argument, so the child exists before its parent. There is no rule and no test for it. A cycle among built gates is impossible for the same reason; the cycle that can be written is among specs, and rule C1 rejects it.
- *At most 64 filters per object type in a node* stays where it is, in `PhreakNodeFactory.buildSequenceNode` (6.13 Tier 1): object types are resolved there.

**Known limitations (accepted at 7.10; confirmed by the project lead 2026-12-30: left until a direct builder user or a DSL extension can reach one).** The rules above are built to their text and do not guard the following. None is reachable from today's DSL or 4.6's, and the DSL layer could not guard them; only a direct caller of the builders reaches them.
- "Propagates at activation" ignores output counters. A veto XNOR over a counted, non-revertable custom child is accepted and restarts without bound; a root whose counter is false at 1 counts as propagating (C5 rejects `vetoGate(XNOR(f).outputCounter(atLeast(2)))`, and the counted XNOR root of C7's accepted test reads `isCompletesAtActivation()` true).
- C5 (main root) and S3 compare an output with `VetoSignalProcessor` literally, and miss a veto behind a counter.
- C4 with several parents: a NOR or NAND gate passes when one of its parents is a qualifying AND gate, so a NOR that also feeds an OR passes.
- A revertable gate with a delay timer (`DelayFromActivatedTimer` or `DelayFromMatchTimer`) and a veto reversion output is accepted (left to 7.10 by 2.2).

No guard is added for these without a decision of the project lead (`SEQUENCING-RETURN-TO.md`, item 12).

**The DSL already enforces part of this.** `ViewPatternBuilder` rejects a sequence whose last step has no positive trigger, a leading absence guard, consecutive guard-only steps with no positive step after them, and a `oneOf` whose children match at activation (`hasPositiveTrigger`, `validateActivationMatching`). Those checks know only today's step types; 4.6 extends them to `action`, `subsequence`, `aggregate` and `count`. The rules above are the engine-level counterpart, for sequences built without the DSL. No DSL form reaches a rule of this section. `within(d, noneOrAll(a, b))` puts a `TimeoutTimer` on a gate that matches at activation, which the circuit builder accepts (C8 is withdrawn); the DSL refuses it itself (4.6, "`within` over a step that matches on activation is rejected"), and the one existing test that builds it is changed in 4.6c.

**Acceptance:** `SequencingReviewReproducerTest.bug7_selfTriggeringStepIsRejectedBeforeItStarts`, with its `@Disabled` removed and its body rewritten on the builders: it builds an XNOR gate over one filter as the root of a circuit whose output is `VetoSignalProcessor`, and asserts that `LogicCircuit.Builder.build()` throws (rule C5). The test as written constructs the gate, circuit and sequence with constructors and setters, which run no validation. One test for each of C1, C4, C5, C6, C7, S1, S2, S3 and S4 that the rule rejects (C2 is tested where its two bounds are written, by the 65-gate test of 2.3 and the 65-counter test of 2.1b, which 7.9 migrates to the builders; 7.10 adds a builder-level case of each), and for C4, C5, C6, C7, S3 and S4 one that the permitted form is accepted: for C7, an XNOR gate with an output counter is rejected as a child of an AND gate and accepted as the main root, where `atLeast(2)` completes the step when the gate has matched, reverted and matched again; a NOR gate with a `DelayFromActivatedTimer`; a NOR gate under an AND with a filter sibling; an XOR gate over an XNOR child with `VetoSignalProcessor` as its reversion output; a gate with a `TimeoutTimer` whose filter input has an input counter; a looping sequence of two action steps is rejected; a looping sequence of an action step and a pattern step is accepted and runs; two circuits given to the sequence builder as builders. For the withdrawn C3, four accepted forms: a `TimeoutTimer` on a child gate, on a veto root, on a child gate of a veto tree, and on the main root. For the withdrawn C8, one accepted form: a circuit whose root is an XNOR gate over two filters with a `TimeoutTimer` builds, its step advances at activation, and no job is scheduled.

**Performance impact:** Zero — validation runs once at construction time. No runtime cost.

### 7.11 Thread-safety documentation

**Instructions:** none: documentation only

**What:** The sequencing engine assumes single-threaded access per SequenceMemory instance. This is not documented and not enforced.

**Add** one class-level Javadoc comment to each of five classes, with exactly this text. No annotation is used: `@NotThreadSafe` would add a dependency, and no field gets its own comment.

| Class | Javadoc |
|---|---|
| `Sequence` | `/** Immutable after build. Its state for one left tuple is a SequenceMemory. */` |
| `Sequence.SequenceMemory` | `/** Not thread-safe: one per left tuple, confined to the thread that evaluates the session. */` |
| `SequencerMemoryImpl` | `/** Not thread-safe: one per left tuple, confined to the thread that evaluates the session. */` |
| `SequenceNode.SequenceNodeMemory` | `/** Not thread-safe: confined to the thread that evaluates the session. */` |
| `DynamicFilter` | `/** Not thread-safe: shared by every left tuple of the node, with its adapters and cached beta context; confined to the thread that evaluates the session. */` |

The plain fields these comments cover are the node memory's delivery count, epoch and mark (1.6), its per-alpha-adapter count of deliveries in progress, which the filters read (1.6), the adapter array with its size and its freed slots (6.1), `activeFilterMask`, `matchedMask` and the cached `ContextEntry` of 1.2. Where a class already has a class-level Javadoc, the sentence is added to it as its last sentence.

A class-level comment of one or two lines is within Hard Rule 3: it states a constraint the code cannot show.

**The rule as it holds today.** Everything that touches one sequence node's memory, its filters and the sequence memories registered on them (deliveries, timer actions, and the evaluation of the node for its left tuples) must run on one thread at a time. A delivery inside a delivery (1.6) is on the same thread and is not an exception to this. Where the rule holds and where it does not:
- *A session that is not thread-safe, driven by one thread with the pseudo clock:* it holds. With the real-time timer service it does not: `ThreadUnsafePropagationList.addEntry` runs a timer action on the timer's thread while the session's thread may be delivering. The same is true of the engine's timer nodes, and such a session is not used with a real-time clock.
- *A thread-safe session, without parallel execution:* it holds for `fireAllRules` and `fireUntilHalt`. Inserts are queued and delivered by the thread that is firing, a timer action that arrives while the session is firing is queued behind them, and one that arrives while it is not firing takes the session's execution state before it runs (2.2). Under `ParallelExecutionOption.PARALLEL_EVALUATION` the rules of different partitions are evaluated on different threads, but a sequence node belongs to one rule's path and one partition, and no delivery runs during that evaluation.
- *One overlap exists in a thread-safe session.* `ConcurrentExecutionStateMachine.toExecuteTask` does not wait when the state is already `EXECUTING_TASK`. A query, which flushes the propagation list in that state (`StatefulKnowledgeSessionImpl.internalGetQueryResult`, `openLiveQuery`), can therefore deliver events on one thread while a real-time timer action runs on another. The engine's timer nodes are exposed to the same overlap. This plan does not change it.
- *`ParallelExecutionOption.FULLY_PARALLEL`:* the rule does not hold, and nothing rejects the configuration before 7.12. `KnowledgeBaseImpl.checkParallelEvaluation` disables parallel evaluation for agenda groups, activation groups, salience and queries, and has no case for a sequence. Two things then put two threads on one node memory: a timer action is added to the propagation list of partition 0 whatever the node's partition (`CompositeDefaultAgenda.addPropagation`), and a repartition of a rule's left chain (`BetaNode.setPartitionId`, `LeftTupleSource.setPartitionIdWithSinks`) does not reach the node's alpha adapters, which keep the partition they were built with and are then queued on another partition's agenda than the one that evaluates the node. With two inserting threads the two walks of an event of two object types can also be separated by another event's walk, which the mark of 1.6 does not allow for.

**Decided (2026-12-30): a KieBase that contains a sequence refuses `FULLY_PARALLEL`.** One more case in `KnowledgeBaseImpl.checkParallelEvaluation`, calling `disableParallelEvaluation` with a message naming the rule, when the rule's condition tree contains a `Sequence`, as it does for a query. `PARALLEL_EVALUATION` keeps the rule above and is not refused, if the existing mechanism can keep it while refusing `FULLY_PARALLEL`; if it can only disable parallel execution as a whole, as for a query, that is what it does. Chunk 7.12.

**Performance impact:** Zero — documentation only.

---

## Implementation Order

Recommended execution sequence (dependencies flow downward). The Work Breakdown gives the same order chunk by chunk, with each chunk's dependencies; where the two differ, this section governs and the Breakdown is regenerated.

```
Phase 0: Measurement and regression tests first
  0.3 Review reproducer tests and benchmarks onto the implementation branch
  0.1 Benchmark harness and PR baseline
  0.2 Zero-allocation test (alpha path)
       ↓
Phase 1: Foundational Performance and PR defects
  1.5 Timer epochs (BUG-2)
  1.6 Filter mask in place of the active-filter list (6.13 Tier 1; BUG-1)
  1.2 ContextEntry caching, including CombinedConstraint
  1.3 NOR/NAND gates
  1.1 Unrolled switch restoration
  1.4 Comment trim (the redirect audit found nothing to change)
       ↓
Phase 6a: JIT + layout that does not depend on restored capabilities
  6.20 Gate function as an opcode switch
  6.5  Pre-computed signalBitMask (changes the SignalProcessor signature; Phase 2 on is written against it)
  6.6  One getLogicGateMemory() read per method
  6.1  Adapter array in DynamicFilter
  6.21 The adapter holds its filter
  6.12 Autoboxing audit
       ↓
Phase 2: Signal Processing Capability Restoration
  2.3 matchedMask and counterMatchedMask, per-step bound
  2.1 ConditionalSignalCounter, input and output positions
  2.2 Delay timers; timers no longer hold their gate; onMatched
  2.4 Patterns as direct gate inputs
       ↓
Phase 3: State Machine Capability Restoration
  3.1 Stack, Sequencer.start/stop, Sequence.complete/abort/start/fail (BUG-3, BUG-4, BUG-7, BUG-8)
  3.3 Controller interface without defaults, DefaultController, LoopController
  3.5 onStart/onEnd
  3.4 TimeoutController.arm, CompositeController
  3.8 Step interface + StepFactory skeleton + step failure handler (Sequence.fail dispatches to it)
  4.5 Owned slots and per-sequence clearing (needed before the first sub-sequence)
  3.2 SequenceStep (includes 4.4, populateSequences)
  3.6 ActionStep
  3.7 Event history, output slot, AggregatorStep
  3.9 All failure sites through Sequence.fail() and the step's failure handler (routing check and tests)
       ↓
Phase 4: Architectural Alignment
  4.7 clearParentBit on the base class
  4.1, 4.2, 4.3 (tests; the behaviour comes from Phases 2 and 3)
       ↓
Phase 6b: Performance work that depends on restored features
  6.8  Common-case-first consume (needs 2.2 onMatched, 2.3, 4.7, 6.20)
  6.11 final fields, first step: every field no setter assigns
  6.2  Hot-field ordering on LogicGate
  6.15 Beta path factored out of DynamicFilter.assertObject
  6.10 Inlining record from PrintInlining
  6.9  Call-site table in docs/
       ↓
Phase 7: API + UX
  7.1  LogicGate builder
  7.2  LogicCircuit builder; KiePackagesBuilder moves onto it (parents built before children)
  7.3  Sequence builder
  7.10 Topology validation (BUG-7, second half)
  7.6  Step labels
  7.7  Filter labels
  7.8  Builder error messages (needs the labels)
  7.9  Setters removed, constructors private, the remaining fields final; hand-wired tests and benchmarks migrated to the builders
  7.4  Lifecycle document and isFinished()
  7.11 Thread-safety documentation (covers 6.18)
       ↓
Phase 4.6: DSL Layer Extensions
  subsequence, loop, count, action, aggregate
  SequenceContext, the view items and conditions, ViewPatternBuilder validation
  KiePackagesBuilder, SequenceScope, LambdaConsequence
  PatternDSL integration tests
       ↓
Phase 5: Final Performance Validation
  6.14 Zero-allocation test, final run with every path
  5.5 Benchmarks, final run against the baseline of 0.1
  5.1 Hot path object creation audit (includes 5.3, memory layout)
  5.2 Virtual dispatch count verification
  5.4 Original-vs-restored comparison, with measured figures

No implementation work: 3.10 (a statement of what is not done), 6.3 (covered by 6.11), 6.4, 6.7 (superseded by 6.13 Tier 1), 6.16, 6.17, 6.18 (covered by 7.11), 6.19, 7.5 (decisions only)
Not part of this work (future work, analysis kept in 6.13): Tier 2 constraint index, Tier 3 range index, Tier 4 keyed table for beta-constrained steps
```

**Why this order differs from a plain phase sequence:**
- The two reproduced PR defects that need no new capability (1.5, 1.6) go first, so every later chunk is tested on a correct base.
- 6.5 changes a signature that every signal processor implements, so it lands before the counters are written.
- 6.8 and 6.11 depend on what Phase 2 and 4.7 add to `LogicGate`, so they move to Phase 6b.
- 6.11 is in two steps: the fields that setters assign become final in 7.9, once the builders exist and the tests that used the setters have moved onto them.
- 4.5 changes what `clearData()` clears, which the first sub-sequence needs, so it lands with 3.2.
- Final validation comes after the DSL work, so that the last benchmark run covers everything that ships.

Each chunk is a separate commit. The last chunk of each phase is its phase gate (G8-G11).

---

## Test Strategy

For each restored capability:
1. **Functional test** — does it work?
2. **Re-entrancy test** — does the mark of 1.6 handle it, for the event that triggers it and for an event inserted from inside its delivery?
3. **Sub-sequence interaction test** — does it work inside a sub-sequence?
4. **Performance assertion** — the zero-allocation test (0.2) covers its signal path

Test files are in `drools-test-coverage/test-compiler-integration/src/test/java/org/drools/mvel/integrationtests/phreak/sequencing/`. The original's are at the same path in the original: repository `https://github.com/mdproctor/drools`, commit `5fd8820e67c` (on branch `sequentiallogic`; the branch has later commits that were not reviewed, so use the commit).

**Original test classes to port to the PR API** (G5 step 1 names these):

| Original class | Restores | Section |
|---|---|---|
| `PhreakSequencerSignalProcessorCounterTest` | counters, input and output positions | 2.1 |
| `PhreakSequencerSignalProcessorTimerTest` | delay timers. Its `testDelayFromActivation` asserts queue sizes only; the behaviour is defined by 2.2, not by this test | 2.2 |
| `PhreakSequencerSequenceLoopTest` | `LoopController` | 3.3 |
| `PhreakSequencerSubsequenceTest` | `SequenceStep` | 3.2 |
| `PhreakSequencerSubsequenceLoopTest` | loop + sub-sequence | 3.2 (it needs `SequenceStep`) |
| `PhreakSequencerSubsequenceTimerTest` | timer + sub-sequence; a child's deadline stops the whole stack, as the original's tests assert | 3.9 (it needs `SequenceStep`) |
| `PhreakSequencerActionTest` | `ActionStep` | 3.6 |
| `PhreakSequencerAggregatorTest` | `AggregatorStep`, event history, output slot | 3.7 |

**Translations every port needs.** The originals were written against the original's API and test helpers. Each port applies the following, and none of them is a change to what a test asserts (G5):
- *Current step.* `sequencerMemory.getCurrentStep()` does not exist. In a port made before `SequenceStep` exists it becomes the helper `getCurrentStep(sequencerMemory)`; from 3.2 on, the table of 3.2 applies.
- *Event classes.* `new B(i, "b")`, `new C(i, "c")` and `new D(i, "d")` become `new BEvent(i, "b")`, `new CEvent(i, "c")` and `new DEvent(i, "d")`: the patterns of `AbstractPhreakSequencerSubsequenceTest` are on the event classes.
- *Indexes.* The original built every gate with gate index 0 and adapter index 0. Here an adapter is created once per adapter index and stays bound to the gate, bit and filter it was created with, so two steps that share an adapter index share an adapter. Within one sequence the gate indexes and the adapter indexes are renumbered 0 to n-1 with none repeated; a child sequence numbers from 0 again. Rule S4 (7.10) requires the same.
- *The scheduler's queue.* `PseudoClockScheduler.getQueue()` does not exist. An assertion that the queue is empty becomes `getTimeToNextJob() == -1`; an assertion that it holds one job becomes `getTimeToNextJob() == d`, with `d` the time left until that job; an assertion that the head of the queue is cancelled becomes `getTimeToNextJob() == -1`, because the scheduler discards cancelled jobs when it looks for the next one. Each asserts the same number of live jobs as the original.
- *Counters.* `new ConditionalSignalCounter(s, k, c)` becomes `new ConditionalSignalCounter(k, 1L << k, c)` (2.1): the original's first argument is dropped, and in the ported tests, which have one step each, the counter's position among the counters of its step is its index. An input-counter array has one element per filter input (2.1), with the counter at the position of the input it counts and null elsewhere.
- *The event stream.* `sequencerMemory.getEvents()` and `events.size()` become `sequencerMemory.getData()` and its `size()`; an unread local that holds `getSequenceStack()`, and a helper no test calls, are not ported.

**Original test classes not ported, and why:**
- `PhreakSequencerSequenceTimerTest` has two tests of the whole-sequence deadline, `testSequenceTimeout` and `testSequenceComplete`; the PR's `PhreakSequencerTimeoutTest.globalDeadlineExpiresSequenceFails` and `sequenceCompletesBeforeGlobalDeadlineTerminates` cover them (3.4).
- `PhreakSequencerEventsMemoryTest` tests the shared event stream and its bookmarking, which are replaced by slots (Comparison 3.4 item 5) and by the per-pass history of 3.7; the history's own tests are in 3.7.
- `SequenceInRuleTest` wires a sequence into a rule by hand; the PR's `PatternDSLSequence*Test` classes cover the same ground through the DSL.

**Review tests** (0.3): `SequencingReviewReproducerTest`, `SequencingReviewSessionResetTest`, `SequencingReviewPathFlushTest`. All but one are enabled by the three fix commits and must keep passing through every section; the four `bug10_*` tests, the six `bug11_*` tests and the two `bug12_*` tests among them guard the delivery invariant of 1.6, and the twelve `defined_*` tests pin behaviour that is defined and not a defect (1.6, 2.2, 3.1, 3.10). A section that changes what a `defined_*` test pins says so and changes the test in the same chunk; none does today. The one `@Disabled` test, `bug7_selfTriggeringStepIsRejectedBeforeItStarts`, is enabled by 7.10 and is that section's acceptance check.

**New tests for interactions:**

| Test | Section |
|---|---|
| Counter + revertable gate (XOR) | 4.2 |
| Beta constraint + counter | 2.1 |
| `and(oneOf(A, B), C)`: A, B, C restarts | 2.3 |
| NOR + `DelayFromActivatedTimer` | 2.2 |
| `DelayFromMatchTimer` + `LoopController` | 3.3 |
| `CompositeController` (Loop + Timeout): complete, expire, veto | 3.4 |
| Veto during pass two of a loop: count 0 (3.3), a full new deadline (3.4), output slot null (3.7), `onStart` called again (3.5) | 3.3, 3.4, 3.5, 3.7 |
| A counted veto input in a recording sequence: the tolerated events are not in the history | 3.7 |
| `DelayFromMatchTimer`: match, reversion, no second match fails nothing; a timed input gate reset by its parent, per job kind | 2.2 |
| An output counter on a revertable gate: rejected on a child gate, accepted on a root (C7) | 7.10 |
| A `TimeoutTimer` on an XNOR root over two filters: the circuit builds (C8 is withdrawn), the step advances at activation, no job is scheduled | 2.2, 7.10 |
| `within(d, noneOrAll(a, b))`, `within(d, or(noneOrAll(a, b), c))` and `within(d, oneOf(noneOrAll(a, b), c))` are rejected by the DSL; `within(d, and(a, noneOrAll(b, c)))` and `within(d, oneOf(a, b))` are accepted | 4.6c |
| `SequenceContext.getPass()`: `getPass() < 3` makes three passes; the same value in an action, in `onEnd` and in the predicate | 4.6 |
| `getCount()` in the predicate, in `onEnd` and after the loop | 3.3, 3.5 |
| A callback that throws, then a left-tuple delete | 3.5 |
| Veto in a parent while a child is active | 4.1 |
| Left-tuple delete while a child is active | 3.2 |
| Parent step and child's first step on the same filter | 4.3 |
| Child loop pass leaves parent slots | 4.5, written with `SequenceStep` (3.2) |
| Each failure site inside a sub-sequence, with the default failure handler | 3.9 |
| A custom failure handler on a step inside a sub-sequence: called once per failure from each site, with that site's cause and source; a handler that does nothing leaves the step active; a child's handler fails its parent through `getParentSequence` | 3.9 |
| One handler called with `STEP_TIMEOUT` and then `DEADLINE`; a parent's deadline reaching the `SequenceStep`'s handler | 3.9 |
| Fan-out: one sub-gate feeding two parents, match and reversion | 7.2 |
| DSL integration for each restored step type | 4.6 |
