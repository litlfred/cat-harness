<!-- GENERATED from cat-harness/sdlc/processes/swarm-peer-check.bpmn by cat-harness-tools/scripts/bpmn-checklist.ts. Do not edit: change the diagram and regenerate (bun run cat bpmn:checklist). -->

# Checklist — Check for other active swarm managers and coordinate through work items

> **Generated, and not the authority.** This is `cat-harness/sdlc/processes/swarm-peer-check.bpmn` (process `Process_SwarmPeerCheck`) walked as a state machine. The diagram and the workflow engine decide; this list only reads them. Follow the `next:` line of each step rather than the order on the page, and record each step with the call it names, so the engine's committed state — not this list — says which edge was taken.

At open and at every heartbeat the swarm manager reads the swarm-management milestone for other swarm work items (owner ruling 2026-12-14: swarm managers should see if other swarm managers are active and use work items to coordinate).

## Begin — Open or heartbeat (`Peer_Start`)

- Begin here.
- Call `workflow_start` with `process: "Process_SwarmPeerCheck"` and the subject this run is about; keep the instance id it returns.
- next: → `Peer_Read` (Read swarm liveness from the state branch)

### 1. Read swarm liveness from the state branch (`Peer_Read`)

- Who: the `Swarm manager` lane (role `swarm-manager`).
- Skill: `swarm-work-item`.
- What: git fetch --depth=1 origin cat/cat-harness/beans; bun run cat swarm:liveness --ref FETCH_HEAD.
- Record it: `workflow_complete` with `node: "Peer_Read"`.
- next: → `Peer_GwActive` (Other live swarm managers?)

### Decide — Other live swarm managers? (`Peer_GwActive`)

- Yes when another in-progress work item under the milestone was pushed within 30 minutes.
- Call `workflow_complete` with `node: "Peer_GwActive"` and `outcome` set to the label that holds:
  - «Yes» → `Peer_Coordinate` (Cross-link peers and record shared lanes)
  - «No» → `Peer_GwJoin` (Joined)

### 2. Cross-link peers and record shared lanes (`Peer_Coordinate`)

- Who: the `Swarm manager` lane (role `swarm-manager`).
- Skill: `swarm-work-item`.
- What: Add each live peer to related and the Peers region (swarm:heartbeat does this); read its lanes; name shared paths, PRs, work items or merge resources and their owner on your own item; put a contested resource or shared decision in one Coordination work item under the milestone that both items link.
- Record it: `workflow_complete` with `node: "Peer_Coordinate"`.
- next: → `Peer_GwJoin` (Joined)

### Merge — Joined (`Peer_GwJoin`)

- Nothing to do or decide: the paths meet here and the engine passes through.
- next: → `Peer_GwStale` (Any stale swarm work item?)

### Decide — Any stale swarm work item? (`Peer_GwStale`)

- Yes when an in-progress work item under the milestone was last pushed more than 30 minutes ago (or has no readable date).
- Call `workflow_complete` with `node: "Peer_GwStale"` and `outcome` set to the label that holds:
  - «Yes» → `Peer_Flag` (Flag the stale manager)
  - «No» → `Peer_GwJoin2` (Joined)

### 3. Flag the stale manager (`Peer_Flag`)

- Who: the `Swarm manager` lane (role `swarm-manager`).
- Skill: `stalled-agent-triage`.
- What: Name the stale work item, its age and its manager in your status report and on your own item; offer adoption (Process_SwarmWorkItemAdopt) to the owner, or adopt it when it is your own swarm or the owner named you heir.
- Record it: `workflow_complete` with `node: "Peer_Flag"`.
- next: → `Peer_GwJoin2` (Joined)

### Merge — Joined (`Peer_GwJoin2`)

- Nothing to do or decide: the paths meet here and the engine passes through.
- next: → `Peer_End` (Peers checked)

## Done — Peers checked (`Peer_End`)

- The instance completes here. `workflow_next` then reports nothing enabled — that, not this line, is the record of completion.
