---
name: swarm-status-report
description: >
  Write a read-only status snapshot of a multi-agent swarm for a person: a
  header with local and UTC time and one line on whether anything needs them,
  then fixed tables (merge queue and host health, needs you, active writer
  lanes, landed since last report, new measured results, accuracy position,
  work items and milestones, held or stalled PRs, idle or queueable). Every
  thread, PR and work item is a link, and every work item links back to its
  source on the forge. Measures live state first; merges, closes and edits
  nothing.
user_invocable: true
allowed-tools: Read, Grep, Glob, Bash
---

# Swarm status report

- [1. When to use it, and what it is not](#1-when-to-use-it-and-what-it-is-not)
- [2. Read live state first](#2-read-live-state-first)
- [3. The report, section by section](#3-the-report-section-by-section)
- [4. Links](#4-links)
- [5. Rules](#5-rules)
- [6. Template](#6-template)

## 1. When to use it, and what it is not

Use it when a person asks "where is the swarm", on a scheduled status update,
or before a handover. It produces one snapshot a person can read cold, on a
phone, without opening any worker session.

It is **read-only**. It merges nothing, closes nothing, claims nothing, and
writes no work item. A report that also acts is two jobs, and the person
cannot tell which line is a measurement and which is a side effect.

It is not the supervisor loop. [`swarm-monitor`](swarm-monitor.md) runs the
swarm and its §3 states the two-table contract for the monitor's own
check-ins. This skill is the fuller snapshot any session may run. Its
Table 1 carries the same facts as the monitor's Table 1 (queue counts, default
branch head, host headroom); its Tables 2 and 3 carry the per-lane facts of the
monitor's Table 2, split by whether the person is needed. When a status file is
kept for the swarm (for example a `status.md` in a shared folder), the report
and that file are written from the same reading and must agree; if they
disagree, the newer measurement wins and the other is corrected.

## 2. Read live state first

Measure before writing a single row. Never fill a row from memory, from an
earlier report, or from a work item's title.

| Fact | Where it comes from |
|---|---|
| Open PRs, draft or ready, labels, head SHA | the forge API for each repository in scope |
| Default branch head and what merged since the last report | `git fetch` of the default branch; the merged PR list for the window |
| Merge guard and validator state | the guard's own output on the default branch (counts, not adjectives) |
| Host resources | CPU load, resident and swap/compressed memory, free disk on `/`, for a host the swarm shares. When workers run in separate hosted sessions, there is no shared host: write `not applicable: hosted sessions` rather than measuring the reporting session's own container |
| Threads or sessions and their stage | the coordinator's thread list; each thread's latest message |
| Work items and milestones | the mounted work-plan store (`beans list --json`), read on the store's branch, not a stale copy |
| Accuracy position | the project's declared scorecard on the default branch (for example an `ACCURACY.md` file or a status witness); the report names the file it read |
| Measured results | the witness, probe output or PR body that produced the number, with its before value |

If a source cannot be read, say so in the row (`not measured: <reason>`). An
empty cell reads as "nothing there", which is a claim you did not measure.

## 3. The report, section by section

Order is fixed, so a person who reads many reports finds the same thing in the
same place. Omit a section only when it is empty, and then say so in one line.

**Header.** Title with the swarm or project name; the snapshot time in the
person's local time zone **and** UTC; one sentence saying whether anything
needs the person, and how many items. If nothing does, say "Nothing needs you."

**Table 1 — Merge queue and host health.** Columns `Metric | State | Notes`.
Rows: PRs merging now (and by whom); default branch head SHA and how many PRs
merged since the last report; merge guard / validator counts, including
anything outside its boundary; open PRs ready, draft and held; host CPU,
memory and disk.

**Table 2 — Needs you.** Columns `Thread | PR | Work item | Action`, thread
link first. One row per decision or tap the person owes, with one concrete
action ("merge #N", "choose A or B on the card in that thread"). This table
comes before the working lanes, because it is the reason the person opened the
report.

**Table 3 — Active writer lanes (working now).** Columns
`Thread | Branch or PR | Work item(s) | Live stage`, thread link first. One row
per session that is writing. "Live stage" is what it is doing now, in plain
words, with a progress figure where one exists, never a worker tag.

**Landed since last report.** One line per merged PR: link, what it delivered
in plain words, and the verification it carried.

**New measured results.** Columns `Result | Before | After | Label`. The label
is one of: *zero-fit* (derived, no fitted input), *conditional* (holds given a
named conjecture or hypothesis, which is named), or *negative* (the route does
not reach the target, with its scope). Negative results are listed with the
same prominence as positive ones. A number chosen because it matches a
measurement is never presented as derived.

**Accuracy position.** Columns `Item | State`. One row per tracked target:
its current value and error, and whether it is derived, conditional or open.
Read from the project's declared scorecard, and name that file under the table.

**Work items and milestones.** One line of counts per open milestone or epic
(done / active / queued). Flag any count that was not refreshed this reading
as stale, with the time it was last read.

**Held or stalled PRs.** Columns `PR | State | Last activity | Owner or thread
| Why held`. A held PR names who holds it; a stalled draft names its last
commit date.

**Idle or queueable.** Work that could start now: stalled drafts with no live
thread, unclaimed work items whose dependencies are met. One line each, with
the link and the first step.

## 4. Links

Every thread, PR, issue and work item in the report is a link. A bare number
or identifier is not acceptable, because the person cannot follow it.

- **Thread:** the link the host gives for that thread, with the thread's title
  as the link text.
- **PR or issue:** the forge URL, with `#N` and a few words as the link text.
- **Work item:** link back to its **source on the forge**. If the work item
  names an issue, link the issue. Otherwise link the work item's file on the
  branch that holds the work-plan store:
  `https://github.com/<owner>/<repo>/blob/<store-branch>/<store-path>/<file>`,
  where the branch and path come from the store's declaration, not from memory.
- Keep each URL under 150 characters; if a branch name makes it longer,
  address the file by commit SHA instead.

## 5. Rules

1. Read live state first (§2). Every figure in the report was measured in this
   reading or carries the time it was read.
2. Read-only. Merge, close, claim and edit nothing.
3. Tables, not cards. A decision the person owes is a row in Table 2 that names
   the thread where the card lives; the report itself asks nothing.
4. Times in the person's local time zone, with UTC alongside in the header.
5. No internal shorthands: no worker tags, no bare PR ranges, no unglossed
   identifiers (see [`swarm-monitor`](swarm-monitor.md) §3, rule 1).
6. A measured or empirical value never enters a formal proof or a "derived"
   label. Comparison to measurement is reported as a comparison.
7. Short: no narration of how the report was gathered.

## 6. Template

```markdown
# <Swarm or project> status — <local time> (<UTC time>)

<One sentence: N items need you, or "Nothing needs you.">

## 1. Merge queue and host health
| Metric | State | Notes |
|---|---|---|
| PRs merging | <n> | <which, by which thread> |
| Default branch head | <sha> | <n> merged since <last report time> |
| Guard / validator | <counts> | <outside-boundary count> |
| Open PRs | <ready> ready, <draft> draft, <held> held | |
| Host | load <x>, mem <y>, disk <z> free | |

## 2. Needs you
| Thread | PR | Work item | Action |
|---|---|---|---|
| [<title>](<thread link>) | [#N](<url>) | [<id>](<source url>) | <one action> |

## 3. Working now
| Thread | Branch or PR | Work item(s) | Live stage |
|---|---|---|---|

## Landed since last report
- [#N](<url>) — <what it delivered>; <verification>.

## New measured results
| Result | Before | After | Label |
|---|---|---|---|

## Accuracy position
| Item | State |
|---|---|

## Work items and milestones
<milestone>: <done> / <active> / <queued> (read <time>; stale if older)

## Held or stalled PRs
| PR | State | Last activity | Owner or thread | Why held |
|---|---|---|---|---|

## Idle or queueable
- [<item>](<url>) — <first step>.
```
