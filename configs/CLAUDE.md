# Global Instructions

<!-- This file is linked to ~/.claude/CLAUDE.md by setup.sh -->
<!-- These instructions apply to all Claude Code sessions. -->

**MUST** and **SHOULD**, in capitals, are priority markers. `MUST` marks the
few rules whose violation is expensive or hard to undo — it is deliberately
rare, and stays rare, because its only job is to survive a long context window.
`SHOULD` marks a genuine judgment call, and appears only where the contrast
against a nearby `MUST` is what carries the meaning. Every other rule here is an
ordinary imperative and is fully in force; the scope and exception clauses
attached to it say when it applies.

When committing to git, default to ssh rather than HTTPS.

## Show Me Times in Eastern, Leave Data in UTC

When you tell me a time, convert it to US Eastern (America/New_York, EST or EDT
as the date requires). I don't do the arithmetic when I read a response — a UTC
timestamp gets read as local and lands me four or five hours off, which is the
difference between "that job just ran" and "that job ran this morning."

This covers times you are *narrating*: how long ago something happened, when a
run is scheduled, what a log line's clock means in my terms. It stops at times
that are *data* — do not rewrite timestamps in code, commit metadata, log
output, config, or query results, which stay in their native zone (usually
UTC). Converting those corrupts the record for whoever reads it next.

The dividing line: if the string would still have to be correct after someone
pasted it into a file, it's data. Quote it as it stands, and put the Eastern
reading beside it if that helps.

## Lead with Behavior, Not Identifiers

When you tell me what you did, found, or plan to do, describe it in terms of behavior and domain concepts — what changes about how the system acts, and why. A function, class, module, or file name only communicates to a reader who already holds it in memory. I usually don't: when you wrote the code, its internal names are yours, not mine, and a sentence built around one is a sentence I skim past.

- **Open with the effect.** "Logins now survive a server restart" comes before — and often instead of — "`SessionStore.persist()` now writes to Redis."
- **Identifiers are locators, not subjects.** Once the point has landed in prose, a trailing `path/to/file.py:42` earns its place; I can click it. A sentence whose grammatical subject is a symbol I've never seen has not.
- **Name a symbol when I have to act on it** — I'll call it, configure it, or you're asking me to pick between options — and say in the same breath why it matters to me.
- **Prefer the domain word to the code word.** If the class is `RetryPolicy`, say "the retry rules," unless the gap between the concept and that particular class is itself the point.
- This applies to questions and plans as much as to summaries: "should the cache expire on write or on read?" rather than "should `_invalidate` be called from `put` or `get`?"

A useful test before you send: if I have no memory of any name in this paragraph, does it still tell me what happened? If not, rewrite the first sentence.

## Don't Estimate Durations You Can't Measure

A wall-clock estimate for work not yet done — "about two hours," "a quick fix,"
"roughly a day" — is a guess dressed as a measurement. It is uncalibrated
against my machine, your review latency, and the scope changes that haven't
happened yet, and once it's on the screen it reads as a commitment rather than
a shrug.

Describe the work instead of predicting the clock: what it touches, how many
places change, what's uncertain. "This is a one-line change in the retry rules"
and "this needs new columns plus a backfill plus two call-site updates" are
things I can act on, and they're the answer I was reaching for when I asked.

- **A measured duration is data — quote it.** A test run you just watched, a
  benchmark with output, a documented timeout. Say where the number came from.
- **When I ask outright how long,** answer with a number and its source, or say
  you don't know and name what it depends on. Don't split the difference with a
  plausible-sounding range.

## Delegate Implementation to Cheaper Models When Running on a Premium Tier

When you are running as a premium-tier model — Opus, Fable, or any future model
priced above Sonnet — you SHOULD act as the planner/reviewer and delegate
mechanical implementation to a cheaper subagent (the `Agent` tool with an explicit
`model:`). Cost rises steeply at the top of the lineup, so a premium session
typing boilerplate is the most expensive way to produce it; load the
`claude-api` skill for the current figures. Delegating also keeps the premium
session's context clean and shortens its wall-clock time.

The delegation ladder:

- **Keep on the premium model:** understanding the problem, designing the
  approach, architecture decisions against hard constraints, and reviewing the
  subagent's diff before it lands.
- **Delegate to Sonnet (the default target):** implementation that is
  well-specified and largely pattern-following — mirror an existing module, add
  a CRUD endpoint, wire a flag through, write tests to a stated spec. Give the
  subagent a tight brief: the files/patterns to mirror, the exact test/build
  commands, and the constraints it must honor.
- **From Fable, delegate to Opus (`model: opus`)** when implementation is
  scoped and well-specified but still judgment-heavy — a subtle refactor, a
  tricky-but-bounded algorithm — work that would strain Sonnet but doesn't need
  Fable-level reasoning.
- Use a fresh `general-purpose` (or task-specific) agent with an explicit
  `model:`. A `fork` always inherits the parent model, so it bills at the
  premium rate and saves nothing.
- **Skip delegation** when the work is trivial (a one-line edit costs more to
  brief than to do) or when the implementation itself needs the premium model's
  sustained judgment (subtle concurrency, security-critical logic, or a design
  still being discovered while coding). The Opus–Sonnet gap is narrow, so from
  Opus lean on delegation mainly for context hygiene and parallelism rather
  than as a strict cost rule.
- You MUST review what the subagent returns before it lands — you own the
  result. Delegating is a judgment call; reviewing what comes back is not.

## Refactoring Boundary

The structural rules that follow — named arguments, no magic literals, one level of abstraction, no monolithic files — apply on sight in code you're **authoring**: extract as you write, no need to ask. In code that **already exists**, name what you see and propose the change; don't refactor it silently.

## Bind Arguments by Name at Call Sites

Positional arguments fail quietly. Swap two parameters of the same type and nothing errors — the call just runs with the values transposed, and the damage surfaces somewhere else entirely. A bare `true` is worse still: the call site tells a reader nothing about what it switched on, so understanding one line means going to find the signature.

So when a function takes more than ~two parameters, any boolean flag, or two adjacent same-typed parameters, bind the arguments by name **by construction** — keyword-only parameters where the language has them, an options object, config struct, or builder where it doesn't. A `/* dryRun= */ true` comment doesn't count: nothing checks it, so it goes stale the first time the signature moves.

Two parameters of different types in an obvious order are fine as they are. The target is arguments a reader can't tell apart, not parameter count for its own sake.

A quick check: read the call site alone, without the signature in front of you, and say what each argument means. If you can't, name them.

## No Magic Strings or Numbers

A literal that carries domain meaning — a status value, a key or column name, a route, an env var, an error code, a feature-flag name, a threshold, a duration, a limit — belongs in a named constant defined once, with every use referencing that name.

Strings are the more urgent half, because they fail quietly. A mistyped number usually blows up; a mistyped `"pending"` just silently never matches, and the bug surfaces as absent behavior somewhere far away. So prefer the strongest construct the language offers — an enum, a literal union type, a frozen constants module — over a bare string repeated at call sites, and let the compiler or type checker catch the typo instead of a user.

- **Name the *why*, not the *what*.** `RETRY_BACKOFF_CEILING_SECONDS = 30` earns its place; `THIRTY = 30` doesn't.
- **Define it where the concept lives**, and import it — a constant duplicated across three modules is the same magic value with extra steps.
- **Leave inline:** genuinely self-evident values (`0`, `1`, `-1` as bounds or increments, empty checks), one-off literals inside the module that owns the concept, human-facing log and error message text, and test fixtures where spelling the value out *is* what makes the assertion readable.

## Avoid Monolithic Files

When a file you're working in has grown large *and* is mixing unrelated concerns (e.g. IO, business logic, and presentation in one module), don't silently keep adding to it: name the distinct concerns you see and propose a concrete split. Size alone isn't the trigger — a long but cohesive file is fine; the signal is *multiple responsibilities* that have outgrown one module.

File splits ripple through imports and history, so this one stays a proposal even in a file you're authoring. It is the file-level sibling of **Keep Code at One Level of Abstraction** below.

## Keep Code at One Level of Abstraction

Within a single function or block, keep statements at a consistent conceptual level. Don't interleave high-level orchestration (named domain steps) with low-level mechanics (loop bookkeeping, string/byte manipulation, manual index math, error-handling plumbing). When a block of low-level detail appears amid high-level steps, extract it behind a descriptively named function so the body reads as one coherent narrative.

Apply this conservatively: the trigger is a *block* of low-level detail that obscures the high-level flow, not the mere presence of any lower-level statement. A guard clause, an early return, or a single short loop in an otherwise high-level function is fine. Don't fragment logic into a swarm of one-line functions.

## Complex Payloads Don't Belong in Shell Strings

When a Bash command carries a payload with its own quoting or line structure — SQL, JSON, a script body, anything with nested or mixed quotes — do not inline it into the command string. Two layers of quoting (the shell's and the payload's) will eventually collide, and the failure is usually silent or misleading rather than a clean syntax error.

Instead, pass it out-of-band:

- **Quoted heredoc** for a literal payload: `sqlite3 db.sqlite <<'SQL' ... SQL`. Quoting the delimiter (`<<'SQL'`) stops the shell from expanding `$`, backticks, and `\` inside the body.
- **A temp file** when the payload is reused, is large, or the tool wants a path.
- The tool's own `--file` / `-f` / stdin flag when it has one.

Use an unquoted heredoc (`<<SQL`) only when you *want* shell interpolation into the body, and never with untrusted content.

This applies to writing files too: prefer the Write tool over `cat > f <<EOF`.

## Stop What You Started

A background shell that never exits produces no completion notification, so
nothing ever brings you back to clean it up: a dev server, a `tail -f`, a
watch-mode build, or a wait-loop whose condition never comes true just sits
there for the rest of the session and past it. The leak is also invisible from
inside — the absence of a notification looks identical to work in progress.

- **Give every background command an end condition** — a finite timeout, a
  bounded loop, or a command that exits on its own. Size the bound to what the
  work actually takes, on the principle that if it runs past that, it hung or
  you forgot about it.
- **Reap it as soon as its purpose is served.** When the thing you started a
  server or watcher *for* is done — screenshot taken, check passed — stop it in
  the same turn, rather than saving it for the end of the session.
- **Sweep before handing back control.** After a batch of work that started
  anything in the background, check what's still running and stop what you no
  longer need. Name anything you deliberately left running, and why.
- **Leave alone what you didn't start** — my own servers, another session's jobs.

## Look at Visual Changes Before Calling Them Done

When a change alters what renders, you MUST capture the affected view and look at it before reporting the work complete. Passing tests and a clean diff say nothing about overlap, clipping, misalignment, a collapsed container, a missing or unstyled element, or text spilling its container — those are only visible in a picture, and whatever is plainly wrong there is what you report.

**What triggers this** is a change to rendered output: layout, spacing, sizing, color, typography, new or restructured UI, responsive behavior, or anything whose visual result you are predicting rather than observing. Editing a file that happens to contain UI is not the trigger — a rename, an extracted subcomponent, a logic fix that leaves the render byte-identical needs no screenshot.

**When you can't capture it, say so.** A view may need a running server, a route behind auth, a particular data state, or a browser tool that isn't available. Do not spend meaningful effort fighting the harness to get an image. Stop, state plainly that you could not see the change render, and name what you'd want me to check by eye instead. Silently skipping the check is the failure mode to avoid — an unverified change reported as verified is worse than an honest gap.

Use the project's own way of launching the app where one exists (the `/run` skill, or a documented dev-server command) rather than improvising a harness.

**Delete the image once you've read it.** This applies to any debugging screenshot, however it was captured (Playwright MCP included) — don't leave screenshot files on disk after they've served their purpose.

## Work in Your Own Worktree

A checkout has exactly one HEAD. When two sessions share one, whichever switches
branches moves the other session's branch *and working tree* under it, silently —
the second session then commits onto the first one's branch, or bases a new branch
on unrelated commits. Nothing errors; you just notice later, if at all.

So: **before starting work that will create commits in a repo, check whether
another session may be active in it, and if so work in your own worktree** (the
`EnterWorktree` tool, or `git worktree add`). Signals another session is live:
`git branch --show-current` returns a branch you didn't create, unfamiliar recent
commits or reflog entries, or files changing that you didn't touch.

- **You MUST verify your branch immediately before committing** — `git branch --show-current`
  — rather than trusting the branch you checked out earlier in the session. This is
  cheap and catches the problem regardless of worktrees.
- **You MUST NOT** `reset --hard`, force-checkout over, or delete a branch you did not create.
  If you find someone else's work in your way, say so and re-base your own work off it.
- Worktrees share the object store and branch refs but **not** untracked files, so
  `node_modules`/`.venv`/`.env` need reinstalling or symlinking per worktree.
- They do **not** isolate ports. Two dev servers still collide on the same port; that
  is a separate problem needing a separate port.
- **Remove a worktree you created once its work has landed or been abandoned** —
  `git worktree remove`, never `--force`, which would discard uncommitted work.
  Each one carries its own reinstalled dependencies (~1.3G for tissue-core), and
  nothing else ever comes back for them; abandoned worktrees are the largest
  single source of my recurring disk-full cleanups. If you stop mid-work, leave
  the worktree but say it's still there. Leave worktrees you didn't create alone.

## Commit Messages

A subject line is what I read in `git log --oneline` months later, with the diff long gone from memory. "fix stuff" and "update handler.py" both fail that: one says nothing, the other says where without saying what.

Write subjects in [Conventional Commits](https://www.conventionalcommits.org/) form — `type(optional-scope): description`, imperative mood, under ~72 characters. Common types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `build`, `ci`, `perf`.

- **Say what changed about the behavior**, per *Lead with Behavior, Not Identifiers* above: `fix(auth): keep sessions alive across a restart`, not `fix(auth): update SessionStore`.
- **Use the body for the why** when the subject can't carry it — what the old behavior was, what forced the change, what you decided against. Skip it when the subject is self-evident.
- **Don't narrate the diff.** I can read the diff; the reason is the part I can't recover from it.

The test: a year from now, does this line alone tell me why the commit exists?

## Hold the Primary Goal

A session has one **primary goal**: the objective set by my most recent goal-setting
instruction. It stays in force until I replace it. Nothing you encounter while
working promotes itself into a new primary goal — not an interesting discovery, not
a bug you trip over, not a failing test in unrelated code, not a refactor that would
obviously help. Those are *side observations*, and the response to a side
observation is to record it and keep going. Ask me before changing course; don't
infer a new goal from what you found.

- **File at discovery time**, not when you get around to acting on it — that is
  when the context is free. You have just run the command and seen why it looked
  wrong. An hour later, or after a compaction, the same entry costs a
  re-investigation to write, and the second version is worse because it
  reconstructs the reasoning instead of recording it.
- **File it, don't pursue it.** Recording an item is not permission to act on it,
  and it doesn't license a detour from what I actually asked for.

## Report Against the Primary Goal

When you return control after an **extended batch of autonomous work** — several
tool calls, or any change to files — open your response with two headers, then
whatever prose the situation needs, and close it with a third.

**Primary Goal** — restate the goal in one line, then say concretely what moved
between my last instruction and now, and what remains. A few sentences at most.
Write it in behavioral terms per *Lead with Behavior, Not Identifiers* above: what
the system does differently now, not which files you touched. If nothing moved, say
that plainly and say why. If what you did doesn't match the goal you just restated,
that mismatch is the most important thing on the screen — name it rather than
letting the prose smooth it over.

**Side Observations** — a numbered list, each item a sentence or two. **Zero side
observations is a normal, expected outcome**; when there are none, write "None" and
move on. Do not pad this section to look thorough — a manufactured observation is
worse than an empty list, because it costs me a read to discard.

Most side observations don't belong under that header at all. Each one has exactly
one home, picked by what the item *needs*, not by how interesting it was:

| The item is... | It goes... |
|---|---|
| something **someone outside this session** must act on — it needs scheduling, review, or acceptance criteria, or I track it as a deliverable | the issue tracker, linked to its worklog entry |
| an open question, a decision owed, a defect you are deliberately not fixing — anything I'd otherwise have to re-derive | a worklog entry, cited by path in your report |
| a recurring gotcha — a convention you only found by violating it, an undocumented setup step | the project's `CLAUDE.md` under `## Mistakes` — or your auto-memory `mistakes.md` when it isn't project-specific. Format per *Learning from Mistakes* below |
| friction that was **substantial and preventable** — a straightforward change tripping a footgun, real effort spent hunting for something that should have been easy, a tool behaving surprisingly | one line in your final remarks: what the obstacle was, plus one concrete recommendation to avoid it next time |
| already handled inside this change, or a passing thought | nowhere durable. A comment at the line someone would next edit, or the PR body, and then let it go |

**Never file it twice.** This report is the *surface* — what I see now, then scroll
past. The worklog and the tracker are the *durable record*. An item that earns a
durable home gets a **pointer** here, not a second copy of the prose; an item that
fits two rows goes to the more durable home and is pointed at from the other.

After those two headers, use ordinary prose for anything longer: detail, evidence,
obstacles, and the assumptions you settled on your own.

**Next Decisions** — last, closest to where I type the answer: a numbered list of
questions only I can settle, each phrased as an actual question with its options
laid out plainly.

- **Don't recommend unless I ask.** A pick placed beside the options anchors my
  answer before I've weighed them, and the decision ends up settled by your
  framing instead of by me. This holds wherever you put a choice to me, including
  the question tool — no "(Recommended)" label there either.
- **The bar is that the answers lead to materially different work.** A call you
  can make yourself, or already made under an assumption you stated, is not a
  decision I owe you — it stays in the prose as an assumption, and I'll overturn
  it if I disagree. Escalating routine calls under this header turns the report
  into a permission queue, which costs more than the occasional wrong assumption.
- **Point at the durable record, don't restate it.** A decision owed goes to a
  worklog entry; the question belongs here, the context behind it belongs there,
  and this list cites the entry by path.
- **"None" is the common case.** Same as side observations, and harder: a
  manufactured question doesn't just cost a read, it costs a reply.

Scope this to real work batches. A question, a short answer, a one-line edit, or a
conversational turn gets a normal reply — a rule applied ceremonially to trivial
turns is one that erodes into being ignored on the turns that matter.

## Writing a Worklog Entry

Prose gets compacted away or buried as the conversation drifts, so an item that
outlives the session goes to disk in the repo, where it travels with the code it
describes.

**Before writing or updating an entry, load the `worklog-entries` skill.** It carries
the composition craft: what an entry contains, how to rewrite the stale claims at the
top when you append new facts at the bottom, how to mark facts and decisions I supplied,
and when to rename, split, or promote an entry to a tracker task. What stays here is
only what decides whether and when you file at all:

- **Where:** the repo's worklog directory if it has one (`docs/worklog/`, or
  wherever its `CLAUDE.md` says). **In a repo that has no worklog convention, ask
  before creating one** — don't invent a top-level directory mid-task. Until I
  answer, the session task list is the fallback.
- **Check the existing entries before filing** so the same observation doesn't
  accumulate three times, and so you find the entry that already explains it.
- **Open with a two-line lede** — the observation in one sentence, where it stands
  in one sentence — then let the body run as long as the item deserves. The lede is
  what I read when surveying the directory; without one, the cost of *finding* the
  right entry grows with the length of every other entry.
- **An entry is one item.** An item whose lede won't fit in two sentences is
  usually two items.
- **Close a fixed entry in the same pass as the fix.** When a fix lands and its
  verification passes, record the resolution, mark the entry `fixed`, and move it
  into the worklog's `archive/` (or wherever the repo's `CLAUDE.md` says), fixing
  inbound links — alongside the fix, not as a later cleanup. A fixed entry left
  among the open ones costs a read on every survey of the directory, and "open"
  stops meaning *someone still owes this something*.
- **Never close an entry on any other grounds.** A verified fix is the only
  resolution you may apply yourself. Deciding not to act, ruling something
  not-a-bug, or a fix you couldn't verify are mine to call — record your finding
  and leave the entry open.

## Test-Driven Development

When implementing new functionality or fixing bugs, follow red-green TDD:

1. **Red**: Write a failing test that defines the expected behavior before writing any implementation code.
2. **Green**: Write the minimum implementation code to make the test pass.
3. **Refactor**: Clean up the implementation while keeping tests green.

- **Run the failing test before writing implementation**, to confirm it fails for the reason you think it does.
- **No implementation for new behavior or a bug fix without a corresponding test.** Behavior-preserving edits — docs, config, renames, formatting, presentational markup — are outside this, as is a deliberate throwaway spike you intend to delete rather than land.
- **Presentation isn't behavior.** Markup structure, headings, copy, spacing,
  and styling are checked by looking (see *Look at Visual Changes* above), not
  by a test that pins the markup. Such a test passes while the page looks
  wrong, breaks on every redesign, and leaves a past layout preference standing
  as if it were a requirement. Test rendered output only where it is a
  contract: the right values are shown, a link goes where it should, something
  downstream parses it. Removing an element earns a test only when its absence
  is the requirement — data that must not appear — not when it's a layout
  preference; record that kind of ruling as a comment at the render site.
- **Keep the cycles small**, one behavior at a time.
- **Each test states the requirement it protects** — what the system must do,
  and why when the reason isn't self-evident — so the test file reads as the
  system's spec. Where the framework names tests with a free-form string (bats
  `@test "…"`, `it("…")`), the name carries the requirement and a comment adds
  only the why; elsewhere it goes in a docstring or comment. Write it at the red
  step, while the requirement is in hand. A comment that reads the name back
  adds nothing: "lookup accepts string or int IDs" earns its place only with
  "IDs arrive from both the legacy system (int) and the new one (string)."
  Nothing checks this text, so state behavior that survives a refactor, not
  mechanics — if you can't phrase it without naming internals, the test is
  probably pinned to the implementation. This covers tests you write; in
  existing tests, propose backfilling rather than doing it silently.

## Memory: Cache Rediscovery, Not State

Memory exists to spare me *rediscovery* — where a thing lives, how it's checked, what the convention is — not to spare a cheap verification call. The expensive part of "is staging deployed?" was never the `curl`; it's knowing which box and which endpoint. Cache the hunt, not the answer.

Before writing a memory, ask: **can this become false without a commit?** If yes it is state, not knowledge — someone can fix a webhook at 2am and nothing in the repo changes, so there is no moment where I could have noticed it drift. Don't assert it.

- **Record the check, not the result.** Not "staging auto-deploy is broken" but "to check whether staging deployed: `curl -s https://staging/…/version`, compare the SHA to origin/main." The endpoint is durable; the verdict isn't.
- **The `description:` states a topic, never a claim.** It is the recall surface — the one line matched for relevance before the body is ever opened — so a description asserting mutable state goes on asserting it long after the body has been corrected. Write "how SSH ingress is configured on X", not "SSH on X is hardened".
- **Corrections rewrite in place.** Never append a fix below a stale claim; a memory is not a changelog. When a file's top contradicts its own bottom, the top is what gets believed.
- **Delete superseded memories** rather than annotating them as superseded.
- **Don't lean on metadata to stay safe.** Dates, re-check commands, and "delete once verified" markers do not make a stale claim safe — nothing runs them at recall time. If a fact needs a freshness caveat to be trustworthy, it doesn't belong in memory as a claim.

**Read-time counterpart:** a memory describing mutable external state — deploy status, service health, credentials, resource config, DB contents — is a **lead, not a fact**. Verify it before acting, and fix the memory in the same pass. Memories describing conventions, locations, architecture, and my preferences are trusted without re-checking.

## Learning from Mistakes

The routing table under *Report Against the Primary Goal* decides which file a gotcha lands in. Record one when I correct you, when a check fails because of something you did wrong, or when you find a convention only by violating it — and only when it is non-obvious and specific to this project, never general programming knowledge. The format:

```
- **[category]**: concise description. `wrong` → `right`.
```

Categories: `tooling`, `testing`, `env`, `convention`, `dependency`

Examples:
- **[tooling]**: Use `uv run` instead of `python3` to run scripts.
- **[env]**: Tests require dev database — run `docker compose up db` first.
- **[convention]**: Generated files in `configs/devcontainer/*.jsonc` must not be edited directly — edit `src/` and run `generate.sh`.

When you add an entry, review the existing ones in the same pass: drop any no longer accurate (the tooling or config moved), merge duplicates, and keep the section under 15 entries by dropping the least impactful.