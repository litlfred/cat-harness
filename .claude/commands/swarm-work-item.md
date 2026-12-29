---
description: "One handover work item per live swarm, all under ONE swarm-management milestone. The swarm manager opens it when the swarm starts, keeps it as the swarm's handover document, and pushes it to the wo..."
argument-hint: "[what to run it on]"
generated: cat-harness-tools/scripts/gen-skill-commands.ts
---

# /swarm-work-item

Run the `swarm-work-item` skill. Read [`sdlc/skills/sdlc-core/swarm-work-item.md`](../../sdlc/skills/sdlc-core/swarm-work-item.md) and follow it.

That file is in the opt-in `cat-harness.sdlc` sub-graph, which a layer that mounts this one
leaves out unless it switches the group on. There, read it upstream: https://github.com/litlfred/cat-harness/blob/main/sdlc/skills/sdlc-core/swarm-work-item.md

This command is a pointer, generated from that skill's `user_invocable: true`; the
instructions live in the skill and nowhere else. The same skill is also served as the
MCP prompt `swarm-work-item` by the folio-assistant server.

Arguments, if any: $ARGUMENTS
