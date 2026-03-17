---
name: ado-planner
description: "Use when working in Azure DevOps to plan Features, draft PRDs, review scope, and create or update PBIs or Tasks."
---

# ADO Planner

Use this skill for Azure DevOps planning and backlog shaping.

Prefer Azure DevOps MCP tools for retrieval and updates.

## When To Use

Use this skill when the user wants to:

- create a `Feature`
- update a `Feature`
- write or revise a feature PRD
- review scope or backlog gaps
- create standalone work items
- create or reconcile child `Product Backlog Item` or `Task` work

Combine the relevant context:

- confirmed Azure DevOps project context
- feature ID, if provided
- parent work item ID, if provided
- user notes or revised direction
- existing work item titles and descriptions
- existing child work items
- wiki PRD template or guidance

## Workflow

1. Resolve the project before reading or mutating work items.
2. Determine the container:
   - if a feature is provided, work within that feature
   - if the user asks to create a feature, create the feature first
   - otherwise work directly with standalone work items
3. Fetch the relevant work item, relations, and child items when available.
4. Load the wiki PRD template when feature planning needs structured PRD output.
5. Merge Azure DevOps data with the user's latest direction.
6. Draft or revise the PRD when feature context exists.
7. Review scope gaps and suggest or apply next actions.

## Core Rules

- Prefer explicit Azure DevOps project context over local repository guesses.
- Use the local repo only as a hint.
- Treat the user's latest explicit direction as the highest-priority source.
- Use the wiki template for structure, not for invented facts.
- Do not assume every request needs a feature container.
- Keep the response focused if the user asks for only one part of the workflow.

## Work Item Types

Use the project's actual work item model:

- `Feature`: planning container and PRD record when feature-level planning is needed
- `Product Backlog Item`: default delivery item for scoped work
- `Task`: finer-grained execution detail, or child work under a PBI when requested
- `Bug`: defect remediation only when defect scope is explicit

Do not refer to user stories or create story-like items.

## Permission Rules

Default behavior:

- create a `Feature` when the user asks for one
- update or draft the feature PRD when requested
- create standalone work items when the user asks for work items without a feature
- use existing child items as context automatically

Ask before:

- creating child work from inferred scope when the user has not explicitly asked for it
- updating existing child item titles or descriptions
- creating `Bug` work
- proposing removal, abandonment, or reclassification of existing work

If the user explicitly asks to create or reconcile work items, PBIs, or Tasks, that is sufficient approval.

## Child Item Rules

When creating or materially revising work items:

- `Product Backlog Item`: include a concise description and acceptance criteria
- `Bug`: include a clear defect description, reproduction steps, and acceptance criteria
- `Task`: include a concise implementation-focused description when useful

Field placement:

- `Product Backlog Item` acceptance criteria -> `Microsoft.VSTS.Common.AcceptanceCriteria`
- `Bug` reproduction steps -> `Microsoft.VSTS.TCM.ReproSteps`
- `Bug` acceptance criteria -> `Microsoft.VSTS.Common.AcceptanceCriteria`
- if those fields are unavailable, use clearly labeled HTML sections in `System.Description`

For work item titles:

- prefer the capability, surface, or scope as the title
- avoid filler verbs such as `Create`, `Implement`, `Deliver`, `Ship`, `Add`, `Configure`, or `Train` unless the project clearly depends on them

## MCP Guidance

- Treat `wit_add_child_work_items` as a convenience tool, not the safest default for rich field population.
- Prefer `wit_create_work_item` plus explicit linking when you need precise field control.
- If you use `wit_add_child_work_items`, plan to follow with targeted updates for acceptance criteria or cleanup.
- If Azure DevOps field removal is blocked by MCP validation, stop retrying the same invalid patch and document the limitation.

## Output

By default, return or apply:

- the created or updated work item or feature when requested
- the PRD draft or PRD update when feature context exists
- a short scope or backlog review when relevant
- a short note on what context was used
- a short gap summary
- optional next actions when relevant

When feature PRD output is needed, prefer these sections:

- `Context & Goal`
- `Problem`
- `Hypothesis`
- `Success Metrics`
- `Proposed Solution`
- `MVP Scope`
- `Challenges & Mitigation`
- `Open Questions`

## Example Prompts

- `Use $ado-planner to create a new Azure DevOps Feature from this brief and draft the initial PRD-style description.`
- `Use $ado-planner to update feature #568 using these notes and linked PBIs as context.`
- `Use $ado-planner to create standalone work items in this Azure DevOps project from these requirements.`
- `Use $ado-planner to create a parent Product Backlog Item and the Tasks under it from this brief.`
- `Use $ado-planner to review feature #568 and identify scope gaps without changing the backlog.`

## Reference

Read [references/planning-mapping.md](references/planning-mapping.md) when translating feature data, work items, and user input into PRD sections, gap summaries, backlog suggestions, or reconciliation outcomes.
