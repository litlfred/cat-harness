<!-- GENERATED from cat-harness/processes/process/decision-log.bpmn by cat-harness-tools/scripts/bpmn-checklist.ts. Do not edit: change the diagram and regenerate (bun run cat bpmn:checklist). -->

# Checklist — Decision log

> **Generated, and not the authority.** This is `cat-harness/processes/process/decision-log.bpmn` (process `Process_DecisionLog`) walked as a state machine. The diagram and the workflow engine decide; this list only reads them. Follow the `next:` line of each step rather than the order on the page, and record each step with the call it names, so the engine's committed state — not this list — says which edge was taken.

One lifecycle for every decision: an owner's ruling, an editor's call on a public comment, an adjudication, a gate's verdict, an agent's choice inside a grant.

## Begin — A question needs deciding (`Start_Raised`)

- Begin here.
- Call `workflow_start` with `process: "Process_DecisionLog"` and the subject this run is about; keep the instance id it returns.
- next: → `Task_Raise` (Raise the record)

## Begin — A decision was taken elsewhere (card tap, ruling, gate, agent choice) (`Start_Taken`)

- Begin here: Recorded after the fact: the record is raised already decided, with its source.
- Call `workflow_start` with `process: "Process_DecisionLog"` and the subject this run is about; keep the instance id it returns.
- next: → `Task_Raise` (Raise the record)

## Begin — Raiser withdraws an open record (`Start_Withdraw`)

- Begin here.
- Call `workflow_start` with `process: "Process_DecisionLog"` and the subject this run is about; keep the instance id it returns.
- next: → `Task_Withdraw` (Record the withdrawal)

## Begin — READ POINT: a new research thread starts (`Start_ReadNewThread`)

- Begin here.
- Call `workflow_start` with `process: "Process_DecisionLog"` and the subject this run is about; keep the instance id it returns.
- next: → `Task_ReadForThread` (Brief the thread with the decisions on its topic)

## Begin — READ POINT: work heads for publication (`Start_ReadPublication`)

- Begin here.
- Call `workflow_start` with `process: "Process_DecisionLog"` and the subject this run is about; keep the instance id it returns.
- next: → `Task_ReadForPublication` (Decision-chain review of what is published)

## Begin — READ POINT: a PR enacts a decision (`Start_PrCites`)

- Begin here.
- Call `workflow_start` with `process: "Process_DecisionLog"` and the subject this run is about; keep the instance id it returns.
- next: → `Task_CheckCitations` (Check the PR's Decisions line resolves)

### 1. Raise the record (`Task_Raise`)

- Who: the `Raiser` lane (role `feedback-provider`).
- Skill: `decision-log`.
- What: New DR-id; title, decides, context, raiser, source.
- Record it: `workflow_complete` with `node: "Task_Raise"`.
- next: → `Task_Triage` (Triage: place it, link earlier decisions, name the decider)

### 2. Record the withdrawal (`Task_Withdraw`)

- Who: the `Raiser` lane (role `feedback-provider`).
- Record it: `workflow_complete` with `node: "Task_Withdraw"`.
- next: → `End_Withdrawn` (Withdrawn)

### 3. Brief the thread with the decisions on its topic (`Task_ReadForThread`)

- Who: the `Triager` lane (role `review-coordinator`).
- Skill: `decision-log`.
- What: Before deriving anything: every active record whose topics or effects touch the thread's subject, open ones first (they may be waiting on this thread), then superseded chains so the thread does not revive a reversed choice.
- Record it: `workflow_complete` with `node: "Task_ReadForThread"`.
- next: → `End_ThreadBriefed` (Thread briefed)

### 4. Decision-chain review of what is published (`Task_ReadForPublication`)

- Who: the `Triager` lane (role `review-coordinator`).
- Skill: `decision-log`.
- What: For every claim, choice and convention in the release: which record decided it, is that record still active, is its authority recorded, and is every named choice it rests on stated as one in the text.
- Record it: `workflow_complete` with `node: "Task_ReadForPublication"`.
- next: → `End_PublicationReviewed` (Publication decision chain reviewed)

### 5. Check the PR's Decisions line resolves (`Task_CheckCitations`)

- Who: the `Enactor` lane (role `authoring-agent`).
- Skill: `decision-log`.
- What: Each DR-id the PR body names exists, is decided and not superseded; the record gets the PR in `effects`.
- Record it: `workflow_complete` with `node: "Task_CheckCitations"`.
- next: → `End_PrChecked` (PR provenance recorded)

### 6. Triage: place it, link earlier decisions, name the decider (`Task_Triage`)

- Who: the `Triager` lane (role `review-coordinator`).
- Skill: `decision-log`.
- What: Search the log by topic.
- Record it: `workflow_complete` with `node: "Task_Triage"`.
- next: → `GW_Triage` (Duplicate, already decided, or to be weighed?)

## Done — Withdrawn (`End_Withdrawn`)

- The instance completes here. `workflow_next` then reports nothing enabled — that, not this line, is the record of completion.

## Done — Thread briefed (`End_ThreadBriefed`)

- The instance completes here. `workflow_next` then reports nothing enabled — that, not this line, is the record of completion.

## Done — Publication decision chain reviewed (`End_PublicationReviewed`)

- The instance completes here. `workflow_next` then reports nothing enabled — that, not this line, is the record of completion.

## Done — PR provenance recorded (`End_PrChecked`)

- The instance completes here. `workflow_next` then reports nothing enabled — that, not this line, is the record of completion.

### Decide — Duplicate, already decided, or to be weighed? (`GW_Triage`)

- Call `workflow_complete` with `node: "GW_Triage"` and `outcome` set to the label that holds:
  - «duplicate» → `End_Duplicate` (Closed as a duplicate)
  - «to be weighed» → `Task_Recommend` (Lay out the options and recommend)
  - «already decided» → `Task_Decide` (Decide)

## Done — Closed as a duplicate (`End_Duplicate`)

- The instance completes here. `workflow_next` then reports nothing enabled — that, not this line, is the record of completion.

### 7. Lay out the options and recommend (`Task_Recommend`)

- Who: the `Recommender` lane (role `reviewer`).
- Skill: `decision-comparison`, `decision-log`.
- What: Options with what each does, gains, costs, changes downstream and how reversible it is; one recommended.
- Record it: `workflow_complete` with `node: "Task_Recommend"`.
- next: → `GW_Disagree` (Do the providers disagree?)

### 8. Decide (`Task_Decide`)

- Who: the `Decider` lane (role `adjudicator`).
- Skill: `ask-the-person`, `decision-log`.
- What: When the decider is a person, through Process_AskThePerson (one card, one tap).
- A subprocess (`Process_AskThePerson`): `workflow_next` reports its own steps; complete those — this call activity itself is not completable.
- next: → `Task_Clean` (Write the cleaned statement)

### Decide — Do the providers disagree? (`GW_Disagree`)

- A person and an agent, or two providers, reach different views: adjudicate before the decision (reference-adjudication's GW_Disagree, generalised).
- Call `workflow_complete` with `node: "GW_Disagree"` and `outcome` set to the label that holds:
  - «yes» → `Call_Adjudicate` (Adjudicate the disagreement)
  - «no» → `Task_Decide` (Decide)

### 9. Write the cleaned statement (`Task_Clean`)

- Who: the `Triager` lane (role `review-coordinator`).
- Skill: `decision-log`.
- What: A faithful paraphrase: dictation errors fixed, filler dropped, every id kept.
- Record it: `workflow_complete` with `node: "Task_Clean"`.
- next: → `GW_Changes` (Does it change an artefact?)

### 10. Adjudicate the disagreement (`Call_Adjudicate`)

- Who: the `Recommender` lane (role `reviewer`).
- Skill: `adjudication`.
- A subprocess (`Process_Adjudication`): `workflow_next` reports its own steps; complete those — this call activity itself is not completable.
- next: → `Task_Decide` (Decide)

### Decide — Does it change an artefact? (`GW_Changes`)

- Call `workflow_complete` with `node: "GW_Changes"` and `outcome` set to the label that holds:
  - «no» → `End_DecidedNoChange` (Decided (status decided))
  - «yes» → `Task_Enact` (Enact on a branch; the PR cites the record)

## Done — Decided (status decided) (`End_DecidedNoChange`)

- The instance completes here. `workflow_next` then reports nothing enabled — that, not this line, is the record of completion.

### 11. Enact on a branch; the PR cites the record (`Task_Enact`)

- Who: the `Enactor` lane (role `authoring-agent`).
- Skill: `decision-log`.
- Record it: `workflow_complete` with `node: "Task_Enact"`.
- next: → `Task_Review` (Independent QA: does the change do what was decided?)

### 12. Independent QA: does the change do what was decided? (`Task_Review`)

- Who: the `Enactor` lane (role `authoring-agent`).
- What: By someone who did not make the change (public-comment-change's QA gate, generalised).
- Record it: `workflow_complete` with `node: "Task_Review"`.
- next: → `GW_QaPassed` (QA passed?)

### Decide — QA passed? (`GW_QaPassed`)

- Call `workflow_complete` with `node: "GW_QaPassed"` and `outcome` set to the label that holds:
  - «failed» → `Task_Enact` (Enact on a branch; the PR cites the record)
  - «passed» → `Task_Incorporate` (On merge: close as enacted, and every grouped record with it)

### 13. On merge: close as enacted, and every grouped record with it (`Task_Incorporate`)

- Who: the `Enactor` lane (role `authoring-agent`).
- Record it: `workflow_complete` with `node: "Task_Incorporate"`.
- next: → `End_Closed` (Enacted (closed))

## Done — Enacted (closed) (`End_Closed`)

- The instance completes here. `workflow_next` then reports nothing enabled — that, not this line, is the record of completion.
