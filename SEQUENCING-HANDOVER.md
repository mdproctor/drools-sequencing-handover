# Sequencing Restoration — Instructions for the Implementer

## Before you start (once)

0. Accept the invitation to this repository. Each chunk commits the journal and the
   learned notes here and pushes them, so you need write access before you start.

1. Clone this repository and run its setup script. Give it the repository you push to
   and your PR branch:
   ```
   git clone https://github.com/mdproctor/drools-sequencing-handover.git
   cd drools-sequencing-handover
   ./setup.sh <your-fork-url> <your-branch>
   ```
   To avoid a second download of drools, put `REFERENCE=/path/to/your/existing/clone` in
   front of `./setup.sh`. The script changes nothing outside this folder.

   This folder is "the working folder" in every document. After the setup it holds:

   | Path | What it is |
   |---|---|
   | `drools/` | A clone of your fork on your branch: the code that changes. It has a remote `analysis` with the original implementation and the fix commits |
   | `drools-original/` | The original implementation at commit `5fd8820e67c`, to read and port tests from. Never edited, never built |
   | `CLAUDE.md`, `AGENTS.md` | What your assistant is told at the start of every session: the goals, the rules and how to go about a chunk |
   | `SEQUENCING-*.md` | The documents (below), the journal and the learned notes |
   | `chunk` | Your guide through each chunk: where you are, a brief, the prompt, the review checklist and the commit commands |
   | `sequencing-review-bench/` | The review's benchmark sources; chunk 0.3 copies them into `drools/` |

   `drools/` and `drools-original/` are ignored by this repository's git and keep their
   own history. This repository tracks the documents, and from the first chunk on, your
   journal and learned notes.

2. Check what the script printed about the three fix commits. If it says one is missing,
   that is expected only if your branch predates it: chunk 0.3 cherry-picks it.

3. Read `SEQUENCING-INSTRUCTIONS.md` once, in full, before chunk 0.3. It defines the
   principles (P codes) and the gates (G1 to G11). You need to know what each gate
   checks in order to judge your assistant's reports. Read `CLAUDE.md` as well: it is
   what your assistant works by, and it is short.

4. **Start your assistant in the working folder, not in `drools/`.** That is where it
   finds `CLAUDE.md` (and `AGENTS.md`, for a tool that reads that name). It reaches the
   code as `drools/...`.

5. The build requires JDK 17 or later. Use two side-by-side terminals in this folder:
   one for `./chunk` and git commands, one for your assistant. You will copy the prompt
   from the first and paste it into the second.

## Starting test count

Run the suite command from the Work Breakdown's "Commands" section, in `drools/`, after
chunk 0.3 has cherry-picked the fix commits. Before chunk 0.3 the count is 262. You
should see:

```
drools-model-compiler:          Tests run: 219, Failures: 0
test-compiler-integration:      Tests run: 80,  Failures: 0, Skipped: 1
```

Total: 299 run, 0 failures, 1 skipped. The skipped test is
`bug7_selfTriggeringStepIsRejectedBeforeItStarts`; chunk 7.10 enables it. The suite
command builds what it tests, so no separate build step is needed before it.

## For each chunk, in the order of the Work Breakdown

Start at chunk 0.3 and take the chunks in document order. One chunk, one commit.
All commands below are run in the working folder.

**If you are ever unsure where you are, run `./chunk` with nothing after it.** It reads
the commits and the state of both repositories, and tells you how many chunks are done,
which is next, and the command for your next step. The numbered steps below are the same
thing in full.

1. Start from a clean state: `git -C drools status` and `git status` both show nothing.

2. Read the brief, then get the prompt and give it to the assistant in a fresh
   conversation:
   ```
   ./chunk 2.3 brief
   ./chunk 2.3
   ```
   The brief says what the chunk is for, where it sits in the plan, which Plan sections
   specify it, which gates it must pass and what each should show you, and what to read
   before you start (about ten minutes). One chunk per conversation, so that the rules
   and the learned notes are read fresh each time.

3. If the assistant stopped with pushback (its review before implementing found a
   problem), evaluate it. Tell the assistant to proceed, adjust, or skip. Do not dismiss
   pushback without reading the evidence — it may have found something the Plan missed.

4. Read the assistant's report against the review checklist:
   ```
   ./chunk 2.3 review
   ```
   The report opens with "For the reviewer": what was built, why it matters, and the
   two or three places in the diff most worth your own eyes. Open those places yourself
   (`git -C drools diff`) before anything else; it is the part of the review that
   nothing else replaces. The checklist then covers the review before the change, the
   chunk's own gates with what each must show, the review after the change, the code,
   the journal entry and the learned notes. A report that doesn't match the structure —
   no analysis, gates without output, no self-review of the diff — is incomplete. Send
   it back.

5. If every gate passed, commit. `./chunk 2.3 commit` prints the commands: one commit in
   `drools/` with the subject
   ```
   [incubator-kie#7345] sequencing chunk <ID>: <chunk heading>
   ```
   and one in the working folder for the journal entry and the learned notes, followed
   by `git pull --rebase` and `git push` there. The push shares the journal and the
   notes, so that what the work is finding can be seen and the documents corrected
   early; the pull brings any correction made since. A chunk that changes no file in
   `drools/` (a phase gate, an audit) uses `--allow-empty` there, with the gate results
   as the commit body.

6. If a gate failed, or the assistant stopped with a question, do not commit and do not
   start the next chunk. Record what differed. If the fault is in a document or in the
   benchmark sources, do not work around it: report it and the repository will be
   corrected. Then restart the chunk:
   ```
   git -C drools stash -u          # sets the chunk's changes aside; nothing is lost
   git checkout -- SEQUENCING-JOURNAL.md SEQUENCING-LEARNED.md
   git pull --rebase               # brings the corrected documents
   ```
   and go back to step 1. Drop the stash once the chunk has passed.

## What each file is for

All are in the working folder. Apart from the journal and the learned notes, don't edit
them: report what is wrong, and the correction arrives with `git pull`.

- **Work Breakdown**: 70 chunks in dependency order. Each lists its files, numbered steps,
  and the tests and gates that must pass. This is what you work from.
- **Plan**: the specification each chunk refers to: signatures, invariants and the reason
  for each. If a chunk and the Plan disagree, the Plan wins — please report it.
- **Instructions**: the principles (P codes) and the gates (G1 to G11) every chunk is
  checked against. See "How the Instructions file is used" below.
- **Comparison**: what differs between the original implementation and the PR. Read once
  for background.
- **Review Findings**: the record of why the Plan says what it says. Only needed if you
  want the reasoning behind a decision.
- **`CLAUDE.md`**: the assistant's orientation: that performance comes first and where
  that is defined and checked, how to go about the work (verify, don't guess; stop
  instead of choosing), where everything is, and the cycle of a chunk — a review before
  any change, the change, a review after it, then the record.
- **Journal** (`SEQUENCING-JOURNAL.md`): yours. The assistant reads it at the start of
  each chunk and appends an entry at the end. It carries what was actually implemented,
  what differed from the Plan, and what later chunks need to know. See "The journal"
  below.
- **Learned notes** (`SEQUENCING-LEARNED.md`): yours. `CLAUDE.md` imports it, so every
  session starts with it. See "The learned notes" below.

## Things to know

- Nothing in a chunk is meant to need a design choice. If a step seems to need one, or
  the chunk, the Plan and the code disagree, stop and ask instead of choosing.
- If the fault is in a document, don't work around it. Report it; the correction
  arrives with `git pull`, and you restart that chunk ("For each chunk", step 6).
- The suite command builds what it tests, so no separate build step is needed before it.
  `make dev` requires `jbang`; without it, use the Maven command in "Commands".
- A new test class is run by the suite command only if its name matches one of the
  patterns: name a new class in `TEST` `PhreakSequencer<Capability>Test` and a new class
  in `TEST_MC` `PatternDSLSequence<Capability>Test`.
- One existing test of yours changes meaning late in the plan:
  `withinStepMatchesImmediatelyOnActivation`. There is an inline comment on it in your
  PR explaining why:
  https://github.com/apache/incubator-kie/pull/7346#discussion_r4808521444
- The documents have been checked against the code and against each other, but none of
  the planned work has been compiled or run. Expect to find the occasional step that
  doesn't fit; that is what the stop-and-report rule is for.
- The assistant is told to push back when it sees something wrong or suboptimal — a Plan
  assumption that doesn't match the actual code, a step that would make things worse, or
  a better approach. If it flags something, evaluate it before telling it to proceed.
  Implementation will surface things the analysis didn't; that feedback is the point.

## How the Instructions file is used

- Your assistant reads it at the start of every chunk. You don't paste it in. The prompt
  and `CLAUDE.md` both tell the assistant to read it in full.
- Each chunk says which gates apply to it. The Instructions file is where each gate is
  defined: what to run and what counts as passing.
- Use it to check the report before you commit. For every gate in the chunk's "Gates"
  field, the report must show the command that was run and its output.
- If a gate cannot pass as defined, stop. Don't relax it and don't let the assistant
  reinterpret it. Report it, the same as any other mismatch.

## The journal

`SEQUENCING-JOURNAL.md` is the running record of what was actually built. Each entry
opens with a **Carried forward** section: a cumulative summary of what later chunks
need to know from all earlier entries. A new session reads the latest Carried forward
and the entries for the chunks the current one depends on; it does not need to read
every entry. This keeps the journal's token cost roughly constant instead of growing
with every chunk.

**What it carries:**
- What files changed and what key choices were made
- Anything that differed from the Plan's sketch, and why
- Anything discovered that later chunks need to know (a signature that ended up
  different, a dependency the Plan didn't mention, a nuance in the existing code)
- Anything left open

**What to look for in an entry:**
- Nuances should name specific code locations (`LogicGate.onMatched` — the re-read is
  load-bearing because...). If a nuance is in the journal but not in a code comment, or
  vice versa, one of them is missing.
- Pivots and diffs should cite the Plan section they diverge from. The next session reads
  the Plan expecting its version of the code — a journal entry that says "this is different"
  without saying "from Plan 2.2's sketch of PropagationTimer" leaves the next session
  guessing.
- Squash group suggestions help you plan the final commit history. You decide the groups;
  the assistant suggests based on what it touched.

**Your part:** Review the journal entry as part of reviewing the report. If it's wrong
or incomplete, correct it before committing. The next session trusts it. The journal is
committed in the working folder, not in `drools/`, so it never appears in a chunk's diff.

## The learned notes

`SEQUENCING-LEARNED.md` is where the work learns from itself. The journal records what
happened in each chunk and grows without limit; nobody can act on all of it. The learned
notes are the short list of what to do differently because of it: facts about the code
as built that the Plan's sketches don't show, mistakes made once and how to avoid them,
what moved a benchmark, what made a chunk go smoothly. `CLAUDE.md` imports the file, so
each new session begins with them as standing instructions.

The assistant revises the file at the end of every chunk, under rules written at the top
of the file: a note must be something a later chunk can act on, must name the chunk that
taught it, must have been verified, and must never override a document. A note that
turns out wrong is removed, not argued with.

**Your part:** read the diff of this file with every report (`git diff` in the working
folder). It is the cheapest place to steer the work: a note you add or sharpen is
read by every session after it, and a wrong note left in misleads every one of them. If
a note contradicts a document, the document has a fault — report it. If you want the
assistant to work differently and it is specific to how you two work, write it here. If
it should apply to anyone doing this work, report it and it goes into `CLAUDE.md`.

## Session boundaries

The default is one fresh conversation per chunk. The journal carries context between
sessions, so a fresh start is not a cold start.

When to continue a session instead of resetting:
- Two small consecutive chunks in the same files (e.g. 1.3 then 1.4) — the context is
  still warm and the journal overhead outweighs the benefit
- A chunk that pushed back on something and you resolved it — the resolution is in
  context, and re-explaining it to a fresh session loses nuance

When to insist on a fresh session:
- Phase boundaries (Phase 1 → Phase 2, etc.) — different area of code, different concerns
- After a large chunk with many file changes — the context is full of implementation
  detail that will crowd out the next chunk's Plan sections
- After correcting a journal entry or a document — the fresh session reads the corrected
  version without carrying the old one in context
- When the assistant starts producing lower-quality output or missing things it should
  catch — context fatigue is real; reset

When in doubt, reset. A fresh session with a good journal is better than a long session
with a tired context.

## Commit strategy

During implementation: one commit per chunk, using the format in "For each chunk" above.
This is the verification boundary — if a gate fails, you know which chunk caused it.

Before the branch lands: squash into semantically meaningful groups. Not one commit per
chunk and not one giant squash. Each group should tell a story: "this group restructured
filter dispatch from linked lists to bitmasks" or "this group restored the timer
strategies with the unified action pattern."

The journal's **Squash group** suggestions are a starting point. You decide the final
grouping. Each squashed commit message should carry:
- What the group does (1-2 lines, the subject)
- Why it's done this way — the nuances from the journal entries, not just "see Plan 2.2"
- What's non-obvious — the same things the code comments call out, so someone reading
  `git log` finds the same context as someone reading the code

The journal and the git history are two views of the same story. A nuance should be
findable from either direction: code comment → journal entry (by chunk ID) → commit
message (by squash group), and commit message → journal → code location.

