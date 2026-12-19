<!-- GENERATED from cat-harness/sdlc/processes/sprint-cycle.bpmn by cat-harness-tools/scripts/bpmn-checklist.ts. Do not edit: change the diagram and regenerate (bun run cat bpmn:checklist). -->

# Checklist — Sprint cycle: open, merge train, handover and a near-final build

> **Generated, and not the authority.** This is `cat-harness/sdlc/processes/sprint-cycle.bpmn` (process `Process_SprintCycle`) walked as a state machine. The diagram and the workflow engine decide; this list only reads them. Follow the `next:` line of each step rather than the order on the page, and record each step with the call it names, so the engine's committed state — not this list — says which edge was taken.

A sprint is one pass of a swarm from goal to a verified near-final build (owner 2026-11-29 19:38Z: "i want a near final build on current sprint ...

## Begin — Owner asks for a sprint, or the last sprint closed (`Sprint_Start`)

- Begin here: Abrupt shutdown is the normal case (owner 2026-11-29): any agent can start here from the swarm work item alone.
- Call `workflow_start` with `process: "Process_SprintCycle"` and the subject this run is about; keep the instance id it returns.
- next: → `Sprint_Open` (Open or adopt the swarm work item)

### 1. Open or adopt the swarm work item (`Sprint_Open`)

- Who: the `Swarm manager` lane (role `swarm-manager`).
- Skill: `swarm-work-item`.
- What: The sprint's handover document is the swarm work item under the swarm-management milestone.
- A subprocess (`Process_SwarmWorkItemOpen`): `workflow_next` reports its own steps; complete those — this call activity itself is not completable.
- next: → `Sprint_Plan` (Name the sprint goal, threads and merge-train owner)

### 2. Name the sprint goal, threads and merge-train owner (`Sprint_Plan`)

- Who: the `Swarm manager` lane (role `swarm-manager`).
- Skill: `swarm-monitor`.
- What: Write in the work item: the sprint goal, the threads with their PRs, and the one merge steward who runs the train (owner 2026-11-29 17:39Z: merge train so things do not collide).
- Record it: `workflow_complete` with `node: "Sprint_Plan"`.
- next: → `Sprint_Train` (Run the merge train)

### 3. Run the merge train (`Sprint_Train`)

- Who: the `Merge steward` lane (role `merge-steward`).
- Skill: `merge-manager-watcher`.
- What: Threads open PRs and mark them ready; only the train merges, green only.
- A subprocess (`Process_MergeTrain`): `workflow_next` reports its own steps; complete those — this call activity itself is not completable.
- next: → `Sprint_Beat` (Heartbeat the handover)

### 4. Heartbeat the handover (`Sprint_Beat`)

- Who: the `Swarm manager` lane (role `swarm-manager`).
- Skill: `swarm-work-item`.
- What: Update and push the work item at least every 30 minutes, with the idle sweep and slot waitlist (swarm-monitor §5).
- A subprocess (`Process_SwarmWorkItemHeartbeat`): `workflow_next` reports its own steps; complete those — this call activity itself is not completable.
- next: → `Sprint_GwDone` (Sprint goal met, or owner closes the sprint?)

### Decide — Sprint goal met, or owner closes the sprint? (`Sprint_GwDone`)

- No while ready PRs or sprint threads remain; yes when the goal is met or the owner closes it.
- Call `workflow_complete` with `node: "Sprint_GwDone"` and `outcome` set to the label that holds:
  - «No» → `Sprint_Train` (Run the merge train)
  - «Yes» → `Sprint_Repin` (Re-pin once)

### 5. Re-pin once (`Sprint_Repin`)

- Who: the `Merge steward` lane (role `merge-steward`).
- Skill: `merge-manager-watcher`.
- What: One re-pin of the platform layers after the last merge of the sprint.
- Record it: `workflow_complete` with `node: "Sprint_Repin"`.
- next: → `Sprint_Build` (Build the site and PDF from that main)

### 6. Build the site and PDF from that main (`Sprint_Build`)

- Who: the `Merge steward` lane (role `merge-steward`).
- Skill: `publication-engine`.
- What: One near-final build from the re-pinned main, through the publication lane (members never dispatch a build themselves).
- Record it: `workflow_complete` with `node: "Sprint_Build"`.
- next: → `Sprint_GwBuild` (Build verified?)

### Decide — Build verified? (`Sprint_GwBuild`)

- Yes when the build ran on the re-pinned main sha and its artefacts are there.
- Call `workflow_complete` with `node: "Sprint_GwBuild"` and `outcome` set to the label that holds:
  - «Yes» → `Sprint_Close` (Close the sprint in the work item)
  - «No, fix and rebuild» → `Sprint_Build` (Build the site and PDF from that main)

### 7. Close the sprint in the work item (`Sprint_Close`)

- Who: the `Swarm manager` lane (role `swarm-manager`).
- Skill: `swarm-work-item`.
- What: Record the sprint result, the main sha, the build link and what carries over to the next sprint; push it.
- Record it: `workflow_complete` with `node: "Sprint_Close"`.
- next: → `Sprint_End` (Sprint closed with a verified build)

## Done — Sprint closed with a verified build (`Sprint_End`)

- The instance completes here. `workflow_next` then reports nothing enabled — that, not this line, is the record of completion.
