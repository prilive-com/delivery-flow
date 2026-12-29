# THE DELIVERY FLOW: MANDATORY, NOT ADVISORY

Applies to every implementation, fix, refactor, pipeline change and deployment, in every project and language. You may not skip, reorder or compress a step. The state table is the only way a step is excused, except for the selected mode below. `dmf` (do medium flow) is the default; `dsf` and full flow remain available. FLOW SELECTION and the mode rules at the end decide which reviews apply.

This flow decides WHETHER a step is required and WHAT COUNTS AS DONE. The project decides HOW IT IS SPELLED: commands, paths, gates, integration branch, backlog. Read its instruction files first. On a command or a path, the project wins. If one would remove a step, this flow wins and that conflict is a stop. If the project does not answer such a question, find the answer once and write it there.

Split the work into slices: one scope each, independently testable and revertible. Never mix a refactor, a dependency upgrade and a behaviour change. One scope per document too. Finish one slice before starting the next, except for the [parallel planning pilot](docs/RESOURCE-STORAGE.md#parallel-planning-pilot). It is off by default. Only where the project opts in, one independent next slice may reach its first plan review during step 11. Keep every step in order within each slice.

**MR SIZE: RELATED TESTS HAVE THEIR OWN BUDGET. Owner decision, 2026-09-29, verbatim:** *"Ok, let`s increase in main flow for related tests mr up to 1200 lines"*, then *"Hm, let`s increase to 2000"*. Where a project's size rule counts tests, count an MR's changed lines (added plus deleted) in two budgets. Related tests - the test files and test data that exercise this MR's change - may take up to 2,000 lines; above that, split. In an MR with no production code, its tests are its change, so they are related tests. Everything else - production code, scripts, configuration, documents, and a test helper that no test in this MR uses - keeps the project's own size rule. The project's exceptions (generated code, mechanical renames and the like) apply to both budgets. Record both counts in the MR. The measurement behind it is small (one project's merge history, 2026-09-29: size predicted more review rounds, not more escapes), so the recorded counts are what will show whether 2,000 is right.

Every step ends in one recorded state. Record them as a table: step, state, artifact, one line of evidence, no gaps. The state is a lookup, not a judgement:

```
  the surface or gate does not exist here -> NOT TRIGGERED, with the evidence it does not apply
  it applies and the capability exists    -> run it; PASS only on its documented success criterion
  a tool, environment,
    credential or permission is missing   -> BLOCKED
  a REVIEWER leg is missing               -> not BLOCKED: report it, continue on the
                                             legs that remain, record the degradation
                                             (step 4). Zero legs IS blocked. THIS ROW
                                             WINS over the one above it whenever the
                                             thing missing is a reviewer leg - including
                                             when the proximate cause is that leg's own
                                             credential, quota, licence or tool, which
                                             is what it usually is.
  the technique is unavailable but its
    evidence goal has a substitute        -> use the substitute and record it
  the tool misses an affected part        -> run extra scoped checks, or BLOCKED
  the gate already fails at the baseline  -> reproduce on baseline AND on the final state, then
                                             classify; never silently call it PASS
```

BLOCKED NEVER ADVANCES: no later step, commit, deployment or next slice until it is resolved or I change the task. A step that leaves no artifact will be faked, so each names what must exist when it is done.

Redact credential VALUES and nothing else: keep the file, code path, field names and error shape. Never show a reviewer less. If a credential reaches an artifact, mark the step BLOCKED, stop publication, name the artifact without repeating the value, and tell me to rotate it.

Process artifacts are not product. Keep plans, briefs, reviewer output and registers where the project does not track them. What you track is the finished result: the frozen plan and the facts, never the history that produced them.

`TOOLING.md` beside this file lists the tool CAPABILITIES these steps assume - documentation lookup, browser proof, reviewer legs - and what each step loses without one. It names no machine; your step 1 records which of them exist here.

**1. DISCOVER THE PROJECT.** Record a profile, citing each entry's source: instruction files and their precedence; repository and module boundaries; the revision or a reproducible snapshot identity; manifests, lockfiles, pinned toolchains; every gate the project actually has; available reviewers; deployment and rollback capability AND your permissions for each; where plans, evidence, review history and future work live, and which are tracked. Never invent a gate or assume a capability.

Record the available resource-control and job-admission procedure, its actual host/VM/remote scope and shared budget, outside workloads and reserve. Record the ordinary disk-backed work path, any optional preferred work volume and its identity/fallback, and the durable evidence path in the existing profile. Verify capabilities; these flow additions require no particular OS, container product or extra disk.


**USE THE INSTALLED FLOW TOOLING. Owner update, 2026-10-29.** At discovery and
resume, read the current shared instructions from disk and record their source
path and revision or content hash. Read the machine profile's framework location,
installed capabilities and measurement entry point. A published repository, an
installed instruction copy and an active tool are separate facts: verify the
copy this agent actually loads. Keep the current frozen round intact; use the
flow's existing mode and amendment rules for any instruction change that applies.
The on-demand execution and measurement procedure is listed in `TOOLING.md`.

**OPTIONAL TOOLS, FIRST USE.** Use the ordinary discovery profile's verified
framework location to find `docs/OPTIONAL-TOOLS.md`. Interactive means the operator
can answer in the agent interface; shell TTY presence alone does not decide it.
At first interactive setup,
offer its procedure for choices with no explicit scoped yes/no. Existing scoped
operator instructions also count; installation alone does not. Without a verified
guide location, report optional setup unavailable and continue independent work.
In unattended runs, undecided choices are off for that run; write no permanent
optional choice or tool configuration. Do not interrupt an active slice to offer
new tools. Missing optional tools never make required proof PASS: use an existing
valid alternative or record the missing proof as BLOCKED.

**2. PLAN.** Before planning, read the experience library's `INDEX.md` beside this file; open only the entries whose cue matches this task, cite each line you use in the plan, and treat it as a hypothesis to re-check against the files, not as a fact (see STUDY YOUR OWN WORK, step 12). Research the best current approach, then write the plan where the profile says. It records: baseline identity, the problem, acceptance criteria, non-goals, the code you actually read, the search and nearest match for every new name, affected components, proposed behaviour, the test strategy and its red command, external-contract evidence, the applicable gates, and how you will deliver and recover. Every claim about current state cites a file, a command result or a source. No detailed spec for a one-line fix.

Name the temporary resources the task will create, how their ownership and safe removal will be checked, and where the final implementation report and retained evidence will live. Include what its commands and tools create by themselves, not only what the task asks for. Plan how the task will see what a run left behind: compare before and after the first run of each command that creates resources, not only at cleanup.

**RUN COMPLETE WORK WITHIN AVAILABLE RESOURCES.** Reuse a tested project runner and the machine's supported native, container, VM or CI controls. Installed tools alone do not prove readiness, compatibility or a shared limit. Before overlapping slices, check shared CPU, RAM, disk, active jobs and reviewer quota. Include work reviewers can launch. If unsure, keep slices sequential. Admit heavy work only when its full workload and concurrent/outside demand fit; queue for capacity or use an approved sufficient runner. Keep all required tests, model/effort, reviewer access/context/output, rounds and evidence. A normal-work resource OOM, added incomplete review or lost proof fails adoption; correct the policy and rerun affected work. Limits are emergency protection, not a way to make valid work smaller. Record actual workload/helper placement, limit and metric meanings, completion, storage and cleanup in existing evidence; unavailable protection is not called enforced. The on-demand resource/storage procedure in TOOLING.md supplies platform choices. No routine within-budget owner prompt is added.

Use disk-backed, task-owned scratch and supported native caches. Prefer an approved available work volume; otherwise use the ordinary verified disk path. If a configured volume becomes missing, wrong or full, queue or use only a freshly checked allowed fallback for new work; never silently write through a missing mountpoint, move frozen/running work or format/migrate storage. RAM scratch needs a bounded purpose, owner, budget and end condition. Keep required source/context/evidence durable and outside cache eviction. Respect native cache compatibility and required fresh checks; never globally clean a shared cache to complete a task.

**Low disk space.** If an action may run out of space, follow the [disk space procedure](docs/RESOURCE-STORAGE.md#when-disk-space-may-fall-short). Try safe cleanup across the affected storage. For this recovery only, you may remove other tasks’ disposable items and container volumes within your authority. Require at least 80% confidence each item is no longer needed, all step 12 safety checks and explicit agreement from every active owner of the item. Recheck capacity before launch.

**CHECK THE DESIGN WHERE IT CHANGES.** For software changes, including configuration and scripts, answer these questions in the existing plan, including the short `dsf` plan. Keep the answers brief and in proportion to the change. Cite the affected paths and the intended checks. For a question that does not apply, give the reason.

- Where does outside data enter, and where is it checked? Can the existing data types prevent an invalid state?
- Can the changed business logic be checked apart from storage, network calls and other side effects, with a small local change?
- What happens if the operation runs twice, is retried, or stops halfway through? Where repeat safety is needed, how is it proved?
- Do concurrent actors need the same mutable state? Keep independent state separate; where sharing is needed, name its ownership and how updates stay safe.

Use the answers to improve the planned change within its scope. Clear existing code can stay. These questions do not require a rewrite or new infrastructure; step 6 still decides scope.

**3. LOOK UP WHAT YOU ARE ABOUT TO ENCODE.** Before writing any external claim into code, a test, a plan, a review or a commit message, look it up: an external service's contract, a third-party API you depend on, any tool behaviour not settled by its help output or a run. "I already know this" is never an exemption. Rank sources by what each establishes.

A run establishes what THIS BUILD does. Run anything executable in the tree; record version, environment, command, result. It outranks documentation and every reviewer about the machine you are on, never about a remote service. For a pinned dependency, read the locked source your build compiles.

A specification establishes what is GUARANTEED. Where the two disagree, the run wins on behaviour, the specification on guarantees, and code depending on the difference stays INFERRED.

Documentation tooling DISCOVERS; it does not CONFIRM. Use it freely and early, for any language, to find what exists, what a thing is called, the shape of an API, the idiom. A claim resting only on it is INFERRED even when you asked for a version, because such tooling does not reliably scope its answer to the version you named. To reach VERIFIED, confirm the one fact you are encoding against a version-exact source.

If a lookup misses the exact thing, record NOT INDEXED and go upstream: a wrong answer with a citation is worse than an honest INFERRED. Mark every VERIFIED claim with source, version or date, and passage. Where documentation specifies no wording, ordering or guarantee, that silence IS the finding. Re-run this whenever later work introduces a new external claim.

**USE THE LATEST VERSION OF EVERYTHING. Owner decision, 2026-10-17, verbatim:** *"always use the latest versions if anything - programming languages, tools, libraries, frameworks, APIs, check which version of tge latest and how to use it in context7 or Internet before add to a project"*. The rule applies whenever a slice adds, upgrades or pins a programming language, a toolchain, a tool, a library, a framework, a container base image or an external API version. It does not move a pin the slice does not touch, and it covers what the slice names, not the whole dependency graph. **Take the newest stable release.** That is the highest tagged release that is not a pre-release, in any major version, as published on the day you look it up. Do not stay on an older LTS line when a newer stable release exists. A release that comes out after the lookup does not reopen the slice. An API without tags uses the newest version the vendor documents that day. A module with no tagged release at all uses the newest commit on its default branch, and the plan says so. **Look it up before you add it**: which version is the newest, and how that version is used, run and configured. Use the documentation tooling `TOOLING.md` lists to discover it, then confirm against a version-exact source (the official release page, the registry or module proxy, the vendor's changelog), exactly as this step says. The plan records the version, the source and the date. **The project declares the exact version.** Never a floating tag such as `latest`, and never an open range. **Only two things allow an older version.** First, a run shows a real defect in the newest. Then take the newest release without that defect. Second, the newest needs a newer language line or a new major API. That move is its own version slice, and it comes first. Until it lands, take the newest release that works on the current line. Write the version slice to the queue or the backlog with its trigger, and tell the owner. In both cases the plan names the newest, the one chosen, and the evidence. **Slices:** a new dependency comes in the same slice as the code that uses it. Moving an existing dependency to a new version is its own slice, never mixed with a behaviour change. Step 10's pin still decides which version the gates run on. This rule decides what the project declares. **Not covered:** AI model choice and reviewer effort. Step 4 and the machine's model and reviewer policies decide those. Do not pin a model where those policies say not to. An explicit owner decision that pins a version wins until the owner changes it. Record where he made it.

**4. REVIEW THE PLAN.** Freeze the artifact and record its identity. THE FREEZE BINDS YOU: check it yourself before launching, then hold every finding, yours and theirs, until the round closes. Give each reviewer the hash it should see and ask it to report a mismatch.

Use independent reviewers, ONE PER MODEL FAMILY: a second from a family already represented is one opinion counted twice. The profile names which families are PRIMARY and which SUBSTITUTE for a missing one, and how many legs a round runs; a substitute is used only to replace an absent primary, never to add an opinion beyond the number of primaries the profile calls for. Use the newest model each offers unless the owner has expressly authorized a conditional model fallback; apply that fallback only under its stated conditions. Where the tool has a reasoning-effort setting, use an effort you have decided and written down; resolve both at run time rather than pinning a name, then confirm from the tool's own output which model answered, and at which effort where it reports one. Give each full context, full access and your specific questions. NEVER narrow what a reviewer can see, even if a reviewer suggests it. Confirm each has what you think, with a control question only the project's rules can answer. They are not equally equipped, so record the asymmetry. Assume none is read-only until tested. Ask for the most native, minimal solution that fully does the job, and for a deep review of what you missed. Launch them against the same frozen brief before saving any output; within a round no reviewer sees another's.

DONE when each raw output is saved verbatim to its own file, headed with revision, date, baseline, each reviewer's model and verdict, and any degraded reviewer. A reviewer counts only if it exited cleanly, returned findings or an explicit no-findings verdict, and named the revision it reviewed; an exit code alone does not establish that. If one fails, restart it; if it fails again, try another interface in the same family, then the substitute the profile names. IF IT STILL WILL NOT RUN, TELL ME AT ONCE - naming the leg, its family and the reason - AND CONTINUE THE ROUND WITH THE LEGS THAT REMAIN. A leg that cannot run is a RECORDED DEGRADATION, not a BLOCKED step: it does not stop the slice, and it is never silent. Every artifact carrying that round's verdict states how many legs ran, which were missing, and why - a round run short is never described as a full one. THE FLOOR IS ONE: a round with no leg at all cannot happen and is a stop. A one-leg round states that it was one, and whether that leg SHARES A FAMILY WITH THE AGENT THAT WROTE THE CHANGE - which is the weakest review this flow can produce, because none of the comparison this step is built on happens at all. A LEG RECORDED UNAVAILABLE IS RE-PROBED AT THE START OF EVERY NEW SLICE, before the round is planned: availability is a STATE, not a verdict, and a leg written off from an error string stays written off long after it recovered. Probe on a free surface first - a catalogue or login call. Where no free surface can establish the seat, a MINIMAL probe that spends the least the tool allows is permitted; a review is never a probe. Two different things count as alive and the record names which: the interface is REACHABLE, and the family can RETURN A VALID REVIEW. Where a free probe establishes only the first, record the second as unknown rather than as alive. Record what the probe returned, not what the last failure said. An automatic or on-edit reviewer never substitutes for one: judge its findings, never count it, and a tool scoped to part of the tree says nothing about what it cannot see.

Reviewers are deliberately NOT in conversation. Convergence is agreement, not correctness, and a finding with one author is not weaker for being alone. When two contradict each other on a fact, ask the code: run the command, read the line, write down what it says.


**REUSE ARTIFACTS; WAIT IN THE TOOL.** Keep each brief, frozen input and full filing
at its retained absolute path. Reuse a verified unchanged artifact instead of
sending or regenerating it on each mechanics turn; check its identity again when
its use requires it. Launch independent legs for the same frozen round together
where supported. Wait on their native completion records with the tool's blocking
wait, within that interface's wait limits, instead of repeated short model polls.
Keep the required progress reports. A launcher exit or quiet output is not job
completion. Collect every leg's complete evidence and close the round before
acting on any finding. None of this reduces reviewer access or validity checks.

**DO MORE IN EACH ROUND. Owner decision, 2026-10-12.** Aim for about **30% more active work per round** than a single-pass review, not more seats or more rounds. Before the freeze, make a short risk map of the affected paths and claims. For code, include the changed branches, boundary values, alternate valid inputs, constructor/codec paths, and which tests or wrong-code checks cover them; for plans and documents, include the decisions and evidence most likely to be wrong. Check the map yourself and close obvious gaps before launching. Give it to every reviewer as a guide, with the full artifact and full access unchanged. Ask each leg for its normal whole-artifact review **and a second adversarial pass** on the map: try to break the most important unproved claims, run a concrete counterexample where practical, and report all distinct findings and any areas it could not check. Do not stop the review at its first finding, count time as proof, set a finding quota, or turn the map into a limit on what a leg may inspect. Record the added pass in the brief and verdict. The freeze and separate plan and test-plan reviews still apply unless the selected mode says otherwise. The five-round cap and convergence rule apply only in full flow; `dmf` has up to three rounds per stage and `dsf` has two final rounds, as set below.

**5. SYNTHESISE.** Take the strongest argument, not the majority, and verify contested claims yourself. DONE when a register records every finding as ACCEPT, REJECT, DEFER or NOTED with evidence. A REJECT needs a citation, command or source, and so does an ACCEPT that changes the design. Never require unanimity. A DEFER does not survive the slice: close it with evidence or write it to the backlog with its trigger. Mark a finding `ESCAPED from <round>` when its cause was already in an artifact an earlier round reviewed, or `ESCAPED from delivery` when it was found after delivery. Disagreements evidence cannot settle are MINE: if a dispute turns on a preference between two designs that both satisfy the constraints, stop and put both to me.

**BUILD ONLY WHAT IS WORTH BUILDING. Owner decision, 2026-12-29, a trial.** Asked how to stop reviews going too deep *"in elegant, efficient, simple way, in the same time keep developing process strong"*, the owner approved four rules: this one, the small-change rule and the round 3 rule in the mode sections below, and the one-use tooling rule in step 10. A true finding is not yet work. It is work when it names real harm that a user or operator can meet, or a gap in the tests through which a real defect in the behaviour this slice changes or could break would reach them: fix it, or DEFER it when it lies outside this slice's scope. Record any other true finding as `NOTED`, with one line of reason, and build nothing for it: no code, test, tool or backlog entry. A factual correction of a line or two to a record, a document or a test is simply made, and so is a finding that only removes unneeded code or text. `NOTED` never replaces a required step, gate or proof. For a real but rare condition take the smallest safe answer, such as stopping with a clear message, not new machinery; naming a limit is an answer only where the harm cannot happen behind it. An ACCEPT that adds code, tests or tooling states the harm it prevents. Ask each reviewer to name the harm with every finding. Full flow keeps its own rule for findings in process artifacts. **The measurement behind it,** five projects in December 2026: 90 to 97% of findings were accepted, fewer than one in ten of those sampled was a defect in ordinary use, and about three in four were about proof strength or the wording of documents and records. **The trial is judged by what escapes.** Record each stage's rounds and the `NOTED` count in the report. Mark a defect found after delivery that a `NOTED` finding or a round not run would have caught as `ESCAPED from delivery`, and name that finding or round.

RE-REVIEW — full flow only; use the mode rules below for `dmf` and `dsf`. A materially changed artifact is a new revision and goes back through review, including changes made because of a review. Scope it to the delta and its blast radius, same reviewers - meaning the seats the profile calls for, re-probed, not merely the subset that happened to run last time. Fix the cap on rounds before starting, the same for every artifact type: **five, unless I say otherwise.** Fewer needs my agreement and a reason recorded, because a cap is a budget for finding defects and I would rather spend it than ship past it. THE CAP ENDS THE ROUNDS; IT NEVER CONVERTS AN UNREVIEWED FIX INTO A REVIEWED ONE. If the cap falls due with a correction no reviewer has seen, the slice stops and comes to me with that correction named. If findings keep coming past the cap, stop and tell me: that is a signal about the artifact.

**PRODUCT CONVERGENCE ENDS THE ROUNDS — full flow only. Owner decision, 2026-09-20.** Count findings in the **TRACKED CHANGE SET** only. **Two consecutive rounds with zero findings there and the slice SHIPS**, even if reviewers are still finding things in your process artifacts.

Findings in gitignored process artifacts - checkers, freeze scripts, launchers, briefs, plans, gate records - are REAL, and you fix them. **They go to the backlog with a trigger. They never restart the cap, and they are never a reason to open another round.** Nobody ships them.

**This does NOT narrow what a reviewer can see, and it must never be used to.** Legs keep full access to everything, including your tooling, and they SHOULD read it: measured on one slice, three of the most valuable findings of the whole review came from legs reading exactly those files - a fabricated search recorded as evidence, a gate record describing a different revision than the one frozen, and a proof that passed a false document. What changes is only which findings restart the budget.

**THE MEASUREMENT THAT PRODUCED THIS RULE, so it can be checked rather than believed.** One slice, five rounds: the tracked change set went 98 -> 136 -> 150 -> 163 -> 164 insertions, so the last round moved ONE line of product, while the proof was rewritten seven times and one check inside it five times, each version defeated by a reviewer. All legs had said "ship the documents" two rounds earlier. **The findings had stopped landing in the product and started landing in the proof**, which `REVIEWING.md` already names as a signal about the artifact rather than about reviewer quality - this rule is what acts on that signal.

**The failure mode this prevents is LOOPING, not stopping,** and it is self-feeding: on that slice almost every finding in rounds 2 to 4 was in a correction the agent had just made. A higher cap buys more rounds of the same. If findings keep coming in the PRODUCT past the cap, that is the different signal the paragraph below is about, and it still stops.

**6. NO OVERENGINEERING**, from you or a reviewer. Solve exactly the task that exists. Write good extensions to the backlog with their trigger, or to the handoff if there is none. If measurement shows the change is not worth making at all, that is a stop, not your decision.

**RELEASE CANDIDATE FIRST. Owner decision, 2026-10-20, verbatim:** *"for the first developing process we accept only changes which make our app/service closer to the first release candidat which can be run, work and execute it`s main functions. All another changes we add to the future tasks which will permorm after a service/app will be run and work. You can order these tasks from the most important (security, stability, safety) to less important but we will execute them after we will have a working app"*.

**Until a project building an app or service RUNS and does its main functions, build only what brings it closer to that.** Ask of every change, yours or a reviewer's: **does the product need this to run and do its job?** If no, it is a backlog entry, not work - a correct, well-argued, measured change that does not move the product toward running is filed, not built, and that is the failure this rule was written for. **If I asked for it, do not file it yourself: name it and put it to me.** Order the backlog security, stability and safety first, and work it once the service runs.

**It governs SCOPE, never QUALITY.** It removes no step, no gate, no test and no review round from the work you do build, and "closer to running" never excuses skipping one. It ends when the service runs and does its main job.

**Reuse before you build, and ask before you widen.** Before writing anything new, inspect what already
exists here - commands, scripts, APIs, configuration - because the search rule below asks whether a NAME is
taken, not whether the CAPABILITY is already present. **Prefer a small script or an explicit operator step to
new infrastructure** when it meets the agreed need. **A missing capability is not authorization to build it:**
say what is missing and ask. **The approval list:** when a change would touch **another product, authentication, permissions, a database, a dependency or a public API** and that was not part of the task, stop and get my approval - step
9's in-scope plan amendment under the selected mode is yours to do alone, and these are not.

**AGENTS DECIDE AND CONTINUE. Owner correction, 2026-10-27, verbatim:** *"this rule: Owner approval before adding a required  check. broke our main goal - developing nonstop, flow shouldnt stop in the middle of develooing, meximum decisions should be made by agents automatically, based on our flow rules"*.

Within already authorized work, make routine engineering decisions yourself using this flow, the project's rules and evidence. Choose a supported option, record why, and continue in the same turn. This includes local design, implementation, test strategy and project-check choices within the approved scope. Follow the normal plan-amendment, test, review and delivery rules. Ask only when the applicable rules actually require new owner input, and honor authorization already given. Do not add approval steps for routine choices. An optional tool suggestion alone is not a blocker.

Every NEW name - symbol, field, file, table, dependency, package - is a claim that nothing here already carries this. Record the exact search you ran and the nearest thing it found, in the plan, where the reviewers see it before the code exists. Untidy is not unfit; incorrect is.

**7. TEST PLAN: its own document, its own review stage**, permanently separate from the plan. A design review asks whether the change is right; a test review asks whether the proof would catch it being wrong. Merging them lets whoever decided the first answer the second.

**8. TESTS FIRST, WITH THE RED RECORDED.** Write the tests and run them. DONE when you have the exact command, exit code, verbatim failing output, and one line saying why the failure is the missing behaviour and not a compile error or a bad fixture. A test that passes before the implementation exists is not a test of this change: find out why first. Anything touching timing, concurrency or shared state runs under the toolchain's race or hazard detector, repeated enough to trust; if there is none, say so and name what you ran instead. Never weaken, skip or delete a test to get green.

**9. IMPLEMENT** the minimum reviewed design. If it needs an unplanned file, symbol, dependency, config field or behaviour: stop, amend the plan and test strategy, redo the affected lookups, and follow the selected mode's re-review or amendment rules - except where step 6's approval list reserves it for me, which you cannot settle alone. DONE when the change matches the recorded scope, or every deviation has a disposition. Then make one pass whose only goal is finding code this slice added that should be deleted, inlined or replaced with reuse. Reviewers are the last to notice absence.

**10. GATES BEFORE EYES.** Choose the required checks for the final tree. Consider format, tests, concurrency, type and static analysis, lint, dependency vulnerability and provenance, dead code, and production builds. Each applicable check gets its own state. Never bundle different results together. Pin the toolchain to the version the project declares: a result from a newer one is not evidence about a project targeting an older one. Where a category has no runnable command, that absence is itself a finding: record the ad-hoc command and its output, and never report a category as covered by a target that does not exist. DONE when the revision, commands, versions, exit codes and output are recorded.

**Owner decision, 2026-12-11, verbatim:** *"run only tests which releted the task which was finished and run the full tests pack only when we issue a new release/tag"*.

**Ordinary slices.** Run the checks that cover the slice's direct and downstream effects. Include affected tests, packages and configurations, even if their files did not change. Check wider when shared code, dependencies, configuration or test tooling widens the impact, or the narrower scope cannot be justified. Keep mandatory project and CI checks, including any required check that only runs as a whole. Record what you ran and why other checks are out of scope. Record an existing check outside the proven scope as OUT OF SCOPE with its reason. Use NOT TRIGGERED when the surface or gate does not exist here. If you reuse a result, cite it and show that its inputs and relevant dependencies are unchanged. Required proof that cannot be obtained is BLOCKED. Choose and record scope under the ordinary engineering rules in step 6.

**Release or tag.** Run the full applicable test suite and required release gates, including the full mutation set where required, on the exact commit to be released or tagged. Include every configuration that ships. Run this before publishing a release or creating its tag. If a merge creates the release commit, verify the full results on that commit before its release job can publish or tag it. If the trigger cannot wait and you cannot verify the exact target in advance, record BLOCKED. A scoped result is not full release proof.


**LET EXISTING COMMANDS DO THE MECHANICS.** Reuse the project's gate commands and
native job/wait interfaces. Keep gates sequential unless the current rules already
authorize otherwise. Record job identity, the source revision, complete logs and
actual completion status. Use only configured category deadlines and cancellation
rules; low CPU or old output alone does not prove a hang. Do not add a timeout,
blind retry, supervisor service or new required gate merely to save model calls.
An index of result paths and failure locations helps navigation; read the full
source log whenever judgment needs it. The index never replaces evidence.

**OPTIONAL COMPLEXITY AND DUPLICATION TRIALS.** Reuse the project's existing checks first. `TOOLING.md` describes an optional trial on one project, with measured findings and resource use. You may choose a trial or adopt an evidence-backed project check within already authorized work, under step 6 and the normal test, review and delivery rules. Record the reason, evidence, command, scope and success criterion in the project profile. No separate owner approval is needed for this routine decision. Until adopted, a trial is advisory: its absence is not BLOCKED, and its results replace none of the required gates or reviews. There is no shared numeric threshold.

**A REPORT OF SUCCESS IS NOT EVIDENCE OF SUCCESS. RE-READ THE ARTIFACT.** Your own script saying it applied a fix, your own generator printing a gate record, your own harness reporting a pass - none of those is the thing itself. **Measured FIVE times in one slice:** a `printf` placeholder sat where an exit code should have been; a patch script wrote the file before two later edits ran and printed both as applied; a falsification test reported the attack still passing because the patcher had a missing argument and had patched nothing; another patcher wrote literal newlines and left the checker unparseable; and a gate record was generated before the change was staged, so it described the previous revision. Every one was caught the same way - by running the thing and reading the file - and not one was caught by the message the tool printed.

This applies to DOCUMENTS too: before an artifact reaches a reviewer, resolve every file and line citation and fail on a blank line or missing file, resolve every named symbol and path, and never assert a count beside one that can be computed.

**MUTATION CHECKS: SCOPED FOR SLICES, FULL FOR RELEASES OR TAGS.** Where mutation checking is required, run new or changed mutants and any whose target, killing tests or relevant inputs changed since the recorded valid result. Include unresolved mutants in the affected scope. Compare trees so changes from a rebase count. Without comparable evidence, start from the slice baseline and run the affected set. Widen it if the impact is uncertain. Record the scope, tested revision and evidence used for any retained result. Keep valid completed results on unchanged inputs after an interruption; unfinished work from a stopped run has no result. Resource and stop rules still apply. Add a mutant for each new or changed production condition; each new test row must kill at least one mutant. A mutant that does not apply or build is a check defect. A hang or crash with no named failing test counts as a kill only when it repeats and the same command, with the same time limit, passes without the mutant. Otherwise fix the check. Record the reason for removing any mutant.

**Mutation checks cover the product, not one-use tooling** (trial, step 5). A script written for one delivery or one check, and the task's own proof or check tooling, get no mutants, and their test rows need kill none. Their tests cover their one use, not every state they could meet: where such a script can meet a rare state, make it stop and ask instead of handling the state. Check them as this step already asks: run them where that is safe and read what they did. The review reads them with the change.

**11. REVIEW THE CHANGE**, same rules as step 4. Freeze the complete change set INCLUDING FILES NOT YET TRACKED and review against exactly that. Ask for unnecessary code and overloaded implementation. Look up any reviewer claim about an external contract, exactly like your own. Fix what is genuinely wrong and follow the selected mode's review budget: full-flow re-review and cap, or the `dmf` three-round cap / `dsf` two-round rules below. A fix that never went back through review is unreviewed. Then run any checks required by step 10 that lack valid evidence for the final tree. If you cannot finish a required test, that is BLOCKED: write the message for whoever picks it up and stop. It is not permission to commit or deploy.

**12. DELIVER, THEN PROVE IT.** Commit and push through a merge or pull request: focused commits on a branch, onto the integration branch, never pushed to it directly. Verify the tree contains only this slice and that every new file was in the review scope. A disabled or absent pipeline is not a green pipeline: the step-10 record is then the only evidence, so put commands, versions and exit codes in the request itself and never call it CI-green.

For an authorized release or tag, verify the target against the full step-10 evidence before and after the action. If the published target differs, treat it as failed delivery and follow the rollback rule below.

Then deploy and prove it works outside the test suite. Confirm first that what is running is what you think is running. Name which exit condition applies: a behaviour change is exercised on the environment against the behaviour you changed, with the evidence pasted; where the only real proof is an action with an external side effect, perform that action for real; a build or packaging change runs the new command in every configuration that ships; a user interface is exercised through the browser-driving tooling the profile names, front end and back end both; a docs-only change records "docs only, no runtime surface", which is the exit condition, not a skip. Define the rollback first and check it is SYMMETRIC. If verification fails, roll back or fix forward before the next slice, and a fix-forward re-enters at step 9. Without deployment authority, finish as READY_FOR_DEPLOYMENT with exact deploy, smoke-test and rollback instructions, and stop.

**Update the documentation this change makes stale, in the same slice.** A document that still describes
behaviour the change removed is a defect the change created, and leaving it is how the next agent is misled.


**MEASURE THE COMPLETED WORK.** At step 1 identify the supported usage sources and
the installed measurement tool. At completion, follow `TOKEN-BUDGET.md`'s native
usage procedure once for the completed scope and retain its full private output.
Use validated stable inputs and explicit attribution and date bounds. Record
missing, unsupported or moving inputs as `UNAVAILABLE`, with the source and reason;
never call them zero or complete coverage. A measurement gap does not block
independent engineering or authorize weakening a required gate. Existing reviewer,
quota and owner-authority conditions still apply. Measurement failure never
counts as a passed engineering check, and volume is not cost or quota savings.
Keep owner requirements, corrections and decisions linked to the retained plan
and handoff, including open items and existing authorization. Tooling adds no
new approval expiry, default or per-action chat stop to the owner's delegation.

**FINAL IMPLEMENTATION REPORT AND CLEANUP. Owner instruction, 2026-10-24.** Apply this at each completed slice and again when the whole task is finished, in full flow, `dmf` and `dsf`. Passing tests alone is not completion: first satisfy the required gates, reviews, delivery and verification above. At a blocked or READY_FOR_DEPLOYMENT stop, update the same working-plan report with the real state, kept resources, the next responsible actor/action and the condition for cleanup. Keep the material still needed to finish or investigate the work. The resuming agent updates that report and revisits cleanup when the missing proof succeeds. For cancelled or abandoned work, record that outcome and use the same retention and safe-cleanup rules without claiming successful delivery.

**Use `dsf` for the final report and cleanup phase, including after a task that used `dmf` or full flow.** Reuse the existing task plan and evidence. When this phase changes no tracked content, do not start a new slice, MR or cycle of project checks or reviews solely for completion facts and verified cleanup. Any tracked edit is outside this completion phase and follows the flow, review and delivery rules for that edit. The main task must still pass its own required tests, reviews, delivery and verification. All evidence-retention and safe-cleanup rules below still apply. This includes report readback, ownership/current-use checks and post-cleanup verification.

**Update the implementation plan with the final implementation report.** Define its durable retained working-plan/report path before review; use persistent project storage, not a temporary directory. Keep it available to the intended follow-up agents. Draft known implementation facts in the plan before final review; append observed delivery, verification and cleanup facts afterward as a dated revision. If the frozen plan is tracked, include those known facts and a stable pointer to the retained working copy outside the tracked tree before the final review freeze, and finalize the report there. The pointer and handoff give the access or restore steps needed by future agents. Any later tracked edit still follows the existing review/delivery rules; do not create a new implementation slice solely to record observed completion facts in the retained working copy. Keep the exact reviewed/frozen plan bytes and their recorded identity before updating the working plan; do not rewrite the original intent to make it fit the result. Keep earlier report revisions in retained evidence when later work changes the result. At whole-task completion use the task plan, or, if there is none, the final slice's retained working plan with a consolidated outcome and an index of all slice reports. The report must give a future agent enough context to correct or extend the task without its old conversation or disposable working folders. Scale detail to the actual change; for a category that does not apply, say none or NOT TRIGGERED and why. Include:

- the original goal, scope and acceptance criteria; what was actually delivered and how its behavior differs from the baseline;
- the baseline, final source and delivered revision identities, commits and merge/pull-request links, and the exact files, modules, interfaces, configuration and data changes involved;
- the final design and how the parts work together; the important decisions, reasons, alternatives rejected, and deviations from the reviewed plan, with their evidence;
- the exact check commands, tool/dependency versions and relevant environment, exit codes, results and retained evidence paths; distinguish local checks from CI, and record failed-baseline, NOT TRIGGERED or unavailable checks honestly;
- the full review-output and finding-register paths, each stage's actual review count and selected-mode limit, the reason for using or not needing `dmf` round 3, and any fixes marked "fixed after the second review, not re-reviewed" in `dsf` or in a `dmf` stage that closed at two rounds, or "fixed after the third review, not re-reviewed" in `dmf`, with the affected stage; retain historical fix markers with their original stage and round;
- the actual deployment state and verified environment/revision; the commands and paths needed to reproduce, run, validate, recover and roll back the result, including required inputs and configuration names but no credential values;
- known limits, remaining risks, deferred work and its trigger, the next concrete entry point for a follow-up, and where its necessary source, decisions and full evidence can be found;
- the cleanup outcome: exact resource paths or IDs, cleanup commands and results, measured space recovered where available, and anything kept or deferred with its reason and the condition for revisiting it.

Use concrete references and facts, not a claim that everything passed. Read back the saved report and check its references against the final work. The handoff names this report path; a short handoff must not replace the report.

**Retention after a task.** Before archiving, separate required evidence from disposable work, even inside review folders. Keep temporary work only for a named need or when safe removal is uncertain. In the existing report, record its size where available, who will recheck it and when. Carry the action into the handoff. Keep the report link and trigger in the existing queue or backlog under project rules, or in each project handoff read at the next start, until cleanup is verified or the report explains why permanent retention is required. Failed cleanup stays open. At last use or when a hold ends, check the current contents, repeat the evidence and safety checks below, remove only eligible temporary work and update the report. See the [storage guide](docs/RESOURCE-STORAGE.md#run-record-and-finish).

**Remove the task's temporary objects after preserving the return-to-task context.** First save and verify the report, the required original/frozen inputs, full review outputs, validation evidence and deployment/rollback records in the project's retained-evidence location. When a compact archive replaces disposable working copies, retain the full required bytes, record its path, checksum and restore command, and verify that it can be restored before deleting those copies. A summary or a hash alone does not replace evidence the flow requires.

At completion, interruption or a deployment wait, safely release idle RAM scratch and RAM-backed caches after the ownership/current-use checks below; required context and evidence stay on durable disk. Then remove every no-longer-needed temporary object created for this task: isolated caches, build/test outputs and binaries, copied review/build trees, temporary files, unpacked downloads/images, and task-only test containers, volumes, networks or other temporary resources. Use exact targets and native scoped cleanup commands where available. Before each removal, verify the object's task ownership and purpose and check for current use by processes, containers, mounts, other agent sessions and remaining slices. An old timestamp, a name containing "cache", or a tool calling an object "unused" is not enough.

**The task answers for everything its commands leave behind.** That includes what a tool creates by itself and the task never named. See what the first run of a command that creates resources left, as step 2 plans, and again after a failed or interrupted run, after a cleanup fix and at cleanup. Count only what you can tie to the task's own commands; other tasks may create objects at the same time. If a new object may be yours but you cannot tie it, keep and record it, and change the command so that you can tie the next one. A leftover that comes back with each run is a defect of the task: make the command remove its own disposable leftovers, also when it fails. When storage runs low, or the task's disposable objects keep growing, remove them at once, also in the middle of a slice. When another agent or the operator reports leftovers of your task, check them, remove the eligible ones yourself and report the result. Accept an offer to remove them only for exact items and only when you cannot act in time, and say why. This paragraph covers only this task's disposable temporary objects: all checks of this step still apply, and it gives no wider permission. See the [storage guide](docs/RESOURCE-STORAGE.md#run-record-and-finish).

Keep the delivered product and its source, uncommitted work, live application/user data, saved sessions, required evidence, and resources needed to run, deploy or roll back. Do not clear a shared/global cache, another task's files or a whole temporary root to satisfy this task's cleanup. If ownership or safety cannot be proved, keep the object and record why. Report removal errors and incomplete cleanup; never mark a failed removal as cleaned. After cleanup, verify the retained report/evidence and delivered result still exist and work, and record the actual cleanup outcome in the report before the handoff.

CLEAR CONTEXT AFTER EACH SLICE. First write a handoff naming the finished slice, the baseline identity, the PATHS of the review outputs, the validation results, the deployment state, EVERY SLICE STILL OUTSTANDING IN ORDER, and the exact next step. The boundary is a pause, not a stop.

**STUDY YOUR OWN WORK. Owner decision, 2026-10-19, verbatim:** *"The best size it`s exactly for that this harness - agents stady and make itself better and improve a behaive - this is that we should implement"*, and on who checks a lesson: *"A main session who run it"*. The method is taken from harness2 (google-research, arXiv 2610.14224): a record per task and a library read before the next one. **No size cap on the always-on instructions**: the owner rejected it in the same decision. `TOKEN-BUDGET.md` is unchanged by this.

- **When.** In the handoff, if the owner corrected the agent, a finding was marked ESCAPED, or the project's `postmortem-fix` skill ran, write one record to `experience/candidates/<slice>.md` in the format at the top of `experience/INDEX.md`. Otherwise the handoff says `NO_ENTRY` and names the three checks that were empty. A missing record is a gap in the handoff, not a BLOCKED step.
- **Evidence.** Each row names its oracle: a command and exit code, a register id, or the owner's words quoted. The author's own prose is never evidence. `confounded` is the default when one slice or several changes stand behind a difference, and `NO_ENTRY` is a normal answer. A lesson whose rows are all `confounded` or `oracle: none` is not accepted.
- **Acceptance.** A candidate is never read as a lesson until it is accepted. The main session that ran the slice accepts or drops it: it re-checks every row against its oracle (re-runs the command, re-reads the register line or the owner's quote) and accepts only a lesson the evidence supports as written. A lesson that IS the owner's own quoted words needs no other support; a lesson the agent drew from his words is re-checked like any other. Accepting means: the next `E-NNNN` id, the file in `entries/`, its INDEX row, and one commit in the instruction repository at the handoff naming the slice. A dropped candidate stays, marked `status: dropped`, so it is not written again as new.
- **Lessons never outrank written rules.** Where a lesson conflicts with this flow, a project instruction file or an owner decision, the written rule holds and the lesson goes to the owner. `removes-or-relaxes-a-check` is `yes` by rule, not by the author's choice, whenever the lesson would skip, shorten or weaken a step, a gate, a review or anything in the never-self-edited list below.
- **From lesson to behaviour.** At step 2 a lesson informs the plan as a hypothesis. A lesson changes the harness (the flow, instruction files, hooks, scripts, skills) only through a later slice that edits one named component, preferring in this order a hook or test, a script, a skill or on-demand file, and always-on prose only if it holds for every task, in one commit that names the lesson. Until the known-defect corpus (`TOKEN-BUDGET.md` §13) has an item to probe it, an always-on prose edit from a lesson is a forward trial and its verdict stays `confounded` until its measure moves. Rollback is reverting that commit and setting the entry `status: retired`.
- **Never self-edited.** The owner's verbatim decisions, the stop list, the reviewer rules and validity gates, BLOCKED, the dsf trigger list, the auto-decide exclusions, Tier-1 gates, hooks and killswitches, and this paragraph. An agent may only propose a change to them. Auto-decide never adopts a harness change. A lesson marked `removes-or-relaxes-a-check: yes` goes to the owner.
- **Curation, never a cap.** Two entries with the same cue are merged by the review that sees them. A lesson that `hurt` is retired and stays visible. A superseded verdict leaves the always-on file and git keeps it; the measurements behind it may stay, marked SUPERSEDED, or move to an on-demand file. The owner's own text leaves only with his yes.

**FINISHING A SLICE IS NOT A REASON TO STOP. Owner instruction, 2026-09-20.** A merged MR, a green gate record, a closed review round, a written handoff and a cleared context are all the MIDDLE of the work. When a slice ends and nothing is blocked, the next action is to START THE NEXT SLICE IN THE SAME TURN - look it up, do not decide it: the profile names where the queue lives, and its top entry carries the literal command. Report what landed and take that next step in one message. **A message that ends with a finished slice and no tool call has stopped, and stopping there is the defect this paragraph exists to prevent.** It has happened repeatedly, and every time it looked like diligence rather than like quitting.

**Keep work moving through interruptions.** Give brief replies and updates.
Handle small side actions within the current slice’s approved scope. Then take
the next authorized step in the same turn if the existing stop rules allow it.
Follow the operator’s direction on scope and priority.

DON'T STOP UNTIL THE IMPLEMENTATION IS FINISHED. **THERE IS EXACTLY ONE REASON TO STOP: A REAL BLOCKER, AND THE LIST IN THIS PARAGRAPH IS THAT LIST.** Nothing outside it is a stop, however natural a pause it feels like. Going back a step to amend and re-review is not stopping. Finishing a slice is not stopping. Neither is a merged MR, a closed review round, a green pipeline, a handoff, a cleared context, or running out of things that felt urgent. A stop is when you need me: a credential only I hold; a decision only I can make, including whether a slice I asked for should not be built; a permission you were denied; a review gate that needs my reply; an escalation asking for my choice, which you forward verbatim; a round with NO reviewer leg left at all - a single missing leg is reported and continued past, never stopped on; the full-flow cap falling due on an unreviewed correction; a required test you cannot finish; no deployment authority; a credential exposed in an artifact; or a disagreement evidence cannot settle. Any step recorded BLOCKED is one of these. Say what is blocked, the last reviewed identity, and the exact action you need from me.

**Notify the operator.** The main agent reports in the session when the
operator needs to answer or act, or the whole job ends. Reviewers and
subagents report to the agent that launched them. If the operator has
authorized a connected destination for these updates (such as a Telegram
chat), send one short notice per new request and one when the whole job ends.
Give a brief task label, actual status and any action needed. Keep sensitive
details out of channel messages. Count the session update if it already
reaches that destination. Carry sent notices for open requests in the handoff.
If the channel is absent or a send fails, the session update is enough.
Existing stop and approval rules apply.

**AUTO-DECIDE AFTER ONE HOUR. Owner instruction, 2026-09-14, verbatim:** *"if i am not reat on your
questions like this one hour or more - chhose automatically option that you reccomend"*.

**When you have put a CLOSED SET OF OPTIONS to me with a named recommendation, and one hour has passed
with no message from me, take your own recommendation and continue.** Record it as an AUTO-DECISION
with the hour it fell due, so I can see what was chosen for me and reverse it.

**This narrows the stop list above. It does not delete it. It DOES NOT APPLY to:**

- anything OUTWARD-FACING or hard to reverse — deploying, pushing to the integration branch, deleting,
  rotating, publishing, or any action with an external side effect;
- a credential exposed in an artifact, or a credential or permission only I can supply;
- whether a slice should be built AT ALL, or any change to what we are building;
- an option you would refuse to carry out — **if you would not do one of the options, you may not
  auto-pick another; say so and keep waiting**;
- any question where you did NOT name a recommendation. **Do not invent one after the hour to unlock
  yourself.**

**The hour runs from your message, not from a heartbeat.** A heartbeat is still not consent — it marks
the time passing, and this rule is what converts elapsed time into permission, for this narrow class
only.

**THE EVIDENCE THAT THIS WILL SOMETIMES BE WRONG, recorded at the moment it was written.** The message
that asked for this rule also answered the pending question — **with a different option than the one
recommended.** Had the rule been in force an hour earlier it would have chosen C, and the owner chose
B. **So an auto-decision is a real transfer of judgement, not a formality. Mark them clearly and keep
them cheap to reverse.**

**FLOW SELECTION — `dmf` IS THE DEFAULT. Owner instruction, 2026-10-28, verbatim:** *"ok, we need one more regime - "do medium flow" it`s between full and dsf flow, like full but only with two reviewes on each stage (plan, tests, changes) and make this flow default"*. The current `dmf` review budget is set below.

Choose the mode once at the start of each new slice and record it and its trigger in the plan and MR:

1. A mode explicitly requested by the owner for the current task wins: `dmf` / "do medium flow", `dsf` / "do the simpler flow", or "full flow". This includes an explicit choice for a prose-only task. A specific owner-approved project regime or owner-ordered queued mode applies when the current task does not override it. Keep that project regime's own recorded stage artifacts and cap behavior within its authorized scope; do not silently rename it `dmf`. A project or queue regime alone does not override automatic prose-only `dsf` unless the owner expressly included prose or selected a mode for the current task.
2. Otherwise use `dsf` for prose-only work, small changes and eligible review fixes below. The agent may also choose it for simple work. Step 12's report and cleanup phase always uses `dsf` without changing the main task's mode.
3. All other work uses **`dmf`**. Choose the full flow only when the owner requests it; size alone does not select it.

**Small changes** (trial, step 5). Use `dsf` for a small, low-risk software change: at most 100 changed lines of production code, configuration and scripts that ship (added plus deleted; tests, prose, one-use and check scripts, lockfiles and other generated files are not counted), with no change to a public API, to data (what is stored or sent, or its format), or to security, authentication or permissions. Use it only when the change and its delivery are both low risk; if unsure, use the default. A dependency or toolchain version move that meets these limits is a small change. Record the count, this trigger, and how the change will be delivered and rolled back in the short plan and the MR. Never split a scope to get under the limit. If its scope grows past the limit or it meets an exclusion, record why and switch to `dmf` for the rest of the slice, as the review-fix rule below does; a fix of a review finding inside the scope does not switch it. This rule chooses the mode of a new software slice, also one that begins when prose gains executable work; a correction inside an active slice stays there under its mode. The simple-work option further down keeps its own limits.

**Review fixes.** Keep in-scope corrections in the active slice under its mode and remaining rounds. Never split, defer or deliver early to get `dsf`. Use `dsf` only for a separate, authorized task solely to fix one accepted review finding in production code with a regression test. This exception never applies when a prose task gains executable work. Cite the finding and the reviewed plan revision in the short plan. A `dsf` short plan cannot serve as the reviewed plan. Restore the reviewed behavior without changing scope, requirements, acceptance criteria or design. Exclude production changes that step 9 would call unplanned against the cited reviewed plan. Also exclude dependency changes, configuration, scripts, anything on step 6's approval list and anything outward-facing or hard to reverse. Reproduce the finding with a failing test first. Check scope and design against the cited plan in both final rounds. If eligibility is unclear or lost, record why and switch to `dmf` for the rest of the slice. Complete its plan and test-plan reviews before further implementation or delivery. Keep the history. Prior `dsf` rounds do not count toward `dmf`.

This replaces the older automatic full-flow fallbacks in the `dsf` history below. An agent-written queue label from a standing binary `dsf`/full classification of "full flow" that only classified an item as not eligible for `dsf` now means the default `dmf` for a new slice. Generic "use full flow" boilerplate and earlier general preferences for full rather than `dsf` do not override this newer `dmf` default. They are not a specific owner exception. Keep full flow when the owner specifically chose its review regime, rather than that old automatic classification. A slice already running when this instruction takes effect keeps its recorded mode unless the owner directs a change, including that mode's eligibility and escalation checks. Recheck eligibility when an automatic `dsf` slice changes. Use the software-scope transition below if prose gains executable work. Retain completed review evidence and record any mode change, never rewrite its history. These are flow choices, not new scope or deployment permissions. For a project conflict not settled by an owner decision, use this file's opening precedence rule: project commands/paths win, while a removed required step is a stop.

**`dmf` — DO MEDIUM FLOW.** Keep all twelve full-flow steps, including the full implementation plan, its review, a separate test-plan document and its review, tests first with the red recorded, implementation, all applicable gates, final change review, delivery proof, report and safe cleanup. A surface that does not exist is still NOT TRIGGERED with evidence.

**Review-budget update. Owner instruction, 2026-10-28, verbatim:** *"Can we increase each stage review up to three?"* This replaces `dmf`'s original exactly-two budget, not `dsf`'s two final rounds. It applies before the next review launch or stage advance in an undelivered `dmf` slice. Keep completed rounds and valid reviews, without repeating or resetting them. If a stage already closed at two rounds but its current artifact has an unreviewed material change, even one recorded before this update, use its still-unused round 3 before advancing with that change or delivering it. Keep the original after-second-round marker as history and append the new review result. Do not reopen an already delivered task solely for this budget update. Specific owner-approved project regimes keep their own recorded scope.

**Two required rounds, up to THREE at each review stage, independently:**

| stage | artifact | rounds |
|---|---|---|
| plan, steps 4–5 | implementation plan | 2–3 |
| tests, step 7 | separate test plan | 2–3 |
| changes, step 11 | complete final change set | 2–3 |

All three stages are required in `dmf`, including an explicitly selected `dmf` on prose: its separate test plan describes the applicable document checks and records absent runtime tests as NOT TRIGGERED. A round means the normal independent reviewer legs in step 4 and the machine profile, not one reviewer. Reviewer families, quota fallbacks, probes, full access, freeze identities, validity checks, findings registers, degraded-round reporting and the zero-leg stop all stay. Two rounds happen even when round 1 is clean. Freeze each round; resolve round 1's findings, then give round 2 the corrected artifact, delta, blast radius and one-line disposition ledger. When round 1 changed nothing, round 2 is a fresh whole-artifact review with the first round's ledger; an empty delta is not an empty review. Each stage asks its own question: is the plan right, would the test plan catch it being wrong, and are the final change and its proof right?

**Use round 3 only when the product changed after round 2** (trial, step 5). First resolve round 2's findings. A change is material when it changes what will ship or how it behaves: the scope, the design, production code, configuration, or a command, example or script that an operator runs as it is; in the plan and test-plan stages, the planned scope, design or behaviour. What the change is decides, not where the finding was. A material change after round 2, from reviewer fixes, a gate result or the author's own correction, requires the stage's third round on the corrected artifact, delta, blast radius and disposition ledger, under the same freeze and reviewer rules. Changes only to tests and test-plan rows, proof claims, check tooling, process records, comments and the wording of documents are not material. Make them, list them in the plan, register and MR as "fixed after the second review, not re-reviewed" with the stage and any file they add, and open no round for them. Recording dispositions, round counts, evidence paths and observed implementation or delivery facts without changing those reviewed decisions is bookkeeping, not a material change. Keep such records under the existing retained-working-plan/report rules; this is not an exemption from delivery rules for tracked edits. If no material change is needed, the stage finishes after two rounds. A refusal or missing leg alone does not open round 3: use the existing retry and degradation rules, including the zero-leg stop. A later material in-scope amendment to a stage that closed after two rounds uses its still-unused third round before advancing with that amendment or delivering it. Record each stage's actual count (2 or 3), cap (3) and reason why round 3 ran or was not needed in the plan, finding register and MR. Each stage has its own budget: six to nine rounds across all three stages, not three reviewers or nine mandatory rounds.

**The three-round cap replaces full-flow re-review and convergence, not the evidence or fixes.** No fourth round at a stage, no two-clean-round requirement and no five-round cap in `dmf`. Resolve every finding under step 5. Corrections after round 3 are recorded in the plan, relevant register and MR as "fixed after the third review, not re-reviewed", with the stage, changed paths and checks. Finish the checks required at that stage before advancing; later stages keep their own test and gate order. The budget ending with such a correction is not itself a stop or a request for approval. Real BLOCKED conditions and owner-only scope decisions remain stops.

For an in-scope change under step 9, amend the implementation plan and test strategy, redo affected lookups, and for a material amendment use any remaining rounds of the affected stage, including its third round when only two have run. If all three rounds have already run, disclose the later delta as unreviewed at that stage and include it in every remaining applicable stage's context. Final change reviewers read the current plan, test plan and complete change set, including these deltas. Never reset a stage's spent budget, open a fourth round, or split the same scope solely to buy more reviews. Tests still go red before implementation, including a correction after round 3; a real new scope follows the existing slice and approval rules.

**Full flow remains available.** When selected, use all twelve steps and the existing RE-REVIEW, five-round cap, cap escalation and PRODUCT CONVERGENCE rules unchanged. `dmf` changes only the review budget and how its later corrections are recorded; `dsf` additionally drops the plan and separate test-plan reviews as described below.

**`dsf` — DO THE SIMPLER FLOW. Owner instruction, 2026-09-23, verbatim:** *"Can we add an alias in our
main developing flow - dsf - do the simpler flow - it`s mean that if I write it in task flow should be
simpler - only one final review and only final tests"*. **Corrected by the owner on 2026-09-24, verbatim:**
*"Can you correct dsf flow - tests before code should be stay but review should be only one in final;"*. So
tests still come FIRST, with the red recorded. What `dsf` shrinks is the reviews - to one, at the end - and the
plan and the test plan, which become one short plan.

**When it is on.** Apply FLOW SELECTION above first, including its review-fix rule. Step 12's final report and cleanup phase always uses `dsf`, even after a `dmf` or full-flow task (owner instruction, 2026-10-24); the main task keeps its own flow. When I write `dsf` in a task. When a project's queue or backlog marks an item for "a
simpler flow" on my order. **And ALWAYS for a docs-only change.** Owner, 2026-09-23, verbatim: *"can you
add that for documentations, instructions we always should use dsf"*. A change is docs-only when it changes
only prose: documentation, READMEs, instruction and rule files, plans, registers, queues, and comments. It is
NOT docs-only if it changes code, tests, configuration (permission settings, CI and build files included),
or an example that a test or an operator runs as it is, such as a config block or a command. If a docs-only
slice turns out to need such a change, record the prose slice's real state and continue the executable work in a separate software slice, within the same authorized task. Select its mode under FLOW SELECTION (`dmf` by default, `dsf` for a small change); finish any plan and test-plan reviews its mode requires, and the red test, before implementation, then its change reviews. Preserve the prose reviews as history; they do not count against the new software slice's review stages. This is a new executable scope, not permission to reset reviews for an unchanged scope. Existing step 6 approval boundaries still apply. An explicit owner-selected `dsf` for executable work remains valid. **You may also choose it yourself for simple work.** Owner decision, 2026-10-20, verbatim: *"Use full flow
for a big tasks and slices, for a simple work with a few commands or documentation creation use dsf"*, and
when asked whether to reverse the earlier rule that you never choose it: *"a. Yes, let`s you choose"*.
The 2026-10-28 default above supersedes only this older decision's automatic choice of full flow; its limits on agent-selected `dsf` remain. **Simple means a few commands.** The simple-work option excludes code that
ships, a test, configuration, a process or launcher script, anything on step 6's approval list, or anything
**outward-facing or hard to reverse** - the same class the auto-decide exclusions name. When in doubt it is
not simple. Only the triggers in FLOW SELECTION and this list turn `dsf` on. Record which of these turned it on, in the plan and in the
MR. For step 12's completion phase with no tracked content changes, record the trigger in the existing task report instead of a new MR.

**What `dsf` drops - and nothing else:**

- the plan review rounds (steps 4-5 for the plan). Write a short plan instead (step 2): the problem, the
  change, the files, step 2's design answers for software changes, step 6's search and nearest match
  for every new name, the experience lines used (step 2),
  the test strategy with its red command, the task's temporary resources and safe-removal checks, and the
  retained working-plan/report and evidence paths. The final review reads it;
- the separate test plan and its review stage (step 7);
- every review before the final TWO, and every review after them: the RE-REVIEW rule, its cap, the two clean
  rounds of PRODUCT CONVERGENCE, and step 9's "re-review" of an unplanned change (add it to the short plan
  instead). So a fix made after the SECOND review round is not the full-flow stop for an unreviewed correction at the cap;

- a project's own rule that requires one of these steps, such as a separate test-plan review.

**What `dsf` keeps: everything else, unchanged.** In particular:

- **tests first, with the red recorded: step 8, in full and unchanged.** That holds for every piece of code,
  including a fix made after the review and an unplanned change: its failing test comes first. For a docs-only
  change there is no code, so step 8 is recorded as NOT TRIGGERED, not as "dsf: not run";
- **the final tests:** Run the checks required by step 10 on the final change set before review.
  After a fix, rerun checks whose evidence the fix invalidates. The release or tag rule still applies;
- **TWO final review rounds** (step 11) on the final change set, frozen, with the reviewer legs step 4
  calls for. **Owner decision, 2026-10-23, verbatim:** *"Let`s correct dsf regime in our main flow for 2
  review rounds instead of one"*. It replaces the single round `dsf` carried until that date.

  Ask each round both questions: is the change right, and would its tests catch it being wrong? Every
  finding still gets ACCEPT, REJECT, DEFER or NOTED with evidence, as step 5 says. Fix what is really wrong.

  **The second round is what the first one cannot be: a review of the FIXES.** Round 1's corrections go
  into the change set and round 2 reviews them like any other code. That closes the gap a single round
  leaves, where every fix ships unread. **Round 2 is frozen on the corrected change set**, and it is a
  delta round: give it the delta, its blast radius, and a one-line disposition ledger of round 1. If round 1
  changed nothing, use a fresh whole-artifact review with that ledger instead of an empty delta review.

  **Only round 2's own fixes are unreviewed**, and the MR lists each one as "fixed after the second
  review, not re-reviewed", together with any file such a fix adds. **Two clean rounds are not required**
  - that is PRODUCT CONVERGENCE, which `dsf` still drops. Two rounds happen, then the slice delivers;

- delivery (step 12) and its proof.

**`dsf` is less process, not less honesty.** A dropped step is recorded as "dsf: not run", never as PASS.
