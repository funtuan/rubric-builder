---
name: rubric-baseline
description: 'Use when: defining rubrics, creating evaluation criteria, establishing baselines, reviewing initial AI outputs, unoptimized results, rubric builder, evaluation rubric. Guides users to run the target task with AI first to save a raw baseline for human review and rubric dimension creation.'
argument-hint: 'Describe the target task you want to evaluate with the rubric'
---

# Rubric Baseline

## Purpose
Establish an unoptimized baseline output before designing a rubric. This baseline serves as raw material for human review, issue distillation, and defining scoring criteria.

## When to Use
- Building a rubric to evaluate AI/Agent outputs.
- Starting a new target task without knowing the AI's default behavior.
- Needing a concrete baseline for human review and issue identification.

## Workflow
1. Ask the user for the target task, context, expected format, and constraints.
2. Format the task into a basic zero-shot prompt without external rubrics, hidden criteria, or coaching.
3. Have the AI/Agent execute the task.
4. Save the exact baseline output and the context needed to reproduce it.
5. Advise the user not to modify the baseline yet to preserve natural failure modes.
6. Provide a neutral summary of the baseline output without scoring it.

## Output Format
```markdown
# Baseline Record
## Target Task
## First-Attempt Prompt
## Baseline Output
## Context And Constraints
## Initial Neutral Summary
```

## Completion Criteria
- A concrete baseline output is created.
- The baseline has not been modified or optimized.
- The task and context are clear enough to proceed to human review.

## Next Step
Use `rubric-human-review` to distill issues from the baseline into an observable issue inventory.
