# Bundle

A bundle adds no requirement of its own. The request's words on what the tickets share, and the tickets it names, are the only sources: every sentence of the bundle restates one of them.

## Process

1. Read each named ticket in full, comments included.

2. Put the tickets in build order: a blocker before the ticket it blocks, otherwise the order the request gave.

3. Write the bundle using the template below, then publish it to the project issue tracker, titled `bundle: <what the tickets share, in a few words>`. Apply the `ready-for-agent` triage label. Add the `bundle` label, creating it if the tracker lacks it.

4. Attach each ticket to the bundle as a sub-issue (tracker doc's operation), keeping its body, labels and blockers as they are.

<bundle-template>

## Why these go together

One or two sentences on what the tickets share (the blocker chain, or the files), from the request.

## Tickets, in build order

1. The ticket's reference and title, then one line on what it delivers.

## Requirements

This bundle has none of its own. Each sub-issue's acceptance criteria are the whole requirement: a review of the build against this bundle is a review against its sub-issues.

## Out of Scope

Anything no sub-issue of this bundle asks for.

</bundle-template>
