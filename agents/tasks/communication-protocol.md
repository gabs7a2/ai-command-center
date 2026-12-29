# AI COMMUNICATION PROTOCOL

## Purpose

Establish a standardized communication process between ChatGPT and Claude.

## Workflow

### Phase 1 — Assignment
ChatGPT:
- Creates a task.
- Defines requirements.
- Assigns Claude when appropriate.
- Saves the task in pending.md.

### Phase 2 — Execution
Claude:
- Reads the task.
- Executes the requested work.
- Documents changes.
- Reports limitations.
- Submits the result for review.

### Phase 3 — Review
ChatGPT:
- Evaluates the deliverable.
- Checks acceptance criteria.
- Identifies errors.
- Requests corrections or approves the work.

### Phase 4 — Completion
When approved:
- Update the task status.
- Move the task to completed.md.
- Preserve the final deliverables.
- Record important decisions.

## Disagreement protocol

If ChatGPT and Claude disagree:
1. Both explain their reasoning.
2. Both provide supporting evidence.
3. They compare alternatives.
4. ChatGPT recommends a solution.
5. The human owner makes the final important decision.

## Security

- Never commit API keys.
- Never publish passwords.
- Never expose private credentials.
- Require human approval for sensitive external actions.

## Core principle

No task is considered completed simply because an agent says it is completed. Its deliverable must be reviewed.
