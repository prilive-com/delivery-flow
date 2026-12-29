# delivery-flow

A mandatory 12-step delivery flow for AI-assisted software work, with `dmf` as the default and `dsf` for simpler work,
independent reviewer rules, and token-budget rules that cut repetition while keeping full access.

| file | what it is |
|---|---|
| `DELIVERY-FLOW.md` | the flow: twelve steps, what each requires, and what counts as DONE |
| `REVIEWING.md` | how to run the reviewer legs steps 4 and 11 require |
| `TOKEN-BUDGET.md` | measured review costs, corrections, and rules for cutting waste without cutting the review |
| `TOOLING.md` | documentation and browser tools, optional complexity/duplication trials, reviewer capabilities, and what is lost without them |
| `token-economy-common.md` | a generic design for context, evidence storage, telemetry, and token, cost and quota control |
| `README.md` | this map and the adoption notes |
| `docs/DFLOW-PILOT.md` | read-only token telemetry, study findings, limits and next steps |
| `docs/DFLOW-INTEGRATION.md` | active workflow discovery, native execution/waits, measurement and installation checks |
| `docs/KERNEL-PILOT.md` | staged instruction-kernel study; full loading stays the default |
| `docs/HEADROOM-STUDY.md` | offline Headroom 0.44.0 study, measured limits and no live adoption |
| `docs/SESSION-PILOT.md` | opt-in fresh-session feasibility checks; no default session reset |
| `docs/OPTIONAL-TOOLS.md` | on-demand optional-tool choices, safe setup, reuse and fallbacks |
| [`docs/GO-SUPPORT.md`](docs/GO-SUPPORT.md) | project-only Go 1.27+ assistance, normal Go gates and release checks |
| `docs/skills/df-setup/SKILL.md` | optional user-only Claude Code shortcut template; not registered automatically |
| `docs/RESOURCE-STORAGE.md` | portable resource budgets, existing runner choices, optional work storage and safe cleanup |
| `dflow/` | the standard-library Python telemetry command |
| `tests/` | synthetic tests for the telemetry reader |
| `.python-version` | the telemetry tool's declared Python 3.15.2 interpreter |

In `DELIVERY-FLOW.md`, **I** and **me** are the person who adopts the flow; **you** is the agent
working for them.

## Current state (2026-12-27)

The delivery rules are in use. The repository also has an optional `dflow`
telemetry tool, delivered in [PR #21](https://github.com/prilive-com/delivery-flow/pull/21).
The tool reads saved logs. The active flow now discovers the installed tooling,
reuses retained artifacts and native completion waits, and measures supported
completed scopes. [The integration guide](docs/DFLOW-INTEGRATION.md) gives the
procedure. Agents keep all existing planning, review, gate and delivery rules.
The flow also requires full jobs to fit the available shared resources. Its
[resource/storage guide](docs/RESOURCE-STORAGE.md) explains the portable policy.

| part | current state |
|---|---|
| Delivery flow | Active. `dmf` is the default, with two required rounds and up to three per stage. `dsf` has two final rounds. See [the mode table](#flow-modes-dmf-is-the-default). |
| Reviewer policy | The maintainer prefers Claude, then Codex, with quota fallbacks. Each adopter defines a local profile. See [the policy below](#maintainers-current-reviewer-policy). |
| Active execution and measurement procedure | In the flow rules. Discover installed tooling, reuse artifacts, wait natively and measure supported completed scopes. Missing measurement is recorded without a new owner stop. Install and verify actual shared instruction copies as well as publishing the source. |
| [Parallel planning pilot](docs/RESOURCE-STORAGE.md#parallel-planning-pilot) | Optional and off by default. While one slice is in change review, a project may allow one independent next slice through its first plan review if capacity permits. Recheck after delivery. Implementation and merges stay sequential. No speed gain is assumed. |
| Resource and storage policy | Active instructions. Check the full shared budget, try safe cleanup for disk shortages, and queue heavy work or use a suitable runner if capacity is still short. Docker, native controls, VMs and CI are options. An extra work disk is optional. Full tests, reviews and evidence stay required. |
| Resource enforcement on each machine | Verify the actual provider and its scope in the local profile. The guide is not a cross-platform runner or proof of Windows, WSL or macOS runtime support. No universal zero-OOM or measured efficiency claim is made. |
| Optional-tool setup | On-demand Context7, Playwright MCP and Go 1.27+ setup procedures. Go assistance is project-only. Check real client and platform readiness in each project. The user-only Claude Code shortcut remains an optional template. |
| `dflow telemetry` | Delivered, read-only and Linux-only. The portable flow does not require this optional reader on other systems. The active procedure uses supported saved logs when available. See [the pilot guide](docs/DFLOW-PILOT.md). |
| Full phase-0 acceptance | Open. The full archive baseline, quality corpus, second-machine checks and missing native Agent completion evidence are still needed. |
| Native Agent review adapter | Study only. Completion, cancellation and parent-restart gaps remain. |
| Execution engine, phases 1 and 2 | Deferred. The state store, workflow guards, job supervision, gate/review runners and owner ledger are not part of the delivered tool. |
| Fresh sessions (B) | The feasibility pilot completed its three planned live slices. The [session guide](docs/SESSION-PILOT.md) records the handoff lesson, partial measurements and next comparison checks. Session continuation stays the default. |
| Instruction kernel (C) | The [study procedure](docs/KERNEL-PILOT.md) is ready. Review the B result against its open quality and adoption checks before starting an isolated trial. The full instruction chain stays active while the study awaits rule delivery, compliance and quality evidence across both clients. |
| Headroom (D1) | [Offline study](docs/HEADROOM-STUDY.md) completed on saved synthetic fixtures. A fresh offline rebuild matched all 48 payload outputs. No live agent/reviewer trial or provider savings proof; Headroom stays outside normal setup. D2/D3 remain gated. |
| Later rollout decisions | Identity separation, sandbox adoption, kernel/instruction-pack adoption, live Headroom and parallel gates keep their evidence and adoption requirements. |

The pilot has not proved a reduction in model calls, tokens, cost or end-to-end
time. [The study and next steps](docs/DFLOW-PILOT.md#checks-evidence-and-next-work)
explain its limits. `token-economy-common.md` remains a design document.

## Using it

Point your agent's always-loaded instruction file at `DELIVERY-FLOW.md` — copy it, symlink it, or
import it, whichever your tool supports. Keep it as the canonical copy and edit it there; if your
tool needs the text inlined, generate that copy rather than editing it, and check the two still
match.

Keep the on-demand guides with the installed `TOOLING.md`, or make its links
resolve to the same reviewed files. After an update, verify the actual loaded
flow, tooling and guide copies. Publishing the repository alone does not update
an agent's installed instructions.

Load `REVIEWING.md` and `TOKEN-BUDGET.md` through that same instruction file. Use `TOOLING.md` as
the capability reference; step 1 records what is actually available on your machine. It names
Context7 for documentation discovery and Playwright for browser proof. Discovery alone leaves a
claim INFERRED; a version-exact source is needed for VERIFIED. Another real browser driver can
supply browser proof; a component test cannot.

Record resource and storage capabilities in the existing project/machine profile.
Use the project's tested runner and the controls available in its real execution
environment. Admit complete work against the shared host budget, including other
agents, VMs, containers and live apps. A missing named tool alone adds no owner
stop; known risky work still needs a safe route. Queue work or use an approved
sufficient runner instead of cutting tests, review context or model effort.

Use disk-backed task scratch and supported native caches. A preferred work volume
is optional and has no fixed path, size or filesystem in this flow. Verify its
identity, access and space before use. Without one, use the normal verified disk
path. A configured missing or full volume needs a checked allowed fallback or a
wait. Keep required evidence durable and outside disposable cache cleanup.

If an action may run out of space, [try safe cleanup across the affected storage](docs/RESOURCE-STORAGE.md#when-disk-space-may-fall-short).
Require at least 80% confidence that each item is no longer needed, permission,
safety checks and agreement from active owners. Recheck space before starting.

See [the guide](docs/RESOURCE-STORAGE.md) for platform differences and adoption
checks. These are instructions to verify existing capabilities, not a new
scheduler, daemon or automatic system configuration.

**Then write a complete local reviewer-tooling profile**: the actual families and seats, tools,
paths, tiers, invocation and failure handling on your machine. This repository gives the
maintainer's current policy as an example below; it does not contain that machine's full profile. Record invocations, validity checks and availability probes. Name its path in the
project's instruction file and load it the same way. Keep it local — accounts and quotas belong
to your machine. `TOOLING.md` is the reference, never that profile.

The flow decides **whether** a step is required and **what counts as done**. Your project decides
**how it is spelled** — commands, paths, gates, integration branch. Where they conflict on a command
or a path, the project wins. Where the project would remove a step, the flow wins and the conflict
is a stop.

### Optional tools

The full methodology works without Context7, Playwright MCP or Go assistance.
At first interactive setup, the agent offers undecided choices through the
[optional-tools guide](docs/OPTIONAL-TOOLS.md). Save yes/no and its scope in the
ordinary profile. Unattended undecided choices stay off for that run, with no
permanent decline. Existing scoped operator instructions remain valid.

[Go 1.27+ assistance](docs/GO-SUPPORT.md) needs an explicit project-only choice.
Declining it leaves ordinary Go development and required gates in place. Go
guidance loads on demand from this Git repository. Check real LSP or MCP
behavior in the intended client before relying on it.

For Codex or another agent, ask it to follow that guide from the installed
framework location. Claude Code users may also choose to copy or link
[`docs/skills/df-setup/`](docs/skills/df-setup/) into the client's supported skills
directory, then use `/df-setup`. This directory in the repository is only a
template. Prefer the user-level directory for a shared Claude installation;
use a project directory only when the operator chooses it. Check the client's
current [skill instructions](https://code.claude.com/docs/en/skills); preserve an
existing same-named skill. Do not register the Claude-only template as a Codex skill.

Explain each concrete setup change and use the operator's existing permission;
ask before uncovered writes. Declining an optional integration preserves required
tests and proof. The guide and shortcut do not hide tools already exposed by the
client or erase current-session context. Source publication does not install them.
Headroom is outside this setup. The owner approved the separate B/C/D experiments
on 2026-11-16, with their staged quality and adoption checks. B starts with the
[session pilot](docs/SESSION-PILOT.md); C starts only after B is evaluated, and D is limited
to offline D1. This does not adopt them as normal behavior, establish token savings
or certify every provider, client or OS.

## Maintainer's current reviewer policy

This is the maintainer's current machine policy, not a vendor requirement of the portable flow.
An adopter sets their own policy in the local profile. The maintainer's preferred pair is
**Claude first and Codex second**, set on 2026-10-25 and clarified on 2026-10-28. A round has two
reviewer seats. The maintainer records this policy in the local reviewer-tooling file; account
details, commands, live quotas and shared state stay on that machine.

| preferred seat | when to use a fallback | fallback order |
|---|---|---|
| Claude or Codex | any applicable account quota window has less than 15% left, or reserve is still active | Grok, then agy |

Keep usable preferred reviewers first. Fill only eligible empty seats, in seat
order, skipping any family already used. If both are limited, use Grok + agy;
one family never fills both seats. Do not wait for a reset or ask for approval.
Return each preferred reviewer before its next launch after its own confirmed
full reset to 100%; keep any valid review already running or completed.

**Normal AGY review (owner request, 2026-11-21).** In the newest eligible Gemini generation, choose the
strongest eligible single Gemini model for deep coding and reasoning. Use
[Google's model guidance](https://antigravity.google/docs/models) and the live
account catalogue. Choose the highest
advertised effort above `medium` and below that model's ceiling. Use `medium`
when it is advertised below the ceiling and no tier fits between them. If a model offers
no usable tier, check the next eligible model in that generation before using
the existing fallback rules. At launch, resolve the exact catalogue entry.
Check the reported model and tier and the native completion result.

**Last AGY model fallback (owner update, 2026-10-31).** If the normal AGY model
is unavailable and no other eligible model can fill a missing review seat, try
**Gemini 3.8 Flash · high** through AGY, with the model and tier set explicitly.
Use it only when the round would otherwise have fewer than two distinct reviewer
families. Keep usable preferred reviewers first and the existing quota/reserve
rules; do not choose Flash when the normal pair can run. Flash fills at most one
Google seat. Record the fallback and its actual result, then return to the normal
selection at a later launch when it is eligible again. The local profile gives
the exact catalogue ID and launch checks; no account default is changed.

Both reviewers use the lowest remaining account quota across the windows that
apply to the review. **Below 15% remaining** starts reserve. Exactly 15% does
not start it. A confirmed Claude account usage-limit rejection can also start
reserve. Each reviewer returns independently once every window that triggered
its reserve has fresh proof it refilled to **100%** and no applicable window
is currently below 15%. Keep the fallback and record the gap if reset proof
is missing. A partial recovery or a reset time passing does not prove a refill.

Use fresh provider readings and keep each account's reserve history across
sessions. Missing or cached usage does not clear a recorded reserve. When a
Claude percentage cannot be read, launch Claude normally only if it has no
known quota block or lost history. Record that the reading is unavailable.
Codex requires a usable fresh quota read and a proven normal mode. A new Codex
account starts normal at 15% or more across its applicable windows. Restore
lost history or verify a fresh 100% reading in every applicable window on the
same account before returning to normal. Leave a reserved seat empty if no
eligible fallback can fill it. Continue with any eligible seats and report
missing legs. Zero valid legs stops the round.

## What it is for

Ordinary engineering discipline, written down so an agent cannot skip it. Work in slices with one
scope each, independently testable and revertible. Every step gets a recorded state and evidence;
BLOCKED never advances. A missing reviewer leg is reported degradation; zero legs is a stop.

The default `dmf` and the full flow review the plan and a separate test plan before implementation. Tests go red before
they go green, every project gate category gets its own result, and the complete change gets a
final review. Deliver through a merge or pull request, define rollback before deployment, and
prove the result. Docs-only delivery records "docs only, no runtime surface".
Ordinary slices check the affected code and keep mandatory project and CI checks.
Run the full required test pack before a release or tag, on the exact target commit.

At each completed slice and at task completion, after the required checks, reviews, delivery and
proof, finalize a dated implementation report in the plan's retained working copy. Define that
durable path before review. A tracked plan includes known facts and a pointer to a retained working
copy outside the tracked tree before the final review freeze. That pointer and the handoff give
access or restore steps. Post-merge facts go in that copy without repeated report-only merges.
Keep the reviewed plan bytes and
the source, decisions, check evidence, deployment/rollback facts and follow-up instructions needed
to return to the task. After saving and verifying those records, remove the task's no-longer-needed
temporary files, isolated caches, builds and test resources. Check ownership and current use first.
A task answers for everything its commands leave behind, including side effects it never named. It
checks what a run left behind, removes its own disposable leftovers itself, and does not wait for the
end of a slice when storage runs low.
Keep live/shared resources and required evidence, and record cleanup results and reasons for
anything retained. Under the [retention rules](docs/RESOURCE-STORAGE.md#run-record-and-finish),
save the proof without bundling disposable work. Carry deferred cleanup forward with a responsible
agent and a trigger, such as the last use of a private cache. Keep failed cleanup open.
Required evidence never expires automatically.
A blocked or READY_FOR_DEPLOYMENT handoff updates the same report with the real
state, kept resources, next responsible actor/action and cleanup condition; resume it when proof succeeds.
Cancelled or abandoned work records that outcome and uses the same retention and safe-cleanup rules.
Use `dsf` for this completion phase even after a `dmf` or full-flow task. Reuse its plan and completed gate/review
evidence; keep its required delivery proof and all retention and cleanup safeguards.
When no tracked content changes, this phase needs no new slice, MR or review cycle; record it in
the task report. A tracked edit follows its own flow, review and delivery rules.

**Independent means one leg per model family**, on the same frozen artifact, with full access,
separate outputs and no conversation between legs. Resolve the newest model at run time unless
the owner's conditional model fallback applies; where effort can be set, choose and record it. Check what actually answered. A clean exit alone is not
proof that a review happened. **DO MORE IN EACH ROUND** asks for about 30% more active work: check a risk map
before the freeze, then ask every leg for its whole-artifact review and a second pass that tries
to break the map's unproved claims. The map never limits access.

**PRODUCT CONVERGENCE** ends full-flow review after two consecutive rounds with zero findings in
the tracked change set. Findings in gitignored process artifacts go to the backlog with a trigger;
they do not buy more rounds. In full flow, the cap is five rounds per artifact. A cap never turns an
unreviewed correction into a reviewed one; reaching it with such a correction is a stop.

**RELEASE CANDIDATE FIRST** limits scope while an app or service cannot yet run and do its main
job. Build only what brings it closer; file the rest for later, security, stability and safety
first. If the owner asked for such work, put it to them. This removes no test, gate or review.
Step 6 also says reuse before building and ask before widening. Its approval list is explicit:
another product, authentication, permissions, a database, a dependency or a public API needs
owner approval when it was not part of the task.

**USE THE LATEST VERSION OF EVERYTHING** applies to versions a slice adds, upgrades or pins.
Look up the newest stable release and its use, confirm against a version-exact source, and declare
an exact version. Untouched pins stay put. Step 3 defines the defect and compatibility exceptions;
an explicit owner pin wins. Existing dependency upgrades get their own slice. AI model choice
and reviewer effort follow their own policies.

Step 2 also asks four design questions where software changes: input checks and
data types, logic apart from side effects, retries and partial failure, and safe
ownership of shared state. Record answers or reasons that a question does not
apply in the existing plan, also in `dsf`. Clear existing code can stay; step 6
still limits scope.

`TOOLING.md` describes an optional complexity/duplication trial on one project,
inspired by selected `ub-mode` ideas. Measure useful and false findings, time,
memory and disk use, then let the agent choose and record the supported action
within already authorized work. Routine design, test and project-check decisions
need no separate owner approval. Existing scope, test, review, delivery and real
blocker rules still apply. There is no global score requirement or automatic
tool installation.

**MR SIZE** gives related tests up to 2,000 changed lines, added plus deleted, where the project's
size rule counts tests. Everything else keeps the project's budget; its exceptions apply to both.
Record both counts in the merge request and split related tests above their budget.

**STUDY YOUR OWN WORK** records an owner correction, an escaped finding or a `postmortem-fix` run
as a lesson candidate; otherwise record `NO_ENTRY` with the checks. The main session checks the
evidence before accepting a lesson. Before planning, read `experience/INDEX.md` and matching entries
as hypotheses to re-check. Lessons never outrank written rules; harness changes take a later slice,
and protected rules can only be proposed to the owner. There is no size cap on always-on instructions.

**AUTO-DECIDE AFTER ONE HOUR** applies to a closed set of options with a named recommendation,
after an hour with no owner message. Record the choice and when it fell due. The exclusions still
hold: external effects or hard-to-reverse actions, exposed credentials, owner-only credentials or
permissions, scope decisions, an option the agent would refuse, or no recommendation. Harness changes are excluded.

## Flow modes: `dmf` is the default

| mode | plan review | separate test-plan review | final change review |
|---|---|---|---|
| `dmf` — do medium flow (default) | 2–3 rounds | 2–3 rounds | 2–3 rounds |
| `dsf` — do the simpler flow | dropped | dropped | exactly 2 rounds |
| full flow | original re-review rules | original re-review rules | original re-review rules |

A round uses the normal reviewer legs; it is not one reviewer. `dmf` keeps the
full twelve steps, full plan, separate test plan, tests before code, all applicable gates,
delivery proof and cleanup. Each stage has two required rounds and its own cap of three. Round 2
reviews round 1's corrections. If round 1 changed nothing, round 2 is a fresh
whole-artifact review with its ledger. All three `dmf` stages stay required even
for explicitly selected `dmf` on prose: the separate test plan covers document checks. Two clean rounds and
the full-flow five-round cap do not apply to `dmf`.

Resolve findings and run the required checks. Round 3 runs only when the product changed after
round 2: a change to the scope, the design, production code, configuration, or a command, example or
script that an operator runs as it is, from review fixes, gate results or the author, requires
round 3 on the corrected artifact and its delta. Changes only to tests, proof claims, check tooling,
process records, comments and the wording of documents are made and listed as "fixed after the
second review, not re-reviewed", with any file they add; they open no round. Otherwise the stage
finishes after two rounds. A refusal
or missing leg alone uses existing retry/degradation rules, not an extra round. Recording counts, dispositions, evidence paths and later observed facts that do
not change those decisions is bookkeeping; it does not trigger round 3.
Existing retained-report and tracked-edit delivery rules still apply. A later material in-scope amendment to a stage that
closed at two uses its remaining third round before advancing with it or delivering
it. Record each stage's actual count, cap and reason in the plan, finding register, MR
and final report: six to nine rounds in total.
The owner raised the `dmf` cap on 2026-10-28; completed rounds and valid reviews stay.
Before the next launch or stage advance in an undelivered slice, use an unused
third round for any currently unreviewed material change after round 2, even one
made before this update. Keep its old marker as history and append the new review
result. Already delivered tasks are not reopened solely for the new budget.

List corrections after round 3 in the plan, relevant register and MR as "fixed
after the third review, not re-reviewed", with their stage, paths and checks. The
cap adds no fourth round or approval wait solely because the budget ended.
In-scope amendments update the plan and test strategy, use remaining stage rounds when material,
and disclose changes after the cap to remaining stages. Do not reset budgets to
buy more rounds. Real blockers, scope limits, reviewer validity and tests-first
still apply. `dsf` keeps its two final rounds; full flow keeps its original cap.

A true finding is not yet work (owner decision, 2026-12-29, a trial). Fix a finding that names real
harm a user or operator can meet, or a test gap through which a real defect in the behaviour the slice
changes or could break would reach them. Record other true findings as `NOTED` and build nothing for them; `NOTED` never
replaces a required step, gate or proof. For a rare condition take the smallest safe answer. One-use
scripts and the task's own check tooling get no mutants. The trial is judged by defects found after
delivery.

An explicit owner mode for the current task wins, including for documents. A
specific owner-approved project regime or owner-ordered queued mode remains unless
the current task overrides it; keep its recorded artifacts and cap behavior
within its scope. Automatic prose-only `dsf` stays unless the owner expressly
included prose in that exception or chose a mode for the current task.
Agent-written "full flow" labels from standing binary `dsf`/full rules that
only mean "not dsf", generic full-flow boilerplate and older general full-over-`dsf`
preferences use this newer default for new slices. A specific owner
choice of the full review regime stays full.
Otherwise use `dsf` for prose-only tasks, small low-risk changes (at most 100 changed lines of
production code, configuration and scripts that ship, low risk in the change and in its delivery,
with no change to a public API, data, security, authentication or permissions; a scope that outgrows
this switches to `dmf`), eligible review fixes and simple work as described below. All other work,
including big tasks, uses `dmf`. Ask for "full flow" to use the original cap,
re-review and convergence rules. Record the selected mode and trigger in the
plan and MR. Slices already running when this rule takes effect keep their recorded mode
unless the owner changes it, including their mode's own eligibility checks.
When automatic prose-only `dsf` gains executable work, record its real state and
continue in a new software slice within the authorized task, `dmf` by default.
Keep the prose review history; it does not count as software-stage reviews.
The software slice gets the reviews its mode requires. This
is new executable scope, not a budget reset for the same scope.
Step 12's report and cleanup phase always uses `dsf`.

## The simpler flow: `dsf`

Use the selection order above. Without an explicit owner mode, `dsf` stays on for prose-only changes. The owner can also request it directly or through the queue.
The final report and cleanup phase also uses `dsf`, including after a `dmf` or full-flow task.
Runnable examples are not docs-only. The agent may choose `dsf` for simple work of a few commands.
Shipping code, tests, configuration, process or launcher scripts, step 6's approval list, outward-facing
or hard-to-reverse work are not simple. If in doubt, use the default `dmf`, unless the owner selected another mode. Record the trigger in the plan
and MR, or in the existing task report for completion work with no tracked content change.

**Review fixes.** A separate, authorized task solely to fix one accepted review finding in production code with a regression test uses `dsf` only within the reviewed design. This exception never applies when a prose task gains executable work. Cite the finding and the reviewed plan revision, reproduce the failure first and check scope and design against that plan in both final rounds. Keep in-scope corrections in the active slice under its existing mode and budget. See [flow selection](DELIVERY-FLOW.md) for exclusions and the switch to `dmf` if eligibility is unclear or lost.

Write one short plan, including step 2's design answers for software changes, temporary
resources, safe-removal checks and the retained
working-plan/report and evidence paths. There is no plan review or separate test-plan review.
There are exactly two final review rounds with the normal reviewer legs. Tests still come first
with the red recorded; for docs-only work step 8 is NOT TRIGGERED. Follow step 10 for
the required checks. After a fix, rerun checks whose evidence the fix invalidates. Fixes after the second round are listed as "fixed after the second review,
not re-reviewed". Re-review, its cap and the two clean rounds of product convergence do not apply.
Delivery and its proof stay. Dropped steps are "dsf: not run", never PASS.

## On the token budget

`TOKEN-BUDGET.md` is here because its rules are rules *about this flow*. Its governing line is
**cut what a brief repeats, never what a reviewer can see**. Reviewer access and complete evidence
stay intact. Normal budgets warn and escalate; they never terminate a valid leg. A separate fuse
for a broken loop records INVALID / INCOMPLETE, never PASS.

It carries a measured baseline from one real slice — and **section 0 is where to start**, because
it lists what the previous revision got wrong. Ignoring cache reads broke both the reported total
and the input:output ratio: cache reads were 93% of input on the measured Google leg. Later
corrections in sections 2 and 3 explain why printed CLI totals are not the full spend.

No saving may be claimed until section 3's attribution exists. Record numbers as measured,
`UNAVAILABLE`, or estimates with their method. A zero must never mean "we did not look". Report
token savings and cost savings separately; failed attempts still count. Quality is known-defect
recall, not the number of findings, and each optimisation must be reversible.

`token-economy-common.md` sets out the generic design: fresh sessions, compact handoffs, evidence
on disk, read-on-demand context, telemetry and quality checks. Its small-kernel target is not a
size cap on this flow's always-on instructions; `TOKEN-BUDGET.md` calls its own kernel an experiment.

## Scope

The delivery flow is a set of instructions. The repository also has an optional,
read-only telemetry pilot. This optional reader runs on Linux from this checkout with its declared Python 3.15.2 runtime and
measures saved Claude and Codex logs. The machine profile can name a separately
validated compatibility runtime for read-only measurement. See [the pilot guide](docs/DFLOW-PILOT.md)
for the command, its evidence limits, and the parts of dflow that are still deferred.
The reader reports usage; the active flow procedure governs how agents reuse
native tools and collect measurements. No execution engine runs the stages.
