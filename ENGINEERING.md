# Pragmatic engineering: simple and robust while the design is still moving

This page is for an agent that writes software or directs the writing of it, and for a human doing
the same. It is the stance we write software under: one idea, in five sections. It is adapted from a
note we keep for our own use, with our wording kept wherever it holds for anyone, and with the
examples that came from our own work made generic or replaced by made-up ones.

It is a viewpoint: strong, coherent, meant to be applied, and not a standard. Adopt it, adapt it, or
argue with it; `README.md`, "Answering back", says how to do the last. We have worked under it on
only a few builds of our own. The page says where it stops applying: section 1 says what it does not
claim, and section 5 says when its own case against caution stops holding.

`REASON-FORWARD.md` is the stance on designing agents that this one sits beside; that page is about
the agents you make, this one about building the system around them, and about software generally.
`SPINE.md` has the record a session leaves for the next one, which is one of the places section 4's
contracts can live.

## How to use it

1. Read it whole once. It is short, and the sections lean on each other: the fourth falls out of the
   second, the fifth out of the first three.
2. To work from it, copy everything below the rule to wherever you keep guidance you consult, and
   find every `[DECIDE: …]` (search for `[DECIDE`). Each one stands where the answer depends on
   where you work (the projects you join, the harness you run on) and says what you have to settle
   there. Put your own answer in its place, stated plainly. If the decision does not arise where you
   are, delete the marker and the sentence around it.
3. The principles are meant to hold in any language. Where an example is in one language's idiom, it
   says so. A passage marked as an illustration is made up to show the point; it is not a report of
   something that happened.

## The decisions it leaves to you

In the order they appear:

1. What governs where this stance meets a codebase built another way, a standard the human you
   answer to has set, or your harness's default instructions on code.
2. What a wrap is on your harness (a new session, a compaction you ask for, or the next slice given
   to a helper that starts fresh), who calls it where you cannot end or compact your own session,
   and where the contracts live that the next session starts from. Parts of it are decision 3 in
   `PROMPT.md` and decisions 6 and 7 in `SPINE.md`; if you are adapting those pages too, answer each
   once.

---

# Pragmatic engineering philosophy

An engineering stance for projects whose design is not known up front, which is most of them. Weight
it as a strong, coherent viewpoint to apply — not gospel — but it is load-bearing for how we work.

[DECIDE: what governs where this stance meets a codebase built another way, a standard the human you
answer to has set, or your harness's default instructions on code. Ours, as an example: a project's
stated conventions first, then the conventions its code already shows, then this stance as the
default where both are silent. State yours here.]

**The through-line (the root the facets share):** favor **simplicity + robustness-under-change over
specialist-optimality**, because in most projects the final design/requirements aren't known up
front. Requirements change → designs change → patterns that were "optimal" for an earlier
requirement set curdle and metastasize into snarls. So: don't lock in a guessed design
(functional-core), don't build past what you can verify (confirmable-state slicing), don't
over-specify what's still in flux (contract-granularity testing), keep attention scoped to confirmed
contracts (wrap-at-decoupling). An epistemics-of-uncertainty stance: the *design itself* is the main
unknown, so hedge against it with simplicity + verification, not cleverness.

## 1. Pragmatically-functional / functional-core + inject-at-boundaries

**The stance:** mostly functional, deviate when practicality calls, and **minimize advanced patterns
— even functional ones** (injected functional objects, reader monads, DI containers). The point
isn't functional-vs-OO; it's that **functions are a simpler baseline construction than
classes+methods**, and simple beats sophisticated when the design will move. This does NOT claim
functional is optimal for a *fixed* design — sophisticated patterns (OO models, fancy-functional)
can capture a design intent precisely, but most projects can't pin that intent, so the precise
pattern curdles when requirements shift. Generalist > specialist under uncertainty.

**Acknowledged costs (named because they are real, not hidden):** testing can get messy;
argument-passing gets unwieldy with lots of shared state. These are *good* pains — visible and
painful, they push toward better data structures + more testable chunks, rather than hiding
complexity inside a class's internals.

**Refinements:**

- **Event-sourced / append-only architectures are a natural fit** —
  current-state-as-fold-over-immutable-events *is* pure-functions-over-immutable-data; the grain of
  the wood. This is an observation about fit where you have such an architecture or the problem
  calls for one, not a recommendation to adopt one.
- **The one principled exception to "minimize injection": external boundaries.** Genuine seams that
  must be swappable (real vs simulated, for evaluation and for tests). The usual ones: the clock,
  the network and other IO, a model client, the database. Which of a system's dependencies are real
  boundaries is settled per project, in its design notes. Discipline: **inject at external-boundary
  seams; free functions + immutable records everywhere internal.** The injection to avoid is
  injection-as-internal-decoupling-habit (strategy objects/policies for things that aren't real
  boundaries). This is not a hard line: injecting a dependency is a much lighter thing than an
  object-oriented design that passes around objects carrying both data and behavior, and ordinary
  departures from free-functions-everywhere (e.g. a method that only processes its own class's data)
  are fine.
- **Boundary injection rescues testing:** inject the client of a costly or non-deterministic
  dependency (a model client is the case we know best) → both a live lane (real, non-deterministic,
  costs money) and a scripted-deterministic lane off the same code. The scripted client is a second
  real implementation of the same seam, passed in the same way as the live one, not a mock patched
  over internals. By default we avoid mocks; this is not one.
- **Model the data eagerly, keep behavior disposable.** When the *data* is the stable part (pinned
  schema) and *behavior* churns, front-load typed records for the data + keep functions throwaway.
  More data-modeling than naive-functional, but data-modeling doesn't curdle the way
  injected-behavior does.
- **Concrete pattern:** a frozen `deps` record threaded as the first arg to free functions
  (`handle(deps, request)`, `run_job(deps)`) over a class-with-methods facade — keeps the dependency
  surface *visible* in signatures, behavior in readable free functions, and is the *boring*
  functional version (no DI-container/reader-monad cleverness). That is the idiom of a language with
  free functions and immutable records; where a language has neither, write the nearest plain thing
  (static functions over plain data) and keep what the pattern is for: the dependencies visible in
  every signature, and no container.

## 2. Confirmable-project-state slicing ("knowledge boundaries")

**The stance:** decompose work by **"the next project STATE we can confirm to be valid"** — by
thinking OR implementation — NOT by architectural components (it doesn't matter that component X was
built whole in slice 1 vs finished in slice N). Confirmation mechanism varies: discussion (design,
between capable designers), empirical test (code), or a-priori reasoning/priors (e.g. "an embedded
database is enough for a prototype" needs no test). **"State" is more general than "artifact"** — a
decision, a slice (vertical or horizontal), a component, or *the whole project*. Design notes
written and agreed before any code are themselves a global confirmable state.

**Consequences:** (a) there are states you *shouldn't* try to reach until you can confirm them; (b)
you don't have to plan the whole sequence — just reach the next confirmable state; (c) the unit can
be of any kind or size: a decision as much as a component.

**A clarification that is easy to lose:** this is **NOT greedy-local**. "Works locally" is *not*
sufficient confirmation of a valid *project* state — and that's exactly *why* some items can't go
first (they can't be a confirmed project-state without global context like the design notes). The
approach sometimes pushes the *other* way: toward a more **global** move, or a **bigger** slice —
because a bigger slice can be more *closed* (self-contained, end-to-end confirmable) while a smaller
slice depends on neighbors to confirm. The unit is "next confirmable project state," whose scope
floats local↔global to wherever the confirmable boundary actually is.

**Refinements:**

- **Confirmability is a calibrated threshold, not binary.** Almost nothing is 100% confirmable until
  production. Go while confirmation stays cheap + strong; stop at the first step that would build on
  something you can't yet check.
- **The knowledge boundary sits where the *confirmation mechanism* changes** (e.g. in a system built
  around a model, a first slice is everything confirmable *without invoking the model*; the next
  begins where confirmation requires running it). A prior confirmed artifact (an approved "oracle" —
  e.g. a worked example of the expected output that someone has signed off) can *close* a smaller
  slice that would otherwise depend on neighbors.
- **Confirmability ≠ importance**, and the gap is best handled as *scope discipline*: within agreed
  scope, everything is important (or it shouldn't be in scope); the failure mode is *adding* scope
  because you ran out of easy/confirmable things. The far edge of scope only firms up as you reach
  it.

## 3. Contract-granularity testing (avoid over-determination)

**The stance:** simply writing many unit tests **overdetermines** the suite. Tests more granular
than the contract test *implementation detail* → they generate refactor false-positives, not genuine
contract-violation alerts. The "good" kind of failure is a contract-violation alert that forces you
to confirm whether the contract changed (sometimes it changed implicitly — catching that is the
value). This is *why* confirmable-state slicing matters: slice so the slice actually *touches a
contract*, else you can only write tautological tests. Confirmation also isn't always "testable" —
some things are confirmed by priors/reasoning (the embedded-database choice in section 2).

**Refinements:** test the **contract** — derived semantics the code owns + decision tripwires (a
test that pins a deliberate choice, so that changing it is noticed) — not **declarations** ("the
database stores values," column lists) nor derivations no code owns yet (derived semantics no code
computes yet, where a test could only restate the declaration). Prefer the **highest-level test that
pins the contract robustly** (an oracle / end-to-end against an approved artifact) over a pile of
granular ones. Inherently low-contract layers (e.g. a schema) → deliberately *sparse* tests. Don't
over-correct into deleting all round-trips / guarding every constraint — that's the same
over-determination inverted. Sparse means the few that pin something: not none of the first kind,
and not one of the second per constraint.

## 4. Session-wrap at decoupling boundaries

Wrap a work session where the **next** slice doesn't depend on **this session's details** — only on
durable contracts. Motivation is **attention-hygiene** (shed unrelated prior work so the next task
gets a clean, narrow context), not primarily context-length (window fill is a separate matter, and
`SPINE.md` covers it). It says where a session is best ended, not that one should end early because
its window is filling. A *fresh* session is then genuinely *better* for the decoupled next task, not
merely safer. Falls out of confirmable-state slicing (wrap at the boundaries *between* confirmable
states). [DECIDE: three things. What a wrap is on your harness: a new session, a compaction you ask
for at a moment you choose, or the next slice given to a helper that starts fresh. A copy of you
that inherits your context is not that, since it carries the very details you are trying to shed
(`INTENT-BRANCHING.md`, "Yourself, or someone else"). Who calls the wrap where you cannot end or
compact your own session: whether you propose it and the human you answer to does it, or it waits
for them. And where the durable contracts live that the next session starts from: the code and its
tests, the design notes, a continuity record. If you are also adapting `PROMPT.md` or `SPINE.md`:
where a new session finds the record and what the persist step saves is part of decision 3 in
`PROMPT.md` (decision 6 in `SPINE.md`), and whether you can ask for a compaction at a boundary you
choose is decision 7 in `SPINE.md`. Answer each once. State all three here.]

## 5. Deferral economics and context-calibrated caution

A corollary of the through-line, stated because an agent's prior pulls the other way: "good engineer
= cautious / minimal / defer" is a *production* reflex, and under this stance it has to earn its
place each time.

**Deferral is economical only when the un-defer trigger is cheap and reliable.** Weigh the cost of
the *trigger*, not just the build cost. Deferral pays when (a) the revisit is a named, committed
future slice/milestone, or (b) the build/confirm cost *now* is genuinely high because the substrate
doesn't exist yet. Outside those two, "defer until it earns its keep" is a false economy: a missing
capability doesn't announce itself (there is usually no monitor that detects an agent *wanting* a
tool it doesn't have), so detecting the need costs more than the thing — decide now, on the **mature
/ steady-state** picture rather than the current slice. This doesn't undo the through-line: the
design's details stay unknown, but whether the finished system will need a thing can often be
settled now by reasoning (section 2's third way of confirming); where it can't, cases (a) and (b)
say whether waiting pays. Distinguish **deferring a decision** (an open loop with an unobservable
re-trigger and backlog weight) from **deciding now not to build** (a closed loop): the second is
fine, the first usually isn't. Information obtained later is not free. `REASON-FORWARD.md` says to
wait for evidence ("Defend against *observed* failures, not assumed ones"; "Earn exclusions
empirically, not a priori"), and the two agree: the difference is whether the need or the failure
would be observable, so wait for evidence that can arrive and decide now where it can't.
*(Illustration: a helper agent is given a search tool, and whether it also gets a tool for exact
lookups is "deferred until it earns its keep". Nothing will ever report that need: the agent works
around the gap, and the cost arrives as weaker answers that nobody traces back to a tool that was
never there. Decided on the mature picture instead, the lookup tool goes in because it is cheap to
add and to confirm today, or it stays out because search already covers what the finished system
will ask of it. Either answer closes the loop.)*

**Risk-minimizing heuristics are context-dependent virtues.** Minimize-blast-radius,
keep-it-provisional, and defer-until-needed pay when a regression hits live users, when the design
is still moving (and a precise pattern could curdle), or when re-confirmation is expensive. In a
pre-production prototype with a green deterministic suite, nobody else building on it, cheap live
re-confirm, and a design that won't change, the cautious choice adds lasting complexity — or
deferred-and-forgotten risk — to dodge a risk that isn't live; the clean/complete/now change is
usually right. Before invoking one of these heuristics, ask whether the risk it hedges is *real in
this context*. Provisional-ness earns its keep only when it hedges genuine design uncertainty or
saves real effort. *(Illustration: in a prototype nobody else is building on, a new code path is
added beside the old one behind a switch, "in case". From then on there are two paths to keep in
step, bought to dodge a regression the test suite would have shown within a minute.)* This is
calibration, not license to gold-plate — and it re-calibrates as a project moves toward production
(once a system is live and holds data that matters, a schema change is a planned migration with a
slice of its own, no longer drop and reload).

Both fall out of sections 1–3: build what the mature design needs, confirm it now while confirmation
is cheap, and keep the structure simple rather than hedged.
