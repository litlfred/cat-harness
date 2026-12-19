<!-- GENERATED from cat-harness/sdlc/processes/swarm-work-item-adopt.bpmn by cat-harness-tools/scripts/bpmn-checklist.ts. Do not edit: change the diagram and regenerate (bun run cat bpmn:checklist). -->

# Checklist — Adopt a swarm whose manager is stale

> **Generated, and not the authority.** This is `cat-harness/sdlc/processes/swarm-work-item-adopt.bpmn` (process `Process_SwarmWorkItemAdopt`) walked as a state machine. The diagram and the workflow engine decide; this list only reads them. Follow the `next:` line of each step rather than the order on the page, and record each step with the call it names, so the engine's committed state — not this list — says which edge was taken.

Take over a swarm whose work item has not been pushed to the state branch within 30 minutes (owner ruling 2026-12-14).

## Begin — A swarm work item reads stale (`Adopt_Start`)

- Begin here.
- Call `workflow_start` with `process: "Process_SwarmWorkItemAdopt"` and the subject this run is about; keep the instance id it returns.
- next: → `Adopt_Reread` (Re-read the verdict from the state branch)

### 1. Re-read the verdict from the state branch (`Adopt_Reread`)

- Who: the `Swarm manager` lane (role `swarm-manager`).
- Skill: `swarm-work-item`.
- What: Fetch again and run swarm:liveness --ref FETCH_HEAD.
- Record it: `workflow_complete` with `node: "Adopt_Reread"`.
- next: → `Adopt_GwStill` (Still stale?)

### Decide — Still stale? (`Adopt_GwStill`)

- Call `workflow_complete` with `node: "Adopt_GwStill"` and `outcome` set to the label that holds:
  - «Yes» → `Adopt_Ask` (Ask the owner, unless own swarm or named heir)
  - «No» → `Adopt_EndNo` (Not adopted)

### 2. Ask the owner, unless own swarm or named heir (`Adopt_Ask`)

- Who: the `Swarm manager` lane (role `swarm-manager`).
- Skill: `interaction-modality`.
- What: Adoption changes who drives someone else's work: a decision card with the item, its age and what is in flight.
- Record it: `workflow_complete` with `node: "Adopt_Ask"`.
- next: → `Adopt_GwYes` (Adoption approved?)

## Done — Not adopted (`Adopt_EndNo`)

- The instance completes here: The manager pushed again, or the owner declined. `workflow_next` then reports nothing enabled — that, not this line, is the record of completion.

### Decide — Adoption approved? (`Adopt_GwYes`)

- Call `workflow_complete` with `node: "Adopt_GwYes"` and `outcome` set to the label that holds:
  - «Yes» → `Adopt_Record` (Record the takeover and reconcile)
  - «No» → `Adopt_EndNo` (Not adopted)

### 3. Record the takeover and reconcile (`Adopt_Record`)

- Who: the `Swarm manager` lane (role `swarm-manager`).
- Skill: `stalled-agent-triage`.
- What: Log who, when, the stale age and the previous manager in the work item; set Manager to yourself; run stalled-agent-triage section 0b before dispatching.
- Record it: `workflow_complete` with `node: "Adopt_Record"`.
- next: → `Adopt_Beat` (Heartbeat and push)

### 4. Heartbeat and push (`Adopt_Beat`)

- Who: the `Swarm manager` lane (role `swarm-manager`).
- Skill: `swarm-work-item`.
- A subprocess (`Process_SwarmWorkItemHeartbeat`): `workflow_next` reports its own steps; complete those — this call activity itself is not completable.
- next: → `Adopt_End` (Swarm adopted)

## Done — Swarm adopted (`Adopt_End`)

- The instance completes here. `workflow_next` then reports nothing enabled — that, not this line, is the record of completion.
