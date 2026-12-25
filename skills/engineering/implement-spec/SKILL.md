---
name: implement-spec
description: "Implement the result of /to-spec and /to-tickets in code."
disable-model-invocation: true
---

You have been provided a spec. This spec should have tickets associated with it, describing how to implement the spec.

The issue tracker should have been provided to you. If not, tell the user to run `/setup-matt-pocock-skills`.

The goal is the entire spec implemented on a single **integration branch**, with every ticket resolved the way the issue tracker closes work.

The tickets are not a list of steps. They are a **task graph** with blocking relationships between them. This means there is always a **frontier** of tickets which are ready to be grabbed. A ticket is on the frontier only when it is marked `ready-for-agent` and every blocker is closed as completed or merged into the integration branch. When a blocker was closed as not planned, ask the user whether the ticket still stands. A ticket marked anything else, or blocked by something this run will not build, stays open for the user.

Delegate all hands-on work, including debugging, to subagents, each started with a fresh context window. The merge script of step 6 is the exception: run it yourself.

Communication to and from subagents should be sparse. Communicate primarily through **context pointers**: to the spec, tickets, research notes, and previous commits. Don't duplicate information already available via pointers.

Keep one **notes directory** for the run, inside the integration worktree of step 3: at the path the project's instructions name, otherwise `docs-working/implement-spec/<spec>/`. Every subagent reads and writes it through its absolute path, so all of them see one copy. Each merge in step 6 commits what changed in it, so it is pushed with the integration branch and a run can be resumed on another machine. Keep secrets and anything copied from an environment file out of it. It holds:

- `shared.md`, the brief every implementer shares: rules of the repo and the user's machine that no ticket states, the build order, file numbers and helper owners set in step 4, which reviewers run as Codex tasks, for which kinds of review, and in place of the sub-agent or alongside it, when the user's request or the project's CLAUDE.md names Codex for them, and how to use what worktrees share (databases, containers, caches, ports, installed tools): a scratch copy or name prefix of its own, or read-only;
- `<ticket>-scout.md`, the scout's brief for one ticket;
- `<ticket>-notes.md`, what that ticket's implementer leaves for later tickets: names, paths and functions it created, where it departed from its ticket, the findings it rejected with their reasons, and anything unresolved.

Each implementer reads `shared.md`, its own scout brief and the notes of every merged ticket before starting, and rechecks what the brief says about any file changed since the commit it names. It fills a gap next to what the brief points at by reading or searching itself, and sends anything wider to the session that started it, which puts the question to that ticket's scout and passes the answer back.

**Implementer subagents** should be run in the background where possible for maximum concurrency.

## Steps

1. Read the spec and tickets to understand the task graph. Tell the user which tickets stay open for them, and why.

2. When a ticket depends on an outside service or library, send a subagent to read its official documentation and save what the ticket needs, with sources, in the **notes directory**, once step 3 has made it.

3. Create the integration branch in a worktree of its own, from the up-to-date default branch: `git fetch`, then `git worktree add --no-track .claude/worktrees/<name> -b <integration branch> origin/<default branch>` (the local default branch when there is no remote). Merges then never change a checkout that a live install or skill link points into. Move into it with the EnterWorktree tool (`path`) before starting any other subagent: with `worktree.baseRef` set to `head`, each implementer worktree then starts from the integration branch tip (verified against Claude Code 2.1.352). Set it up so the project's checks run there. If the issue tracker closes work through PRs, or the user asks for one, open a draft PR after the first merge in step 6 (a branch with no commits ahead of main can't open one), marked as closing every ticket it builds, and the spec when none of its tickets stays open. Record the notes directory's path in the repository in its body.

   If the integration branch already exists, an earlier run stopped: enter its worktree (recreate it without `-b` if missing), read `git log <default branch>..HEAD` for tickets already merged, find the notes directory at the path the draft PR body records, and finish or discard leftover ticket branches.

4. Scout each ticket on the frontier just before it is built and after its last predecessor is merged, with one `scout` subagent per ticket, run in parallel. When two frontier tickets may change the same ground, scout one first and give its brief to the other's scout, so both name the same order. Give each the integration worktree and its tip commit to read, its ticket and the spec as references, the other tickets about to be built or still being built as its sibling tickets, and the path of its scout brief. Start a background `sleep 1200` with them: when it ends, stop each scout whose brief is still missing and have that ticket's implementer do the scouting itself. Then read the briefs' sections on ground shared with sibling tickets and write in `shared.md`:
   - the build order: two tickets run one after another when both change the same function, test helper, database table or interface, or when one uses something the other adds. Any other shared file holds no ticket back. Send an "unknown" back to its scout to settle first;
   - the number of every new numbered file (a migration, a decision record), and which ticket adds each helper that more than one needs.

5. Use a fresh **implementer subagent** for each scouted ticket whose predecessors in `shared.md` are merged, each in its own worktree on its own branch. Each implementer subagent:
   - confirms its worktree is at the integration branch tip before starting; if not, it creates its branch from that tip with `git checkout -b <ticket branch> <integration branch>`;
   - calls the Skill tool with `tdd` to build the ticket, and shows in its report every new test failing on its assertion: on the integration commit it started from when the code under test exists there, otherwise on the tdd skill's wrong-value placeholder, with the repository's own check for that where it has one;
   - once its tests pass, does the "Refactor before review" pass;
   - puts the ticket reference in every commit message;
   - merges the integration branch tip into its own branch;
   - calls the Skill tool with `code-review`. Fixed point: the integration commit it just merged. Spec source: this ticket. Context: the parent spec and its other tickets, passed as references. Scope: judge the diff against this ticket, flag anything that contradicts the spec or gets in the way of another ticket, and treat work belonging to other tickets as out of scope;
   - settles every finding by that skill's finding rules; the review in step 8 covers these fixes, except for a ticket built after it;
   - merges the integration branch tip again if it moved, runs the project's full check command on its final commit, writes its `<ticket>-notes.md` (when that write is refused, in the scratchpad, naming the path in its report for the main session to copy), then reports done with that commit and the check's closing line as printed.

6. Once an **implementer subagent** completes, decide the findings it left to you and send any fix back to it. Then merge its work to the integration branch yourself, one merge at a time:

   `~/.claude-pocock/scripts/merge-ticket.sh <integration worktree> <ticket branch> <integration branch tip> <commit the implementer reported> '<merge message>' <notes directory>`

   Both commits are ids, such as `git rev-parse` prints. The script merges without fast-forward, commits what changed in the notes directory, pushes when the repo has a remote named `origin`, and prints one line. Act on its exit status and that line:
   - exit 0 with `same tree outside the notes`, and the implementer's report shows the check passing on the commit it reported: the merge is done.
   - exit 0 with `differs outside the notes`, or the report shows no passing check on that commit: before any other ticket starts or merges, a **merger subagent** runs the project's full check command on the merged result. When the check fails, a fresh subagent fixes it, reruns it and pushes.
   - exit 3, `conflict` (the merge aborted): the ticket's implementer merges the new tip into its own branch, resolves the conflicts and repeats its last step.
   - exit 1, `refused` (nothing changed): the line gives the reason. A branch that moved: read its new commits, then run the script again with the commit it is at. An uncommitted file outside the notes: find the subagent that left it, have it committed or removed, and run the script again. `already holds`: look for this ticket's merge in `git log --merges`. When it is there, check that the notes are committed and the branch pushed. When it is not, the ticket branch has no commit of its own: send the ticket back to its implementer.
   - exit 4, `push failed`: the merge and the notes are committed on the local branch only. Get the push through, then act on the line's verdict as for exit 0.
   - exit 2: stderr carries the reason, and the script's header says which messages mean something changed. Before the next merge, reach one of two states: the integration branch back at the commit it was at, or the merge commit on it with the notes committed and the branch pushed.

7. Re-read the spec's tickets and their blocking relationships from the issue tracker: tickets can be added during the run. Return to step 4 for tickets new to the **frontier**, and to step 5 for scouted tickets whose predecessors are now merged. This allows for maximum concurrency.

8. Once no ticket is left on the frontier or being built, call the Skill tool with `code-review` on the integration branch. Fixed point: the default branch. Spec source: the whole spec. Scope: tickets that stay open for the user are out of scope. Give each reviewer a path in the notes directory for its report. Pass each axis its extra work:
   - Standards: the same logic written by more than one ticket, the smells implementers rejected, each with its reason, to judge again, and every conflict resolution of the run, read from `git log --merges --remerge-diff <default branch>..HEAD`;
   - Spec: requirements no ticket covered, pieces that don't fit together, and the bug claims implementers rejected, each with its reason, to judge again.

   A single fresh **implementer subagent** settles the findings by that skill's finding rules. No later review covers its fixes, so it runs the one more review whenever those rules ask for it, before reporting done. Its work is merged as in step 6. Then reconcile the leftovers, where the user's instructions name a skill for it, before step 9: build each ticket it files for this branch through steps 4 to 6, without repeating this step.

9. Delete the notes directory in one last commit and push it: the branch's history keeps the notes, and the default branch never carries them. Run on the new tip whatever the repository requires of a pull request. If a draft PR exists, rewrite its body (with the closing references from step 3 brought up to date, and the last commit that holds the notes), comment the code review's reports on it, confirm its `headRefOid` equals the local integration branch tip, and mark it ready for review. Otherwise, resolve each ticket the way the issue tracker closes work, and report the integration branch.

10. Remove every **implementer subagent** worktree and its branches (the ticket branch and `worktree-agent-*`). Keep the integration worktree until its branch is merged.
