<!-- GENERATED from cat-harness/sdlc/processes/swarm-work-item-heartbeat.bpmn by cat-harness-tools/scripts/bpmn-checklist.ts. Do not edit: change the diagram and regenerate (bun run cat bpmn:checklist). -->

# Checklist — Heartbeat: update and push the swarm work item at least every 30 minutes

> **Generated, and not the authority.** This is `cat-harness/sdlc/processes/swarm-work-item-heartbeat.bpmn` (process `Process_SwarmWorkItemHeartbeat`) walked as a state machine. The diagram and the workflow engine decide; this list only reads them. Follow the `next:` line of each step rather than the order on the page, and record each step with the call it names, so the engine's committed state — not this list — says which edge was taken.

The swarm manager updates its swarm work item and pushes it to the work-plan state branch at least every 30 minutes, even when nothing changed (owner ruling 2026-12-14).

## Begin — Handover changed, sweep, or 30 minutes since the last push (`Beat_Start`)

- Begin here: Whichever comes first.
- Call `workflow_start` with `process: "Process_SwarmWorkItemHeartbeat"` and the subject this run is about; keep the instance id it returns.
- next: → `Beat_Update` (Update the handover sections)

### 1. Update the handover sections (`Beat_Update`)

- Who: the `Swarm manager` lane (role `swarm-manager`).
- Skill: `handover-report`.
- What: Strategy, lanes, exit criteria, PRs, open questions and next step; pull sibling sections in (siblings never edit the front matter).
- Record it: `workflow_complete` with `node: "Beat_Update"`.
- next: → `Beat_Peers` (Check for other active swarm managers)

### 2. Check for other active swarm managers (`Beat_Peers`)

- Who: the `Swarm manager` lane (role `swarm-manager`).
- Skill: `swarm-work-item`.
- What: Find active peers, cross-link them, record overlap, and flag stale ones.
- A subprocess (`Process_SwarmPeerCheck`): `workflow_next` reports its own steps; complete those — this call activity itself is not completable.
- next: → `Beat_Stamp` (Write the heartbeat)

### 3. Write the heartbeat (`Beat_Stamp`)

- Who: the `Swarm manager` lane (role `swarm-manager`).
- Skill: `swarm-work-item`.
- What: bun run cat swarm:heartbeat <id>: peers region, related, updated_at and a log line.
- Record it: `workflow_complete` with `node: "Beat_Stamp"`.
- next: → `Beat_Push` (Push to the state branch)

### 4. Push to the state branch (`Beat_Push`)

- Who: the `Swarm manager` lane (role `swarm-manager`).
- Skill: `swarm-work-item`.
- What: bun run cat state:push.
- Record it: `workflow_complete` with `node: "Beat_Push"`.
- next: → `Beat_GwOk` (Pushed?)

### Decide — Pushed? (`Beat_GwOk`)

- Yes when state:push reports pushed or unchanged.
- Call `workflow_complete` with `node: "Beat_GwOk"` and `outcome` set to the label that holds:
  - «Yes» → `Beat_Arm` (Arm the next wake within 30 minutes)
  - «No, conflict» → `Beat_Stamp` (Write the heartbeat)

### 5. Arm the next wake within 30 minutes (`Beat_Arm`)

- Who: the `Swarm manager` lane (role `swarm-manager`).
- Skill: `swarm-monitor`.
- What: Timer or swarm-monitor fallback, never longer than 30 minutes.
- Record it: `workflow_complete` with `node: "Beat_Arm"`.
- next: → `Beat_End` (Heartbeat pushed)

## Done — Heartbeat pushed (`Beat_End`)

- The instance completes here. `workflow_next` then reports nothing enabled — that, not this line, is the record of completion.
