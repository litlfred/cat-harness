---
name: swarm-work-item
description: >
  One handover work item per live swarm, all under ONE swarm-management
  milestone. The swarm manager opens it when the swarm starts, keeps it as the
  swarm's handover document, and pushes it to the work-plan state branch at
  least every 30 minutes; an item older than that marks a stalled manager. At
  every push the manager checks for other active swarm managers under the same
  milestone and coordinates with them through work items. Read before starting,
  adopting or ending a swarm, and on every swarm-monitor heartbeat.
user_invocable: true
satisfies:
  - "req:agent-workflow#swarm-manager-handover"
  - "req:agent-workflow#swarm-work-item-heartbeat"
input: https://litlfred.github.io/bootstrap/v0/schemas/skills/shared/message.schema.json
output: schemas/skills/shared/change-set.schema.json
---

# The swarm work item: one handover document per swarm, pushed every 30 minutes

Owner ruling, 2026-12-14, verbatim: *"All swarms should go under a single
milestone for swarm management. If it doesn't exist, it should be created. Each
swarm manager creates a work item underneath that milestone for this one that
they're managing. That work item is the handover document which as they manage
this form they give updates to and push to the repo Branch at least every 30
minutes. This is a way that we can tell if a swarm manager has stole or not."*
And: *"swarm managers should see if they're active, other store managers and use
work items to help coordinate if so"* (store = swarm).

This skill owns the **work item's lifecycle and its liveness**. It does not
replace the skills around it:

| question | skill |
|---|---|
| whether to run a swarm at all, and how big | [`swarm-management`](swarm-management.md) |
| supervising the workers, status reports, merge handoff | [`swarm-monitor`](swarm-monitor.md) |
| what a handover document must say | [`handover-report`](handover-report.md) |
| what to do once a manager is found stalled | [`stalled-agent-triage`](stalled-agent-triage.md) |
| **where the handover lives, how often it is pushed, how staleness and peers are read** | **this skill** |

The executable processes are four subprocesses in
[`sdlc/processes/`](../../processes/), and one parent that runs a whole sprint:

| subprocess | diagram | tool |
|---|---|---|
| `Process_SwarmWorkItemOpen` — open or resume the swarm's work item | `swarm-work-item-open.bpmn` | [`swarm-work-item-open`](../../tools/swarm-work-item-open/swarm-work-item-open.json) |
| `Process_SwarmWorkItemHeartbeat` — the 30-minute push | `swarm-work-item-heartbeat.bpmn` | [`swarm-heartbeat`](../../tools/swarm-heartbeat/swarm-heartbeat.json) |
| `Process_SwarmPeerCheck` — find other active managers, coordinate, flag stale ones | `swarm-peer-check.bpmn` | [`swarm-liveness`](../../tools/swarm-liveness/swarm-liveness.json) |
| `Process_SwarmWorkItemAdopt` — take over a stalled swarm | `swarm-work-item-adopt.bpmn` | `swarm-liveness`, `swarm-heartbeat` |
| `Process_SprintCycle` — one sprint: open, merge train, heartbeat, re-pin and a verified build (§6) | `sprint-cycle.bpmn` | the three above |

`swarm-dispatch-and-monitor.bpmn` calls the first at `Task_InitOrClaimSwarmEpic`
and its sweep calls the second at `Task_RefreshSwarmHandover`.

## 1. One milestone, one work item per swarm

- **The milestone.** One `milestone` bean titled `Swarm management` and tagged
  `swarm-management`. Find it by the tag, else the exact title; create it only
  when neither exists. Never mint a second one: two milestones split the
  liveness check and each manager sees half its peers.
- **The work item.** One `task` bean per swarm, `parent:` the milestone,
  `status: in-progress`, tags `swarm` and `handoff`. Its title names the swarm's
  goal, not the session. It IS the handover document: goal, manager (thread or
  session, by link), exit criteria, lanes and where each sibling keeps its
  section, open questions and next step, a `## Peers` region between
  `<!-- peers:begin -->` and `<!-- peers:end -->`, a `## Waiting` section for
  threads the session cap refused ([`swarm-monitor`](swarm-monitor.md) §5,
  "Idle sweep and session-cap waiting list"), and a keeper log. The content
  rules for each section are [`handover-report`](handover-report.md)'s.
- **An existing swarm epic stays.** A swarm already bound to an `epic`
  (`swarm-monitor` §1) keeps it for its child work; its handover work item goes
  under the milestone and names the epic in `related:`. The epic holds the work;
  the work item holds the handover and the heartbeat.

```sh
bun run cat swarm:open --title "<swarm goal>" --manager "<thread or session link>" [--goal "<one line>"]
bun run cat state:push
```

`swarm:open` finds the milestone (or creates it), then finds the work item by
exact title (or creates it). Re-running it never mints a duplicate.

## 2. The heartbeat: push at least every 30 minutes

The manager updates the work item as it works, and **pushes it to the state
branch at least every 30 minutes even when nothing changed**:

```sh
bun run cat swarm:heartbeat <work-item-id>   # peers, related, updated_at, log line
bun run cat state:push
```

The push, not the edit, is the heartbeat: siblings and other managers read the
state branch, never your container. A heartbeat written and not pushed is
indistinguishable from a stalled manager, by design.

Rules:

1. **The cadence is a ceiling.** Push whenever the handover changes; the
   30 minutes only bounds the silence. Arm the next wake (timer or
   `swarm-monitor` fallback) for at most 30 minutes.
2. **A conflict is not a failure.** `state:push` refuses when another writer
   changed the same file. Re-read, re-apply your edit, push again. Never force.
3. **Siblings write their own sections**, not the work item's front matter. The
   manager pulls their sections in; two writers of the front matter collide.

## 3. Staleness: older than 30 minutes on the state branch

```sh
git fetch --depth=1 origin cat/cat-harness/beans
bun run cat swarm:liveness --ref FETCH_HEAD      # exit 0 all live, 1 any stale, 2 could not determine
```

An `in-progress` work item under the milestone whose `updated_at` **on the state
branch** is more than 30 minutes old is **stale**: its manager has stalled
(quota, context, eviction). Read the branch (`--ref`), not your mount: a mount
can be old, and a manager that edited but never pushed is exactly the case the
check exists to catch.

- **Exit 2 is never "all live".** An unreadable store or ref is reported as
  could-not-determine.
- **A missing or unreadable `updated_at` reads stale.** An item that cannot show
  it is alive is not counted as alive.
- **Stale is a signal, not a verdict.** It says the manager stopped pushing. It
  does not say the work is abandoned or wrong.

## 4. Peers: check for other active managers, coordinate through work items

At open and at every heartbeat, `swarm:heartbeat` lists the **active peers**:
the other `in-progress` work items under the milestone pushed within the window.
When there are any:

1. **Cross-link.** The heartbeat adds each active peer to your item's `related:`
   and to its `## Peers` region. Read each peer's item: its lanes, PRs, beans and
   paths.
2. **Record overlap on your own item.** Under `## Lanes and sections`, name any
   path, PR, work item or merge resource you share with a peer and who owns it.
3. **Put a shared decision in one coordination work item.** A contested
   resource, a lane split or an order both swarms depend on goes in ONE `task`
   bean under the milestone, titled `Coordination: <topic>`, linked from both
   items' `related:`. Both managers write there; neither edits the other's item.
4. **Never merge, close or re-scope a peer's work items.** Raise a conflict on
   the coordination item, and tell the owner when it needs a decision
   (`interaction-modality`).

Messages between threads may nudge, but the record is the work items: an agent
arriving cold can read them and cannot read the messages.

## 5. Adopting a stale swarm

When `swarm:liveness` reports a peer stale:

1. **Re-read from the branch** (`git fetch` again, `--ref FETCH_HEAD`). Only a
   stale verdict read from the branch may be acted on.
2. **Ask the owner, unless the swarm is yours or the owner already named an
   heir.** Adoption changes who drives someone else's work; put it on a card
   with the item, its age and what is in flight.
3. **Adopt.** Record the takeover in the item's log (who, when, the stale age,
   the previous manager), set `**Manager.**` to yourself, run
   [`stalled-agent-triage`](stalled-agent-triage.md) §0b reconciliation, then
   heartbeat and push. Nothing is deleted; the previous manager's text stays.

## 6. Sprints: one pass from goal to a verified build

Owner, 2026-11-29 19:38Z: *"keep merging and i want a near final build on
currnent sprint (add bean to create srpint cycles w/ swmar mananger, handover,
etc.)"*, and *"just make sure abrupt shutfowns are coming"*. A sprint is one
pass of a swarm, run by `Process_SprintCycle`
([`sprint-cycle.bpmn`](../../processes/sprint-cycle.bpmn)):

1. **Open** (swarm manager). Open or adopt the swarm work item
   (`Process_SwarmWorkItemOpen`). Write the sprint goal, the threads with their
   PRs, and the **one merge steward** who runs the train for this sprint.
2. **During** (merge steward and manager, in a loop). Threads open PRs and mark
   them ready; only the train merges, green only (`Process_MergeTrain`). Re-pin
   at most every 15 minutes, and log each merge and re-pin as it happens. The
   manager heartbeats the work item (`Process_SwarmWorkItemHeartbeat`), which
   includes the idle sweep and the slot waiting list of
   [`swarm-monitor`](swarm-monitor.md) §5 — for qou, the same rule as
   `skills/local/swarm-sibling-launch.md` §5
   ([litlfred/qou#15961](https://github.com/litlfred/qou/pull/15961)).
3. **Close** (merge steward). When the goal is met or the owner closes the
   sprint: one re-pin, then one near-final build from that main through the
   publication lane ([`publication-engine`](publication-engine.md)); members
   never dispatch a build themselves. Verified means the build ran on the
   re-pinned main sha and its artefacts are there; if not, fix on main through
   the train and build again.
4. **Handover, continuously.** Abrupt shutdown is the normal case, so no sprint
   state lives only in a session: the work item and the merge log are the
   restart point. At close the manager records the sprint result, the main
   sha, the build link and what carries over, and pushes it.

## 7. Ending a swarm

Set the work item `completed` with a closing summary (what landed, what was
parked and where) and push. A completed item leaves the liveness check. Never
delete it: the milestone's children are the swarm history.

## 8. What this does not cover

- **Sibling sections and their cadence** — set by the swarm (a folio may pull
  sibling section files every 15 minutes, as qou does); this skill fixes only
  the manager's push cadence.
- **The merge steward's own liveness** — [`merge-manager-watcher`](merge-manager-watcher.md)
  §"Liveness and stalls".
