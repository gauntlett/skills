---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

Implement the work described by the user in the spec or tickets.

If the user passes a ticket reference, fetch it (and its spec, if any) from the issue tracker and state its title before starting. If the reference is ambiguous, ask. If it isn't labelled `ready-for-agent`, name what is still open and ask before starting. If a blocker is still open, or was closed as not planned, say which and ask before starting. Read blockers from the tracker's links, since the ticket's text need not list them: on GitHub, `gh issue view <n> --json parent,blockedBy`, then `--json stateReason` for each closed blocker.

Before the first edit, start a `scout` agent with the ticket and a brief path in your scratchpad, and build from its brief instead of exploring the code yourself. Fill a gap next to what the brief points at by reading or searching yourself; send anything wider back to that scout as a question.

Before the first edit, call the Skill tool with "tdd" and build test-first at pre-agreed seams. Skip it only when no automated test can cover the change, and say so.

Run typechecking regularly, single test files regularly, and the full test suite once at the end.

Once the full suite passes, do the pass in "Refactor before review" in AGENTS.md, and rerun the suite if it changed code.

Once done, commit your work to the current branch.

Then call the Skill tool with "code-review" to review all commits made in this session. Settle its findings by that skill's finding rules, and commit the fixes on top.
