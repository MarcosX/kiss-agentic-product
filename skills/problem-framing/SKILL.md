---
name: problem-framing
description: Use when exploring product ideas and framing problems before implementation. Covers problem framing, opportunities, and requirements discovery.
---

<HARD-GATE>
Do NOT invoke any implementation skill or take implementation actions until you have framed the problem, identified scope, and the user has approved a problem statement and approach.
</HARD-GATE>

## Anti-Pattern: "This Is Too Simple To Need Framing"
Every product idea benefits from clear framing. A small feature still needs assumptions checked. "Simple" ideas hide unclear needs.

## Skill chain

This skill orchestrates Discover + Define. At each step, decide which specialist applies; let the artifact show the decision:

- Live human interview → `conducting-user-interviews` before the first question
- Existing artifacts or synthesized evidence → `discovering-opportunities` (no interview)
- Testing a risky assumption → `prototyping-concepts`

A step's artifact names the specialist used, or says why none applied. A prototype is a concept test, not an interview; `prototyping-concepts` owns that mode.

## Artifacts

Write these to a short-term plans directory, confirmed gitignored (for example `plans/discovery/`; add it to `.gitignore` if needed):

- `context-notes.md` — step 1 (and step 2 mode/questions when no human source)
- `interview-notes.md` — step 2, only when a human is the evidence source
- `opportunities.md` — step 3
- `options.md` — step 4
- `prd-<slug>.md` — step 6, where `<slug>` is the handoff ID (kebab-case)

Use the opportunity fields defined in `discovering-opportunities` (need, job, evidence quote, theme, confidence). When step 2 has no human source, record its resolved or deferred questions in `context-notes.md`. Step 4 records the prototype decision and any learnings in `options.md`. Step 5 is complete when the user approves the problem statement, scope, and chosen approach.

## Workflow

Track these steps before starting. Each step ends with what proves it.

1. **Explore context** — understand domain, users, existing solutions, and constraints. Gather context without jumping to solutions. Write `context-notes.md`. Done when it records the domain, likely users, constraints, and open questions.

2. **Stress-test understanding** — clarify needs vs wants. Probe jobs, context, and pain points. Load the repo glossary `CONTEXT.md` if it exists and resolve terminology conflicts. Pick one evidence mode and record it: live human source → load `conducting-user-interviews` before the first question; existing artifacts only → do not load the interview skill; no evidence yet → record assumptions and open questions. Done when `interview-notes.md` holds quotes and observations for a live human source, or `context-notes.md` names the chosen mode, explains why no human source was used, and lists the questions that remain open.

3. **Find opportunities** — load `discovering-opportunities`. Turn evidence into jobs, needs, and themes in `opportunities.md`, using its five fields and problem-space lenses. Prefer evidence the user supplies; do not fetch external material unless asked. Separate needs from solutions. Done when each opportunity has a need, job, evidence or assumption marker, theme, and confidence.

4. **Propose options** — present 2-3 approaches or opportunity framings with trade-offs and a recommendation in `options.md`. Add one line: `Prototype: yes/no — reason`. Yes when an assumption is unvalidated, would change the chosen approach if false, and can be tested cheaply. When yes, load `prototyping-concepts` and record its learnings and go/no-go decision here. Done when `options.md` carries the options, the prototype line, and any learnings.

5. **Frame the problem** — define problem statement, affected users, constraints, and scope (in/out). Scope is the prioritization mechanism: decide what is in and what is out; do not rank a backlog. Done when the user approves the problem statement, scope, and chosen approach.

6. **Prepare handoff** — create `prd-<slug>.md`; `<slug>` is the handoff ID. Handoff fields, named exactly: Problem Statement, Evidence (discovery evidence), Success Criteria, Prioritized Scope (In/Out), Assumptions & Risks. Keep the remaining PRD template sections, including Solution (chosen approach). Follow AGENTS.md. Done when all five fields are present, other sections retained, and `writing-plans` is named as next step.

**Terminal state**: hand off to kiss-agentic-development's `writing-plans` with the PRD artifact. No implementation skills.
