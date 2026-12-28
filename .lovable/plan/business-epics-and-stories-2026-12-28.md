# Business Epics and Stories

## Outcome

Create `docs/BUSINESS_EPICS_AND_STORIES.md` as a product-facing Markdown backlog that combines what the current project implements with the features requested in the conversation. Deduplicate repeated requests and show the implementation status of every story.

## Plan

1. Inventory the current product from its routes, hotel and admin logic, existing feature-audit documents, and relevant data/security definitions. Use current code as the source for implementation status; prior assistant summaries are not proof that a feature works.
2. Review the project conversation's user requests, group them into business epics, consolidate repeated requests, and let newer requirements replace older conflicting behavior. Keep requested-but-unverified work visible rather than presenting it as shipped.
3. Write one Markdown document with an overview, status legend, stable epic/story IDs, user-story statements, concise acceptance criteria, status, and code/document evidence paths where applicable. Include cross-cutting mobile/usability, access/security, and reporting needs where they affect business workflows.
4. Add a closing overview of implemented capabilities, partial or known-gap stories, requested items not found in the current code, and superseded requests. Check that the coverage is traceable to both the source inventory and the user-request history.

## Status labels

- **Implemented** — supported by current code evidence.
- **Partially implemented** — only part of the requested behavior is evidenced.
- **Implemented with known issue** — present, with a specific limitation or caveat.
- **UI only / Backend only** — evidence exists on only one side of the user workflow.
- **Requested / not found** — requested in the conversation but not evidenced in current code.
- **Needs runtime verification** — code does not establish the real deployed/runtime behavior.
- **Superseded** — an earlier request was replaced by a later conflicting requirement; retain it only as traceability, not as the current acceptance criteria.

## Technical details

- Deliverable: `docs/BUSINESS_EPICS_AND_STORIES.md`.
- No application code, database data, or schema changes.
- Prefer business language; cite relevant source paths without turning the document into a technical implementation audit.
- Do not infer completion from past assistant messages. Mark uncertainty explicitly.