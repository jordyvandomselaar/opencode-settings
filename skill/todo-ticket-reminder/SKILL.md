---
name: todo-ticket-reminder
description: Enforce linking future-work TODOs to tracked tickets with a provided Jira title and description.
compatibility: opencode
metadata:
  audience: developers
  workflow: hygiene
---

# TODO Ticket Reminder

Ensure TODO comments that defer work to future tickets include a reminder to create the ticket and add the ticket link.

## What I do

- Detect TODOs that mention future tickets or follow-up work
- Require a reminder to create the ticket and link it in the comment
- Provide a Jira ticket title and description for the user

## When to use me

Use this whenever writing TODO comments that defer work to a future ticket.

## Core rule

When writing a TODO that references future work, you must:

1. Remind the user to create the ticket
2. Remind the user to add the ticket link in the comment
3. Provide a Jira ticket title and description

## Example reminder

When adding a TODO comment, include a reminder like:

- "Create a Jira ticket for this TODO and add the ticket link to the comment."

Then provide a ticket draft:

**Jira Ticket Title**: <short title>

**Jira Ticket Description**:
<one-paragraph description of the deferred work, scope, and acceptance criteria>
