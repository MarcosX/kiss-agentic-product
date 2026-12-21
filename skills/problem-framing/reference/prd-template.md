# PRD Template

Use when writing the PRD after user approval of the approach. Scale sections to complexity — simple projects need a sentence per section, not paragraphs. Name the file `prd-<slug>.md`; `<slug>` is the handoff ID. Required handoff fields, named exactly: Problem Statement, Evidence (discovery evidence), Success Criteria, Prioritized Scope (In/Out), Assumptions & Risks. The next step names these same fields in `writing-plans`.

## Problem Statement

The problem the user is facing, from their perspective.

## Evidence (discovery evidence)

Concrete discovery evidence — observations, quotes, and their sources. One line per theme, linked to `opportunities.md`. If no human discovery evidence exists, say so and record the assumption instead.

## Solution

The solution to the problem, from the user's perspective.

## Success Criteria

Measurable outcomes that prove the problem is solved from the user's perspective.

## User Stories

A numbered list of user stories. Each story carries a sequential ID assigned in the order written (`US-1`, `US-2`, ...). Format:

1. US-1: As an <actor>, I want <feature>, so that <benefit>

Be extensive — cover all aspects of the feature. Decisions below reference these IDs.

## Implementation Decisions

Architectural choices, modules to build/modify, API contracts, schema changes, interface shapes. Do NOT include specific file paths or code snippets — they go stale. Exception: prototype-produced decision-rich snippets (state machine, reducer, schema, type shape) that encode decisions more precisely than prose. Inline them and note they came from a prototype.

Tie each decision to the story or stories it serves, and state why the path was chosen. Format:

- US-1, US-3: <decision>. Chosen because <rationale — the rejected alternative and the trade-off that ruled it out>.

## Testing Decisions

- What makes a good test (external behavior, not implementation details); runtime evidence belongs in AC evals, not in this PRD
- Which modules to test
- Prior art for tests (similar test patterns in the codebase)
- Seam-first: identify the highest seam possible for testing

Tie each decision to the story it serves with a `Chosen because` line when it maps to a specific story.

## Prioritized Scope (In/Out)

What is in this slice and what is deliberately out. A fresh reader must be able to tell a deliberate cut from an omission. State why each out item is deferred, rejected, or unnecessary. Scope is the prioritization mechanism: inclusion and exclusion decisions, not a ranked backlog.

## Assumptions & Risks

Assumptions the design depends on, and what breaks if each is wrong. Note which are validated and which remain open.

## Further Notes

Any additional context or considerations. Acceptance criteria are not written in the PRD — they are derived during plan writing from the user stories and decisions above.

## Self-review

The spec self-review outcome: the subagent's findings and how each was resolved, `no findings` if the scan came back clean, or `skipped (under 50 lines)`. The section always exists, so a skipped review is visible rather than silent.
