---
name: implement-spec
description: "Implement the result of /to-spec and /to-tickets in code."
disable-model-invocation: true
---

You have been provided a spec. This spec should have tickets associated with it, describing how to implement the spec.

The issue tracker should have been provided to you. If not, tell the user to run `/setup-matt-pocock-skills`.

The goal is the entire spec implemented on a single **integration branch**, with every ticket resolved the way the issue tracker closes work.

The tickets are not a list of steps. They are a **task graph** with blocking relationships between them. This means there is always a **frontier** of tickets which are ready to be grabbed. A ticket labelled for a human (`ready-for-human`), or blocked by one, is never on the frontier: it stays open for the user.

Delegate all hands-on work, including debugging, to subagents, each started with a fresh context window.

Communication to and from subagents should be sparse. Communicate primarily through **context pointers**: to the spec, tickets, research notes, and previous commits. Don't duplicate information already available via pointers.

Keep one **notes directory** for the run, outside the repo and readable by every subagent. It holds the brief every implementer shares (rules of the repo and the user's machine that no ticket states) and a note per ticket. Each implementer reads the notes before starting and leaves what a later ticket must know: names, paths and functions it created, and where it departed from its ticket.

**Implementer subagents** should be run in the background where possible for maximum concurrency.

## Steps

1. Read the spec and tickets to understand the task graph.

2. (optional) Explore with one `scout` subagent per ticket, run in parallel. Give each its ticket and the spec as references, the other tickets of this run as its sibling tickets, and the path of its ticket's note in the **notes directory** to write its brief to. Then read the briefs' sections on ground shared with sibling tickets: tickets that change the same functions run one after another, and you hand out the number of every new numbered file (a migration, a decision record) in the shared brief. This lets **implementer subagents** focus on implementation rather than exploration.

3. Create the integration branch, checked out in a worktree of its own: never in a checkout that a live install or skill link points into, since every merge changes what that install runs. If the issue tracker closes work through PRs, or the user asks for one, open a draft PR after the first merge in step 5 (a branch with no commits ahead of main can't open one), marked as closing every ticket it builds, and the spec when no ticket is left open for the user.

4. Use a fresh **implementer subagent** for each ticket, each in its own worktree on its own branch. Each implementer subagent:
   - confirms its worktree is based on the integration branch before starting, and resets onto it if not;
   - calls the Skill tool with `tdd` to build the ticket, and shows in its report every new test failing on the integration commit it started from, with the repository's own check for that where it has one;
   - puts the ticket reference in every commit message;
   - merges the integration branch tip into its own branch;
   - calls the Skill tool with `code-review`. Fixed point: the integration commit it just merged. Spec source: this ticket. Context: the parent spec and its other tickets, passed as references. Scope: judge the diff against this ticket, flag anything that contradicts the spec or gets in the way of another ticket, and treat work belonging to other tickets as out of scope;
   - commits a fix for every finding that cites a written rule (the repository's documented standards, its decision records, or the user's instructions) and for every bug claim it reproduced, or reports the finding as one needing the main session's decision; it rejects only bug claims that did not reproduce and judgement-call smells no written rule backs, and reports each rejection with its reason;
   - merges the integration branch tip again if it moved, then reports done.

5. Once an **implementer subagent** completes, merge its work to the integration branch with a **merger subagent**.

6. Re-read the spec's tickets and their blocking relationships from the issue tracker: tickets can be added during the run. If the **frontier** changed, kick off more **implementer subagents** to work on the new tickets. This allows for maximum concurrency.

7. Once all tickets are complete, call the Skill tool with `code-review` on the integration branch, against the whole spec. Pass every finding the implementers rejected, with its reason, for the review to judge again. Ask it to also check across tickets: the same logic written by more than one ticket, pieces that don't fit together, and spec requirements no ticket covered. Fix all issues raised by the code review in a single fresh **implementer subagent**.

8. If a draft PR exists, rewrite its body (keeping the closing references), comment the code review's reports on it and mark it ready for review. Otherwise, resolve each ticket the way the issue tracker closes work, and report the integration branch.

9. Clean up all **implementer subagent** worktrees.
