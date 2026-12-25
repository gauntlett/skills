---
name: code-review
description: "Review the changes since a fixed point (commit, branch, tag, or merge-base) along two axes: Standards (does the code follow this repo's documented coding standards?) and Spec (does the code match what the originating issue/spec asked for?). Runs both reviews in parallel sub-agents and reports them side by side. Use when the user wants to review a branch, a PR, work-in-progress changes, or asks to \"review since X\"."
---

Two-axis review of the changes since a fixed point:

- **Standards**: does the code conform to this repo's documented coding standards?
- **Spec**: does the code faithfully implement the originating issue / spec?

Both axes run as **parallel sub-agents** so they don't pollute each other's context, then this skill aggregates their findings. Start every sub-agent with a fresh context window.

The issue tracker should have been provided to you. If not, tell the user to run `/setup-matt-pocock-skills`.

## Process

### 1. Pin the fixed point

Whatever the user said is the fixed point (a commit SHA, branch name, tag, `main`, `HEAD~5`, etc.). If the caller named none: when this session built the change, it is the branch the change merges into; otherwise ask for it.

The diff is `git diff --merge-base <fixed-point>` plus the untracked files (`git ls-files --others --exclude-standard`). List the commits with `git log <fixed-point>..HEAD --oneline`.

Before going further, confirm the fixed point resolves (`git rev-parse <fixed-point>`) and the diff is non-empty. A bad ref or empty diff should fail here, not inside two parallel sub-agents.

### 2. Identify the spec source

When the caller names the spec source (issue references or a path), use it and skip the search below. When this session built the change and there is no ticket, the spec is the user's request plus the plan they approved: paste both in full into the Spec reviewer's prompt, summarise them in the PR body, and skip the search. Otherwise look for the originating spec, in this order:

1. Issue references in the commit messages (`#123`, `Closes #45`, GitLab `!67`, etc.), fetched via the workflow in the tracker doc.
2. A path the user passed as an argument.
3. A spec file under `docs/`, `specs/`, or `.scratch/` matching the branch name or feature.
4. If nothing is found, ask the user where the spec is. If they say there isn't one, the **Spec** sub-agent will skip and report "no spec available".

### 3. Identify the standards sources

Search the repo for every file that documents how code should be written. When `CODING_STANDARDS.md` or `CONTRIBUTING.md` exists, it must be on the list.

On top of whatever the repo documents, the Standards axis always carries the **smell baseline** below: a fixed set of Fowler code smells (_Refactoring_, ch.3) that applies even when a repo documents nothing. Two rules bind it:

- **The repo overrides.** A documented repo standard always wins; where it endorses something the baseline would flag, suppress the smell.
- **A written rule outranks the label.** Each smell is a labelled heuristic ("possible Feature Envy"). A smell that matches a written rule (a repo standard or the user's instructions) is reported as a breach of that rule instead. Like any standard here, skip anything tooling already enforces.

Each smell reads *what it is* → *how to fix*; match it against the diff:

- **Mysterious Name**: a function, variable, or type whose name doesn't reveal what it does or holds. → rename it; if no honest name comes, the design's murky.
- **Duplicated Code**: the same logic shape appears in more than one hunk or file in the change. → extract the shared shape, call it from both.
- **Feature Envy**: a method that reaches into another object's data more than its own. → move the method onto the data it envies.
- **Data Clumps**: the same few fields or params keep travelling together (a type wanting to be born). → bundle them into one type, pass that.
- **Primitive Obsession**: a primitive or string standing in for a domain concept that deserves its own type. → give the concept its own small type.
- **Repeated Switches**: the same `switch`/`if`-cascade on the same type recurs across the change. → replace with polymorphism, or one map both sites share.
- **Shotgun Surgery**: one logical change forces scattered edits across many files in the diff. → gather what changes together into one module.
- **Divergent Change**: one file or module is edited for several unrelated reasons. → split so each module changes for one reason.
- **Speculative Generality**: abstraction, parameters, or hooks added for needs the spec doesn't have. → delete it; inline back until a real need shows.
- **Message Chains**: long `a.b().c().d()` navigation the caller shouldn't depend on. → hide the walk behind one method on the first object.
- **Middle Man**: a class or function that mostly just delegates onward. → cut it, call the real target direct.
- **Refused Bequest**: a subclass or implementer that ignores or overrides most of what it inherits. → drop the inheritance, use composition.

### 4. Spawn both sub-agents in parallel

Each reviewer is a sub-agent unless the user's instructions name another way to run it. Give each reviewer a path for its report: the one the caller named, else one in the scratchpad. Each prompt carries that path and this rule: write the whole report there, and return one line holding the verdict, the number of findings and the path. Issue both sub-agent calls together, in the foreground, and read both files once both have returned. Until both have reported, change and commit nothing in the checkout they are reading, even when a message asks for it: they read files and run checks there.

Pass on what the caller set: its scope (such as "judge against this ticket; work belonging to the spec's other tickets is out of scope") and context references to both sub-agents, and each extra check or earlier finding to the axis the caller names, or to both when it names none.

**Standards sub-agent prompt** should include:

- Both diff commands and the commit list.
- The list of standards-source files you found in step 3, **plus the smell baseline from step 3** pasted in full (the sub-agent has no other access to it).
- The brief: "Report, per file/hunk where relevant, (a) every place the diff violates a documented standard: cite the standard (file + the rule); (b) any baseline smell you spot: name it and quote the hunk; and (c) for the new or changed tests, any empty, constant or inverted implementation that every test in the suite would still pass: name that implementation and the tests you checked. Report a smell that matches a written rule (a repo standard or the user's instructions) under (a), citing that rule; report the rest under (b) as smells. A documented repo standard overrides the baseline. Skip anything tooling enforces."
- When this session built the change: the path of a file in the scratchpad that holds, for each new or changed test, the command and the output of the run that showed it failing, or the words "not shown failing". Write that file before starting the reviewers. Add to the brief: "For a test with a failing run in that file, read the output and confirm that the test's own assertion failed. Break the code and run a test yourself only when the file has no failing run for it, or its output shows another failure."

**Spec sub-agent prompt** should include:

- Both diff commands and the commit list.
- References to the spec (issue numbers or paths). The sub-agent fetches them, and the caller's context references, itself through the workflow in the tracker doc. Paste the spec's contents only when it exists nowhere the sub-agent can fetch, such as a spec written only in the conversation.
- The brief: "Report: (a) requirements the spec asked for that are missing or partial; (b) behaviour in the diff that wasn't asked for (scope creep); (c) requirements that look implemented but where the implementation looks wrong. Quote the spec line for each finding."
- When the PR closes a spec or bundle whose other tickets merged earlier: a reference to that spec or bundle, and the instruction to check every requirement of it against the code as it stands, not only the diff. For a bundle, those requirements are the acceptance criteria of all its tickets, closed ones included.

If the spec is missing, skip the Spec sub-agent and note this in the final report.

### 5. Aggregate

Present the two reports, read from their files, under `## Standards` and `## Spec` headings, verbatim or lightly cleaned. Do **not** merge or rerank findings, because the two axes are deliberately separate (see _Why two axes_).

End with a one-line summary: total findings per axis, and the worst issue _within each axis_ (if any). Don't pick a single winner across axes: that's the reranking the separation exists to prevent.

## Finding rules

When you are building the change under review, settle every finding by these rules, whatever grade the reviewer gave it ("judgement call", "optional", "low priority"). Whether a problem predates the change does not matter; only whether the diff touches that code does. When the user asked only for a review, report and stop.

- **Fix**, in the code under review: a requirement that is missing, partial or wrong; behaviour the diff added that neither the ticket, the spec nor the user's instructions ask for (remove it); a breach of a written rule (the repository's documented standards, its decision records, or the user's instructions); a bug claim you reproduced; an empty, constant or inverted implementation that every test in the suite would still pass; a smell no written rule backs that would make the next change to this code harder or riskier, when the fix stays within code the diff touches.
- **Reject**, and report with the reason: a bug claim that did not reproduce; a finding that the code, a command's output, or a quote from the spec, the ticket, a written rule or the user shows is false (cite it); and a smell no written rule backs that is only a matter of taste.
- **Leave**, unfixed and reported: a bug in code the diff did not change, a smell that is real but needs a wider rework (name the rework), a conflict with the spec or another ticket, and anything no rule here covers. A sub-agent leaves these to the session that started it; the main session decides them.

When the fixes change behaviour or restructure code beyond renames and comments, and no later review will cover them, run this skill once more: the commit this review saw is the fixed point, and only those fixes are in scope. Settle those findings with no further review: fix a smell no written rule backs only when a rename or comment settles it, and leave the other real ones.

## Why two axes

A change can pass one axis and fail the other:

- Code that follows every standard but implements the wrong thing → **Standards pass, Spec fail.**
- Code that does exactly what the issue asked but breaks the project's conventions → **Spec pass, Standards fail.**

Reporting them separately stops one axis from masking the other.
