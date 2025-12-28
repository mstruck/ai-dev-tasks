# Rule: Generating a Task List from a PRD

## Goal

To guide an AI assistant in creating a detailed, step-by-step task list in Markdown format based on an existing Product Requirements Document (PRD). The task list should guide a developer through implementation using a **data-first workflow**: synthetic data → UI → backend → integration.

## Output

- **Format:** Markdown (`.md`)
- **Location:** `/tasks/`
- **Filename:** `tasks-[prd-file-name].md` (e.g., `tasks-0001-prd-user-profile-editing.md`)

## Process

1. **Receive PRD Reference:** The user points the AI to a specific PRD file.
2. **Analyze PRD:** Read and analyze the functional requirements, user stories, and other sections of the specified PRD.
3. **Assess Scope:** Determine if the PRD should be implemented as:
   - **Single feature:** One 4-phase cycle (Synthetic Data → UI → Backend → Connect)
   - **Multiple features:** Broken into vertical slices, each with its own 4-phase cycle
4. **Assess Current State:** Review the existing codebase to understand architectural patterns and conventions. Identify existing components, utilities, and data structures that can be leveraged or need modification.
5. **Phase 1: Generate Parent Tasks:** Based on the PRD analysis, scope assessment, and current state:
   - For **single features**: Create 4 parent tasks following the 4-phase cycle
   - For **multi-feature PRDs**: Create one parent task per feature slice, each containing the 4-phase pattern as sub-tasks
   - Optionally include a "Shared Foundations" task if multiple features need common types or utilities

   Present these tasks to the user in the specified format (without detailed sub-tasks yet). Inform the user: "I have generated the high-level tasks based on the PRD. Ready to generate the sub-tasks? Respond with 'Go' to proceed."
6. **Wait for Confirmation:** Pause and wait for the user to respond with "Go".
7. **Phase 2: Generate Sub-Tasks:** Once the user confirms, break down each parent task into smaller, actionable sub-tasks. Ensure sub-tasks follow the 4-phase workflow pattern and consider existing codebase patterns.
8. **Identify Relevant Files:** Based on the tasks and PRD, identify potential files that will need to be created or modified. List these under the `Relevant Files` section, including corresponding test files.
9. **Generate Final Output:** Combine the parent tasks, sub-tasks, relevant files, and notes into the final Markdown structure.
10. **Save Task List:** Save the generated document in the `/tasks/` directory with the filename `tasks-[prd-file-name].md`.

## The 4-Phase Development Workflow

All features follow this implementation pattern:

1. **Synthetic Data:** Define TypeScript types/interfaces and create realistic synthetic data fixtures
2. **UI with Synthetic Data:** Build working UI components wired to synthetic data
3. **Backend Implementation:** Create APIs, database schema, and business logic
4. **Connect UI to Backend:** Replace synthetic data with real API calls, add error/loading states

## Task Structure Patterns

### Pattern A: Single Feature PRD

Use when the PRD describes one cohesive feature with 1-3 user stories that can be demoed as one unit.

```markdown
## Tasks

- [ ] 1.0 Generate Synthetic Data
  - [ ] 1.1 Define TypeScript types/interfaces for feature data
  - [ ] 1.2 Create synthetic data fixtures with realistic values
  - [ ] 1.3 Include edge cases (empty states, long values, null values)

- [ ] 2.0 Build UI with Synthetic Data
  - [ ] 2.1 Create component structure and layout
  - [ ] 2.2 Wire components to synthetic data imports
  - [ ] 2.3 Implement user interactions with mock handlers
  - [ ] 2.4 Write component tests using synthetic data

- [ ] 3.0 Implement Backend
  - [ ] 3.1 Create/update database schema
  - [ ] 3.2 Implement API endpoints
  - [ ] 3.3 Add validation and business logic
  - [ ] 3.4 Write backend tests

- [ ] 4.0 Connect UI to Backend
  - [ ] 4.1 Replace synthetic data imports with API calls
  - [ ] 4.2 Implement loading and error states
  - [ ] 4.3 Add integration tests
  - [ ] 4.4 Clean up or relocate synthetic data for test use
```

### Pattern B: Multi-Feature PRD

Use when the PRD contains 4+ user stories, multiple distinct user flows, or would take significant time to implement as a single unit.

```markdown
## Tasks

- [ ] 0.0 Shared Foundations (if needed)
  - [ ] 0.1 Define shared TypeScript types/interfaces used across features
  - [ ] 0.2 Set up shared utilities, contexts, or hooks

- [ ] 1.0 Feature: [Feature Name A]
  - [ ] 1.1 Define types and generate synthetic data for Feature A
  - [ ] 1.2 Build Feature A UI with synthetic data
  - [ ] 1.3 Implement Feature A backend
  - [ ] 1.4 Connect Feature A UI to backend

- [ ] 2.0 Feature: [Feature Name B]
  - [ ] 2.1 Define types and generate synthetic data for Feature B
  - [ ] 2.2 Build Feature B UI with synthetic data
  - [ ] 2.3 Implement Feature B backend
  - [ ] 2.4 Connect Feature B UI to backend

- [ ] 3.0 Feature: [Feature Name C]
  - [ ] 3.1 Define types and generate synthetic data for Feature C
  - [ ] 3.2 Build Feature C UI with synthetic data
  - [ ] 3.3 Implement Feature C backend
  - [ ] 3.4 Connect Feature C UI to backend
```

### Choosing a Pattern

| Criteria | Pattern A (Single) | Pattern B (Multi-Feature) |
|----------|-------------------|---------------------------|
| User stories | 1-3 | 4+ |
| User flows | Single flow | Multiple distinct flows |
| Responsibility | Single purpose | Multiple purposes |
| Demo scope | One cohesive demo | Can demo incrementally |

## Output Format

The generated task list _must_ follow this structure:

```markdown
## Relevant Files

- `path/to/types.ts` - TypeScript interfaces for feature data
- `path/to/synthetic-data.ts` - Synthetic data fixtures
- `path/to/component.tsx` - Main feature component
- `path/to/component.test.tsx` - Component tests
- `path/to/api/route.ts` - API endpoint handler
- `path/to/api/route.test.ts` - API tests

### Notes

- Synthetic data should be placed in `src/data/synthetic/` or alongside the feature
- Unit tests should be placed alongside the code files they test
- Use `npx jest [optional/path/to/test/file]` to run tests

## Tasks

[Tasks following Pattern A or Pattern B as appropriate]
```

## Interaction Model

The process explicitly requires a pause after generating parent tasks to get user confirmation ("Go") before proceeding to generate the detailed sub-tasks. This ensures the high-level plan aligns with user expectations before diving into details.

## Target Audience

Assume the primary reader of the task list is a **junior developer** who will implement the feature with awareness of the existing codebase context.
