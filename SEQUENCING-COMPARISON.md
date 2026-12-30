# Drools Sequencing: Original vs PR #7346 — Deep Comparison

**Date:** 2026-12-04
**Original:** repository `https://github.com/mdproctor/drools`, commit `5fd8820e67c` (on branch `sequentiallogic`; the branch has later commits that were not reviewed, so use the commit)
**PR:** the head of the pull request, commit `6c60f3cca75` ([incubator-kie#7346](https://github.com/apache/incubator-kie/pull/7346))

**Reviewed:** `SEQUENCING-REVIEW-FINDINGS.md` records the review of these documents against both code bases. Its findings are applied here; finding IDs (ACC-n, DES-n, DOC-n, PERF-n, BUG-n) are cited where a statement rests on one.

---

## How to Read These Documents

There are four documents, plus the review findings. Read them in this order:

1. **`SEQUENCING-COMPARISON.md` (this document)** — what each implementation does well, what the PR removed, and what regressed. Read it in full before writing any code. The key parts are:
   - **"Hard Rules" below** — non-negotiable constraints on all code changes.
   - **Section 3.2** — 12 capabilities from the original that the PR removed. All of them must be restored.
   - **Section 3.4** — 12 PR designs that are better than the original. Do not regress these. Each entry explains why reverting would be a mistake.
   - **Section 3.6** — 3 performance regressions to fix.
   - **Section 3.7** — defects in the PR code that the review reproduced. Each has a failing test and a Plan section.
2. **`SEQUENCING-RESTORATION-PLAN.md`** — the merged design, by phase:
   - **Review Dimensions** — the 17 dimensions (10 performance, 7 design) that every change is evaluated against.
   - **Phase 0** — the defect fixes already made on the PR, the benchmarks and the zero-allocation test, before any other engine change.
   - **Phases 1-5** — restoration, alignment and validation.
   - **Phase 6** — performance improvements that go beyond both implementations.
   - **Phase 7** — API and UX improvements (builders, fluent DSL).
3. **`SEQUENCING-INSTRUCTIONS.md`** — principles P1-P15 and review gates G1-G11, and how they are enforced.
4. **`SEQUENCING-WORK-BREAKDOWN.md`** — the work as 70 chunks (61 work chunks and 9 phase gates), with dependencies and verification steps. Start with chunk 0.3.

**Workflow:**
1. Read all four documents in full
2. Take chunks from the Work Breakdown in dependency order, reading the Plan section each one references
3. Before committing a chunk, pass every gate it lists
4. Performance trumps all other design considerations — if a "cleaner" approach adds allocation or indirection to the hot path, it is wrong

**The goal is the best possible merged design — not loyalty to either the original or the PR.** Where the PR is better, keep it. Where the original had capabilities the PR removed, restore them using the redesigned implementations in the plan (which are often better than the original's approach). Where neither is optimal, the plan describes a new design.

## For the Implementer

### Hard Rules

1. **DO NOT introduce any object creation on the signal hot path.** The path `assertObject → DynamicFilter → SignalAdapter → LogicGate → output → Sequence.next` must have zero `new`, zero lambdas, zero boxing, zero iterators, zero streams. If your change adds any of these, it is wrong regardless of how clean the code looks.

2. **DO NOT replace arrays with collections.** `long[]`, `boolean[]`, `int[]`, `Object[]` are deliberate. Do not replace them with `ArrayList`, `HashMap`, `EnumMap`, or any collection type. Arrays are register files. Collections are heap objects with iteration overhead.

3. **DO NOT add comments that explain what the code does.** Well-named identifiers already do that. Only add a comment when the WHY is non-obvious — a hidden constraint, a subtle invariant, a workaround for a specific bug. Multi-line Javadoc blocks, `<h3>` sections, and `<pre>` diagrams are noise in this codebase.

4. **DO NOT rename things without a semantic reason.** `INSTANCE` → `MATCH`, `propagate` → `consume` — if the rename doesn't reflect a change in what the method does, don't do it. Renames create diff noise that obscures real changes. This applies to future changes. Reversals explicitly recommended in the restoration plan (e.g., Section 7.5) are intentional design decisions, not gratuitous renames.

5. **DO NOT add method indirection.** If a method's only job is to call another method with the same parameters, it should not exist. Every method on the signal path costs inlining budget. HotSpot's `MaxInlineLevel` is 15 on JDK 14 and later (9 before); the limits that bind first are a call site with more than two receiver types, which is not inlined at any depth, and a hot callee over 325 bytecodes (`FreqInlineSize`).

6. **DO NOT use `Stream`, `forEach`, `Collectors`, or any `java.util.stream` API anywhere in the signal processing code.** Stream infrastructure allocates objects (Spliterator, pipeline stages) and defeats JIT inlining. Use indexed `for` loops.

7. **DO NOT use `Consumer<T>`, `Function<T,R>`, `Supplier<T>`, or `Predicate<T>` on the signal dispatch path.** These are boxing wrappers that allocate on every invocation. Use primitive-specialised variants (`LongPredicate`, custom `LongBiPredicate`) or direct calls. The original's `ConditionalSignalCounter` had a `Consumer<SignalStatus>` lambda allocation per signal — that was a bug in the original, not a pattern to follow. Exceptions: `Consumer<SequenceMemory>` for lifecycle callbacks (onStart/onEnd, ActionStep) and `Predicate<SequenceMemory>` on `LoopController` are acceptable because these fire once per sequence activation, step transition or completed pass, not per event. Each is stored in a final field at build time; none is created at run time.

8. **Section 3.4 lists 12 designs from this PR that are demonstrably better than the original. DO NOT regress any of them.** Each entry explains why the design is superior and why reverting would be a mistake. Read the full analysis before modifying any of the listed components.

9. **Section 3.2 lists 12 capabilities that were removed from the original. All of them must be restored.** The restoration plan (`SEQUENCING-RESTORATION-PLAN.md`) specifies how each should be implemented — many have redesigned implementations that are better than the original. Follow the plan, not the original's code.

---

## 1. Architecture Overview

Both implementations share the same fundamental architecture: a bit-indexed state machine integrated into the Phreak evaluation network. Events flow through DynamicFilters → SignalAdapters → LogicGates, where bitmask operations determine step transitions.

The original was designed with a "metal to meta" philosophy: register-indexed arrays instead of object stacks, bitmask arithmetic for routing and evaluation, singleton processors, unrolled switch dispatch, lazy allocation, and aggressive avoidance of object creation and lambdas on hot paths.

---

## 2. File-by-File Comparison

### 2.1 Signal Processing Core

#### SignalProcessor.java (base class)

| Aspect | Original | PR |
|--------|----------|-----|
| `consume()` signature | `consume(SignalStatus, SequenceMemory, ValueResolver)` | `consume(SequenceMemory, ValueResolver)` |
| Indexed overload | `consume(int, SignalStatus, SequenceMemory, ValueResolver)` | `consume(int, SequenceMemory, ValueResolver)` |

**Verdict: IMPROVED.** `SignalStatus` parameter removed from the abstract contract. On the hot path, `SignalStatus.MATCHED` was always passed — it was dead information. Removing it eliminates an enum comparison and parameter push per signal. The PR handles reversion structurally through separate methods rather than threading state through every call.

#### Gates.java (static bitmask predicates)

| Gate | Original | PR | Note |
|------|----------|-----|------|
| `and(a,b)` | `a == b` | `a == b` | Identical |
| `or(a,b)` | `(a & b) > 0` | `(a & b) != 0` | **Bug fix:** `> 0` fails when bit 63 is set (negative long) |
| `xor(a,b)` | `v > 0 && v != b && (v & -v) == 0` | `v != 0L && (v & (v - 1)) == 0L` | **Bug fix:** `(v & -v) == 0` is never true for positive v. PR uses correct power-of-2 test |
| `xnor(a,b)` | identical | identical | — |
| `nor(a,b)` | `(a \| b) == 0` | **Removed** | Capability loss |
| `nand(a,b)` | `(a & b) == 0` | **Removed** | Capability loss |

**Verdict: IMPROVED** on existing gates (two real correctness bugs fixed), but NOR/NAND capability removed.

The original's `nor` and `nand` were themselves wrong. A gate calls `predicate.test(currentMatched, allMatched)`, and `allMatched` is non-zero for any gate with an input, so `(a | b) == 0` is never true: the original `nor` is unsatisfiable. `(a & b) == 0` is true when no input is set, which is NOR, not NAND. No original test calls either. The Plan (1.3) restores the capability with corrected functions, not the original lines (ACC-3).

#### LogicGate.java (core signal evaluation)

**What's preserved:**
- `long allMatched` bitmask with `1L << i` construction
- `long[] gateMemory` register-indexed approach
- `int gateIndex` for register addressing
- `LongBiPredicate` for gate evaluation
- `int[] filterIndexes` and `int[] signalAdapterIndexes` wiring
- `PropagationTimer` interface and `TimeoutTimer`
- `LogicGateJob` singleton
- `resetPrior()` cascade
- `activate()` / `deactivate()` with filter-indexed signal adapter creation

**What's improved:**
- Bounds check: `if (totalInputs > Long.SIZE) throw` — prevents silent overflow for 65+ inputs
- The timer action checks the gate's matched flag before failing. The flag is cleared again on propagation, so this does not cover an action that was queued before the match (BUG-2, section 3.7)
- Job context simplified: removed `Trigger` field and `actionType` discriminator
- Timer dispatch uses `ValueResolver.TimerAction` instead of `AbstractPropagationEntry` — cleaner engine integration
- All `System.out.println` debug statements removed from production paths

**What's genuinely new:**
- `statusCanRevert` flag + `reversionOutput` processor — enables gates whose match status can toggle back (needed for XOR/XNOR semantic correctness)
- `clearInputBit()` method — inverse of consume, allows parent gate to clear a child's contribution
- `VetoSignalProcessor` integration point
- The predicate is evaluated at activation (`activate()`), so a gate that is true with no inputs (XNOR today; NOR and NAND once restored) can complete its step without an event. The original never evaluated at activation

**What's removed:**
- `ConditionalSignalCounter` integration — `inputSignalCounters` field and all counter wiring gone
- `DelayFromActivatedTimer` — delay-from-activation timer strategy (unfinished in the original: `matched()` is empty and the job only fails an unmatched gate, so a match is held and never released; ACC-4)
- `DelayFromMatchTimer` — delay-from-match timer strategy (had `System.out.println("delayed match")`)
- `SignalStatus` parameter from consume — replaced with boolean tracking

**Verdict: MIXED.** Hot path is simpler and faster (no SignalStatus switch). Genuine capability additions (reversion, veto). But three capabilities removed (counters, two delay timers).

#### LogicGateOutputSignalProcessor.java

| Aspect | Original | PR |
|--------|----------|-----|
| Target dispatch | Unrolled switch for 1-4 targets, loop fallback for 5+ | Single target only |
| Fields | `gate1`/`index1` through `gate4`/`index4`, plus `SignalIndex[]` | Single `gate`/`index` |
| New capability | — | `clearParentBit()` for gate reversion |

**Verdict: REGRESSION + NEW CAPABILITY.** The unrolled switch was a deliberate micro-optimisation avoiding loop overhead, array bounds checking, and enabling predictable branch prediction for the common 1-4 target case. The PR replaces this with single-target-only dispatch — multi-parent fan-out now requires multiple processor instances (more objects, more virtual dispatch). In current usage across both codebases every construction uses exactly one SignalIndex, but fan-out is a capability of the original and is restored and kept: the circuit builder (Plan 7.2) builds a multi-target processor for a gate with several parents. The PR's one-target form is already a direct call through two final fields; measured, the unrolled switch is neither faster nor slower for one target (6.03 ns against 6.11 ns, ACC-11). What the switch restores is fan-out to 2-4 parents without extra processor objects. The `clearParentBit()` is a genuine addition needed for revertable gates.

#### TerminatingSignalProcessor.java

Structurally identical. The singleton field, `INSTANCE` in the original, is `private static final ... MATCH` in the PR and is reached through `TerminatingSignalProcessor.get()`; no caller sees the field name. Private constructor added (good practice). `SignalStatus` parameter removed (matches contract change).

**Verdict: PRESERVED.**

#### ConditionalSignalCounter.java

**REMOVED in PR.** No replacement.

The original wrapped a signal processor with count-based predicates using `LongPredicate` and counter slots in `long[] counterMemories`. Supported patterns like "fire after exactly N matches" or "fire after at least N occurrences."

A counter has two positions. Between an adapter and a gate input it counts events (`consume(int, ...)`). On a gate's output it counts how many times the whole gate matched before forwarding (`consume(SignalStatus, ...)`, wired with `gate.setOutput(counter); counter.setOutput(...)` in the original's `testSingleOutputCounter`). Both must be restored (ACC-2).

Notable: the original's `consume()` method created a `Consumer<SignalStatus>` lambda on every signal — `(ss) -> output.consume(signalBitIndex, ss, memory, vr)` — which is object allocation on the hot path. This was anti-performance, contrary to the metal-to-meta philosophy.

**Verdict: CAPABILITY REMOVED** (but the original implementation had a performance flaw).

#### SignalStatus.java

**REMOVED in PR.** Three-state enum (`MATCHED`, `UNMATCHED`, `FAILED`) replaced by `boolean[] gateMatched` in SequenceMemory.

**Verdict: PERFORMANCE IMPROVED** (1 byte per gate vs 4+ byte object reference, no enum comparison on hot path), but loses tri-state expressiveness.

#### VetoSignalProcessor.java

**NEW in PR.** Stateless singleton, reached through `VetoSignalProcessor.get()`. Resets the sequence to step 0 when an absence guard fires (not/nor). The original's `Sequencer.fail()` was `{}` — it couldn't actually handle absence guards.

**Verdict: GENUINE NEW CAPABILITY.**

---

### 2.2 Core State Machine

#### Sequence.java

**SequenceMemory (register-based memory model):**

| Aspect | Original | PR |
|--------|----------|-----|
| Gate memory | `long[] gateMemory` | `long[] gateMemory` — **Preserved** |
| Gate status | `SignalStatus[] signalStatuses` (enum array, gates + counters) | `boolean[] gateMatched` (primitive, gates only) — **Simplified** |
| Counter memory | `long[] counterMemories` | Constructor accepts but no code uses — **Dead** |
| Loop count | `int count` with get/set | **Removed** |
| Events | One stream of every matched fact in arrival order; `int eventsStartPosition` marks where a sub-sequence's events begin | Replaced with slot-indexed storage, one fact per filter, in the list owned by `SequencerMemoryImpl`. No arrival order and no history: a filter that matches twice overwrites its slot (section 3.2 item 11) |
| Callbacks | `Consumer<SequenceMemory> onStart/onEnd` | **Removed** |
| `outputSize` | Slots a sub-sequence reserves in the parent's stream for its result; `AggregatorStep` writes there | **Removed** (section 3.2 item 11) |

**Step transition logic:**

Original had `next()` inline in `Sequence.next()`. PR delegates to `controller.next()` where `DefaultController.next()` does the same deactivate/increment/activate-or-end. Same behaviour, different dispatch point — cleaner separation of concerns.

**Controller pattern:**

| Controller | Original | PR |
|-----------|----------|-----|
| `DefaultController` | `end()` pops stack, calls sequencer.next() | `next()` does deactivate/increment/activate, `end()` calls `match()` |
| `LoopController` | Tests predicate, increments count, restarts or ends | **Removed** |
| `TimeoutController` | Present (typo: `TimoutController`), schedules timer on start | Extends `DefaultController`, cancels superseded deadline on restart, clears on end — **Improved** |
| `CompositeController` | Composes multiple controllers | **Removed** |

**Other:**
- `clone()`: Original returned null. PR implements it. **Improvement.**
- `fail()`: Original called `step.onFail()` (stub chain). PR deactivates current step and marks terminal. **Functional implementation.**
- `restart()`: Original private/inline. PR routes through controller. **Cleaner.**
- `populateLogicGates()`: Original used `Arrays.stream().forEach()`. PR uses explicit for-loop. **Performance improvement** (avoids stream/lambda at build time).

#### Sequencer.java

| Aspect | Original | PR |
|--------|----------|-----|
| `populateSequences()` | Recursively walks `SequenceStep` children | Flat — just the root sequence |
| `start()` | Pushes onto stack via `sequence.start()` | Creates/sets memory explicitly |
| `stop()` | Walks stack backwards, deactivates each | Deactivates single memory; does not cancel a whole-sequence deadline (BUG-3) |
| `next()` | Peeks current from stack, delegates | **Removed** — controller handles directly |
| `fail()` | `// TODO reset all memory` | **Removed** — `Sequence.fail()` handles |

**Verdict: SIGNIFICANT CAPABILITY REMOVAL.** The stack-based sub-sequence traversal is entirely removed. The original supported nested sequences where Sequencer orchestrated a stack of active sub-sequences.

#### SequencerMemory.java

| Aspect | Original | PR |
|--------|----------|-----|
| Stack operations | `pushSequence()`, `popSequence()`, `getCurrentSequence()`, `getSequenceStack()` | **All removed** — single `childSequenceMemory` field |
| Events | `getEvents()` returning `CircularArrayList<Object>` | Renamed to `getData()` |
| `match()` | No parameters | Takes `ValueResolver` parameter |
| `getOrCreateSequenceMemory()` | Not present | **Added** — lazy creation with data parameter |

---

### 2.3 Steps

| Step Type | Original | PR | Assessment |
|-----------|----------|-----|-----------|
| `Step` interface | `activate()`, `deactivate()`, `onFail()`, `getParentSequence()`, plus static factories for 4 types | `activate()`, `deactivate()` only, single factory | **3 of 4 step types removed** |
| `AbstractStep` | Has `index`, `parentSequence`, `StepFailureHandler` chain | Has only `sequence` | **Failure handling removed** (the handler is restored: Plan 3.8, 3.9) |
| `LogicCircuitStep` | Direct activate/deactivate loops | Same loops + **re-entrancy guard** (captures `thisStepIndex`, breaks if step changes mid-activation) | **Genuine improvement** |
| `SequenceStep` | Pushes sub-sequence, manages event position | **Removed** | **Sub-sequence composition removed** |
| `ActionStep` | Fires `Consumer<SequenceMemory>`, auto-advances | **Removed** | **Programmatic step actions removed** |
| `AggregatorStep` | Extends `SequenceStep`, sets onEnd callback | **Removed** | **Aggregation steps removed** |

---

### 2.4 Rete Integration

#### SequenceNode.java

| Area | Original | PR | Verdict |
|------|----------|-----|---------|
| `AlphaAdapter.assertObject` | Debug println; iterates `f.getNext()` after `f.assertObject()` | Removed debug; captures `next` before `assertObject` call | **PR is a genuine fix** — original's pattern fails if assertObject triggers step advancement that removes `f` from the linked list. Removal of the *following* filter during the same delivery still ends the loop early (BUG-1) |
| `PhreakSequenceNode` | Stateless static class | Has `final ReteEvaluator` field | Style change, performance-neutral |
| `doNode` | No staged child tuple flushing | Flushes `stagedChildTuples` into `trgLeftTuples`, updates segment clean node mask | **PR fills original's TODO** |
| `doLeftUpdates` | Empty method body | Full implementation: stop/delete/restart/re-add | **PR fills original's stub**; the restart does not clear the facts matched by the abandoned run (BUG-4) |
| `doLeftDeletes` | No child tuple cleanup | Full child deletion with staged/unstaged handling | **PR fills original's stub** |
| `SequenceNodeMemory.reset()` | Empty `{ }` | Full reset implementation | **PR fills original's stub**; it does not stop the running sequences first (BUG-8) |
| `doRemove` | Returns `true` unconditionally | Checks `isInUse()`, detaches AlphaAdapters | **PR makes node removal work** |
| `hashCode`/`equals` | `leftInput` only | Includes `sequencer.getSequence()` identity | **PR prevents hash collisions** |
| Constructor | Debug comment | Sets `objectCount` and `setStreamMode(true)` | **PR enables event semantics** |

#### SequencerMemoryImpl.java

| Area | Original | PR |
|------|----------|-----|
| Sequence tracking | `ArrayList<SequenceMemory>` with push/pop/peek | Single `childSequenceMemory` field |
| Events buffer | `CircularArrayList<>(FactHandle.class, 100)` fixed | `CircularArrayList<>(Object.class, Math.max(filterCount, 4))` sized to filter count |
| `match()` | Stages a tuple only | Full segment notification: `TupleFactory`, `addInsert`, `notifyRuleLinkSegment`, `forceFlush` |
| `filters` array size (`SequenceNodeMemory`) | Sized by alpha-adapter count, which overflows when a type has more than one filter | Sized by filter count |

**Verdict on match():** This is a **critical fix**. The original just staged a tuple — rules would never actually fire from sequencing. The PR properly links segments and forces network evaluation. This was the missing piece for end-to-end rule firing.

#### DynamicFilter.java

| Area | Original | PR |
|------|----------|-----|
| Debug output | `System.out.println("true : " + ...)` | Removed |
| Re-entrancy guard | None | **Epoch-based:** `deliveryEpoch` incremented per assertObject; iteration stops at the first adapter registered during this delivery. Per filter as written, which let one event advance a left tuple twice through two filters (BUG-10); the second fix commit makes the epoch the node's, per event, and the third makes it a count that orders a delivery begun inside another (BUG-11) |
| Constraint support | Alpha-only | Alpha + beta (checks `getRequiredDeclarations().length`, does `BetaConstraint` evaluation) |

**Verdict: GENUINE HARDENING + NEW CAPABILITY.** Epoch guard prevents infinite re-entrancy. Beta constraints enable tuple-binding references. However, beta constraint path creates `ContextEntry` via `betaConstraint.createContext()` on every call — object allocation in a hot path. A step with more than one constraint is wrapped in `CombinedConstraint`, whose `isAllowedCachedLeft()` creates a further context per beta child per call (ACC-10). The beta path also evaluates the constraint once per waiting left tuple (PERF-4).

#### SignalAdapter.java

| Area | Original | PR |
|------|----------|-----|
| `receive()` | Appends to shared event buffer, passes `SignalStatus.MATCHED` | Calls `memory.setData(filterIndex, factHandle)` (slot-indexed), no status parameter |
| New fields | — | `filterIndex`, `registrationEpoch` (in the PR as first written; since the third fix commit a `registrationStamp` from the node's count, with `UNREGISTERED`), `getAnchorTuple()` |

**Verdict: ARCHITECTURAL CHANGE.** Original used shared stream with append. PR uses per-filter-slot storage. New fields serve real purposes (epoch guard, beta constraints).

---

### 2.5 DSL/Model Layer

**The original has NO model/DSL layer for sequencing.** Zero sequencing-specific files in `drools-model/`. The original's `SequenceInRuleTest.java` manually constructs Sequence, LogicGate, Step objects and injects them directly into RuleImpl — bypassing the model layer entirely.

**The PR adds an entirely new model/DSL layer:**

| File | Purpose |
|------|---------|
| `SequenceStep.java` (model) | Marker interface for DSL step composition |
| `SequenceConditionImpl.java` (model) | `Condition.Type.SEQUENCE` model representation |
| `PatternDSL.sequence()` | Entry point: `sequence(SequenceStep... steps)` (no name argument) with `or()`/`and()`, `absent()`, `oneOf()`, `noneOrAll()`; `within(Duration, step)` for a per-step timeout and `.completeWithin(Duration)` on the sequence for a whole-sequence deadline |
| `ViewPatternBuilder` (model) | Build-time validation and rewriting of steps: every step must have a positive trigger, leading and trailing absence guards are rejected, guard-only steps are folded into the following step |
| `SequenceScope.java` (compiler) | Scope tracking during rule compilation |
| `KiePackagesBuilder` (+129 lines) | Translates model → runtime Sequence/Sequencer/SequenceNode |
| `LambdaConsequence` (+146 lines) | Supplies sequencer fact-handles to rule consequences |
| 11 PatternDSL test classes | Comprehensive DSL-level tests |

**Verdict: GENUINE NEW CONTRIBUTION.** This bridges PatternDSL to the runtime engine. Without it, sequencing is unusable from rules.

---

## 3. Summary Scorecards

### 3.1 Metal-to-Meta Fidelity

| Pattern | Status |
|---------|--------|
| `long[]` register-indexed gate memory | **Preserved** |
| Bitmask evaluation via `Gates` static methods | **Preserved + bug-fixed** |
| Singleton stateless processors | **Preserved** (private constructors added) |
| Lazy `JobHandle[]` allocation | **Preserved** |
| Linked-list signal adapter chain | **Preserved** |
| CircularArrayList ring buffer | **Improved** (power-of-2 `& mask` instead of `%`) |
| `SignalStatus[]` → `boolean[]` | **Performance improvement** |
| Unrolled switch dispatch | **Removed** (theoretical regression) |
| No-lambda hot path | **Improved** (counter's per-signal lambda gone — but so is the feature) |
| `populateLogicGates()` stream → for-loop | **Improved** |

### 3.2 Capabilities Removed

1. Sub-sequence composition (SequenceStep, stack traversal, push/pop, stack-walking `stop`)
2. Loop/repeat (LoopController, count field)
3. Action steps (ActionStep, Consumer-based programmatic steps)
4. Aggregator steps (AggregatorStep, onEnd callback)
5. Composite controllers (CompositeController)
6. ConditionalSignalCounter (count-based gating with LongPredicate), on a gate input and on a gate output
7. NOR and NAND gate functions (both incorrect in the original; see 2.1)
8. DelayFromActivatedTimer (unfinished in the original: a match is held and never released)
9. DelayFromMatchTimer
10. onStart/onEnd lifecycle callbacks on Sequence
11. Sub-sequence output slot and per-pass event access (`outputSize`, `eventsStartPosition`, `addEmpty`, `resetHeadByOffset`). The original's aggregator test reads every event of each loop pass and writes its result into the reserved slot; the PR's slot model has neither the history nor the slot (ACC-1)
12. Per-step failure handler (`Step.onFail()`, `AbstractStep.StepFailureHandler`, default `FailStackFailureHandler`). In the original only the whole-sequence timeout reached it and no other handler could be installed; it is restored with all four failure sites routed through it and with a way to install one (Plan 3.8, 3.9). `Step.getParentSequence()` is not restored: the handler receives the sequence memory

### 3.3 Genuine Improvements

1. DynamicFilter epoch guard (re-entrancy prevention)
2. LogicCircuitStep re-entrancy guard (prevents double-advance)
3. AlphaAdapter next-capture before assertObject (linked-list iteration fix)
4. PhreakSequenceNode full lifecycle (doLeftUpdates, doLeftDeletes, match(), reset())
5. Gates.or() sign bug fix
6. Gates.xor() popcount bug fix
7. VetoSignalProcessor (absence guards)
8. Gate reversion (statusCanRevert, clearInputBit)
9. Beta constraint support in DynamicFilter
10. DSL/model layer (PatternDSL.sequence() through to runtime)
11. CircularArrayList power-of-2 bitmask
12. Sequence.clone() implementation
13. Debug System.out.println removal from hot paths
14. Stream → for-loop in populateLogicGates()
15. `SequenceNodeMemory.filters` sized by filter count (the original sizes it by alpha-adapter count and overflows when a type has more than one filter)
16. `cancelJobHandle` skips a null handle (the original passes null to `removeJob`)
17. `CircularArrayList.getHead()` is correct at `head == 0` (the original's `(head-1) % capacity` yields -1)
18. Gate predicate evaluated at activation (new behaviour; makes XNOR, and NOR/NAND once restored, usable as "true until something arrives")

### 3.4 PR Designs to Keep

This section expands on selected items from Section 3.3 that represent architectural design decisions. Items in 3.3 not covered here (bug fixes, debug removal) are still genuine improvements but don't require the same depth of analysis to protect.

These are design decisions in the PR that are demonstrably better than the original. They should be preserved as the foundation for the merged codebase, not rolled back. Each entry explains the original's approach, why the PR's approach is better, and why reverting would be a mistake.

---

**1. SignalStatus elimination → boolean[] with structural separation of concerns**

*Original approach:* A 3-state enum `SignalStatus` (`MATCHED`, `UNMATCHED`, `FAILED`) was threaded through every `consume()` call on the entire signal processing chain. The `SignalProcessor.consume()` signature was `consume(SignalStatus, SequenceMemory, ValueResolver)`. Every signal adapter passed `SignalStatus.MATCHED`. Every `LogicGate.consume()` switched on the status to decide whether to set or clear a bit. The status was stored in a `SignalStatus[]` array in `SequenceMemory`, sized for both gates and counters. This meant every signal dispatch pushed an enum reference onto the method stack, every gate evaluation compared an enum, and every gate's status occupied 4+ bytes (object reference) in the memory array.

*PR approach:* The PR treats match propagation, reversion and failure as three distinct operations with different frequency profiles:
- **Match propagation** (hot — every signal): just set a bit in the gate bitmask. No status parameter needed. The `consume()` signature becomes `consume(SequenceMemory, ValueResolver)` — one fewer parameter pushed per call.
- **Reversion** (rare — XOR/XNOR gates and gates with such a gate as an input): separate `clearInputBit()` method. Only called when `statusCanRevert` is true.
- **Failure** (rare — absence guards, timeouts): flows through `VetoSignalProcessor.consume()` → `sequence.restart()`. Structural routing, not a parameter value.

Gate matched state is tracked with `boolean[] gateMatched` — 1 byte per gate vs 4+ bytes for a `SignalStatus` reference. The array is primitive, not a reference array, so no card-marking overhead for GC.

*Why the PR is better:*
- Removes one parameter from every `consume()` call on the entire signal path — fewer bytes pushed to stack per signal
- Eliminates an enum comparison on every gate evaluation (the `switch` on SignalStatus)
- Reduces per-gate memory from 4+ bytes (SignalStatus reference) to 1 byte (boolean)
- Separates three concerns with different performance profiles into three code paths — the hot path (forward signal) is stripped to the minimum
- The UNMATCHED state was used for bit-clearing in the gate, but the PR achieves the same through the explicit `clearInputBit()` path, which is only reached for revertable gates — the common case (AND/OR) never pays for reversion logic

*Why reverting would be a mistake:* Re-introducing `SignalStatus` would add a parameter to every signal dispatch, add an enum comparison to every gate evaluation, and bloat the per-gate memory array — all for carrying information that's `MATCHED` on >99% of calls. The original's design was conceptually uniform (one parameter handles all cases) but operationally wasteful (the common case pays for the rare case).

---

**2. Controller delegation — single dispatch point for all lifecycle**

*Original approach:* State machine lifecycle was split between `Sequence` and `Controller`:
- `Sequence.start()` pushed onto stack, set step=0, activated step[0], called `onStart` callback, THEN called `controller.start()`
- `Sequence.next()` did deactivate/increment/activate, called `onEnd` if complete, THEN called `controller.end()`
- `Sequence.restart()` was a private method — reset step to 0, reset events by offset, re-activated step[0]
- `Sequence.fail()` was a private method — called `step.onFail()` through a failure handler chain

To understand a step transition, you had to read `Sequence.next()` (which does the mechanical deactivate/activate), then follow to `controller.end()` (which decides whether to loop, pop, or complete), then potentially back to `Sequence.restart()` from `LoopController.end()`. The execution path bounced between `Sequence` and `Controller`.

*PR approach:* The PR routes `start`, `next` and `restart` through the controller:
- `Sequence.next()` → `controller.next()` (the controller does deactivate/increment/activate AND decides whether to advance or end)
- `Sequence.start()` → `controller.start()` (the controller sets step=0 and activates)
- `Sequence.restart()` → `controller.restart()` (the controller deactivates, clears data, re-starts)

`start`, `next` and `restart` are routed through the controller. `fail` and `stop` are still implemented on `Sequence` and `Sequencer`, and neither tells a `TimeoutController` to cancel its job (BUG-3). The Plan (3.1-3.4) moves every exit behind `Sequence.complete` and `Sequence.abort`, both of which cancel the deadline: the controller's `end` calls `complete`, and `fail` and `stop` go through `abort`.

*Why the PR is better:*
- **Execution path structure (Dimension 15):** You can read the entire lifecycle in one class (the controller). No bouncing between Sequence and Controller to trace a step transition.
- **Extensibility:** When LoopController and CompositeController are restored, each controller fully owns its behaviour. LoopController.end() decides whether to loop or complete — it doesn't share that decision with Sequence.next(). The controller is the single source of truth for "what happens when a step/sequence completes."
- **Testability:** Controllers can be tested in isolation — give them a Sequence and a SequenceMemory, call `next()`, verify the result. No need to mock Sequence's internal methods.
- **Performance:** Same or better. The PR's pattern has the same number of method calls (Sequence.next → controller.next vs Sequence.next doing work then calling controller.end). In some paths it's one fewer call.

*Why reverting would be a mistake:* The original's split-responsibility pattern made the code harder to follow without being faster. The common case (default step advancement) requires reading two classes. With the restored LoopController and CompositeController, the split pattern would become even more confusing — three-way bouncing between Sequence, Controller, and LoopController.

---

**3. TimeoutController extends DefaultController (vs delegation)**

*Original approach:* `TimoutController` (the typo is in the original code) held a `DefaultController` instance as a field and manually forwarded every lifecycle method:
```java
public void start(SequenceMemory memory, ValueResolver vr) {
    defaultController.start(memory, vr);  // forward
    // ... schedule timer
}
public void restart(...) { defaultController.restart(...); /* cancel timer */ }
public void end(...)     { defaultController.end(...); /* cancel timer */ }
```

Three methods that do nothing but forward to `defaultController` and add timer management.

*PR approach:* `TimeoutController extends DefaultController`. Gets `start()`, `next()`, `end()`, `restart()` behaviour automatically. Only overrides the methods where timer management differs.

*Why the PR is better:* Fewer lines, no delegation boilerplate, no risk of forgetting to forward a method when new lifecycle hooks are added. Same runtime cost — the JIT inlines super calls identically to field-delegation calls. The inheritance is appropriate because a timeout controller IS a default controller with timer management added, not a wrapper around an arbitrary controller. The Plan (3.4) keeps the subclass and adds an `arm()` method so that the same class can also serve as a modifier inside `CompositeController`.

---

**4. Epoch-based re-entrancy guard in DynamicFilter**

*Original approach:* No guard, and `signal.getNext()` is read after `receive()`. When the delivery deactivates the delivering adapter (every step transition deactivates the old step before activating the next), that adapter's `next` is nulled and the loop ends. The remaining adapters, which belong to other left tuples, never see the event.

*PR approach:* The PR captures `next` before `receive()`, which fixes the lost deliveries. That capture is what makes a second problem reachable: an adapter appended during the delivery (a restart or loop back to the same step) would receive the event that created it. The epoch guard prevents that. One `long deliveryEpoch` field on DynamicFilter is incremented at the start of each `assertObject()`. Each SignalAdapter has a `registrationEpoch` set when it is added. Adapters are appended, so iteration stops at the first one registered during this delivery.

```java
final long startEpoch = ++this.deliveryEpoch;
for (SignalAdapter current = signalAdapters.getFirst(); current != null; ) {
    if (current.getRegistrationEpoch() - startEpoch >= 0) {
        break;                                   // registered during this delivery
    }
    SignalAdapter next = current.getNext();
    current.receive(valueResolver, factHandle);
    current = next;
}
```

*Why the PR is better:*
- **Cost:** One `long` increment per `assertObject()` (~1 cycle), one subtraction + comparison per adapter (~1 cycle). Total overhead for 3 adapters: ~4 cycles. Negligible.
- **Correctness:** Together with the early `next` capture, every adapter that was waiting sees the event once and no adapter sees the event that registered it. The epoch pattern is well-known in concurrent systems (used in RCU, epoch-based reclamation) and maps cleanly to the signal delivery problem.
- **No allocation:** The epoch is a primitive field increment. No objects created.

*Why reverting would be a mistake:* Without the capture, other left tuples silently miss events. With the capture and without the guard, a sequence that returns to the same step consumes one event twice. The guard costs essentially nothing.

*What it did not cover (BUG-10, section 3.7; fixed on the PR):* The epoch above belongs to one filter, so it stops an adapter from receiving the event that registered it only when the registration is on the filter that is delivering. An adapter registered on another filter that the same event is still to reach (the next step's filter later in the walk, or a filter of a second object type the event matches) received the event, and the left tuple advanced twice. The second fix commit keeps the guard and moves its epoch to the node: `SequenceNodeMemory.deliveryEpoch` holds the propagation number of the insert being delivered, each filter's `assertObject` receives it as an argument, `addSignalAdapter` stamps the adapter with it, and `DynamicFilter` has no epoch field. The loop is the one shown, with `current.getRegistrationEpoch() == deliveryEpoch` as its test. Plan 1.6 states the invariant and how the later sections keep it.

*What that did not cover (BUG-11, section 3.7; fixed on the PR):* a delivery that begins inside another delivery to the same node, which an insert or a clock advance made from code that runs during a delivery causes in a session that is not thread-safe. The inner delivery overwrote and then cleared the node's one epoch, and a test for equality cannot order two events. The third fix commit keeps the guard and changes what is compared: the node memory counts (`deliveryCount`), an event's mark is the count at which its delivery began, an adapter takes the next value of the same count as its stamp at registration (`SequencerMemory.getRegistrationStamp()`), and an event reaches only adapters whose stamp is below its mark. The propagation number is used only to give the second object type of one insert the mark of the first. `beginDelivery` returns the mark and `endDelivery` restores the delivery it began inside; `delivering[]` is a depth count; and an adapter that leaves its filter during a delivery to that object type is stamped above every mark and stays linked until the outermost such delivery ends, so the adapter walk never loses its place: it visits every linked adapter, tests the stamp, and has no early exit. The walk stores nothing in an adapter. A first form of the commit recorded each visit on the adapter and could deliver an outer event twice after a nested one (BUG-12); the commit as it stands holds the fix and its test.

---

**5. Per-filter-slot data model (replacing shared event stream)**

*Original approach:* All matched facts were appended to a shared `CircularArrayList<Object>` on `SequencerMemoryImpl`. Sub-sequences managed their region of this shared buffer via position bookmarking:
```java
// On sub-sequence activation:
events.addEmpty(subSequenceMemory.getSequence().getOutputSize());  // reserve slots
subSequenceMemory.setEventsStartPosition(events.size());

// On sub-sequence deactivation:
events.resetHeadByOffset(events.size() - subSequenceMemory.getEventsStartPosition());  // roll back
```

To access "the fact that matched filter 2," you'd compute `events.get(eventsStartPosition + filterOffset)` — arithmetic that depends on knowing the sub-sequence's position in the shared buffer.

*PR approach:* `SignalAdapter.receive()` stores the fact at `filterIndex` in the list owned by `SequencerMemoryImpl`; the consequence reads the same list by filter index. Filter indexes are assigned per pattern across the whole node.
```java
memory.setData(filterIndex, factHandle);             // store: O(1) indexed write (SignalAdapter)
sequencerMemory.getData().getOrNull(filterIndex);     // retrieve: O(1) indexed read (LambdaConsequence)
memory.clearData();                                   // reset: null-fill, no offset math
```

*Why the PR is better:*
- **Simplicity:** No position bookmarking arithmetic. No `addEmpty()` / `resetHeadByOffset()`. No `eventsStartPosition` tracking.
- **Consequence access:** A consequence that needs "the fact that matched filter 2" reads slot 2 — obvious and O(1). No offset computation.

*What the slot model does not provide:* It keeps one fact per filter. A filter that matches twice overwrites its slot, there is no arrival order, and there is nowhere for a sub-sequence to put a result. Aggregation in the original used all three (section 3.2 item 11). The Plan (3.7) keeps the slots for the consequence and adds, for a sequence that asks for it, a per-pass event history and a reserved output slot.

*Why reverting would be a mistake:* The slot model gives the consequence O(1) access by filter index and removes the bookmarking arithmetic. It does not by itself provide the event history or output slot that aggregation used; Plan 3.7 supplies those without bringing the shared stream back.

---

**6. AlphaAdapter captures `next` before `assertObject()`**

*Original approach:*
```java
for (DynamicFilter f = filters.getFirst(); f != null; f = f.getNext()) {
    f.assertObject(factHandle, reteEvaluator);
}
```
`f.getNext()` is evaluated AFTER `f.assertObject()`. If `assertObject()` triggers step advancement → step deactivation → filter removal from the linked list, then `f`'s `next` pointer has been nulled by the removal. `f.getNext()` returns `null`. The loop terminates. All remaining filters are silently skipped.

*PR approach:*
```java
for (DynamicFilter f = filters.getFirst(); f != null; ) {
    DynamicFilter next = f.getNext();  // capture BEFORE assertObject
    f.assertObject(factHandle, reteEvaluator);
    f = next;
}
```

*Why the PR is better:* One-line fix that prevents silent filter-dropping under step transition. This is a classic linked-list iteration-during-mutation bug. The fix is zero-cost (the `next` read happens anyway — it's just moved earlier).

*What it does not cover:* This covers removal of the filter being delivered. Removal of the *following* filter during the same delivery still ends the loop early: `LinkedList.remove` nulls the captured filter's own `next`, so the loop visits it and stops, and any filter after it is skipped (BUG-1, reproduced). Plan 6.13 Tier 1 replaces the list with a mask that is re-read after each delivery, which removes the problem; that chunk is scheduled in Phase 1 for this reason.

---

**7. PhreakSequenceNode lifecycle — filling the original's stubs**

*Original state:*
- `doLeftUpdates()`: empty method body `{}`
- `doLeftDeletes()`: stops sequencer, removes from memory, nulls context — but no child tuple cleanup. Comment: `// TODO add code here to propagate deletion of child LT (mdp)`
- `SequenceNodeMemory.reset()`: empty body `{}`
- `doRemove()`: returns `true` unconditionally
- `match()`: creates `new LeftTuple(lt, sink, lt.getPropagationContext(), false)` and adds to staged list — but never triggers segment evaluation. Rules registered on sequencing never fire.
- `hashCode()`: only compares `leftInput.hashCode()` — SequenceNodes with different sequencers on the same left input hash-collide
- Constructor: comment `// Is this still relevant? (mdp for multi input)`, no stream mode

*PR state:*
- `doLeftUpdates()`: full implementation — stops sequencer, deletes child tuples, restarts sequencer, re-adds to memory
- `doLeftDeletes()`: full child deletion with staged/unstaged tuple handling via `deleteChildren()` helper
- `SequenceNodeMemory.reset()`: clears leftTupleMemory, resets stagedChildTuples, clears activeFilters arrays, fills filters with null
- `doRemove()`: checks `isInUse()`, detaches AlphaAdapters from parent ObjectSources
- `match()`: `TupleFactory.createLeftTuple(...)` → `getStagedChildTuples().addInsert(child)` → `notifyRuleLinkSegment(nodePosMaskBit)` → `forceFlushLeftTuple(...)` → `forceFlushWhenSubnetwork(...)`. Full Phreak segment notification chain.
- `hashCode()`/`equals()`: includes `sequencer.getSequence()` identity — prevents hash collisions
- Constructor: sets `setObjectCount()` and `setStreamMode(true)` — enables event semantics

*Why the PR is better:* Without these implementations, the sequencing engine:
- Cannot fire rules (match() doesn't notify segments)
- Leaks child tuples on delete (no cleanup)
- Silently ignores updates (empty doLeftUpdates)
- Cannot be reset (empty reset())
- Leaks AlphaAdapter connections on removal (no detach)
- Suffers hash collisions (incomplete hashCode)
- Doesn't process events correctly (no stream mode)

The original left these as stubs, several marked TODO. The PR implements each one.

---

**8. Gate reversion (statusCanRevert + clearInputBit)**

*Original approach:* Gates were match-monotonic and nothing ever sent `UNMATCHED`. The original `xor` never returned true (see the Gates table), so an XOR gate never matched at all; with `xor` corrected, a gate would still match on its first input and have no way to unmatch on the second.

The original had the UNMATCHED path in its `SignalStatus` switch:
```java
case UNMATCHED: currentMatched = currentMatched & ~(1L << (signalBitIndex - 1)); break;
```
But there was no mechanism to trigger it — no caller ever passed `SignalStatus.UNMATCHED` during normal signal processing.

*PR approach:* The PR adds two fields to `LogicGate`:
- `boolean statusCanRevert` — set for XOR/XNOR gates, and for any gate that has a revertable gate as an input
- `SignalProcessor reversionOutput` — a dedicated handler for the reversion (for example `VetoSignalProcessor` for XOR). When it is null, the gate clears its bit in the parent through `LogicGateOutputSignalProcessor.clearParentBit()`

When the predicate goes from true to false on a revertable gate, the gate takes the reversion path:

```java
// LogicGate.consume()
boolean matched = predicate.test(currentMatched, allMatched);

if (matched && !memory.isLogicGateMatched(gateIndex)) {
    memory.setLogicGateMatched(gateIndex, true);
    if (propagationTimer != null) {
        propagationTimer.matched(memory, valueResolver);
    } else {
        propagate(memory, valueResolver);
    }
} else if (!matched && statusCanRevert) {
    if (memory.isLogicGateMatched(gateIndex)) {
        memory.setLogicGateMatched(gateIndex, false);
        if (reversionOutput != null) {
            reversionOutput.consume(memory, valueResolver);
        } else if (output instanceof LogicGateOutputSignalProcessor) {
            ((LogicGateOutputSignalProcessor) output).clearParentBit(memory, valueResolver);
        }
    }
}
```

*Why the PR is better:*
- **Correctness:** XOR/XNOR gates now have correct semantics. The original couldn't express "exactly one of these inputs must match."
- **Zero overhead when not needed:** `statusCanRevert` is `false` for AND/OR gates with no revertable input (the vast majority). The reversion path is only entered for revertable gates that were previously matched — a rare condition.
- **Architecture fit:** Reversion flows through the same `SignalProcessor` dispatch as forward propagation. No new abstractions, no special-case machinery.

---

**9. VetoSignalProcessor — filling the original's fail() stub**

*Original state:* `Sequencer.fail(SequenceMemory memory)` had an empty body `{}` and a comment `// TODO reset all memory`. `Sequence.fail()` called `step.onFail()` which went through a `StepFailureHandler` chain, but the chain's terminal handler (`FailStackFailureHandler`) just deactivated the step and stopped the sequencer — no restart, no retry, no absence guard semantics.

*PR approach:* `VetoSignalProcessor` is a stateless singleton:
```java
private static final VetoSignalProcessor INSTANCE = new VetoSignalProcessor();

public static VetoSignalProcessor get() {
    return INSTANCE;
}

public void consume(SequenceMemory memory, ValueResolver valueResolver) {
    memory.getSequence().restart(memory, valueResolver);
}
```

It's wired as a gate's output for absence patterns. When a "not" gate fires (meaning the vetoed event arrived), the VetoSignalProcessor restarts the sequence from step 0. This enables:
- `sequence(A, absent(X), B)` — if X arrives while the guard is active, restart from step 0
- `sequence(A, absent(X, Y), B)` — if X or Y arrives, restart

*Why the PR is better:*
- Fills a known gap in the original's design (the TODO comment acknowledges it)
- Uses the existing `SignalProcessor` dispatch mechanism — no new object types, no new call paths
- Singleton — zero per-event allocation
- Calls `sequence.restart()` which goes through the controller (the restored controller delegation pattern), so timeout/loop controllers handle the restart correctly

---

**10. CircularArrayList: `& mask` instead of `%`**

*Original approach:* `CircularArrayList` used `index % capacity` for index wrapping. Integer modulo on x86 compiles to `idiv` — 20-40 cycles depending on the CPU microarchitecture. On ARM, integer division is similarly expensive (20-50 cycles).

*PR approach:* Capacity is rounded up to the nearest power of 2. Index wrapping uses `index & mask` where `mask = capacity - 1`. Bitwise AND compiles to a single `and` instruction — 1 cycle on all architectures.

```java
// Construction:
int cap = capacity <= 1 ? 1 : Integer.highestOneBit(capacity - 1) << 1;   // round up to power of 2
this.windowSize    = capacity;
this.arrayCapacity = cap;
this.mask          = cap - 1;

// Access:
array[index & mask]  // vs array[index % capacity]
```

*Why the PR is better:* One AND instead of one integer divide on the data structure that stores every matched fact. The power-of-2 rounding wastes at most `capacity - 1` array slots (bounded, known at construction). It also makes `getHead()` correct at `head == 0`, where the original's `(head-1) % capacity` yields -1. This is the original's own design philosophy — hardware-friendly arithmetic — applied to a data structure the original hadn't optimised yet.

---

**11. match() with full Phreak segment notification**

*Original approach:* When a sequence completed, `match()` created a child left tuple and added it to a staged list:
```java
new LeftTuple(lt, sink, lt.getPropagationContext(), false);
// added to stagedList (a TupleList)
```
But it never notified the Phreak segment that new tuples were available. The rule evaluation engine never saw the tuples. Rules registered on sequence completion never fired. The sequencing engine was functionally inert — it processed events, tracked state, completed sequences, but produced no observable output.

*PR approach:*
```java
boolean wasEmpty = nodeMemory.getStagedChildTuples().isEmpty();
TupleImpl child = TupleFactory.createLeftTuple(lt, sink, lt.getPropagationContext(), true);
nodeMemory.getStagedChildTuples().addInsert(child);

long          nodePosMaskBit = nodeMemory.getNodePosMaskBit();
SegmentMemory smem           = nodeMemory.getSegmentMemory();
if (wasEmpty) {
    smem.notifyRuleLinkSegment(nodePosMaskBit);
} else {
    smem.linkSegmentWithoutRuleNotify(nodePosMaskBit);
}

PathMemory pmem = smem.getPathMemories().get(0);
reteEvaluator.getRuleNetworkEvaluator().forceFlushLeftTuple(pmem, smem, new TupleSetsImpl());
reteEvaluator.getRuleNetworkEvaluator().forceFlushWhenSubnetwork(pmem);
```

This path allocates: the child tuple, a `TupleSetsImpl`, and inside `forceFlushLeftTuple` a segment cursor and a tuple set per node evaluated. It runs once per completed sequence, not per signal. Flushing the first path memory only is correct: a sequence node is never shared between rules, and `notifyRuleLinkSegment` links every path memory of the segment (verified by `SequencingReviewPathFlushTest`).

*Why the PR is better:* Without this, the sequencing engine literally doesn't work. This is the bridge between the signal processing pipeline and the rule evaluation network. It's the single most important functional contribution in the PR. All the gate bitmask logic, step transitions, and state machine management are infrastructure FOR this moment — when a completed sequence produces a tuple that fires a rule.

---

**12. LogicCircuitStep re-entrancy guard**

*Original approach:* `LogicCircuitStep.activate()` iterated the gate array and called `gate.activate()` on each:
```java
for (LogicGate gate : circuit.getGates()) {
    gate.activate(memory, vr);
}
```
The original's `activate` never evaluated the predicate, so activation could not advance the step and the loop needed no guard.

*PR approach:* The PR evaluates the gate's predicate at activation, so a gate that is true with no inputs (XNOR, and NOR/NAND once restored) can advance the step from inside `activate()`. The guard stops the loop from activating the remaining gates of a step that is no longer current:
```java
int thisStepIndex = sequenceMemory.getStep();
for (LogicGate gate : circuit.getGates()) {
    if (sequenceMemory.getStep() != thisStepIndex) {
        break;  // step advanced during activation — stop activating old gates
    }
    gate.activate(sequenceMemory, valueResolver);
}
```

*Why the PR is better:*
- **Cost:** One `int` capture before the loop (~0 cycles), one `int` comparison per gate (~1 cycle). For a typical 2-3 gate step, that's 2-3 cycles total.
- **Correctness:** Prevents activating gates from a step that's no longer current. Without this, the old step's remaining gates activate alongside the new step's gates — corrupting gate state and potentially triggering spurious matches.

*Limit:* A gate that is true at activation and whose output returns the sequence to the same step recurses without bound; the guard is never reached (BUG-7). The DSL rejects such steps today (`ViewPatternBuilder`, `hasPositiveTrigger`); Plan 7.10 extends that check to the restored step types.

### 3.5 Comment and naming changes with no behavioural effect

- VetoSignalProcessor: 50-line Javadoc block with `<h3>` sections, `<pre>` diagrams, `<ol>` lists
- Explaining-the-obvious comments: `// No-op: LogicGateOutputSignalProcessor is a fan-out node whose reset is driven by each downstream LogicGate...`
- `INSTANCE` → `MATCH` rename of the private singleton field on TerminatingSignalProcessor (no semantic reason, and not visible to callers)
- Apache license headers on every file (procedural)
- Javadoc on PropagationTimer interface methods that restates the method names. The comment inside the default `matched()` is wrong: it says "default: propagate immediately" and the default body is empty. `TimeoutTimer.matched()` is what propagates, and `LogicGate.consume` calls the timer's `matched()` instead of propagating itself

These are cosmetic. Hard Rule 3 applies to them; Plan 1.4 trims them.

### 3.6 Performance Regressions

1. **LogicGateOutputSignalProcessor** — unrolled switch removed (theoretical, not exercised in practice; no measurable cost or gain for one target)
2. **DynamicFilter beta path** — creates `ContextEntry` via `betaConstraint.createContext()` on every call (new path only, not a regression of existing alpha path). `CombinedConstraint.isAllowedCachedLeft()` also creates one context per beta child per call
3. **Gate predicate call site** — every gate runs the same `predicate.test(...)` instruction, and `Gates::and`, `::or`, `::xor`, `::xnor` are four classes. Once more than two are in use the call is not inlined. Measured: 2.24 ns per gate evaluation with one predicate class, 4.52 ns with four; an opcode `switch` restores 2.24 ns (PERF-1). The original had the same shape, so this is a shared weakness, listed here because it sits on every signal

Two further costs are not regressions against the original, which had no DSL and no beta path, but are fixed by the Plan:

- The DSL builds one single-input gate per pattern, so `and(A, B)` runs two gates and an output processor per signal: 8.31 ns per signal against 2.98 ns with the patterns as direct inputs (PERF-2, Plan 2.4)
- A beta-constrained step evaluates its constraint once per waiting left tuple: 76 µs per event at 10,000 tuples against 20 ns with a keyed table (PERF-4). This is not changed by the planned work: the keyed table is deferred as future work, with its analysis in Plan 6.13 Tier 4

The figures are from `sequencing-review-bench/` (JMH, Corretto 22.0.2, arm64) and size each effect against its alternative on the gate and filter paths in isolation. They are not end-to-end throughput.

### 3.7 Defects in the PR Found in Review

**Status:** BUG-1, BUG-2, BUG-3, BUG-4, BUG-7 (empty sequence) and BUG-8 are fixed on the PR, with the tests named below, by the commit `[incubator-kie#7345] fix(sequencing): lost events, stale timer actions and lifecycle leaks found in review` ("the fix commit"). BUG-10, found after the review, is fixed on the PR with its four tests by a second commit, `[incubator-kie#7345] fix(sequencing): one event advances a tuple by at most one step` ("the second fix commit"). BUG-11, found while settling open checks by test, and BUG-12, found in a first form of its fix, are fixed on the PR with their eight tests by a third commit, `[incubator-kie#7345] fix(sequencing): deliveries that begin inside a delivery` ("the third fix commit"). The Plan sections in the last column describe how the restoration work builds on those fixes; only BUG-6 and the second half of BUG-7 are still open.

Each has a failing test in `SequencingReviewReproducerTest` or `SequencingReviewSessionResetTest` (same package as the PR's `PhreakSequencer*Test` classes). The test is the acceptance check for the fix.

| ID | Defect | Test | Plan |
|---|---|---|---|
| BUG-1 | `AlphaAdapter` stops delivering when a delivery empties the next filter in the list; another left tuple misses the event | `bug1_eventReachesFilterListedAfterAnEmptiedFilter` | 6.13 Tier 1, scheduled in Phase 1 |
| BUG-2 | A timer action queued before a match or restart fails the sequence afterwards (per-step timeout and whole-sequence deadline) | `bug2_staleStepTimeoutActionDoesNotFailAnAdvancedSequence`, `bug2_staleDeadlineActionDoesNotFailARestartedSequence` | 1.5 |
| BUG-3 | Stopping or failing a sequence leaves its whole-sequence deadline job scheduled, which keeps the deleted left tuple reachable | `bug3_deletingTheLeftTupleCancelsTheDeadline` | 3.1 |
| BUG-4 | A left-tuple update restarts the sequence without clearing the facts matched by the abandoned run | `bug4_leftTupleUpdateClearsMatchedFacts` | 3.1 |
| BUG-6 | `clearInputBit` propagates a match without consulting the gate's timer | none yet; harmless until the delay timers exist | 2.2 |
| BUG-7 | The engine API accepts a sequence with no steps (index error at start) and a step that completes with no event and returns to itself (unbounded recursion). The DSL rejects both | `bug7_emptySequenceIsRejectedBeforeItStarts`, `bug7_selfTriggeringStepIsRejectedBeforeItStarts` | 3.1, 7.10 |
| BUG-8 | `SequenceNodeMemory.reset()` discards filters without stopping the sequences; a timer action already queued when a session is reset throws `NullPointerException` | `bug8_deadlineActionQueuedBeforeAResetIsHarmless` | 3.1 ("Session reset": `isValid()` makes the queued action a no-op; `reset()` stops nothing) |
| BUG-10 | One event can advance one left tuple by two steps: an adapter registered for the next step during a delivery receives the same event through another filter. Triggers: a multi-input step, a beta-constrained step, an event of two object types | `bug10_oneEventAdvancesATupleByOneStepOnly`, `bug10_betaConstrainedStepDoesNotDoubleAdvance`, `bug10_eventMatchingTwoObjectTypesAdvancesOneStepOnly`, `bug10_redeliveredEventIsNotSwallowedByAStaleStamp` | 1.6 (the invariant), 6.1, 6.13 Tier 1, 6.15, 6.21 |
| BUG-11 | A delivery that begins inside another delivery to the same node (an insert or a clock advance made during a delivery, in a session that is not thread-safe) loses events, advances a tuple twice, or delivers to an adapter that has left its filter | `bug11_filterEmptiedBeforeANestedDeliveryStaysLinkedForTheOuterDelivery`, `bug11_adapterRegisteredAfterANestedDeliveryDoesNotReceiveTheOuterEvent`, `bug11_adapterRegisteredAfterANestedDeliveryOfAnotherObjectTypeDoesNotReceiveTheOuterEvent`, `bug11_adapterRegisteredByANestedDeliveryDoesNotReceiveTheOuterEvent`, `bug11_adapterRemovedByANestedDeliveryDoesNotReceiveTheOuterEvent`, `bug11_adapterRemovedByATimeoutInsideADeliveryDoesNotReceiveTheEvent` | 1.6 (the mark and the walk), 6.1, 6.13 Tier 1, 6.15, 6.21 |
| BUG-12 | In a first form of the fix for BUG-11: after a walk went back over a filter's adapters, one that a nested delivery had reached received the outer event a second time. No observable effect until a gate counts its inputs | `bug12_adapterReachedByANestedEventReceivesTheOuterEventOnce`, `bug12_adapterRegisteredAgainInsideADeliveryDoesNotEndTheWalk` | 1.6 (the walk), 6.1 |
| — | `SequenceController.next()` has an empty default body, so a controller that omits it compiles and never advances | none | 3.3 |

---

## 4. Traceability: Findings → Plan

Every finding in this document maps to a plan phase. Orphaned items (no plan phase) indicate gaps. Plan Phases 6 and 7 go beyond both implementations; their sections trace to the Plan's review dimensions, not to this document.

### 4.1 Capabilities Removed (Section 3.2) → Plan Phases

| # | Capability | Plan Phase | Status |
|---|-----------|------------|--------|
| 1 | Sub-sequence composition, including stack-walking `stop` | 3.1, 3.2 | Covered |
| 2 | Loop/repeat | 3.3 | Covered |
| 3 | Action steps | 3.6 | Covered |
| 4 | Aggregator steps | 3.7 | Covered |
| 5 | Composite controllers | 3.4 | Covered |
| 6 | ConditionalSignalCounter, input and output positions | 2.1 | Covered |
| 7 | NOR and NAND gates | 1.3 | Covered |
| 8 | DelayFromActivatedTimer | 2.2 | Covered |
| 9 | DelayFromMatchTimer | 2.2 | Covered |
| 10 | onStart/onEnd callbacks | 3.5 | Covered |
| 11 | Sub-sequence output slot and per-pass event access | 3.7 | Covered |
| 12 | Per-step failure handler | 3.8, 3.9 | Covered: restored, with all four failure sites routed through it |

### 4.2 Genuine Improvements (Section 3.3) → Plan Action

| # | Improvement | Action | Plan Phase |
|---|-----------|--------|------------|
| 1 | Epoch guard | KEEP (PR superior design), as a count on the node memory and a stamp on the adapter, as the third fix commit left it (BUG-10, BUG-11) | — |
| 2 | LogicCircuitStep re-entrancy guard | KEEP | — |
| 3 | AlphaAdapter next-capture | KEEP until replaced by the filter mask (BUG-1) | 6.13 Tier 1 |
| 4 | PhreakSequenceNode lifecycle | KEEP + fix (BUG-3, BUG-4, BUG-8) | 3.1 |
| 5 | Gates.or() fix | KEEP | — |
| 6 | Gates.xor() fix | KEEP | — |
| 7 | VetoSignalProcessor | KEEP | — |
| 8 | Gate reversion | KEEP | — |
| 9 | Beta constraint support | KEEP + fix (caches ContextEntry) | 1.2 |
| 10 | DSL/model layer | KEEP + extend | 4.6 |
| 11 | CircularArrayList bitmask | KEEP | — |
| 12 | Sequence.clone() | KEEP | — |
| 13 | Debug println removal | KEEP | — |
| 14 | Stream → for-loop | KEEP | — |
| 15 | `filters` sized by filter count | KEEP | — |
| 16 | `cancelJobHandle` null check | KEEP | — |
| 17 | `getHead()` at `head == 0` | KEEP | — |
| 18 | Predicate evaluated at activation | KEEP + validate topology | 7.10 |

### 4.3 Superior Designs (Section 3.4) → Plan Action

| # | Design | Action |
|---|--------|--------|
| 1 | SignalStatus → boolean[] | KEEP (plan extends to matchedMask in 2.3) |
| 2 | Controller delegation | KEEP + complete it: completion goes through `Sequence.complete`, and `fail` and `stop` through `Sequence.abort` (Plan 3.1-3.4) |
| 3 | TimeoutController extends DefaultController | KEEP as a subclass; gains `arm()` (Plan 3.4) |
| 4 | Epoch guard | KEEP, as a count on the node memory and a stamp on the adapter, as the third fix commit left it (BUG-10, BUG-11) |
| 5 | Per-filter-slot data model | KEEP + add opt-in event history and output slot (Plan 3.7) |
| 6 | AlphaAdapter next-capture | KEEP until replaced by the filter mask (Plan 6.13 Tier 1) |
| 7 | PhreakSequenceNode lifecycle | KEEP + fix (Plan 3.1) |
| 8 | Gate reversion | KEEP |
| 9 | VetoSignalProcessor | KEEP |
| 10 | CircularArrayList & mask | KEEP |
| 11 | match() segment notification | KEEP |
| 12 | LogicCircuitStep re-entrancy guard | KEEP |

### 4.4 Performance Regressions (Section 3.6) → Plan Phases

| # | Regression | Plan Phase | Status |
|---|-----------|------------|--------|
| 1 | Unrolled switch removed | 1.1 | Covered |
| 2 | ContextEntry allocation, including `CombinedConstraint` | 1.2 | Covered |
| 3 | Gate predicate call site | 6.20 | Covered |
| — | One gate per pattern (DSL) | 2.4 | Covered |
| — | Beta path linear in waiting tuples | deferred | Deferred: future work; analysis in Plan 6.13 Tier 4, no chunk |

### 4.5 Defects Found in Review (Section 3.7) → Plan Phases

| ID | Plan Phase | Status |
|---|---|---|
| BUG-1 | Fixed on the PR (Plan 0.3) | Done |
| BUG-2 | Fixed on the PR (Plan 0.3) | Done |
| BUG-3, BUG-4, BUG-8 | Fixed on the PR (Plan 0.3) | Done |
| BUG-6 | 2.2 | Covered |
| BUG-7 | Empty sequence: fixed on the PR (Plan 0.3). Self-triggering step: 7.10 | Covered |
| BUG-10 | Fixed on the PR by the second fix commit (Plan 0.3) | Done |
| BUG-11 | Fixed on the PR by the third fix commit (Plan 0.3) | Done |
| BUG-12 | Fixed on the PR in the third fix commit (Plan 0.3) | Done |
| `SequenceController.next()` empty default | 3.3 | Covered |

### 4.6 Section 3.5 (comments and naming) → Plan Phases

| Item | Plan Phase | Status |
|---|---|---|
| Javadoc and comment noise listed in 3.5 | 1.4 | Covered |
