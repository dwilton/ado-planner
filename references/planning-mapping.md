# Planning Mapping

Use this reference to turn Azure DevOps planning context into:

- a concise PRD-style description when feature context exists
- a gap summary
- backlog or work item recommendations

Use it for:

- mapping available context into PRD sections
- creating a new feature description from a brief
- reviewing feature or backlog scope for gaps
- proposing work item additions
- reconciling existing child items to revised scope

## Inputs

- confirmed Azure DevOps project
- feature title or parent work item title
- existing feature or work item description
- child work item titles and descriptions
- PRD template headings from the wiki
- user-provided brief, revised direction, or problem statement

## Context Precedence

When sources conflict, prefer:

1. the user's latest explicit direction
2. confirmed Azure DevOps work item data
3. the existing description
4. the wiki template structure

## PRD Sections

Use these only when feature-level PRD output is needed.

### Context & Goal

- Start from the feature title or parent work item.
- Fold in any new user direction.
- Explain why the work matters now.

### Problem

- `User Problem`: what users or internal teams struggle to do today
- `Business Problem`: operational risk, duplication, poor visibility, slow delivery, or similar impacts supported by the data

### Hypothesis

Use this pattern:

`We believe [change] for [users or teams] will [outcome]. We will know this is true when [observable result].`

### Assumptions

List only assumptions needed to make the plan coherent.

### Success Metrics

- Prefer one completion metric tied to delivered output.
- Add two or three adoption or quality indicators when supported by the context.
- Avoid invented percentages.

### Proposed Solution

- Turn work items into a plain-language summary of the work.
- If there are no existing work items yet, write the solution directly from the available brief.

### MVP Scope

- Include the minimum set of deliverables required to make the work usable.
- If no child items exist, define the smallest plausible delivery slice implied by the brief.

### Challenges & Mitigation

Typical risks include:

- incomplete data or context
- missing artefacts
- low-quality converted content
- adoption risk after rollout
- admin or dependency constraints

### Dependencies

Use only dependencies clearly suggested by the work.

### Open Questions

Use for unresolved scope, cutover timing, retention, reports, automations, or similar unknowns.

## Gap Summary

When useful, summarize gaps in these buckets:

- missing PRD or planning detail
- unclear scope
- missing backlog coverage
- existing items that may need review

## Work Item Suggestions

When proposing or reconciling work items:

- prefer independently understandable, non-overlapping items
- tie each item directly to the MVP
- avoid pure open questions or speculative future work

When reconciling existing items, prefer:

- revise in place when intent is the same
- add new items only for truly missing scope
- flag possible removals as recommendations, not automatic actions

## Reconciliation Outcomes

Classify each existing child work item as one of:

- `still fits`
- `needs update`
- `missing new item`
- `possibly obsolete`

Treat `possibly obsolete` as a review outcome, not a deletion command.

## Tone

- Write plainly.
- Be specific without overcommitting.
- Prefer short paragraphs and compact lists.
- Do not present guesses as confirmed facts.
