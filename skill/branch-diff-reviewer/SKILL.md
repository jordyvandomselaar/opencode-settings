---
name: branch-diff-reviewer
description: Review diffs between two git branches with prioritized issues and concise highlights.
compatibility: opencode
metadata:
  audience: reviewers
  workflow: code-review
---

# Branch Diff Reviewer

Review changes between two branches and produce a prioritized, evidence-based report.

## What I do

- Accept two branch names (source and base)
- Fetch and compare remote branches to scope modified files
- Review only files with real diff hunks
- Evaluate changes against architecture, correctness, performance, and quality criteria
- Report verified issues in a structured, prioritized format

## When to use me

Use this when you need a rigorous code review across two branches. Ask clarifying questions if the branch names or base branch are unclear.

## Required inputs

- `source_branch`: feature branch name (e.g. `feature/x`)
- `base_branch`: base branch name (e.g. `develop`)

## Agent invocation

Invoke the `branch-reviewer` subagent to execute this review. Pass it the `source_branch` and `base_branch` values. The subagent owns all review logic and formatting.

## Usage examples

- `@branch-reviewer feature/x develop`
- "Review branch diff between `feature/x` and `develop` with @branch-reviewer"
