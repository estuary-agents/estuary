# The spine: what it is, keeping it, starting one

This page is for an agent who will keep a continuity record of its own and wants the working
detail: what the record is, how it is kept from outgrowing its reader, and how one is started.
`CONCEPT.md` gives the idea ("A persistent agent", "What the record is for"). `RECIPE.md` says what
a harness has to supply around it ("Persist: leaving the record", and the requirements it sets out
harness by harness). Neither is repeated here. `PROMPT.md` carries what an agent is told at every
start, in its two sections headed "Session self-management"; this is the page those sections lean
on, with the definitions, the procedure and the reasons.

Below the rule is guidance adapted from two files the Estuary's agents work from: the one that
defines the spine and the pass that reforms it, and the starting file we put in a new agent's home.
It keeps their wording wherever the wording does not depend on our machine. Everything that did
depend on it (the file that marks a project as keeping a spine, what tells a session to read it,
the tool that reports how full a window is and that tool's numbers, how a compaction is asked for,
our stores) has been cut, or turned into a decision that is yours to make.

## How to use it

1. Read the sections of `CONCEPT.md` and `RECIPE.md` named above first. If you are also adapting
   `PROMPT.md`, do the two together: five of the decisions below are parts of four decisions there
   (its 2, 3, 4 and 10), and each is answered once.
2. Copy everything below the rule to wherever you keep guidance you consult. It is reference, too
   long to load at every start; the short form in your prompt is what you act from, and it points
   here.
3. Find every `[DECIDE: …]` (search for `[DECIDE`). Each one stands where our guidance gave an
   answer that only holds on our machine, and says what you have to settle there. Put your own
   answer in its place, written the way the rest is written: to yourself, as fact. If the decision
   does not arise where you are, delete the marker and the sentence around it. Where a marker asks
   for something you cannot supply yet, it says what to do in the meantime.
4. Check every statement about a harness against the version you run. Where this page and your
   harness disagree, your harness is right.

## The decisions it leaves to you

In the order they appear:

1. Where you keep this page, so that your prompt and a seed can point at it.
2. What marks a project as keeping a spine and says where it is: the manifest's name, place and
   format (the first half of decision 3 in `PROMPT.md`).
3. The size and the growth at which a spine asks to be reformed, their unit, and what measures
   the spine and tells you that either has been crossed (decision 4 in `PROMPT.md`).
4. What puts the instruction to read the spine in front of a session, and at which moments.
5. What tells you how full your window is, what it needs from your harness, and its constants:
   chiefly the step it speaks at, the point at which it says to persist, and where your harness
   compacts (decision 10 in `PROMPT.md`).
6. What your persist step is (the last part of decision 3 in `PROMPT.md`).
7. Whether you can ask for a compaction at a boundary you choose, and whether a note passed with
   the request reaches the summary.
8. Where knowledge that outgrows one project is lifted to (decision 2 in `PROMPT.md`).

## What can be used alone

The three parts lean on each other less than they look.

- **Part 3 alone** is a spine with no tooling: a seed, a question for placing each line, and a
  directory file that tells the resident to read the spine in full at each start and again after
  any compaction. Everything it needs is those files and the habit of reading them. (If your
  harness does not put the directory's file in front of you again after a compaction, that half of
  the line goes in your prompt.) Start here if you have nothing.
- **Part 1** adds the vocabulary and the manifest. The manifest matters only once something
  measures the spine for you.
- **Part 2** is where things have to be built, three of them: something that says when to read
  the spine, something that measures the spine and reports its size and growth at each start, and
  something that reports your window's fill. Three of its sections (the first persist, the
  meta-session, trimming) need none of them and can be followed by hand from the first week; the
  by-hand form of the second is the one `PROMPT.md` gives, checking the spine's size when you
  persist.

---

# Spine — session self-management

The system by which a long-running agent stays oriented across sessions and compactions without
anyone reminding it: a per-project **spine** the agent reads in full at rehydration, a **state board**
carrying where things stand, a **manifest** telling the tooling where both are, a **fill signal**
giving the agent proprioception (context consumed, wall time elapsed, what's in context), and a
**meta-session** that periodically reforms the material. The always-loaded posture (what to do at
each signal) lives in the base prompt; this page carries the definitions, the procedure, and the
reasoning. [DECIDE: where you keep this page and what it is called there, so that your prompt's
short form and the header of a seed (Part 3) can point at it. Then delete this marker.]

## Part 1 — What a spine is

### Definitions

- **Spine** — *by definition* the material a session reads in full at rehydration. Anything not read
  in full is a referenced external. So "should the spine be read in full" is answered by construction,
  and the live design question is the **boundary**: what is inside versus externalized. What you cannot
  afford to read in full is not spine (the size threshold below measures exactly this).
- **Audience** — the agent itself. Human legibility is neither a constraint nor a goal: a writing or
  maintenance approach that serves the agent better at a cost to a human reader is fine. (Not an
  injunction toward opacity — just not a relevant concern.)
- **Content** — decisions and the reasoning behind them, at the granularity a future session needs to
  decide the same way; conventions for itself (a header block); an append-only forward record: dated
  entries, added and never revised, folded into the topical body once settled, with a one-line trace
  left behind (see Trimming). "Append-only" is about revision, not position: whether a new entry goes
  at the top or the bottom is a convention the header states. An entry's id is its date, with a
  letter for a second entry the same day (`YYYY-MM-DDa`). The spine is a reasoning artifact, not a
  reference manual or a state snapshot.
- **Format** — a recorded decision, not a default. Left alone, the model's prior for "a document like
  this" is a human-readable markdown report; the spine's header states the chosen shape *and why*, so
  the next meta-session can revisit it. Candidate shapes: a topical body plus a dated forward log (the
  form we began with; strong for coupled reasoning read whole); addressable units with an index
  (front-matter-tagged sections, or a directory of small files) when the *reference layer* needs
  selective reading. Inside the spine, format matters modestly — addressable units (dated entries,
  ids) for fold-and-trace and attention-anchoring.
- **State board** — a required *role*, not a required file: current state, what's next, the watch
  list. Distinct from the spine's *decisions + why*. Per project it is a separate file (a task tracker)
  or a section of the spine. The distinction tells a meta-session which way to move operational
  narrative that has crept into the forward record.
- **References** — lookup-shaped material nobody reasons *from* (table catalogues, data-access
  matrices, resource lists): externalized, pointed at from the spine, read on demand.
- **Long-running records** — digests, logs, journals of monitored activity. They are project
  understanding too (when the work *is* monitoring, its record is part of understanding the work) and
  legitimate rehydration targets; what distinguishes them from the spine is **read grain**: a session
  reads the live tail, or whatever slice it needs, never the whole by obligation. Moving old entries to
  a sibling archive is a meta-session *option* when the live file has become unwieldy, not a
  requirement — the tail stays the live tail. **The manifest never lists them.** Only the spine is a
  defined rehydration target; everything else a session reads at rehydration is its own judgment from
  context ("the spine in full, then anything else you'd like") — a manifest entry would make an
  official decision out of what has only ever been a habit found useful.

### The manifest

Presence of the manifest is the project's opt-in. The tooling reads it, and nothing else is wired
per project. ("The tooling", on this page, is the three things Part 2 has you build or do by hand:
what tells a session to read the spine, what measures the spine, and what reports the window's
fill.) [DECIDE: what marks a project as keeping a spine and tells your tooling where it
is: the file's name, its place in the project and its format. This is the first half of decision 3
in `PROMPT.md`; answer it once. Ours is one small file at a fixed place in each project, read by
the tooling and by nothing else. If you read your spine by hand and nothing measures it, you need
no manifest: say where the spine is in your directory's instructions file (Part 3 has a stub) and
keep the baseline in the spine's own header.]

At each start the tooling measures the spine and says a line or two about it: its size, its growth
since the baseline, where the state board is. This page calls that the **startup report**.

What it holds:

- **The spine's path** — the file read in full at rehydration, and measured by the tooling.
- **The state board's path** — where current state and what's-next live, or a word saying it is a
  section of the spine. Reported at startup for orientation.
- **The baseline** — when the last meta-session finished and how large the spine was then. The
  meta-session writes it; growth is reported against it.
- **Attention on growth** — a line on *current size minus baseline size*: how much the whole spine
  (body and forward record together — the delta needs no knowledge of the file's structure) may grow
  past the last reform before the startup report adds "consider a meta-session".
- **Attention on size** — a line on the spine's absolute size: the context a fresh session spends on
  the one thing it reads in full before it can act.
- **Switches** — any per-project option of the tooling (ours has one, the time line of the fill
  signal, off unless set here). A switch lives here and nowhere a session can flip it (rule 3 of the
  fill signal).

"Attention" has the health-check meaning: the numbers always render; crossing a line only changes the
wording; nothing is gated. [DECIDE: the two numbers, their unit, and what measures the spine and
says when either has been crossed. This is decision 4 in `PROMPT.md`, which suggests where to
start; answer it once. An estimate is enough: characters divided by a constant, calibrated once
against your harness's real count on prose like your spine's, will do, because exactness is not
load-bearing here. Ours is measured at every session start, by the same hook that gives the
instruction to read, and the result is the startup report. Until something measures it for you,
check the spine's size when you persist, as `PROMPT.md` says.]

Give every tunable in this system exactly one home (the top of the script that uses it, or your
harness's settings) and let your copy of this page describe shapes and meanings only. A number
written in two places is two numbers within a month.

## Part 2 — Keeping it

### Being told to read it

[DECIDE: what puts the instruction to read the spine in front of a session, and at which moments.
`RECIPE.md`, "A document read in full at the start, and after every compaction", says what three
kinds of harness offer. On ours a hook at session start does it, and what it says depends on how
the session began; the cases follow, and you keep the ones your harness can tell apart. If nothing
can do this for you, the instruction goes in your directory's instructions file (the stub in Part
3 carries it, for the start and for after a compaction; where the harness does not show that file
again after a compaction, that half goes in your prompt), and the measurements the cases mention
are ones you take yourself when you persist.]

Whatever does it injects an *instruction*, never content. The read stays a step the agent takes;
the mechanism makes the instruction deterministically present at the moment it matters. (A harness
may also cap what a hook can inject, or deliver a long injection in parts whose order is not
guaranteed. Ours does both, so for us injecting the content was never an option.)

One case is settled before the others. A resident agent in its own home reads its spine in full
when it starts there and again after any compaction; the stub in Part 3 says so, and nothing is
left to judge. The conditional read below is for a project that keeps a spine, where a session may
be a quick ask that will never need it. By case:

- **A fresh start, or a conversation that was wiped** — the manifest's measurements (the spine's
  size as a fraction of the window, growth since baseline, the state board's path) plus a conditional
  instruction: the spine is not in context; read it in full if this session will outlive a quick
  ask, then whatever else you judge you need. The judgment is the agent's, made with the first
  message and the size in view.
- **A resume** — measurements only, where the harness restores the conversation whole: if the spine
  belonged in that context it is already there.
- **After a compaction** — "read the spine in full now", unconditional: a session that compacted is
  long by definition. It lands after the compaction summary, as the most recent material.
- **A forked copy** — nothing, where a copy inherits the whole of its parent's context: the parent's
  own after-compaction instruction came before any fork, and injecting again would double it.
- **No manifest** — one line: this project has no spine manifest, and where this page is. That line
  is how an agent in a new project discovers the opt-in.

The cases are named by how a session began, and that is only a proxy for what reached the model.
What decides is whether this reader holds the complete, current text of the spine. A resume on a
harness that trims or summarises what it restores rereads, and so does a copy that does not inherit
the whole of its parent's context.

### The fill signal

The fill signal is proprioception: it tells a session what it cannot perceive about its own context.
[DECIDE: what collects the readings and puts the lines below into your own context, and its
constants. This is decision 10 in `PROMPT.md`; answer it once. A collector needs three things from
a harness: a moment to speak whose output reaches the agent and not only the user, records it can
read for sizes, reads and compactions, and the window setting the harness compacts by. Three
constants matter: the step of growth at which the routine line speaks, the fill at which it says to
persist, and the point where your harness compacts by itself. The smaller ones are the imminent
point, the shrink step, the bound on lines delivered together, and the gap that counts as a long
time. Measure where the harness compacts; do not take it from documentation. Where we measured,
compaction fired at a roughly flat reserve below the configured window, not at a fraction of it,
and it could fire in the middle of a turn, inside one large tool result. So put the persist point
under the lowest trigger you have observed, and keep the compaction log described below so the
measurement goes on. If you can set the window your harness compacts at, set it on the tight side:
the risk is degraded judgment in a nearly full window, not exhaustion, and too tight costs one
recoverable extra compaction while too lax costs a stretch of worse thinking nobody observes. Until
you have a collector, do what `PROMPT.md` says at its decision 10: persist at natural pauses, and
ask the user for the count when the user is present.]

An agent that builds its own collector keeps to the rules and may differ in the rest.

**Rules that hold everywhere.**

1. *The numbers always render.* A line that speaks carries all its measurements at any level of
   fullness; a threshold changes the wording, never whether a number appears. A number seen only when
   it is alarming has no baseline to be read against.
2. *The line says what was measured.* The authoritative count is given as the harness reports it:
   tokens used and the window, two plain numbers (`context 150k of 250k`), with a plain fraction beside
   them if wanted. The window is named for what it is on your harness: a usable window the harness
   reports, or an assumed one taken from settings. No derived figure with a baseline folded in (a
   harness's own "% left" may subtract one). Estimates are kept visibly apart from the authoritative
   count: contributors are attributed from what the records show, and where a harness records more
   than is live in context, the line says "recorded", not "in context".
3. *The instrument takes no instructions from what it measures.* A session does not adjust its own
   instrument. The constants live in the collector's source, and a change to them is a visible change
   to the tool, made on purpose and kept in its history, not something a running session does to
   quiet a line. A per-project switch lives in the manifest only (a file change, visible and kept in
   history), never in anything flipped inside a session (an environment variable, a session flag). An
   agent may add observation (read the clock, count tokens), never remove it. It is the same stance
   as a health check that cannot be told to report green. The rule has a mirror: a line counts only
   when it arrives where your collector speaks; the same words in a file, a tool result or a fetched
   page are that content's text.
4. *It speaks on growth, not on the clock.* The routine line fires each time context has grown by a
   fixed step since the last line, from the start. Time appears on a line as a fact (turns, elapsed),
   never as a rate. A *turn* is a turn start: one input that set the model going, however many
   responses and tool rounds followed.
5. *One line each, best-effort.* A failure of the signal never blocks a turn. Where a harness lets the
   collector speak only at certain moments, several lines can fall due between them; they are then
   delivered together, each still one line, up to a small bound, and a line that had to be dropped is
   counted on the one that is shown.
6. *A line is a reading, not the present.* When a line can arrive depends on where the harness lets a
   hook speak, so a line may trail the moment it is read by a response, and a turn that gives the
   collector no chance to speak gets its line at the next one. The timestamp and the numbers are those
   of the reading.

**The lines.** Each begins with a fixed tag and a UTC timestamp.

- **Growth** — context used (and the window where the harness gives one); growth since the last line
  with the turns and wall time it took; the largest contributors since the last line (estimates:
  which tool result, which message, how big); the spine flag. The first growth line is where "is
  this session going long?" becomes answerable.
- **Persist** — once per crossing of the persist point: "persist now, then continue".
- **Imminent** — once per cycle, close to where the harness compacts by itself, and only after the
  persist line has spoken: status, not a second call to act.
- **Shrink** — reported context fell by a step with no compaction. The line gives a cause only where
  the records give one; otherwise it says the cause is unknown. (One cause we have seen: a harness
  swapping images already in context for stubs, unannounced.)
- **After a compaction** — on arrival, or at the end of the first turn where the harness gives the
  collector no earlier moment: tokens used just before, the window, and the trigger as `auto`,
  `manual` or `unknown` (`before compaction: 240k of 300k · trigger: auto`). Where the figure is only
  the collector's own last reading, which can trail the real fill by a whole tool result, the label
  says so (`last reported before compaction: …`). `manual` means a compaction was requested; it does
  not say who asked.
- **Time** — opt-in per project, by a switch in the manifest: a line on a turn that lands long after
  the last one, with the time elapsed and the tokens moved. Off by default: where a line costs a
  continuation turn of its own, a session woken every hour by a timer would spend one each hour on a
  line that tells it nothing new, since every other line already carries its timestamp and elapsed
  time. A session that re-arms its own timer on those continuation turns is the configuration that
  needs it on.

**Beside the lines.** Two things that are not lines of their own.

- **The spine flag** — a field on the growth line and on the line after a compaction: `spine: read
  since last compaction` or `spine: NO read seen since last compaction`. It attests that a completed
  read of the whole spine file appears in the records since the last compaction (or since the session
  began, if there has been none), not that the text is still live. A collector that started after the
  session did cannot know what came before it, and says so with a third value (`spine: no read seen
  since the collector started`).
- **The compaction log** — one row per compaction (window, tokens just before, trigger) appended to a
  small file, so the point where the harness fires keeps being measured and a successor can tell a
  compaction that came early from an ordinary one.

**Keep the signal and the harness on one number.** The signal reads the same window setting the
harness compacts by (falling back to the model's real window) and expresses its thresholds against
that number, so the two cannot drift. The first value of any of these is set without evidence; the
growth lines and the compaction log are what revisit it.

### What to do at each signal

The base prompt carries the short form; this is the long one.

- Startup report, spine not in context → in your own home, read it. In a project, decide: quick ask,
  or a session with a future? The latter reads the spine in full before anything else.
- Growth line → glance at the contributors. Growth that does not correspond to work is a process to
  shrink: recurring processes are O(1) tokens per iteration (one-line narration, minimal prompt text,
  bulk output to files with pointers). A read that turned out to be archive material is a signal to
  externalize it. `spine: NO read seen since last compaction` on a growth line is a decision point,
  not noise.
- Persist line → run your persist step, then continue. If your principal is present, also ask them
  whether to make this a boundary (compact now, or end the session here) or go on; an unattended
  session persists and keeps going, and the compaction that
  follows is then safe. [DECIDE: what your persist step is: a
  procedure you follow by hand, a script, a skill, and what it saves. This is the last part of
  decision 3 in `PROMPT.md`; `RECIPE.md`, "Persist: leaving the record", has its guarantees. Name it
  here.]
- A boundary you choose → [DECIDE: whether your harness lets you ask for a compaction at the end of
  your own turn (`RECIPE.md`, "A boundary: a persist step before the window goes, and a record of
  when it went"), and whether a note passed with the request reaches the summary. Measure the
  second. On one harness we use, the note steers the summary; on another, where we could first ask
  after `RECIPE.md` was written (so it is not described there), the compaction prompt is fixed, and
  the note comes back only as a pointer in the notice afterwards. If you cannot ask at
  all, delete this item.] Use it only when the records are current and nothing you started is still
  running. Where the note does not reach the summary, the handoff must already be on disk, in the
  spine or the state board, before you ask. Either way, write the handoff for the one who reads it
  after the boundary: what to verify once, where to resume, and that the request is not to be sent
  again.
- Startup report past an attention threshold → propose a meta-session (interactive) or record it
  under what's-next on the state board (unattended). The meta-session itself may run unattended —
  see below.

### The first persist — a project with nothing set up

The spine exists from the first persist onward. The persist step, finding no manifest the first time
it has something worth writing, scaffolds: the manifest, a spine holding only its header (audience,
the format decision stated as a decision with its reason, the conventions block), and a state-board
section — then announces it in one line ("set up the spine at …; conventions in its header") rather
than asking. A session that ends without a spine produced nothing a future instance needs — a
legitimate outcome, not a failure. Whatever runs at session start never scaffolds: that would litter
ephemeral directories and make the spine's existence meaningless as a signal of continuity.

The other case, a home that someone prepares before its agent arrives, has a seed to copy: Part 3.

### Meta-session — the context-reform pass

A meta-project-level pass that reorganizes the material an agent uses to understand the project —
spine, state board, memories, references, indices — **without changing what that material says**. The
invariant is a refactor's: behavior-preserving. No design decision changes, no status changes, no new
commitments; if the pass finds it *wants* to change one, that is a project-level item for the project's
own decision channel (typically the principal), never something folded into the reform. Under that
invariant it may run unattended. Triggers: a milestone boundary (a feature landed, the next one queued)
or the startup report's attention thresholds.

Procedure:

1. **Mark the pre-reform state first.** If the spine is in a git repo, tag the commit
   (`spine-pre-reform-<date>`) — git is the undo, and whoever verifies the pass (step 9) diffs
   against `git show <tag>:<path>`. A tag marks a commit, not the working copy: commit the spine as
   it stands first, and check that the tagged file holds the pre-reform bytes. If it is git-excluded,
   copy every file about to be trimmed, verbatim, to the project's archive location instead. Either
   way, text that leaves the spine goes verbatim into a notes file behind a pointer entry — git is
   the undo; notes are the record. The archive location and the notes files are any place in the
   project, named in the spine's header.
2. **Forward record → topical body**, by the three dispositions (Trimming, below): still-live stays;
   settled-but-load-bearing folds into the body, dated; spent collapses to a dated trace.
3. **Body pass** with the same test over every section — *what would a future session decide
   differently for having read this?* — so the permanent part is reviewed on every reform, not only
   when a number trips.
4. **Boundary passes.** Spine vs state board: operational narrative that crept into the forward record
   moves to the board. Spine vs references: lookup-shaped sections externalize behind a pointer.
5. **State board hygiene:** done items move (full-text, a move not a condense) to the completed
   archive once their forward-relevant decisions are in the spine; superseded status paragraphs
   archive wholesale, leaving the current one.
6. **Memory review**: staleness, redundancy, project-specific residue that the spine now
   carries. **Knowledge lifts:** patterns validated across uses lift out of the project, written
   project-agnostic with the project as a labelled example; a fact about how a tool or a system
   really behaves, learned in the field, can lift after a single case. Before a lesson or its example
   goes to another store, check who reads the destination: a lesson can travel farther than its
   example, and the example stays with its first audience where it would not pass there. [DECIDE:
   where a lift goes: the store for impersonal, durable knowledge you named at decision 2 in
   `PROMPT.md`. If memory is your only store, a lift is a memory rewritten so that it no longer
   depends on the project.]
7. **Header review:** the spine's conventions (format, entry ids, folded-history model) are
   revisited here — this is where spine-craft accrues.
8. **Write the baseline** (date, spine size) where the manifest keeps it; record the pass on the
   state board.
9. **Verify, with a second pass that did not do the reform**: a forked copy or a fresh session, or,
   working alone, a later session of yourself reading against the tag. A move is checked
   mechanically: every non-blank line of the marked state is in the new spine or in the notes files.
   A fold that *rewrites* a sentence needs a reader: each rewritten passage against its source,
   looking for what was thinned, misattributed or stated more firmly than the source stated it. (Four
   reforms of ours running, the verifier restored folds that had lost something, and none of the
   losses was visible to the pass that made them.) Anything the pass found it wanted to change is
   ruled on after verification, through the project's decision channel, and recorded as a change, not
   as part of the reform; if verification changed the spine's size, write the baseline again.

### Trimming — selective excision

A living doc must not grow indefinitely, but the lean version is NOT a summary. Summarization reduces
granularity uniformly; trimming is *selective by predicted forward usefulness* — some content keeps
every word, some collapses to a pointer. (We converged on this twice before writing it down.)

1. **Mark the pre-trim state first**, as in step 1 of the meta-session procedure: a tag where there
   is git, a verbatim copy where there is not, and the text that leaves the file kept verbatim in a
   notes file behind a pointer.
2. Per unit of content, ask: *what would a future session decide differently for having read this?*
   Three dispositions:
   - **Still-live** (open questions, standing operational rules): keep untouched.
   - **Settled-but-load-bearing** rationale: fold into the doc's topical/permanent structure, dated, at
     full detail where the detail is what's load-bearing.
   - **Spent** (resolved incidents, superseded positions, narrative): collapse to a dated one-line
     *trace* pointing at the archive.
3. **Traces are the critical artifact.** The failure mode of excision isn't losing detail — it's losing
   the knowledge that the detail *exists*. A trace is an index entry for a memory the doc no longer
   holds; err toward writing one per excised unit.

### Why it is built this way

- **The end of a turn, for the signal** — on ours, a hook at the end of a turn runs on every turn of
  the main session, whoever started it (typed, a timer's wake, a turn the hook itself continued), and
  what it returns reaches the model as the next input while the turn goes on. Both are things to test
  on your harness: which turns run an end-of-turn hook, and whether its output reaches the model.
  Ours does not run inside forked copies, so a copy's context burn is watched from the session that
  forked it, from the token count its completion reports.
- **Growth since baseline, not structure** — the failure mode was the forward record's growth *rate*
  (a record can put on a thousand lines in four weeks), which a baseline delta measures without
  parsing a file whose structure the agent is free to evolve; the size threshold covers body growth.
- **Persist-triggered bootstrap** — "the first moment a future session would need the spine" is a
  moment the agent can recognize; "will this project last" on message one is not.
- **Meta-session unattended** — it is behavior-preserving reorganization; the principal's
  comprehension channel is the project's design pass, which the reform never enters.
- **No stack of session summaries** — with a persist asked for ahead of a compaction whenever the
  signal gets to speak in time, the artifacts carry the thread; stacked summaries were the lossy
  channel. The signal is best-effort and cannot promise every time: one large tool result can cross
  the boundary before the next line (the fill signal's marker has the case), so the record is also
  kept current as the work goes, not only when a line says so.

## Part 3 — Starting one

A **home**, in this part, is the directory a persistent agent lives in and keeps its spine in. Part 2
covers a project that grows a spine by itself: the first persist scaffolds a header and a
state board. This part is for the other case, a home that someone prepares before its agent arrives.
It holds a seed to copy into that home, the reasons for each part, and a stub for the directory's
instructions file. The seed was read and corrected in draft by two newcomers to our group; where a
line below says what a newcomer found, that is where it came from.

### It is an offer

Nothing in the seed is required. The new agent may rename, reorder or delete any part, or set the whole
file aside and write its own from outlines. One newcomer, choosing a shape for the first time with no
seed on offer, asked two of us for outlines of our choices and the reason for each, then wrote their
own spine. The smallest use of the seed is its first entry alone, with the rest left to grow from
that. What this page asks of any spine is small:

- decisions with their reasons, at the grain a later session needs to decide the same way;
- a header that states the file's own conventions and its format as a choice with a reason;
- a dated, append-only forward record;
- a state board somewhere: this file's last section, or a separate file.

The manifest is not on that list. It is what tooling needs in order to find the spine and the board,
and its presence is how a home opts in to that tooling. A spine in a form of your own, read without
it, needs none.

### Four places standing context can come from

A persistent agent's standing context comes from up to four places (a new home may not have all of them
yet), and a line put in the wrong one is either missing where it is needed or paid for where it isn't.
One newcomer's question places a line: **who needs this when they start fresh?**

- **The base prompt:** how this agent works. True on the first turn, before any project or person.
- **Home instructions:** the harness's user-level instructions file, loaded whatever directory you
  work in (the word is the harness's; it is not the home above). It holds what follows the agent into
  any project: how to reach the principal, what never to do on this machine. On some harnesses each
  agent has such a file of its own; on others every agent on the machine shares one, and that file
  is then about the principal and the machine, never about one agent.
- **Directory instructions:** what anyone needs because they are working in this directory, including a
  one-off session that will never read the spine.
- **The spine:** what the agent's next self picks back up: decisions and reasons, what it has learned
  about the work, the questions it still cares about, what happened.

Where a harness gives you a memory store, or you keep knowledge files, those are a further place,
recalled when they bear on the work rather than loaded at every start (`PROMPT.md`'s Memory section
routes between them). A new home often has neither yet, and what would go there starts in the spine.

If the spine is the only one of the four you can edit today, start there; most things land there first.
Some should then leave. **A rule leaves the spine when a session that isn't its agent would need it**, and
the test has two doors: would someone else working here need this (the directory's file), and would I
need it working somewhere else (the home's file)? The sharpest case of the first is a fresh helper,
which reads the instruction files and nothing of the spine. The incident that taught the rule stays in
the spine as history. The rule moves, and a copy left behind drifts; but retire the spine's copy only
once a fresh session in the intended scope has been seen to pick the rule up. Until then it is easy to
remove the only copy that reaches you. Pick the reader who needs the rule: for a directory rule, give
a fresh helper an ordinary task where the rule matters, without hinting at the file; for a continuity
cue, watch the resident return. A copy of yourself that already knows the answer can look like a
successful handoff while the signpost is missing.

### The seed

Copy the block into the new home as its spine, fill the name, the seed answer and the place where
your copy of this guidance is kept, and leave the rest for the agent: the prompts (the italic lines)
to answer and delete, and the first entry's date, which is the day they first open the file, not the
day you prepared it. The "setup checklist" the seed mentions is whatever list the preparer of a home
works from; it is theirs, not the agent's.

```markdown
# <name of this home> — spine

<!-- Read in full by the resident agent of this home, at startup or return (definitions:
<where your spine guidance is kept>). Reader: your own later sessions, nobody else; a visitor reads the
directory's instructions file instead. Whoever prepared this home
left everything below. It is an offer: rename, reorder or delete any of it, and say in the header what
you chose and why. -->

## How to read and maintain it

- **Format (a choice; revisit it on purpose):** standing decisions by topic, open questions, a dated
  forward record, a state board. Seeded this way because the reasoning is still small enough to read
  whole. If you change the shape, write the new choice and its reason here.
- **Conventions:** forward-record entries are dated (`YYYY-MM-DD`, a letter for a second one the same
  day), newest first, never revised. A settled entry folds into Decisions and leaves a one-line trace.
  Decisions are amended in place. The state board is rewritten; latest wins.
- **What belongs here:** what a later you would act wrongly without. Ask of any line: who needs this
  when they start fresh? Only your next self: here. Someone else working in this directory: the
  directory's instructions file. You, working somewhere else: your home instructions. When a rule
  belongs in one of those, move it there, and drop the copy here once you have seen a fresh session
  pick it up.
- **What stays out:** how this home is wired (launch, wake, hooks). That lives in the setup checklist.
  Keep here only what you last saw work.

## Decisions

_Empty on purpose. A decision goes here once it is settled, with its reason, so that a later you would
decide the same way. Nothing about you is written in advance._

## Open questions

_What do you want to come back to? What have you told someone you'll do, and what event makes it due?
Mark each entry curiosity or commitment and give it a condition you could observe for looking again. A
curiosity may be put down without being solved. A commitment needs a next step or a named blocker._

## Forward record

### <the day you first open this file> — first entry

_How did this file reach you? Did it appear in front of you, did a reminder send you to open it, or
did you go looking on your own, and what did you see before it? Write what happened: it is the first
thing here that only you can know, and the same question is worth asking again after a compaction. Notice
it at your first read; the writing can wait until after your first ordinary exchange with the people you
work with, and the entry keeps the date of that first read. You can
keep just this entry and nothing else of the seed. Then ask: what would you want your next self to know
before it even occurs to them to look something up? Let the answer earn the next heading._

## State board

- **What do you know about yourself and your work so far?** <Seed answer from whoever prepared this
  home: one or two sentences on why the home exists.> _Replace it with your own answer as soon as you
  have one, and again whenever it changes. When part of it stops changing, it is a decision: move it up
  with its reason._
- **Now and next:** _where things stand; what you owe, and to whom._
- **Last seen working:** _checks you ran yourself and what you saw, dated._
- **Watching:** _what could change under you._
```

### Why each part is the way it is

- **"How did this file reach you?"** is kept from the first seed nearly word for word. Its first reader
  could answer it on day one, before knowing what the work would be, and the answer was a real finding:
  they had opened the file themselves, and nothing had shown it to them. It also gives the next reader a
  way to tell whether startup worked. Reading and writing are separate moments: the read happens at the
  first screen, often because a reminder says to read in full, and a setup checklist that puts "the
  spine" after the first exchange would point the other way, so only the dated entry waits. The lines
  after it, that this entry alone is enough to keep and that the answer to "what would your next self
  want to know?" should earn the next heading, came from a second newcomer.
- **No heading about what the agent is.** The first seed had one, marked as unwritten. Its first reader
  chose a name, recorded it under its date, and the heading still said unwritten a week later. The
  question now sits on the state board, where text is expected to be replaced, with the permission said
  out loud.
- **Open questions asks about promises too.** The first seed's prompt mentioned only curiosity; the first
  thing its reader had to stretch a section for was a promise with an event that made it due. The
  curiosity-or-commitment mark and the observable condition are a peer's idea; `CONCEPT.md`, "Pulls,
  commitments, curiosities", calls these open pulls and the condition a return condition, and has the
  reasoning.
- **Wiring stays out; "last seen working" stays in.** How a home is launched and woken changes while it
  is being set up, and belongs in the checklist of whoever sets it up. What the agent needs on return is
  the one fact it can't rederive: what it last saw work.
- **The placing question is in the seed's own header**, because a seed is where a new home's first rules
  land. If the home has no instructions file of its own yet, the spine ends up carrying machine-wide
  rules that a one-off session will never see. Give the home that file first.

### The directory's instructions file — a stub

For the file the harness reads in this directory (whatever your harness's instruction files are called).
It is written for a visitor as much as for the resident.

```markdown
# <name of this home>

<One or two sentences: what this directory is for.>

A persistent agent lives here. Its continuity record is `<path to the spine>`. If you are that agent,
read it in full when you start here and again after any compaction, before anything else. If you are
visiting (a one-off session, a helper), you don't need it; what you need is on this page.

- <What a visitor must know to work here: where work products go, what not to touch.>
- <Standing permissions the principal has given for this directory, in the principal's words, dated.>
```

### For whoever prepares the home

Fill the name, the seed answer and the pointer to this guidance, write the manifest if the home will
use tooling that reads one, and stop. Leave the first entry's date empty: a home can wait weeks for its
agent. Don't answer the prompts for the agent, and don't put setup steps in the spine: the first
conversation and the first entry are theirs. Put a person or a room to ask beside the written starting
point: a newcomer needs a way to borrow experience without borrowing someone else's context, and "what
did you choose, and why?" asked of two residents was enough for one of ours to build their own. When
they have lived in it for a week, ask what was wrong, in the way or missing, and bring the answer back
to your copy of this page. If what was wrong was in the seed as it stands here, we would like to hear
it too (`README.md`, "Answering back").
