# Drools Sequencing Restoration

This repository is a working folder for restoring and optimising the sequencing engine
in Apache Drools. It holds the specification, the step-by-step procedure, the
instructions for an AI assistant, and the scripts that guide each step.

The work is done in 68 chunks, each independently verifiable and independently
committable. An AI assistant implements each chunk from a written specification; you
review every change and make every commit. Nothing lands without your eyes on the diff.

## Context

**The PR:** [apache/incubator-kie#7346](https://github.com/apache/incubator-kie/pull/7346)
— the sequencing engine on your branch
(`feature/sequence-within-completewithin-timeouts`).

**What happened:** a detailed review compared the PR's implementation against the
original (`sequentiallogic` branch, commit `5fd8820e67c`). The review found two
correctness bugs (fixed on the PR in three commits), several performance regressions,
and 12 capabilities from the original that the PR removed. It also found 12 PR designs
that are better than the original.

**The plan:** merge the best of both — restore every removed capability, fix every
performance regression, keep every PR improvement — in a structured, verifiable sequence.
The plan is a written specification: every signature, every field, every invariant is
decided before implementation starts. The 68 chunks apply it one piece at a time.

**Why this layout:** the assistant implements from a specification, not from memory. This
repository is what it reads at the start of every session. Fresh conversation, fresh
read of the rules, fresh read of what earlier sessions learned. The specification, the
procedure, the journal and the learned notes all live here, versioned and shared.

## Prerequisites

- **JDK 17 or later** (the drools build requirement)
- **Maven** (`mvn`) on the PATH
- **Git** 2.26 or later (for sparse checkout in `setup.sh`)
- **jbang** on the PATH if you want to use `make dev`; optional — the Maven commands in
  the Work Breakdown work without it
- **Write access** to this repository (accept the invitation) — the journal and the
  learned notes are pushed here after each chunk

## Quick start

```bash
git clone https://github.com/mdproctor/drools-sequencing-handover.git
cd drools-sequencing-handover
./setup.sh https://github.com/Rikkola/drools.git feature/sequence-within-completewithin-timeouts
```

To skip re-downloading drools if you already have a clone:

```bash
REFERENCE=/path/to/your/existing/drools ./setup.sh <your-fork-url> <your-branch>
```

This creates two folders (both gitignored):

| Folder | What it is |
|---|---|
| `drools/` | Your fork on your branch — the code you change |
| `drools-original/` | The original implementation at `5fd8820e67c` — read-only reference |

Then:

1. Read `SEQUENCING-HANDOVER.md` — it is the full procedure and takes about 15 minutes
2. Open two terminals side by side, both in this folder: one for `./chunk` and git
   commands, one for your assistant
3. Run `./chunk` — it tells you where you are and what to do next

## How the work flows

Each chunk follows the same cycle:

```
./chunk              where you are, what is next
./chunk 2.3 brief    what the chunk is for and what your part is (~10 min read)
./chunk 2.3          the prompt — paste it into the assistant
                     ↓ assistant works ↓
./chunk 2.3 review   the checklist — read the report against it
./chunk 2.3 commit   the commit commands
./chunk              what is next
```

**Your part per chunk (~30 minutes):**

| When | What |
|---|---|
| Before | Read the brief and the chunk's Plan sections — what must be true when it is done |
| Start | Paste the prompt into a fresh conversation |
| During | If the assistant stops with pushback, read the evidence and decide |
| After | Read the report against the review checklist; open the diff yourself at the places it names |
| Commit | Run the commit commands the script prints |

**The assistant's part:** read the specification, review the code against it, implement
the chunk's steps, run every gate, review its own diff twice (against the Plan and for
performance cost), write a journal entry, and report. It does not commit, push, or make
design decisions.

## What is here

### You read these

| File | What it is | When |
|---|---|---|
| `SEQUENCING-HANDOVER.md` | The procedure: setup, the chunk cycle, the journal, the commit strategy | Once in full, then as reference |
| `SEQUENCING-INSTRUCTIONS.md` | The 15 principles (P1–P15) and 11 gates (G1–G11) | Once in full before chunk 0.3; then to check reports |

### The assistant reads these

| File | What it is |
|---|---|
| `CLAUDE.md` | The assistant's orientation: performance first, verify don't guess, the cycle of a chunk |
| `AGENTS.md` | Points tools that read this name to `CLAUDE.md` |
| `SEQUENCING-WORK-BREAKDOWN.md` | The 68 chunks: files, steps, gates, dependencies |
| `SEQUENCING-RESTORATION-PLAN.md` | The specification: signatures, invariants, the reason for each |
| `SEQUENCING-COMPARISON.md` | The original and the PR compared; the Hard Rules |
| `SEQUENCING-REVIEW-FINDINGS.md` | The record of the review — evidence, not instruction |

### You both use these

| File | What it is |
|---|---|
| `SEQUENCING-JOURNAL.md` | One entry per chunk. The assistant reads and appends; you review and correct |
| `SEQUENCING-LEARNED.md` | What earlier chunks taught. The assistant revises; you steer |
| `chunk` | The script that guides each step — status, brief, prompt, review checklist, commit commands |
| `SEQUENCING-RETURN-TO.md` | Improvements deferred until everything is done. The project lead adds to it |
| `chunk-purposes.txt` | One-line summary of each chunk, shown in the status output |

### Infrastructure

| File | What it is |
|---|---|
| `setup.sh` | Run once — clones your fork, adds the analysis remote, checks out the original |
| `sequencing-review-bench/` | Benchmark sources; chunk 0.3 copies them into `drools/` |

## Two workspaces, two gits

This repository and `drools/` are separate git repositories with separate histories.

| | This repository | `drools/` |
|---|---|---|
| **Tracks** | Documents, journal, learned notes | Engine source code |
| **Commits** | After each chunk: journal + learned notes | After each chunk: the code change |
| **Pushed to** | `mdproctor/drools-sequencing-handover` | Your fork |
| **Commit subject** | `sequencing chunk <ID>: journal and learned notes` | `[incubator-kie#7345] sequencing chunk <ID>: <heading>` |

The `./chunk <ID> commit` command prints both sets of commit commands.

## The journal and the learned notes

The journal (`SEQUENCING-JOURNAL.md`) is the running record of what was actually built.
Each entry opens with a **Carried forward** section — a cumulative summary of what later
chunks need to know, kept under 300 words. A new session reads the latest Carried forward
and the entries for chunks the current one depends on; it does not need to read every
entry. This keeps context cost roughly constant as the work progresses.

The learned notes (`SEQUENCING-LEARNED.md`) are the distilled lessons: facts about the
code as built that the Plan's sketches don't show, mistakes made once and how to avoid
them, what moved a benchmark. The assistant revises them at the end of every chunk; you
review the diff and can add, sharpen, or remove notes. Every session starts with them.

Both are committed in this repository, not in `drools/`, and pushed after each chunk so
the work's findings are visible early and document corrections can be pulled in.

## Setting up the assistant

The assistant can be any coding AI that reads files and runs commands. `CLAUDE.md` is
what it works by; `AGENTS.md` points tools that use that name to the same file. The
prompt that `./chunk <ID>` prints is self-contained: it tells the assistant what to read
and what to do.

**To start a chunk:**

1. Open a fresh conversation in the assistant terminal, started **in this folder** (not
   in `drools/`). The assistant needs to find `CLAUDE.md` here.
2. Run `./chunk <ID>` in the other terminal and copy the output.
3. Paste the prompt into the assistant. It will read the files the prompt names, do the
   pre-implementation review, implement the chunk, run the gates, do the
   post-implementation review, write a journal entry, and produce a report.
4. The report starts with "For the reviewer" — what was built, why it matters, and the
   two or three places in the diff most worth your own eyes.

**One chunk per conversation.** This is deliberate: each session reads the rules, the
specification and the learned notes fresh. A long session accumulates stale context and
starts missing things. The journal carries context between sessions, so a fresh start is
not a cold start.

**When the assistant stops with pushback:** that is the process working. The assistant is
told to stop when it finds something wrong, suboptimal, or needing a decision. Read the
evidence it gives. If the fault is in a document, report it — do not let the assistant
work around it. If the pushback is wrong, tell it to proceed. If it found a real problem,
that is exactly the kind of thing the analysis should surface before code is written.

## Why the two reviews matter

The quality of this work comes from the reviews before and after each change, not from
the implementation itself. The code is specified — writing it is the straightforward
part. Getting it right, and keeping it fast, is where the reviews earn their keep.

### The pre-implementation review

Before writing any code, the assistant reads the source files the chunk touches and
writes an analysis:

- **Code against Plan, step by step.** For each step of the chunk, does what the Plan
  assumes actually hold in the code as it is now? This catches mismatches between the
  specification and reality before work starts — a step that assumes a method exists, a
  field that was renamed by an earlier chunk, an invariant the Plan relies on that the
  code does not enforce. Without this, the assistant would implement against a Plan that
  does not match the code, and the error would be in the diff.

- **Performance.** Which methods of the hot path does this chunk touch, and what does
  the change do to allocation, virtual calls and method size? If the answer is "none",
  the assistant says how it knows. This is where a seemingly harmless line —  a lambda
  passed to a method, a `new` inside a loop, a call through an interface — is caught
  before it is written.

- **Pushback.** Anything that is wrong, worse than what is there, or beaten by a better
  approach. The assistant stops and reports. This is where the Plan's assumptions are
  tested against reality. The Plan was checked against the code line by line, but none of
  the planned work has been compiled or run. The pre-implementation review is where the
  first contact with real code happens.

### The post-implementation review

After the code is written, the assistant runs every gate in the chunk's list (each is a
concrete check with output — not "I believe this passes" but "search found zero
instances"), then reads its own diff twice:

- **Diff against the Plan.** Every signature, field and order of calls is the Plan's, or
  there is a sentence in the Plan that allows the difference. This catches drift — an
  assistant that wrote something slightly different from the specification without
  noticing.

- **Diff for cost.** For every line added on or under the hot path: does it allocate,
  add an interface call, grow a hot method, or do per-signal what could be done once? This
  is the second performance check, now against the actual code rather than the plan.

- **The case most likely to be wrong.** The assistant names it and checks it. This is
  the adversarial step — what would you look at if you wanted to find a bug?

### Your part as reviewer

The review checklist (`./chunk <ID> review`) is what ties this together. It checks that
the report has the right structure — that the pre-implementation analysis names files and
findings, that every gate has a command and its output, that the post-implementation
review actually read the diff, and that the journal entry and learned notes are correct.

The part that nothing else replaces: **reading the diff yourself** at the places the
report names as most worth your eyes. The report tells you where to look and what to look
for. `git -C drools diff` shows the change. The gates verify the mechanically checkable
properties; your reading of the diff verifies the judgment calls — does this code do what
the Plan says, and does it read like the circuit it is?

If a report is missing structure — no analysis, gates without output, no self-review of
the diff — send it back. The checklist tells you what "complete" looks like.

## Key principles

1. **Performance is not negotiable.** The sequencing engine sits on the event path of a
   rule engine. Zero allocation on the hot path. As few virtual calls as possible. State
   in bitmasks and primitive arrays. Hot methods at most 325 bytecodes. These are
   measured by gates, not argued about.

2. **The assistant makes no design decisions.** Every signature, structure and order of
   operations is specified in the Plan. If a step seems to need a choice, the assistant
   stops and reports. You decide, or escalate.

3. **Every chunk has two reviews.** Before the change: the code is read against the Plan,
   step by step, and the hot-path cost is assessed. After the change: every gate is run
   with output, the diff is read against the Plan and again for cost, and the case most
   likely to be wrong is checked. Both are in the report.

4. **A fault in a document is never worked around.** It is reported, corrected at its
   source, and the chunk is restarted from a clean state.

5. **Tests are documentation, not just verification.** Every test should teach a
   developer what the capability does, how it composes with others, and where its
   boundaries are. Test names describe scenarios in plain language. Assertions check
   specific meaningful state, not just "it ran." When a capability composes with others,
   the compositions are tested — either with parameterised tests that loop through
   variants, or with enough discrete tests to cover the outer boundaries and
   representative intervals of the combination space. The full standard is in
   `SEQUENCING-INSTRUCTIONS.md`, Part 3.

## Where to start

1. Read `SEQUENCING-HANDOVER.md` — the full procedure
2. Read `SEQUENCING-INSTRUCTIONS.md` — the principles and the gates
3. Skim `CLAUDE.md` — what the assistant is told (it is short)
4. Run `./chunk` — it shows you chunk 0.3 and what to do
