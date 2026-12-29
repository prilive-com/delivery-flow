# Resource use and optional work storage

This guide supplies a small capability procedure for Delivery Flow. The common flow sets quality, evidence and cleanup rules. A machine/project profile names the available commands and storage. This procedure adds no required OS, container product, extra disk, configuration parser or background service. The project's own platform requirements still apply.

## Discover once; recheck what can change

Record these facts in the existing step1 profile:

- The tested project runner and its actual execution domain: local host, VM/container or remote host; native and helper/daemon jobs it covers; combined and per-job controls and metric meanings. An executable on PATH proves neither readiness nor suitability.
- The shared capacity/admission procedure, job envelope, outside workloads and host reserve. Reuse existing coordination; a lock covers only processes that take it. Do not assume Linux flock coordinates native Windows work. Use one verified admission domain or separate pools whose totals and outside work fit the host. Start with one heavy job at a time where that coordination covers the work. A free-memory check is not a reservation.
- The optional preferred work root, expected volume identity and allowed ordinary disk fallback; actual filesystem/capacity/private access. Unconfigured extra storage uses the normal disk-backed path. Do not assume a drive letter or directory proves the expected device is mounted.
- The durable evidence root, disk reserve, task ownership/end condition and existing native cache policy. These are entries in the current profile, not a second state database.

## Select a compatible existing runner

| Environment | Suitable existing capability when present | Required distinction |
|---|---|---|
| Linux | Native group controls such as cgroup v2/systemd, tested container/VM/CI | Per-job versus shared cap; daemon-created work must be enrolled or separately budgeted. |
| Native Windows | A tested runner using Job Objects, or compatible bounded container/CI | Job commitment differs from Linux memory accounting. A PowerShell job is not proof of a Job Object limit. |
| Windows with WSL2 | The existing Linux workflow plus verified guest controls and host VM budget | WSL VM settings do not limit every job or native Windows tool. Count actual shared/separate VMs and host work once. |
| macOS/other | Tested native capability, otherwise compatible existing bounded VM/container/CI | Do not invent a tree-memory guarantee for launchd, nice or per-process limits. |

Reuse the current project recipe first. Choose Docker when available, ready and compatible with every required project surface; it is optional. Verify daemon location, image OS/architecture, mounts, auth/network and full commands. A Windows-native gate cannot be replaced with a different Linux test to fit Docker. The Docker client, Compose/SDK helpers, builder and remote daemon may have different limits/storage domains.

Label protection verified, documented-but-untested or unavailable. The baseline admission/storage discipline remains usable without a hard-cap provider; known risky work needs a safe configured route. Missing a particular product alone is not a new blocker. Preserve the flow's existing real-blocker and authority rules. Do not install a new framework or change machine permissions merely to follow this guide.

## Optional work volume

Prefer an approved available work root after validating its volume identity, filesystem semantics, private access and free capacity. Keep paths outside tracked source/frozen inputs unless the project's recipe explicitly needs otherwise. A simple layout is enough:

```
<work_root>/tasks/<project>/<unique-task-attempt>/
<work_root>/caches/<tool>/<environment>/   # only supported native cache reuse
<evidence_root>/<project>/<task>/        # durable, outside disposable eviction
```

Selecting a root alone does not redirect tools. Use their supported cache/temp settings for this job and explicit compatible container mounts. Preserve the project's source, HOME/auth and SDK paths; do not change global settings as a side effect. Keep native Windows, WSL/Linux and other build environments distinct; respect the tool's cache keys and limitations. A cache hit cannot replace a gate that requires a fresh run. Reuse private working data during a task; shared caches need their own documented policy and must not be globally cleared by task cleanup.

No extra disk: use the normal disk-backed work path. A configured preferred volume missing/full/wrong: wait or select only an allowed freshly checked fallback for a new job, record it, and prevent accidental writes through a missing mountpoint onto the system drive. Do not guess a device by size, auto-format it, move a running/frozen task or migrate Docker/VM/distro storage as a side effect. Provision once under existing authority; ordinary jobs do not ask again.

Use actual available bytes, filesystem allocation limits (such as available inodes/file records), admitted remaining growth and a configured reserve for each affected filesystem, including evidence storage. Do not promise a hard quota from monitoring alone. In a VM/VHD, check physical host backing space as well as guest free space. A remote Docker bind source belongs to its daemon host; validate mapping. Prefer the executing environment's compatible filesystem, not one universal path or format.

## When disk space may fall short

If expected peak growth may exceed the capacity above, try to recover the gap before starting. Check the actual storage behind each path, VM or container service. Leave unrelated disks alone.

1. **Look across the affected storage.** Start with your own disposable work. If needed, look in all authorized locations, including other projects, temporary directories, caches, build outputs, Docker images, containers and volumes. Prefer low-risk items. Follow shared cache and host policies.
2. **Check each candidate.** Require at least 80% confidence it is no longer needed. Record the evidence for that judgment, such as a completed task record identifying a disposable test build. Age, size, a missing process or an “unused” label alone cannot establish this. Confidence cannot replace permission, verified ownership or step 12 protections.
3. **Coordinate with active owners.** Ask each through an authorized channel whether the exact path or resource ID can be removed now. Let them remove it or wait for an explicit yes for that item. Skip it on refusal, silence or uncertainty and try other candidates. An agent's yes cannot grant wider rights. An owner asked about its own task's leftovers removes them itself where it can, under step 12, and answers with the result. If no owner is active, verify release from the owning task’s records or the applicable host policy. Skip items with unknown ownership.
4. **Remove only verified items.** Before each removal, including after any wait, confirm the item can still help a current shortfall on that storage. Recheck identity, contents, mounts and current use by agents, processes and running or stopped containers. Skip changed or uncertain targets. Keep anything in use or protected by step 12, including evidence and rollback copies. A detached volume may hold persistent data. Remove a volume only with proof its contents are disposable. Use exact targets and scoped native commands. Never use this procedure for blanket pruning or clearing entire shared caches, even where separate host maintenance allows it.
5. **Measure again.** Check free space after each removal. Record decisions, owner replies, targets, commands, results and space before and after in the existing run record. Stop cleanup as soon as the full action fits with concurrent growth and reserve. Recheck before launch. If still short, queue or use a freshly verified approved fallback. Keep every required check.

## Parallel planning pilot

Off by default. A project can opt in through its existing profile. Keep stricter
project rules. One lead checks the queue across sessions and keeps one writer
for shared records. Allow at most two slices in the project, both authorized.
If the lead cannot confirm an exclusive claim on the next ready slice, stay sequential.

- **Before overlap**, check current CPU load, RAM, free space on every affected
  volume, running jobs and reviewer quota under the existing profile. Include
  other projects, both reviewer teams, their builds and the current slice's
  remaining checks. Keep the required reserves. If capacity or quota is unclear
  or a review would lose a seat, stay sequential. Recheck before each extra launch.
- **During A's step 11**, B may run steps 1–3 and its first plan review in order.
  B must be independent of A's results, decisions, contracts and mutable state.
  If B has no plan review (including `dsf`), or independence is unclear, wait.
  Use separate working copies, frozen inputs and evidence. Defer shared setup.
  Keep all normal review rules. Give A priority. Include the step 2 test
  strategy and red command. B stops after its first plan review. No separate
  test plan (step 7), implementation, shared edits or delivery. Never overlap
  rounds within a slice.
- **If conditions change**, stop adding overlap. Preserve work and collect running
  reviews under the usual rules. A pause or BLOCKED state still stops advancement.
  Record B's identity, round status and evidence in A's handoff.
- **After A completes step 12**, recheck B's authorization, queue position,
  baseline, dependencies, decisions and frozen inputs before continuing.
  Resolve its findings and review the current plan in the next required round.
  Follow the mode's amendment rules for changes. Never credit stale evidence or
  repeat a completed round to buy more reviews. Keep the count and never reset
  the stage budget.

Compare time to deliver both slices with comparable sequential work. Include
rechecks, retries, resource use, missing reviewers, rework and escaped defects.
If overlap harms quality or brings no clear gain, return to sequential work.
Keep all evidence. No scheduler or new approval step is needed.

## Run, record and finish

Admit complete heavy work before launch. Queue or use an approved sufficient runner when it cannot fit. Normal children reuse the admitted envelope without self-deadlocking on a second lease. Track real helper/daemon boundaries. Keep every required test, selected model/effort, review round, full access/context/output and original evidence. Caps are emergency protection; a normal-work resource failure is not a successful optimization.

Reuse the existing run record for job/owner/source/command, execution domain and limits, storage identity/paths, start/end, actual exit, metric source/completeness, full logs and cleanup. Keep commitment, kernel charges, RSS, sampled and cached values distinct. A lost or falsely low metric is not zero. An outer failed/killed check is not green; deliberate negative tests must explicitly verify their expected behavior under the existing rules.

At completion, interruption or deployment wait, save and verify required context/evidence on durable storage; safely release idle RAM-backed scratch. Remove only no-longer-needed owned private work after current-use checks. Keep live data, required products, source, sessions, shared caches and evidence. No age-only sweep, global prune or hidden evidence-retention period. Cleanup errors stay visible.

Apply step 12 to each task-owned work folder, including reviewer scratch and private caches reused across slices. Measure by folder where practical. Check exact targets against the freeze, report and evidence paths. Size and age help locate work. Neither proves it safe to remove.

- **Keep the proof.** Save the required originals and each distinct revision. Where one verified retained copy meets all requirements, point to it from later reports. Preserve required paths, access, independent backups and rollback copies. Test any archive restore before removing a working copy. Never pack a whole checkout just to keep a log.
- **Release temporary work.** For example, keep a failing test input and its log, then remove an idle private build cache after checking ownership and current use. Reuse across slices alone does not make it a shared cache. If another slice still needs it, name that slice and the agent responsible for cleanup at last use.
- **See what a run leaves.** Find what a command left behind by comparison, not from memory. Before and after the first run of a command that creates resources, list what exists in each place the command or its tools can create objects: storage paths, caches, background work, and whatever a local or remote service keeps for it. Use that place's own listing. Where that is impractical, an exact record of what the run created is enough: its own folder or the identifiers it returned. A count or size can only show that something grew. Compare again after a failed or interrupted run before retrying, on the next run after a cleanup fix, and at cleanup. Where the task owns the script of a command that runs many times, let it check its own objects and fail on a leftover. Record the result in the run record.
- **Remove only your own disposable leftovers.** Tie each new object to this task's command, because other tasks may create objects at the same time. If one may be yours but you cannot tie it, keep and record it, and give the next one a name, a label or a location of its own. What step 12 keeps is not a leftover, and neither is a shared cache. Temporary work the task still needs goes into its list of temporary resources, with its removal point. Remove only this task's temporary work that passes all step 12 checks, and keep and record anything uncertain. Then make the command remove its own disposable leftovers, also when it fails. A fix to a tracked file follows the flow. Report an object outside the task's authority instead of removing it.
- **Recheck deferred items.** On task selection, resume and completion, recheck deferred cleanup flagged in the queue, backlog or handoff. Follow the linked report when the trigger applies. Keep anything needed for an open investigation, delivery or recovery. When a hold ends, act for the owning task only on the items its report identifies and within the original authority. Check again before removing disposable work. Required evidence has no automatic expiry. This gives no permission to prune other tasks or old archives.

Before adoption, run the same complete workload and quality checks with/without the optional disk and on each claimed environment. Include missing/full/wrong volume, concurrency/domain boundaries, cancellation, metric failure, cold/warm caches and preserved evidence. No normal-work resource OOM, added incomplete review or lost proof is accepted. Roll back to a verified recipe for new jobs; do not reduce quality or silently run unsafe heavy work unbounded.

The checks must reject a missing/wrong volume without new bytes behind its path, a Linux-only lock claimed to cover native Windows, WSL2 controls claimed for WSL1, and exhausted filesystem allocation despite free bytes. Check that the edited rules and guide exist in each installed location the agent actually loads. For an installation with a copied CLAUDE.md FLOW region, update the installed TOOLING/guide as well as DELIVERY-FLOW, then use its existing sync and verify the loaded copies. Other machines use their existing loader procedure. This guide does not port or require the optional Linux-only dflow reader.

## Primary references

- [Windows Job Objects](https://learn.microsoft.com/en-us/windows/win32/procthread/job-objects), [commitment and peak fields](https://learn.microsoft.com/en-us/windows/win32/api/winnt/ns-winnt-jobobject_extended_limit_information).
- [WSL VM settings](https://learn.microsoft.com/en-us/windows/wsl/wsl-config), [filesystem guidance](https://learn.microsoft.com/en-us/windows/wsl/filesystems), [host and VHD space](https://learn.microsoft.com/en-us/windows/wsl/disk-space).
- [Docker limits](https://docs.docker.com/engine/containers/resource_constraints/), [Desktop VM settings](https://docs.docker.com/desktop/settings-and-maintenance/settings/), [daemon-side bind mounts](https://docs.docker.com/engine/storage/bind-mounts/).
- [Linux cgroups](https://docs.kernel.org/6.8/admin-guide/cgroup-v2.html), [systemd example provider](https://www.freedesktop.org/software/systemd/man/255/systemd.resource-control.html).

These document capabilities; they do not certify a machine or supply a cross-platform runner. Record installed versions and verify the relevant behavior before claiming enforcement.
