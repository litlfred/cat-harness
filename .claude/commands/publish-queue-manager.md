---
description: "The merge manager's publish-queue sub-lane: while a swarm runs, the members never dispatch a site-publish, preview or paper build themselves; they send a publish request, and this lane dispatches t..."
argument-hint: "[what to run it on]"
generated: cat-harness-tools/scripts/gen-skill-commands.ts
---

# /publish-queue-manager

Run the `publish-queue-manager` skill. Read [`sdlc/skills/sdlc-core/publish-queue-manager.md`](../../sdlc/skills/sdlc-core/publish-queue-manager.md) and follow it.

This command is a pointer, generated from that skill's `user_invocable: true`; the
instructions live in the skill and nowhere else. The same skill is also served as the
MCP prompt `publish-queue-manager` by the folio-assistant server.

Arguments, if any: $ARGUMENTS
