<!-- GENERATED from cat-harness/sdlc/processes/code-strangulation.bpmn by cat-harness-tools/scripts/bpmn-checklist.ts. Do not edit: change the diagram and regenerate (bun run cat bpmn:checklist). -->

# Checklist — Code strangulation: move a backlog across a line that only drains

> **Generated, and not the authority.** This is `cat-harness/sdlc/processes/code-strangulation.bpmn` (process `Process_CodeStrangulation`) walked as a state machine. The diagram and the workflow engine decide; this list only reads them. Follow the `next:` line of each step rather than the order on the page, and record each step with the call it names, so the engine's committed state — not this list — says which edge was taken.

The general code-strangulation process: how any repository moves a backlog across a line that only drains, without the line regrowing.

## Begin — A line that only drains is wanted (`Start`)

- Begin here.
- Call `workflow_start` with `process: "Process_CodeStrangulation"` and the subject this run is about; keep the instance id it returns.
- next: → `T_Line` (Name the line, its ratchet and its owner ruling)

### 1. Name the line, its ratchet and its owner ruling (`T_Line`)

- Who: the `Authoring agent` lane (role `authoring-agent`).
- Skill: `code-strangulation`.
- What: Say what crosses the line (an import, a type, a tactic, a literal) and write the ratchet FIRST: script with --check and --selftest, drain-only baseline, strict row in the gate runner.
- Record it: `workflow_complete` with `node: "T_Line"`.
- next: → `T_Detangle` (Rank shards with the graph-detanglement skill)

### 2. Rank shards with the graph-detanglement skill (`T_Detangle`)

- Who: the `Authoring agent` lane (role `authoring-agent`).
- Skill: `graph-detanglement`.
- What: INPUT STEP.
- Record it: `workflow_complete` with `node: "T_Detangle"`.
- next: → `X_Owner` (Is the shape or the order an owner call?)

### Decide — Is the shape or the order an owner call? (`X_Owner`)

- Call `workflow_complete` with `node: "X_Owner"` and `outcome` set to the label that holds:
  - «yes» → `C_Ask` (Ask the owner on a card)
  - «no» → `T_Shard` (Move one shard (one PR, one worktree))

### 3. Ask the owner on a card (`C_Ask`)

- Who: the `User` lane (role `user`).
- What: Put the decision on a card with its blast radius, the default if unanswered, and one recommended option.
- A subprocess (`Process_AskThePerson`): `workflow_next` reports its own steps; complete those — this call activity itself is not completable.
- next: → `T_Shard` (Move one shard (one PR, one worktree))

### 4. Move one shard (one PR, one worktree) (`T_Shard`)

- Who: the `Authoring agent` lane (role `authoring-agent`).
- Skill: `code-strangulation`.
- What: One shard per PR, one git worktree per agent so stacked branches do not collide, merge main into the branch rather than rebasing a stacked branch after a rebase-merge.
- Record it: `workflow_complete` with `node: "T_Shard"`.
- next: → `T_Diff` (Run the ratchet diff on the PR head (background))

### 5. Run the ratchet diff on the PR head (background) (`T_Diff`)

- Who: the `Authoring agent` lane (role `authoring-agent`).
- Skill: `code-strangulation`.
- What: Run the repository diff-scoped ratchet runner against the merge base.
- Record it: `workflow_complete` with `node: "T_Diff"`.
- next: → `X_Cross` (New crossing or baseline growth?)

### Decide — New crossing or baseline growth? (`X_Cross`)

- Call `workflow_complete` with `node: "X_Cross"` and `outcome` set to the label that holds:
  - «yes: fix it» → `T_Shard` (Move one shard (one PR, one worktree))
  - «no» → `C_Merge` (Merge by the merge steward)

### 6. Merge by the merge steward (`C_Merge`)

- Who: the `Merge steward` lane (role `merge-steward`).
- What: The merging agent runs the diff on the PR head; exit 1 blocks.
- A subprocess (`Process_MergeBase`): `workflow_next` reports its own steps; complete those — this call activity itself is not completable.
- next: → `T_Rerank` (Re-rank the remaining queue and re-measure)

### 7. Re-rank the remaining queue and re-measure (`T_Rerank`)

- Who: the `Authoring agent` lane (role `authoring-agent`).
- Skill: `graph-detanglement`.
- What: Re-run the ranking on the new main: the downstream counts and cut points moved.
- Record it: `workflow_complete` with `node: "T_Rerank"`.
- next: → `X_Zero` (Baseline empty (or frozen by the owner)?)

### Decide — Baseline empty (or frozen by the owner)? (`X_Zero`)

- Call `workflow_complete` with `node: "X_Zero"` and `outcome` set to the label that holds:
  - «no: next shard» → `T_Detangle` (Rank shards with the graph-detanglement skill)
  - «yes» → `T_Guard` (Close the strangler and keep the guard on)

### 8. Close the strangler and keep the guard on (`T_Guard`)

- Who: the `Authoring agent` lane (role `authoring-agent`).
- Skill: `code-strangulation`.
- What: Closing does not end the work: the ratchet stays strict and the post-merge sweep on main stays on.
- Record it: `workflow_complete` with `node: "T_Guard"`.
- next: → `End` (Strangler closed and guarded)

## Done — Strangler closed and guarded (`End`)

- The instance completes here. `workflow_next` then reports nothing enabled — that, not this line, is the record of completion.
