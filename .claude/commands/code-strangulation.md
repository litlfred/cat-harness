---
description: "Move a backlog across a line that only drains, strangler-style: write the ratchet first, rank the shards with graph-detanglement, move them in small PRs, block only NEW crossings in the merge queue..."
argument-hint: "[what to run it on]"
generated: cat-harness-tools/scripts/gen-skill-commands.ts
---

# /code-strangulation

Run the `code-strangulation` skill. Read [`sdlc/skills/sdlc-core/code-strangulation.md`](../../sdlc/skills/sdlc-core/code-strangulation.md) and follow it.

That file is in the opt-in `cat-harness.sdlc` sub-graph, which a layer that mounts this one
leaves out unless it switches the group on. There, read it upstream: https://github.com/litlfred/cat-harness/blob/main/sdlc/skills/sdlc-core/code-strangulation.md

This command is a pointer, generated from that skill's `user_invocable: true`; the
instructions live in the skill and nowhere else. The same skill is also served as the
MCP prompt `code-strangulation` by the folio-assistant server.

Arguments, if any: $ARGUMENTS
