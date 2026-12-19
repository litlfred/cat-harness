<!-- GENERATED from cat-harness/sdlc/processes/swarm-work-item-open.bpmn by cat-harness-tools/scripts/bpmn-checklist.ts. Do not edit: change the diagram and regenerate (bun run cat bpmn:checklist). -->

# Checklist — Open or resume the swarm work item

> **Generated, and not the authority.** This is `cat-harness/sdlc/processes/swarm-work-item-open.bpmn` (process `Process_SwarmWorkItemOpen`) walked as a state machine. The diagram and the workflow engine decide; this list only reads them. Follow the `next:` line of each step rather than the order on the page, and record each step with the call it names, so the engine's committed state — not this list — says which edge was taken.

Open, or resume, the one handover work item a swarm keeps under the single swarm-management milestone (owner ruling 2026-12-14).

## Begin — Swarm starts or is taken over (`Open_Start`)

- Begin here: A swarm is approved (swarm-management) or a manager takes over a swarm whose work item is missing or stale.
- Call `workflow_start` with `process: "Process_SwarmWorkItemOpen"` and the subject this run is about; keep the instance id it returns.
- next: → `Open_FindMilestone` (Find or create the swarm-management milestone)

### 1. Find or create the swarm-management milestone (`Open_FindMilestone`)

- Who: the `Swarm manager` lane (role `swarm-manager`).
- Skill: `swarm-work-item`.
- What: Look up the milestone tagged swarm-management, else titled Swarm management, in the mounted work plan (bun run cat swarm:open does this).
- Record it: `workflow_complete` with `node: "Open_FindMilestone"`.
- next: → `Open_GwExists` (Work item for this swarm exists?)

### Decide — Work item for this swarm exists? (`Open_GwExists`)

- Yes when an in-progress task under the milestone carries this swarm's exact title (re-running swarm:open finds it).
- Call `workflow_complete` with `node: "Open_GwExists"` and `outcome` set to the label that holds:
  - «Yes» → `Open_Resume` (Read the work item and record the manager)
  - «No» → `Open_Create` (Create the work item from the handover template)

### 2. Read the work item and record the manager (`Open_Resume`)

- Who: the `Swarm manager` lane (role `swarm-manager`).
- Skill: `handover-report`.
- What: Read the handover first (handover-report).
- Record it: `workflow_complete` with `node: "Open_Resume"`.
- next: → `Open_GwJoin` (Joined)

### 3. Create the work item from the handover template (`Open_Create`)

- Who: the `Swarm manager` lane (role `swarm-manager`).
- Skill: `swarm-work-item`.
- What: bun run cat swarm:open --title <goal> --manager <thread>: an in-progress task under the milestone with goal, manager, cadence, exit criteria, lanes and sections, open questions, Peers region and keeper log.
- Record it: `workflow_complete` with `node: "Open_Create"`.
- next: → `Open_GwJoin` (Joined)

### Merge — Joined (`Open_GwJoin`)

- Nothing to do or decide: the paths meet here and the engine passes through.
- next: → `Open_Peers` (Check for other active swarm managers)

### 4. Check for other active swarm managers (`Open_Peers`)

- Who: the `Swarm manager` lane (role `swarm-manager`).
- Skill: `swarm-work-item`.
- What: Run the peer check before the first push, so lanes are agreed before work is dispatched.
- A subprocess (`Process_SwarmPeerCheck`): `workflow_next` reports its own steps; complete those — this call activity itself is not completable.
- next: → `Open_Push` (Push the work item to the state branch)

### 5. Push the work item to the state branch (`Open_Push`)

- Who: the `Swarm manager` lane (role `swarm-manager`).
- Skill: `swarm-work-item`.
- What: bun run cat state:push.
- Record it: `workflow_complete` with `node: "Open_Push"`.
- next: → `Open_End` (Swarm work item live)

## Done — Swarm work item live (`Open_End`)

- The instance completes here. `workflow_next` then reports nothing enabled — that, not this line, is the record of completion.
