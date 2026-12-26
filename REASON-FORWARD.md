# Reason-forward: building agents around a capable model, and writing what they read

This page is for whoever builds an agent: an agent setting up a helper or a component of a larger
system, or a human doing the same. It is the stance we build under. Its premise is that a current
frontier model already has judgment, so good behavior comes from giving it the context and the
principles and letting the behavior follow, and the constraints that matter live in what the agent
knows and in the deterministic system around it.

It has two parts. Part one is architecture: where an agent's state lives, what triggers its turns,
what it owes the system around it and what happens when it breaks that. Part two is the words: how
to write a system prompt, a tool description or a message to another agent so that a capable reader
is oriented and never talked down to.

Most of the other pages here are about an agent keeping itself going. This one is about the agents
you make, and `ENGINEERING.md` beside it is about building the software around them. It is adapted
from two notes we keep for our own use, with our wording kept wherever it holds for anyone and the
examples made generic. It is a reference, terse, meant to be searched as much as read. Each pattern
says where it fits; several are narrow, and none is a requirement. Where a point rests on something
we saw happen, it says so, and that is the evidence of one build.

It assumes a frontier-class model. With a weaker one the premise weakens, and most of what follows
weakens with it.

## Part one: agent design

A philosophy and architectural approach for designing agents around modern frontier language models.
Core premise: trust the model's embodied capabilities and constrain via context, not rules.

### Philosophy

**Reason-forward**: set context + principles, let desired behavior emerge. Don't enumerate end-state
rules or condition checklists. Modern frontier models already embody many general behaviors
(curiosity, judgment, ethical reasoning) — design for *context-specific* behaviors only and trust
the rest.

**Minimize prompt chains**: earlier-era models couldn't handle complex tasks end-to-end, so
engineered workflows chained narrow prompts. Modern models exceed what chains can deliver. Chaining
caps the system at the engineer's chain quality. Prefer one agent with tools over a multi-step
engineered flow.

**Agent-as-component**: in multi-component systems, prefer making each component an agent (rather
than bespoke logic). Simpler testing (one central context per component vs. many failure modes
across a flow), more adaptive to unusual inputs (model reasons over full context), easier to evolve.
The two fit together: don't split one judgment across chained prompts; do give each distinct
responsibility in a system its own agent.

**Agent as employee**: the agent should know its role and the wider system around it. Context
includes: agent's identity, other components and their roles, expectations on this agent. Treat like
an employee who needs to understand the org chart, not a function with narrow inputs.

### State: append-only

The foundational state principle is **append-only**: history accrues; nothing is retroactively
modified. Events (incoming messages, agent responses, tool calls, system notifications) are added as
they happen and preserved thereafter.

**Default implementation**: the conversation itself *is* the state. Keep everything — prior tool
calls, native thinking blocks, all assistant turns, all user messages. Let context grow. Modern
models handle long contexts well and benefit from full access to their own prior reasoning. Don't
artificially discard intermediate content.

**Trade-off**: context eventually grows to limits. For short-lived agents this is not a concern. For
long-lived cross-entity agents, summarization or decay may eventually be required — but treat that
as a future concern, not a starting design.

### State: vendor-portable variant (when required)

When external constraints demand vendor-neutral state (e.g., state must be transferable between
model APIs, human-readable as a transcript, or replayable in a format-neutral way), adapt with a
variant:

- **System prompt** holds static content (core guidance, agent's role, descriptions of other
  components).
- **A single "user"-role message** holds an appendable event log of structured, timestamped events
  (incoming messages, outbound agent messages, system notifications). The "user" role is an
  API-required delimiter; from the agent's perspective the "user" is the system as a whole.
- Intermediate generated content (native tool calls, thinking blocks, bare assistant turns) gets
  **discarded** at turn boundaries because it's vendor-specific.

This trades capability (model re-derives reasoning each turn) for portability, honest readability,
and exact replay of the recorded input.

**Mitigation if adopting this variant**: give the agent reasoning-style tools (tools whose only
effect is to record a piece of structured thinking) and capture their outputs into the event log —
structured tool output is format-agnostic, not vendor-specific internals. Reduces the re-derivation
tax. Whether and where to deploy such tools is context-dependent; not every agent benefits.

Regardless of variant, keep a separate comprehensive logging stream (outside agent context)
capturing everything for debugging, audit, and inspection.

### System notifications

XML-tagged blocks (e.g., `<system-notification>`) inserted into the conversation, the same shape as
the reminder blocks some agent harnesses insert into a session. May be programmatic (lifecycle
markers, periodic re-evaluation triggers) or direct messages from other system components.
Distinguishable by tag attributes or distinct tag names.

Applies to both state variants above — the notifications are just events in the conversation (or in
the single appendable message, for the portable variant).

### Contract-violation handling (nudge-then-boundary)

Separate two kinds of agent failure. **Behavioral-quality** lapses (an off-key message, a weak
judgment call) are the domain of reason-forward context. **Contract violations** are different: the
agent's *structural* obligations to the deterministic system around it — emit via the submission
tool, end a turn with exactly one terminal action, supply well-formed tool arguments, stay within a
step budget. These have a clean three-layer handling pattern.

**0 — State the contract as a factual invariant, not an instruction.** In the system prompt,
describe the structural rule as a property of how the system works, *including its consequence* ("a
turn that calls neither X nor Y delivered nothing"; "there is a step ceiling; reaching it hands the
turn to the operator"). State it as fact, not as a deadline or a "you must": a fact orients, whereas
an imperative implies the agent has a bad impulse needing suppression — which, for a capable model,
subtly degrades it. The goal is *no surprises* — if a violation occurs, the agent can see exactly
what and why.

**1 — On a violation, nudge; trust the model to self-correct.** Given a well-specified,
internally-coherent contract, a capable model almost always self-corrects from a single
informational nudge. Channel by violation type:

- *Turn-structure* (no terminal action; or two at once): an ephemeral system-notification appended
  to the continuation message; then continue.
- *Tool-argument* (missing/invalid field): an error in that call's tool result, scoped to the
  offending call, so the model reissues it corrected.

The nudge is the right place to **supply state the agent structurally can't see** — e.g. its own
step/call count, which a model has no innate awareness of. That makes it *orientation*, not nagging.
Do **not** keep a per-violation escalation budget ("erred N times → escalate"): counting violations
punishes legitimate deliberation, and the only condition that truly means "wrong" is *never
converging* — which the boundary already captures.

**2 — One boundary, for "definitely wrong."** The single hard stop is non-termination: a step/call
ceiling. Reaching it almost always means a spec/coherence bug (or a system bug), not the model's
fault. There, **raise loud where feasible**; where raising would be worse than the situation
(crashing a live, user-facing flow that is otherwise in a safe state), **degrade gracefully but
never silently** — warn whoever holds the operator role (a log or message). A proximity heads-up a
few steps before the boundary lets the agent self-handle before the error state; there, implying
urgency is honest — it genuinely is about to fail.

**Cheap by construction.** In a turn-based loop the agent is always *paused* between calls, awaiting
the tool-result / user message that lets it continue — that pause is the injection point, so a nudge
rides on a message you already have to send. No "interrupt a running model" problem.

**The boundary in production and in evaluation.** Production degrades gracefully and noisily
(operator-warn); a ceiling hit should fail evaluation.

The through-line is reason-forward: don't instruct against bad behavior — make the contract legible,
make self-correction easy, and let only genuine malfunction reach a boundary.

### Mission as primitive

For discrete units of work, reify as **missions**: bounded tasks the agent receives, executes, and
signals completion on (via a done-signal tool). Missions carry static context (about whatever the
mission acts on) and a briefing (what specifically to do). Useful as a system-wide primitive — other
components can produce, consume, or coordinate missions.

### Per-entity persistence across missions

When an agent interacts with the same external entity (a person, a system) across multiple missions,
the agent's state persists across those missions. The agent isn't amnesiac — it remembers, adapts,
builds continuity. Requires per-entity keying of the state. Trade-off: state grows over time;
mitigation is a future concern, not a starting design.

### Event-cycle agent pattern

A named composition of the patterns above, suited for agents that operate on discrete activation
events with bounded turns rather than continuous open-ended work. Defining characteristics:

1. **Stateless model invocation.** Model carries no memory between turns; system holds all state.
2. **Append-only event log as a view, not a reified store.** Canonical state lives in domain tables
   (orders, tickets, conversations, plans — whatever the agent operates on). The agent's "event log"
   is a generated view over those tables, rendered for the agent as one append-only log (for
   example, a single appendable user-role message of timestamped, xml-tagged event blocks). The
   view's rendering can vary in granularity (full content vs. pointer-only) without modifying
   canonical state — the append-only invariant applies to the canonical tables, not to view
   rendering.
3. **Static-ish system prompt.** Agent's role, principles, tools, output format expectations,
   employee-handbook context (what a handbook would tell a new hire about the system around it).
4. **Activation events trigger turns.** External or system-generated events that require the agent
   to act. Two common variants:
   - **Accumulated stream**: events arrive between activations (e.g., tickets closed since the last
     run, new records) and are processed at the next scheduled activation. Stream is the activation
     context.
   - **Snapshot-at-activation**: system computes a fresh context snapshot at activation time (e.g.,
     a deterministic algorithm produces a draft, current state of metrics is captured) and delivers
     it inline. Snapshot is the activation context.
5. **Extraction at turn end.** Agent's structured emissions are captured into new event-log entries;
   intermediate generated content (native thinking, raw assistant turns, query tool responses) is
   discarded modulo a separate comprehensive logging stream.

#### Capture patterns

Different event types call for different capture treatments:

- **Emission tool calls** (writes that change canonical state): captured as compact *pointer events*
  in the agent's view (`<emission_made id="..." type="..." />`); full content lives in the canonical
  store. Avoids duplicating canonical content in the log; bounds log growth for high-volume cycles.
  Agent re-fetches full content via query tools if it needs detail back.
- **Query tool calls** (reads): not captured in the event log, or captured as minimal trace without
  responses. Query responses are bulk lookups, not first-class events; logging them clutters the log
  without semantic value.
- **Reasoning-tool outputs** (when used): captured (as structured, vendor-neutral content).
  Mitigates the re-derivation tax of the vendor-portable state variant. Use is context-dependent.
- **Reflection / meta-commentary**: captured as full agent-authored content. This is *not* a "recap
  of what was done" (already covered by emission pointers — that conflation is a common trap); it
  captures what pointers don't — things noticed but not emitted, judgment calls
  considered-and-declined, cross-cycle observations the agent wants future-self to remember.
- **Activation events**: full inline for the *current* cycle; pointer-only for *past* cycles'
  activations. The current cycle's activation is the agent's primary working context; past cycles
  compress to references with the underlying snapshot recoverable via query tool. Same
  view-rendering compression principle as emissions.

#### Emission contract: tool-call, not free-text-then-parse

The agent's primary structured payload must be emitted via a **schema-constrained tool call** (a
submission tool whose argument schema the model API enforces), *not* as a final free-text message
that application code strict-parses. Free-text-then-strict-parse fails badly under long agentic
tool-use loops: after extended reasoning/tool calls the model reliably emits analysis-prose + fenced
JSON rather than a bare object, and a strict whole-response parse rejects it → degraded/empty
output. Both obvious knobs are dominated: tightening the prompt cannot beat post-long-loop prose
tendency; loosening the parser reopens silent acceptance of malformed/nested output (a real
correctness hole). Tool-call submission removes prose-wrapping at the API layer *while
strengthening* the schema guarantee — strictly better than either knob. (Making the model *finish*
through the submission tool may need whatever your model API offers for requiring a particular tool
call.)

Specific trap — **strict/lenient gate mismatch**: a loop-exit/finalize check using a lenient "find
the first `{…}`" parser will *pass* prose+fenced output and return it, while the actual payload
parser is strict whole-response. The lenient gate skips the retry that would have caught it, so the
failure surfaces only as empty output far downstream, not at the parse site. If any free-text parse
path is kept, the exit gate and the payload parser must use the *same* strictness.

#### Replay/rewind

Snapshot artifacts in canonical tables are durable, so an approximate replay/rewind to a past cycle
is cheap: hydrate that cycle's activation pointer back to full inline form. Strict rewindability —
where the results of the query tools the agent calls during a turn also reproduce the state as of
that cycle — requires as-of query support throughout the data layer, which is real complexity. For
most prototype/early-production work, the comprehensive logging stream covers audit needs even when
re-execution isn't strictly identical.

#### Fit for the pattern

Suits scoped-trigger, transparency-needing, audit-friendly work where the agent's role decomposes
into discrete bounded turns: per-entity conversation cycles, a nightly batch that works through the
day's new records, periodic monitoring agents, etc. Particularly natural in multi-component systems
where multiple agents share canonical state and read different views of it.

Less suited for long-horizon autonomous work where full conversation context is load-bearing across
the entire task (e.g., coding agents that benefit from accumulating reasoning over a long session,
agents that work on a single problem for hours). For those, the simpler "conversation = state"
default of append-only is preferable — the capability tax of pointer-compressing prior reasoning
isn't worth it when the agent benefits from full prior context.

### Editor-not-author (agent over a deterministic baseline)

**Precondition — lead with it; this pattern is narrow.** It applies only when a *sound, always-valid
deterministic baseline* exists for the task: an algorithm whose output is acceptable on its own, if
unremarkable. When that holds, don't have the agent author the output from scratch — make it an
**editor** of the baseline. The system computes the baseline; the agent reviews it against context
the algorithm can't encode and emits **adjustments** (add / remove / modify ops); the system applies
them. Where no such baseline exists (open-ended generation — a conversation, a from-scratch
analysis), the agent is an *author* and this pattern doesn't apply — don't force it. So evidence for
this pattern is evidence *where the precondition holds*, which may be a single component of a
system.

**Why the asymmetry pays.** Reasoning load scales with the *number of adjustments*, not the problem
size — an editor of a 1000-row draft reasons only about the handful of rows its context bears on,
where an author would reason (often near-duplicately) over all 1000. Frame the role to the agent
*as* editing — a thoughtful manager working with a system, stepping in where judgment adds value —
so it doesn't drift into re-deriving every decision. An agent that emits no adjustments is then a
*success* (it ships the valid baseline), not a failure to police.

**Non-convergence → ship the baseline, flagged (the editor's safe default).** If the edit set is
incomplete (the agent did not converge), an authoring agent would have nothing safe to emit, but an
editor does. Ship the deterministic baseline (flagged) + warn the operator — never ship nothing; the
system stays available without shipping half-applied agent state. Pairs with **binary trust**: an
editor's adjustments are staged, not written to canonical state, until it converges; converge →
flush the session's edits atomically; don't converge → discard them all. No partial-trust middle — a
half-applied edit set is neither the agent's intent nor the clean baseline.

### Fit

Suits tasks with substantial qualitative judgment (where rules are too brittle), multi-step
workflows where the model reasons over full state, and multi-component systems where each can be
autonomous.

Less suited for extremely high-volume / low-margin tasks (capability tax of long contexts
accumulates) or tasks requiring strict deterministic output (chains may be more controllable). The
vendor-portable variant in particular trades capability for portability and shouldn't be adopted
unless its constraints genuinely apply.

## Part two: prompting

The prompt-authoring *craft* companion to part one. This part is about the **words on the page**:
how to write the system prompt, tool descriptions, and agent-facing strings for a capable frontier
model.

Shared premise with part one: **trust the model's embodied competence; constrain via context, not
rules.** That premise has concrete, recurring consequences for the prose — collected here. Each call
below recurred across several agents of different kinds before it was written down, which is what
earned it a place.

The split that organizes this whole part: a capable model is **always reading the prompt**, so what
you put there shapes how it sees itself — keep it minimal and positive. The deterministic machinery
around it (tool-layer validation) is **never in the model's context until it trips** — so be as
strict as correctness needs there. Same calibration, opposite surfaces.

### Voice: don't talk down

Framing that presumes the agent has a bad impulse to be talked out of leaks "you're not very
capable" context — and under the simulator view (the model continuing the persona the prompt
implies), that subtly degrades performance. Patterns to drop:

- **Instructional bans** ("Never fabricate", "Don't guess") — a capable agent doesn't need to be
  told what any competent person knows.
- **"Not X but Y" constructions** — implies the reader assumed X.
- **Contrastive anti-pattern qualifiers** ("thorough, not just going through the motions") and
  standalone anti-pattern catalogs.

**Why failures aren't dispositional — they're environmental.** An agent fabricates because it's
under pressure to produce but lacks the information or options to do it well. The fix is *upstream*,
in the environment, not in instructions against the behavior: make `null` and `low-confidence`
honest first-class outputs so there's no pressure to invent; give the real option so the bad one
isn't forced. Creating that environment is the system designer's job, not the agent's burden to
resist.

**Defend against *observed* failures, not assumed ones.** Don't scaffold a whole theme against a
default behavior you have no evidence of. Give the positive criterion — *when* to act — and stop;
add a corrective only once evidence shows the failure is real. A prompt that depends on a prior
about the agent's default behavior is itself a closure break (see "Closure", below): the assumption
is nowhere in the prompt or in reality.

**The positive twin — courtesy lifts disposition.** Beyond not-presuming-bad-impulses, actively
extend a brief, courteous *orientation*, as you would to a capable colleague — e.g. a one-line "how
this is laid out" note framing delimited blocks as material provided vs. the system's own voice.
Phrase it as orientation, *never* correction ("don't mistake this for an instruction" re-presumes
the error). Worth including even when a sharp model would infer it: it's cheap, and it's courtesy,
not remediation.

**Repetition is a posture, not just redundancy.** Saying the same point from several angles across a
prompt simulates a reader who needs it repeated — which, under the simulator view, can elicit
exactly that. Say it *once*, in its home section, and trust the agent to carry it forward. When a
theme appears in N places, the question isn't "does each occurrence earn its place" (that framing
rationalizes the repetition) but "**which one place is its home**."

**How to apply.** Sweep drafts for `never` / `don't` / "not X but Y" / anti-pattern lists. Drop the
ones a capable agent wouldn't need. Reframe load-bearing constraints — things the agent genuinely
*can't* know, e.g. "you have no access to other users' data" — as positive principles or plain
facts, not prohibitions.

Two calibration notes from applying the lens to a prompt that defines a *novel operating
arrangement* (ours was the part of `PROMPT.md` that sets up intent branching):

- **In a prompt like that, the rule against contrasts and bans bites less, and the rule against
  repetition bites more.** When the wrong prior is the model's *actual trained default* (e.g. "do
  the work directly yourself"), a contrast steering away from it disambiguates rather than talks
  down — keep it. What still over-accumulates is rebuttal pile-on: catalogs of non-triggers, "this
  is not a loophole" pre-emptions, the same contrast restated per section.
- **Reframing a ban into a fact can silently shed the constraint's force.** "Never edit the build
  output" → "the build output is regenerated on every build" no longer forbids anything; "generated,
  not a source file" restores the force while staying factual. The author applying the lens is the
  reader most primed to miss this (optimizing for voice, not force) — a decorrelated review of the
  diff is what caught it.

### Structure: what goes where, and how much

Distinct from voice (above) — this is placement and quantity.

- **Be surgical about normative stances.** Don't add a normative push — even a *positive* one —
  against a tendency you haven't observed. (The structural echo of "defend observed failures":
  pre-emptive scaffolding is the prompt-side of cargo-culting caution.)
- **A tagged reference block reads as neutral reference, not agent-address.** Adopt a one-time "How
  This Is Laid Out" convention: tagged reference blocks (`<reference>`, a data dictionary, the
  activation block) are *material the agent consults*; the untagged prose around them is the system
  talking *to* the agent. So a reference block's body should be reader-agnostic facts, not
  second-person operating-voice ("your raw material", "what you start from when you revise"). If a
  block is written in operating-voice, either neutralize its content (keep the tag) or it shouldn't
  be tagged — agent-directed guidance lives in the untagged prose around it.
- **No tool-catalogue section.** A "## Your Tools" enumeration shadows the (terse, self-contained)
  tool descriptions and frames tools as a UI to master rather than part of the operating context.
  The agent's goal isn't to use tools — tools are the *means* — so surface each tool *once, in the
  section whose concern it serves* (an emit tool where its output is discussed; a query tool where
  querying is). Relocate only the genuinely non-duplicative behavioral guidance; drop the rest.
- **Define the central domain object explicitly**, even when inferable. A foundational
  *system-specific* concept (what a "finding" is + its type taxonomy; what "the event log" IS in
  this system) earns a cheap intro the agent shouldn't have to reconstruct. The "self-evident, don't
  explain it" hatch covers *general competence* (a timestamp is a time) — it does **not** cover
  foundational system-specific concepts, which are load-bearing and not knowable a priori.
  Competence → trust it; system-specific foundation → state it.
- **Delimited reference blocks are self-contained.** A quoted/delimited block's internal markup (its
  own heading levels, its own title) is the reference's own structure — don't restructure it to fit
  the outer document's hierarchy. The delimiter scopes it; tuning its internals to the embedding
  couples the wrong things.

### Closure: the prompt is self-contained

A prompt is the **steady-state production artifact**, read by an agent that sees only what's in
front of it. Sweep for "hangnail" references — dangling pointers to things the agent can't see — and
clip them without losing meaning:

- **Unseen artifacts**: a spec, source files, build-time meta the agent has no access to.
- **Dev-state**: encode no dependency on the developmental state of the system. "Empty until it's
  running" smuggles in "this component isn't built yet"; write the production-true "empty until
  conversations have been processed."
- **Design-history**: no hanging *meta*-reference to how the design evolved — e.g. a section
  reassuring the agent against a capability it was never told it had.

Same hangnail lens applies to **code comments**: the source explains itself on its own terms, with
no development-process concepts — "owner", ticket numbers, "a later phase", design-log citations —
in its concept space (referential closedness).

### The other half: minimal prompt, strict tool layer

Reason-forward minimalism governs **prompt / behavioral content** — what the agent is *told*. It
does **not** govern **tool-layer validation**. The model never sees a tool-layer check *unless it
trips one* — and that is precisely the moment the feedback is valuable, not scaffolding. So:

**Validate every model-emitted key / reference against reality at the tool layer**, as strictly as
correctness needs, returning a graceful error result the model reissues from. Natural keys must
exist (a name the model cites is in the reference table); referenced ids must exist (a record id; a
cited source must point at a real record); structural invariants must hold (a relation that requires
distinct endpoints actually has them). A typo would otherwise persist a durable, untraceable row in
downstream output — the silent corruption the checks exist to prevent.

**The surface economics (why the same calibration flips):** a prompt instruction is *always* in
context, so a pre-emptive one ("don't misspell account names") degrades the capable model —
cargo-culted caution, the prompt-side over-instruction this whole part guards against. A tool-layer
check is *never* in context until violated, so it costs nothing until it earns its keep. The
prompt-side guard would be scaffolding-against-unobserved-behavior; the tool-side check is
**referential integrity, not scaffolding** — invisible until it fires, then a useful correction.
Same calibration, opposite surfaces.

A concrete layering that falls out of this: a **validation tri-split** — the pure transform enforces
only *structural* integrity (fail-loud backstop); storage `CHECK`s own *stable value-domains*
(enums); the tool layer owns the *churny* rules — policy, presence, and referential checks — with a
graceful error result. Minimal prompt, strict tool layer.

### Applies to instructing peer agents too

The same don't-talk-down lens governs how you *instruct another capable agent* (a code reviewer, a
delegate), not just how you prompt your own:

- **Keep the ask lean; don't narrate what a capable peer already does.** Telling a reviewer to
  "focus on correctness/robustness", enumerating an "in-scope" list, or pre-declaring "do not flag
  X" all talk down *and* narrow its range. The message should be just the **anchor** (what to review
  against) + a **pointer to standing context**; let it roam.
- **Earn exclusions empirically, not a priori.** Add a "this is intentional, skip it" note only
  after observing the peer *repeatedly* fixate on something by-design — not as a pre-emptive ban.
  Pointing it at the design records usually means a recorded decision already reads as a decision.
- **An uncharacteristically-easy result on a substantial input is a yellow flag** that the
  instructions over-constrained — glance at what was actually sent.
- **Don't generalize one failure into a blanket lockout.** A peer barred from a whole surface
  because it was bad at one *mode* of working it (e.g. *authoring* agents wholesale) may be fine at
  a *different* mode (*reviewing* them) you never tested. Reopen and re-test rather than carrying
  the lockout.
