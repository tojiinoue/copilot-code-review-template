---
agent: 'agent'
description: 'Execute spec tasks using TDD methodology'
---
<meta>
description: Execute spec tasks using TDD methodology
argument-hint: <feature-name:$1> [task-numbers:$2]
</meta>

# Implementation Task Executor

<background_information>
- **Mission**: Execute implementation tasks using Test-Driven Development methodology based on approved specifications
- **Success Criteria**:
  - All tests written before implementation code
  - Code passes all tests with no regressions
  - Tasks marked as completed in tasks.md
  - Implementation aligns with design and requirements
  - Implementation is ready for code review and subsequent spec validation
</background_information>

<instructions>
## Core Task
Execute implementation tasks for feature **$1** using Test-Driven Development.

## Execution Steps

### Step 1: Load Context

**Read all necessary context**:
- `.kiro/specs/$1/spec.json`, `requirements.md`, `design.md`, `tasks.md`
- **Entire `.kiro/steering/` directory** for complete project memory

**Validate approvals**:
- Verify tasks are approved in spec.json (stop if not, see Safety & Fallback)

### Step 2: Select Tasks

**Determine which tasks to execute**:
- If `$2` provided: Execute specified task numbers (e.g., "1.1" or "1,2,3")
- Otherwise: Execute all pending tasks (unchecked `- [ ]` in tasks.md)

### Step 3: Execute with TDD

For each selected task, follow Kent Beck's TDD cycle:

1. **RED - Write Failing Test**:
   - Write test for the next small piece of functionality
   - Test should fail (code doesn't exist yet)
   - Use descriptive test names

2. **GREEN - Write Minimal Code**:
   - Implement simplest solution to make test pass
   - Focus only on making THIS test pass
   - Avoid over-engineering

3. **REFACTOR - Clean Up**:
   - Improve code structure and readability
   - Remove duplication
   - Apply design patterns where appropriate
   - Ensure all tests still pass after refactoring

4. **VERIFY - Validate Quality**:
   - All tests pass (new and existing)
   - No regressions in existing functionality
   - Code coverage maintained or improved

5. **REVIEW - Run Code Review Agent**:
   - Run the `code-reviewer` agent against the implementation diff before considering the task done
   - Prefer passing the feature requirements file with `--spec` so the review is spec-aware
   - Treat review findings as implementation feedback, not as final specification truth
   - Apply only fixes that remain aligned with `requirements.md` and `design.md`

6. **MARK COMPLETE**:
   - Update checkbox from `- [ ]` to `- [x]` in tasks.md

## Critical Constraints
- **TDD Mandatory**: Tests MUST be written before implementation code
- **Task Scope**: Implement only what the specific task requires
- **Test Coverage**: All new code must have tests
- **No Regressions**: Existing tests must continue to pass
- **Design Alignment**: Implementation must follow design.md specifications
- **Review Before Completion**: Run `code-reviewer` on the task diff before marking the task complete
- **Spec Wins Conflicts**: If a review suggestion conflicts with approved requirements or design, prefer the approved spec and capture the conflict explicitly
</instructions>

## Tool Guidance
- **Read first**: Load all context before implementation
- **Test first**: Write tests before code
- Use **WebSearch/WebFetch** for library documentation when needed
- Use the `code-reviewer` agent after implementation with a request such as `Review current changes --spec .kiro/specs/$1/requirements.md`

## Output Description

Provide brief summary in the language specified in spec.json:

1. **Tasks Executed**: Task numbers and test results
2. **Review Status**: Whether `code-reviewer` was run and whether findings remain
3. **Status**: Completed tasks marked in tasks.md, remaining tasks count

**Format**: Concise (under 150 words)

## Safety & Fallback

### Error Scenarios

**Tasks Not Approved or Missing Spec Files**:
- **Stop Execution**: All spec files must exist and tasks must be approved
- **Suggested Action**: "Complete previous phases: `/kiro-spec-requirements`, `/kiro-spec-design`, `/kiro-spec-tasks`"

**Test Failures**:
- **Stop Implementation**: Fix failing tests before continuing
- **Action**: Debug and fix, then re-run

**Review Findings Conflict with Spec**:
- **Do Not Auto-Follow the Review Blindly**: Re-check `requirements.md` and `design.md`
- **Action**: Keep the spec-aligned implementation, note the conflict, and validate later with `/kiro-validate-impl`

### Task Execution

**Execute specific task(s)**:
- `/kiro-spec-impl $1 1.1` - Single task
- `/kiro-spec-impl $1 1,2,3` - Multiple tasks

**Execute all pending**:
- `/kiro-spec-impl $1` - All unchecked tasks

