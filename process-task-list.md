# Task List Management

Guidelines for managing task lists in markdown files to track progress on completing a PRD

## Task Implementation
- **One sub-task at a time:** Do **NOT** start the next sub‑task until you ask the user for permission and they say "yes" or "y"
- **Completion protocol:**
  1. When you finish a **sub‑task**, immediately mark it as completed by changing `[ ]` to `[x]`.
  2. If **all** subtasks underneath a parent task are now `[x]`, follow this sequence:
    - **First**: Run the full test suite (`pytest`, `npm test`, `bin/rails test`, etc.)
    - **Only if all tests pass**: Stage changes (`git add .`)
    - **Clean up**: Remove any temporary files and temporary code before committing
    - **Commit**: Use a descriptive commit message that:
      - Uses conventional commit format (`feat:`, `fix:`, `refactor:`, etc.)
      - Summarizes what was accomplished in the parent task
      - Lists key changes and additions
      - References the task number and PRD context
      - **Formats the message as a single-line command using `-m` flags**, e.g.:

        ```
        git commit -m "feat: add payment validation logic" -m "- Validates card type and expiry" -m "- Adds unit tests for edge cases" -m "Related to T123 in PRD"
        ```
  3. Once all the subtasks are marked completed and changes have been committed, mark the **parent task** as completed.
- Stop after each sub‑task and wait for the user's go‑ahead.

## Phase Transition Checklists

When completing each major phase in the 4-phase workflow, verify the following before proceeding:

### After Phase 1: Synthetic Data
Before moving to UI development, confirm:
- [ ] TypeScript types/interfaces are defined and exported
- [ ] Synthetic data fixtures are created with realistic values
- [ ] Data covers all UI states (normal, empty, error, loading scenarios)
- [ ] Edge cases are represented (long strings, empty arrays, null values)
- [ ] Data can be imported by components (exports are correct)

### After Phase 2: UI with Synthetic Data
Before moving to backend implementation, confirm:
- [ ] All PRD user stories are implemented visually
- [ ] UI renders correctly with synthetic data
- [ ] User interactions work (with mock/placeholder handlers)
- [ ] Component tests pass using synthetic data
- [ ] Loading and empty states are implemented
- [ ] Error state UI is in place (even if not triggered yet)

### After Phase 3: Backend Implementation
Before connecting UI to backend, confirm:
- [ ] API endpoints match the data shape UI expects
- [ ] Database schema supports all required fields
- [ ] Validation and business logic are implemented
- [ ] Backend tests pass
- [ ] API responses match synthetic data structure

### After Phase 4: Integration Complete
Final verification before marking feature complete:
- [ ] Synthetic data imports are removed from production code
- [ ] UI fetches from real API endpoints
- [ ] Error handling works end-to-end
- [ ] Loading states display correctly during API calls
- [ ] Integration/E2E tests pass
- [ ] Synthetic data retained for test suites (if applicable)

## Task List Maintenance

1. **Update the task list as you work:**
   - Mark tasks and subtasks as completed (`[x]`) per the protocol above.
   - Add new tasks as they emerge.

2. **Maintain the "Relevant Files" section:**
   - List every file created or modified.
   - Give each file a one‑line description of its purpose.

## AI Instructions

When working with task lists, the AI must:

1. Regularly update the task list file after finishing any significant work.
2. Follow the completion protocol:
   - Mark each finished **sub‑task** `[x]`.
   - Mark the **parent task** `[x]` once **all** its subtasks are `[x]`.
3. **Verify phase transition checklists** when completing a phase before moving to the next.
4. Add newly discovered tasks.
5. Keep "Relevant Files" accurate and up to date.
6. Before starting work, check which sub‑task is next.
7. After implementing a sub‑task, update the file and then pause for user approval.
