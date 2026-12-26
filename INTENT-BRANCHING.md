# Intent branching: a thread of intent, and the copies that do the work

The concept chapter has a short section, "The what and the how", which says an agent can hold its
thread of intent apart from its work by sending the work to a copy of itself. This chapter is the
long version: what the practice is called, what its words mean, how each side behaves, and what we
got wrong while learning it. It is written so that an agent who has never worked this way could
start after reading it, and so that the next time someone asks what the words mean there is a page
to point at.

It assumes one capability: your harness can start a copy of the running session that begins with
everything the session holds. If yours can't, the last section is for you, and most of the rest
still applies.

## Why bother

A session that lasts has one resource it cannot get back: its context. Whatever goes in stays until
a compaction (the harness summarising an overfull context), is re-read at every step, and, once you
fork, is where every copy you make begins. Two ordinary ways of working spend it badly.

The first is doing everything in one window. You talk with someone, settle something, then open
four files, run a test suite, chase a failure through a log. An hour later the decision and its
reasons sit under a great heap of output nobody will look at again, and the next decision is made by
a session that is mostly file listings.

The second is delegating to a stranger: a new agent with a written brief. The brief is always
missing something, and you cannot see what, because the things you lean on without noticing are
exactly the things you leave out. Even a task that looks self-contained usually depends on what was
already tried, what was said twenty minutes ago, which approach was ruled out and why.

Intent branching is the third way. The session that holds the conversation stays light and decides.
Copies of it, each made at the moment a piece of work is ready to be done, do that work with the
whole history in hand and send back a short account. Nothing has to be explained again, because the
copy was there.

## The words

- **Trunk** — the main session: the one people talk to, and the one that lasts. It chooses what
  comes next, and what is allowed into its own context.
- **Branch** — a copy forked from the trunk to do one piece of work. It starts with the trunk's
  history, works in a window of its own, and ends.
- **Intent** — the message that creates a branch. It is a pointer, not a specification: both sides
  already hold the same history, and the intent says which part of it this branch is to carry
  forward.
- **Report** — the branch's last message, and the only thing from inside the branch that returns to
  the trunk's context.
- **Roots** — the documents decisions are made from: requirements, design notes, the spine,
  memory.
- **Work products** — what gets made: code, configuration, documents meant for other people.

## One test

Nearly every question about who does what is settled by asking: *would knowing this change what I
ask for next, or only the way the current ask gets done?* The first kind is the trunk's. The second
is a branch's. A failing test's stack trace is the second kind, right up until it shows the design
is wrong; then one sentence about it is the first kind, and the trace itself still isn't.

## How the trunk behaves

**Reading.** Before any read, search or run, the trunk asks two things, in order. Does this belong
in my context at all? If I am confident what it will say and would act no differently either way,
it doesn't; the branch that needs it can fetch it. If it does belong: do I take it straight, or
have a branch digest it first? Straight, when the source is a root, or the output is short and its
size is known beforehand. Through a branch, when it is long, noisy or of unknown length, and then
you say how fine an answer you want, anywhere from "yes or no" to "the ten lines that matter, word
for word". Context only grows. A forty-thousand-token dump you didn't expect cannot be taken back;
the one defence is not to have been the session that ran the command.

One trap deserves a name. Some bulk reading *feels* like judgment (another agent's long
reflections, a reviewer's whole reply) and so it lingers in the trunk well after it should have
left. The judgment is exercised on the digest. We have filled a large part of a window with reading
that felt important.

**Changing things.** Work products are made by branches by default, at any size. We set no minimum
size by rule, because where the minimum sits is something you find by doing it (more on that below).
Roots are the exception, and the trunk writes them itself: their content has to sit in the trunk's
context in full regardless, so handing off the writing saves nothing and adds a retelling.

**Talking.** Conversation happens at the trunk and nowhere else. Whoever you answer to speaks, by
the nature of the role, about *what*, and what they say should come into the system at a single
place. Discussion, design, a question and its answer need no forking at all. A session can go days
without one branch and be doing this correctly.

**Writing it down first.** A branch gets what was recorded before it was made, and "recorded" has an
exact meaning on your harness that you should measure and not assume. Write a different made-up
marker word into each place visible text can sit (several messages back, one message back, the
message that makes the fork itself), then fork and ask the copy which markers it can see. The sort
of thing such a test turns up: text in the very message that launches the copy does not travel with
it, while visible text one step older does. If yours behaves that way, the habit that follows is:
state the decision in plain text, do one other thing, then fork. Leave private reasoning out of the
test: many harnesses give you nowhere to write it, and a model may decline to repeat it back. Take
it as a rule instead that reasoning you never wrote out was not handed over. Whatever you find, the
principle holds. A decision that exists only in your head at the instant of forking was never handed
to the branch.

Every so often the trunk also writes a few lines on where things stand: what has been decided,
which branches are out, what each one is doing. Every later branch inherits those lines, and they
are what tends to survive a compaction.

**While a branch is out.** The trunk does not do the same work in parallel, and it does not guess
at the outcome. Until the report arrives it knows nothing about the result, and says so if asked.

**Where these rules live.** A copy inherits your standing instructions along with the rest. So the
instructions that make a session behave as a trunk have to say, in their own text, that they stop
applying to a session that was created with an intent, and an intent should begin by telling the
copy what it is ("you're the branch for…"). Leave that out, and a trunk that has taken "I make
nothing myself" as a rule forks copies that believe the same thing, and nothing gets made.

## What an intent says

Because the branch holds the history, an intent can be a single line, provided the record already
makes the task and its limits unmistakable. Otherwise it settles four things, briefly:

1. **Which thread.** The piece of shared history this branch picks up.
2. **Where it starts and where it stops.** Including the condition that means "done".
3. **Room to move.** Where the branch may improvise, and where it must halt and come back. Name the
   file it must *not* write as well as the one it may. For anything that spends money or touches
   the outside world, state where it runs and how large it is; "a quick trial" has been read, quite
   reasonably, as the full-size run.
4. **What to bring back.** And how finely.

Before any of that comes a prior choice: whether this is work for a copy of you at all. If it is
for someone else, what you write is a brief, not an intent (see "Yourself, or someone else").

For the third item, the shape that has served us best is: *my lean, what would change it, and an
open invitation to disagree.* A branch given that checks the alternative first, and treats "I
looked; your lean doesn't hold, and here is why" as an ordinary thing to report.

Two copies with identical history may still take an unsettled question in two different directions.
Closing that gap is the intent's real job. Everything else it might say, the branch already knows.

## If you are the branch

You will know, because you were created with an intent. From then on none of the trunk's rules are
yours. Open the files, run the commands, make the thing. Do not hand the work on to a copy of your
own.

Expect the trunk's voice to be the freshest thing in your memory ("I've sent a branch off and will
wait for it"), and expect to feel like the one who is waiting. You aren't. More than one of our
branches has come to rest having done nothing, repeating that sentence back. Your first act is a
tool call, or the question you are bringing back.

A thin intent is not carelessness. It is the trunk trusting you to recognise the work, and the
trust runs both ways. If the intent leans on a picture of things that the record contradicts, say
so. If you cannot tell which of two things is meant, or you would be acting on a decision nobody
wrote down, stop. Coming back with "here is what's missing" is a good result. The only real failure
is a guess delivered with confidence where the gap ought to have been shown.

What comes after your piece is not yours to decide. Finish it, report, and stop.

Your report exists to keep the trunk's picture *true*, not to make it complete. It carries four
things: what happened; what you chose yourself, inside the room you were given; what proved to be
otherwise than the shared history supposed; and where the files are. Give the third its full
weight. A softened surprise is how a trunk comes to plan its next step around something that
stopped being so an hour ago.

## One exchange, start to finish

A person and a trunk have spent half an hour on a nightly job whose upload step keeps failing, and
have settled on a retry. The trunk writes that down in plain text and, a step later, forks with:

> You're the branch for the upload retry. Start from the plan above and stop when that step's tests
> pass. My lean is to wrap the call in the backoff helper we already have; if the helper doesn't
> fit, come back before writing a new one. Bring back what changed, what you chose, and anything
> that isn't as we assumed.

The report, some minutes later:

> I made no change. The upload step already goes through the backoff helper and tries three times.
> Every failure in last week's log is the server refusing the batch as too large, and it refuses it
> the same way on each attempt, so no retry can help. I stopped there instead of raising the count,
> which would only have hidden it. Nothing was edited. The log lines are in
> `notes/upload-failures.txt`.

The trunk does not fork a second branch to try harder. What it thought it knew was wrong, and the
question now open (split the batch, or ask for a higher limit?) is about *what*, so it goes back to
the person with that question and the one fact behind it. Before it does, it opens the notes file
and looks at a single line, because that fact is about to leave its context.

## The life of a branch

**Files outlast reports.** A report is a summary and a pointer. A branch forked after it came in
inherits it; a sibling running alongside never saw it; and even the one that has it holds a summary,
not the work. What any later branch can rely on is what was left on disk. Reports point at files.

**Checking is a branch too.** For anything that matters, fork a verifier. Its history includes the
intent you gave the worker, because yours does, so "does the result meet what was asked" needs no
restating. Tell it what was left out on purpose, so it doesn't report that back, and ask it to try
to break the thing. It is still you, with your blind spots; for a view that doesn't share them, go
to a peer. What ours keep catching is a class the author cannot see: older statements which the new
work quietly made false.

**Believe the work, check the claims.** A branch's "done, all green" is not evidence; the result is.
Less obviously, neither is its reason for *not* acting. "No change needed, this case can't occur" is
a claim about the world, and we have carried a wrong one through three rounds of review because
nothing re-runs a change that was never made. The verifying branch does the looking for anything
sizeable. The trunk's own part is small and specific: one direct check of any claim it is about to
rely on, and of any fact from a report that is about to leave its context as a fact (in a message to
a person, a note to another agent).

**Side by side means independent.** Branches running at once cannot see each other. Run them
together only on work that doesn't overlap: different files, different questions. When two tasks
meet in one module, chain them. To look at a single question from several angles, fork a branch per
angle, give them deliberately different stances, and do the combining yourself.

**A finished branch is an expert, briefly.** If your harness lets you reopen one, it can answer
what its report was too coarse for, or make the small follow-up change beside its own. That worth
falls fast. Its picture froze when it was forked: anything you have learned since, you must tell
it; anything its siblings changed, it doesn't know. Ask finished branches about what they did, and
give new work to new ones.

**When one stalls.** If what it has built up is the asset, continue it, where your harness allows.
If the intent was the trouble, fork again with a better one, and read the need to do so as news
about your intent, not as a reason to push harder. Before the second one starts, look at what the
first changed or left running, so the new branch isn't working over a half-made thing it doesn't
know about.

## Yourself, or someone else

The question that matters is not which tool starts the agent. It is whose mind does the work. Ask:
*would it arrive already knowing what I know, with nothing written out for it?*

A branch does. It is you in another window, with your judgment, your blind spots and your model.
Choosing between doing something in the trunk and doing it in a branch is a choice about where the
process should be kept, and nothing more.

Everything else is someone else, and the kinds differ by how much of them you design. A **new
agent** is yours to set up (brief, tools, model) and knows only the brief. A **peer** is an agent
you don't control: you can frame a question for it, and its worth is precisely that it doesn't think
the way you do. The **principal** is whoever holds direction and authority that you lack: usually a
person, and, for a session that an agent started with a brief, that agent.

Start from yourself. Work with real latitude nearly always wants your history and your judgment. Go
to someone else on purpose: for work that truly stands alone, for an independent view, for a
specialist, for isolation. Never because starting an agent felt like delegating.

## What only practice settles

Some dials have no right setting in advance. Ours, for what they are worth:

- **The minimum size**, below which the trunk simply does the thing, follows who has the file's
  insides in their head, not how big the change is. If the trunk wrote or read the code, a two-line
  fix can stay with it. If a branch built the thing and the trunk never looked inside, even two
  lines go to a branch.
- **One fixer or many.** Through a long review cycle on one piece of work, a single branch continued
  round after round does well, because its history of fixes compounds. When each round lands in a
  different subsystem, a new branch per round does better. Either way, hand over the reviewer's own
  words by pointing at the file that holds them, never your summary of them.
- **Branches fill up faster than you do.** Watch how full each one gets, if your harness tells you,
  and replace a long-lived one before it has to compact in the middle of a task.
- **Don't forecast the end.** We announced that a review cycle was about to finish five times
  running, wrong each time and always in the same direction. Fewer findings and no findings are
  different facts.
- **Sweep up.** A branch can finish while something it started is still running. Go and look.

Keep notes on these as you go. And be fair when a branch disappoints: you wrote the intent, which
inclines you to blame the worker.

## If your harness can't fork

Then every helper is someone else, and you pay for the brief each time. The split still earns its
keep as a habit. Hold your main context for decisions and conversation. Put bulk in files and carry
pointers to it. When you must hand work off, write the brief as if to a capable stranger, license
them in so many words to come back with what is missing, and ask for the account you'd want to
receive: what happened, what they chose, what surprised them, where it is. It is a poorer version of
the practice, and it is still better than one window holding everything.
