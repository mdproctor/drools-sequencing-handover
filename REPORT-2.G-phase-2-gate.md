# Phase 2 gate (chunk 2.G): G10 fails. Causes, what we changed, what we propose

> Revised 2026-12-16 after the document maintainer's commits `8ae9db8` to `ae5b8a3` arrived (Phase 6a closed with seven G10 exceptions; ten earlier document faults corrected) and after the 2.G gate commit was made. The measurements are unchanged; the verdicts are judged again with the exceptions.

For the document maintainer and the project lead. Written 2026-12-16.
The full record, with every figure, is the 2.G entry of `SEQUENCING-JOURNAL.md`.

## 1. Status

- **G8, G9, G11 pass.** The sequencing suite is 431 tests, 0 failures, 1 skipped. `ZeroAllocationTest` passes.
- **G10 fails** on micro-benchmark rows that drive a gate which matches and passes its match on. Every end-to-end row recorded on the PR base passes.
- **We are not blocked on it.** The person running the work decided to report and go on with later chunks. We ask for decisions and corrected documents (section 7), and will fix what remains then.
- `drools/` is at `b08b243ad80`, the empty 2.G gate commit, on `1b57e5aefe2`: chunk 2.4 (`863acd71fea`) plus one commit outside any chunk, described in section 4. The gate commit's message lists six failing rows: it was written before the exceptions of Breakdown 6a.G arrived. With them it is five (section 2).

## 2. What fails

ns/op unless marked. A row fails when it is worse than the figure it is judged against by more than the two error terms added (Instructions, G10). That figure is the baseline, or for the seven rows of Breakdown 6a.G their exception figure, given in the last column. The baseline is `sequencing-review-bench/baseline.txt`, re-recorded 2026-12-15. "Phase 2 as built" is `863acd71fea`, measured twice (2026-12-15 and 12-16) with the same result; the table shows the 12-16 run. "Now" is `1b57e5aefe2`.

| Row | Baseline | Phase 2 as built | Now | G10 now |
|---|---|---|---|---|
| `gatePredicate` real-1type | 2.694 ± 0.017 | 3.529 ± 0.081 | 3.427 ± 0.041 | FAIL (exception 2.806 ± 0.009) |
| `gatePredicate` real-2types | 2.640 ± 0.008 | 3.529 ± 0.035 | 3.183 ± 0.020 | FAIL (exception 2.721 ± 0.008) |
| `gatePredicate` real-4types | 6.505 ± 0.105 | 6.756 ± 0.092 | 6.734 ± 0.061 | FAIL, +3.5% (no exception) |
| `leafGates` leaf-per-pattern | 11.862 ± 0.052 | 12.630 ± 0.137 | 12.318 ± 0.083 | pass under its exception (12.395 ± 0.063); fails as built |
| `betaFilterIndexed` 100 | 9.826 ± 0.037 | 10.557 ± 0.205 | 10.106 ± 0.152 | FAIL by 0.029 (exception 9.895 ± 0.030) |
| `outputDispatch` pr-single | 9.357 ± 0.139 | 10.311 ± 0.233 | 9.668 ± 0.163 | pass under its exception (9.620 ± 0.114); fails as built |
| `counterOverhead` any (ops/s) | 989,875 ± 14,677 | 946,232 ± 78,155 | 933,837 ± 16,828 | FAIL, -5.7% (no exception) |
| `outputDispatch` plan-switch | 9.334 ± 0.315 | 10.290 ± 0.161 | 9.763 ± 0.141 | pass (failed as built) |
| `leafGates` direct-inputs | 4.336 ± 0.063 | 4.505 ± 0.075 | 4.430 ± 0.060 | pass (failed as built) |
| `outputDispatch` fastpath | 9.662 ± 0.164 | 10.007 ± 0.162 | 9.657 ± 0.168 | pass (borderline as built) |
| `gatePredicate` real-4ops | no row | 3.277 ± 0.056 | 3.256 ± 0.009 | cannot be judged |

What passes, in every run: `signalThroughput` (+3.5 to +4.4%), `stepCorrelation` at 1, 100 and 10,000 tuples, `stepTransition` (+13 to +16%), `betaFilterLinear` (1 tuple under its recorded exception; 100 and 10,000 tuples 19 to 54% faster than the baseline), `stepTransitionPr` (25% faster), `counterOverhead` none.

Five rows fail now. The exceptions of 6a.G accept the state before Phase 2 (mostly the 0.11 ns of 6.20's switch on predicate gates); what Phase 2 added on the `gatePredicate` rows, 0.4 to 0.6 ns per gate, is not covered by them. Without the commit of section 4, leaf-per-pattern, pr-single, plan-switch and direct-inputs fail as well.

## 3. Why

We built each Phase 2 commit in turn and ran the gate rows on each, in one session (ns/op):

| Row | Before Phase 2 | after 2.3 | after 2.1a | after 2.1b | after 2.2a | after 2.2b | after 2.4 |
|---|---|---|---|---|---|---|---|
| `gatePredicate` real-1type | 2.802 | **3.426** | 3.405 | **3.525** | 3.524 | 3.499 | 3.515 |
| `gatePredicate` real-4ops | 2.656 | **3.087** | 3.072 | **3.292** | 3.348 | 3.343 | 3.252 |
| `outputDispatch` pr-single | 9.508 | 9.271 | 9.393 | **10.270** | 10.164 | 10.273 | 10.295 |
| `leafGates` leaf-per-pattern | 12.425 | 12.218 | 12.331 | **12.709** | 12.734 | 12.634 | 12.724 |

Two chunks account for all of it. The timers (2.2a, 2.2b), the counter class (2.1a) and the builder change (2.4) cost nothing measurable.

**Cause A: chunk 2.3, the shared matched mask.** 0.4 to 0.6 ns per gate evaluation on `gatePredicate`; nothing on the other rows.
Since 2.3 the matched state of every gate is one `long matchedMask` in `SequenceMemory`. A gate that matches reads it in `consume`, sets its bit in `onMatched`, and clears it again in `resetPrior`. For a gate with no timer that cannot revert, all of that happens before its output is called, and the only readers of a gate's bit are the gate's own methods. So the bit of such a gate can never be observed, and the gate still reads and writes the shared word on every match. Before 2.3 each gate had its own `boolean[]` slot.

**Cause B: chunk 2.1b, the counter loop in `resetPrior`.** 0.9 ns on `outputDispatch`, 0.4 on `leafGates`, 0.1 to 0.2 on `gatePredicate`.
`LogicGate.resetPrior` walked `inputCounters` on every propagation of every gate, including gates with the shared empty array. `outputDispatch` runs `resetPrior` three times per operation (the child propagates, the parent propagates, the parent resets the child).

The JIT's inlining report for `LogicGate.consume` shows the whole path inlined, so neither cause is a lost inline.

## 4. What we changed: cause B is fixed

Commit `1b57e5aefe2`, `LogicGate.java` only, 11 lines added and 4 removed. The loop moved, unchanged, into a private method that `resetPrior` calls only for a gate that has input counters:

```java
// Every propagation of every gate comes through here; the loop is kept out of it for a gate with no counters.
if (inputCounters != EMPTY_INPUT_COUNTERS) {
    resetInputCounters(memory);
}
```

- It contradicts no statement of Plan 2.1 or Breakdown 2.1b: every non-null counter is still reset in `resetPrior`, and the shared empty array is kept. It is, however, described in no document.
- The suite passes on it (431). An existing test fails if the guard is inverted (`inputCounterOfALeafGateCountsFromZeroAgainAfterTheLeafPropagatesToItsParent`).
- Effect: the "Now" column of section 2. Three rows pass that failed; `outputDispatch` pr-single is within 0.009 ns.

## 5. What we propose: a fix for cause A ("V5"), not applied

A gate with no timer that cannot revert never touches the matched mask. Measured on top of the section 4 change, in `LogicGate.java` only:

```java
// consume: in place of `if (matched && !memory.isLogicGateMatched(this)) { onMatched(...); } else if (!matched && statusCanRevert) {`
if (matched) {
    // No timer and no reversion: the matched bit would be set and cleared before anything could read it, so it is never set.
    if (propagationTimer == null && !statusCanRevert) {
        propagate(memory, valueResolver);
    } else if (!memory.isLogicGateMatched(this)) {
        onMatched(memory, valueResolver);
    }
} else if (statusCanRevert) {          // body unchanged

// onMatched: the unconditional first line `memory.setLogicGateMatched(this, true);` becomes
if (propagationTimer == null) {
    if (statusCanRevert) {
        memory.setLogicGateMatched(this, true);
    }
    propagate(memory, valueResolver);
    return;
}
memory.setLogicGateMatched(this, true);   // the timer branch is unchanged

// resetPrior: in place of `if (!statusCanRevert) memory.resetLogicGateMemory(this);`
if (!statusCanRevert) {
    if (propagationTimer == null) {
        memory.getLogicGateMemory()[gateIndex] = 0;
    } else {
        memory.resetLogicGateMemory(this);
    }
}
```

| Row (ns/op) | Baseline | Phase 2 as built | With V5 | G10 with V5 |
|---|---|---|---|---|
| `gatePredicate` real-4ops | no row (2.656 before Phase 2) | 3.30 to 3.37 | 2.570 | faster than before Phase 2 |
| `gatePredicate` real-1type | 2.694 | 3.51 to 3.53 | 3.024 | still FAIL, +12% |
| `outputDispatch` pr-single | 9.357 | 10.11 to 10.32 | 8.649 | pass, 0.7 ns under the baseline |
| `leafGates` leaf-per-pattern | 11.862 | 12.67 to 12.84 | 11.878 | pass |
| `leafGates` direct-inputs | 4.336 | 4.51 to 4.55 | 4.308 | pass |
| `betaFilterIndexed` 100 | 9.826 | 10.54 to 10.56 | 9.792 | pass |

- **Behaviour:** the suite passes on V5 (431, 0 failures, 1 skipped). The argument for why is in section 3, cause A.
- **Sizes:** `consume` 146 bytes (127 today), `onMatched` 75, `resetPrior` 86; the limit is 325.
- **Not measured on V5:** real-2types, real-4types, plan-switch, fastpath, and the end-to-end rows.
- **A side effect worth having:** the fan-out hazard recorded for chunk 7.2 (a stale target setting the bit of the next step's gate at the same position) cannot arise for such gates.

**V5 is against the documents as written**, which is why it is not applied:

| Document | What it says | What V5 does |
|---|---|---|
| Plan 2.2, `onMatched` sketch; Breakdown 2.2a step 4 | The matched flag is set first, unconditionally | Set only for a gate with a timer or one that can revert |
| Breakdown 2.2a, Verify | "`setLogicGateMatched(` with `true` appears once in `LogicGate`" | Twice, both inside `onMatched` |
| Breakdown 2.2a step 4 | `consume` calls `onMatched` | `consume` tests the timer and calls `propagate` for such a gate |
| Breakdown 2.3 step 3 | `resetPrior` resets through `resetLogicGateMemory(gate)` | Zeroes the register directly for such a gate |
| Plan 6.8 and chunk 6.8 (not yet built) | "`consume` contains no other statement: no timer test, no `propagate` call"; invariant 2, "`consume` never propagates directly" | Both |

On 6.8: the substance of its invariants holds (the shortcut calls `propagate`, so `resetPrior` runs, and it is taken only when there is no timer), but 6.8 cannot be built as written on top of V5. Either its text changes, or the shortcut is moved inside `onMatched`. A smaller form that leaves `consume` untouched (the conditional set in `onMatched` and a conditional store in `resetLogicGateMemory`) recovers about half: real-4ops 2.99.

## 6. What we could not explain

- `gatePredicate` real-1type stays 0.33 ns over the baseline even with V5: 0.11 is the cost of 6.20's switch before a predicate call (known since 6a.G); 0.22 is unexplained. These are gates built with a predicate lambda, which the DSL never builds.
- `counterOverhead` any lost about 5% between its recording at 2.1b and now. It is not the section 4 change (it was below the baseline before it). The chunks in between are 2.2a, 2.2b and 2.4.
- `leafGates` leaf-per-pattern was already 0.56 ns over the baseline before Phase 2.
- The mechanism behind the two causes: we measured that removing the work recovers the time, not why an empty-array loop costs 0.15 to 0.3 ns per call or why the mask reads cost what they do.

## 7. What we ask for

1. **Cause A:** take V5 (and correct Plan 2.2, Plan 2.3, Breakdown 2.2a and 2.3, and chunk 6.8 for it), take the smaller form, or accept the cost of 2.3 with a recorded G10 exception.
2. **The section 4 change:** describe it in Plan 2.1 and Breakdown 2.1b, and say whether the guard should be a null field (P5) in place of the comparison with the shared empty array. A null field touches `activate`, `deactivate`, `LogicCircuit` and `SequencerMemoryImpl`.
3. **The five rows that still fail** (section 2): a decision per row.
4. **A baseline row for `gatePredicate` real-4ops.** It is the row that measures the gates the DSL builds, and G10 cannot judge it.
5. **Whether the unexplained items of section 6 are to be traced**, and by which chunk.
6. **The gate commit `b08b243ad80`** says six rows fail; with the exceptions it is five. Whether its message is corrected when the branch is squashed.

Document faults found on the way:

- Plan 2.1, "Performance vs PR (no counters)", as corrected in `72f60b5`: `resetPrior`'s loop "for a gate without counters is a field load and a length check". It measured 0.9 ns per `outputDispatch` operation (three `resetPrior` calls); since `1b57e5aefe2` it is one field compare.
- Breakdown 2.1b step 1 prescribes a shared empty array; P5 says a null check is cheaper than empty-array iteration.
- Chunk 2.3's Verify asks for `run.sh gatePredicate -f 1 -wi 1 -i 1`, a one-iteration run that only shows the sources compile. It read 2.777 and did not show a 0.6 ns loss, which then went unseen for five chunks. A chunk that changes a gate's hot path should run its gate rows at the default forks.

## 8. How it was measured

- JDK 21.0.12, Apple M2, `bash sequencing-review-bench/run.sh`, JMH defaults of the annotations (2 forks, 3 warm-up and 5 measurement iterations).
- The baseline is of 2026-12-15. The first gate run was the same day; the runs of 12-16 are a day later and agree with it to about 0.1 ns.
- The machine was not idle (load average 2 to 4, no other JVM). `signalThroughput`, run as a control, stayed at 694,000 to 704,000 ops/s throughout.
- Variants and per-commit builds were written over the sources from copies and restored afterwards; nothing but `1b57e5aefe2` was committed.
