---
name: rubric-goal-feature-iteration
description: 'Use when: implementing Goal Feature pattern, Critic/Actor loop, self-scoring, multi-round iteration, rubric scoring, iterative agent improvement. Guides users to score outputs via a Critic and refine them via an Actor.'
argument-hint: 'Provide the final rubric, target task, and candidate output'
---

# Rubric Goal Feature Iteration

## Purpose
Insert the completed rubric into a multi-round Actor/Critic workflow. The Critic scores the current output using the rubric, points out gaps, and the Actor applies fixes until the goal threshold is met.

## When to Use
- User has a rubric and wants an Agent to self-evaluate.
- User is employing the Goal Feature or Actor/Critic workflow.
- User prefers iterative improvement over a one-shot response.

## Workflow
1. Request the final rubric, target task, passing threshold, max iterations, and stop rules.
2. Have the Actor generate or revise a candidate output.
3. Have the Critic score each rubric dimension using concrete evidence from the output.
4. The Critic should list minimal necessary fixes so the Actor doesn't ruin already strong parts.
5. Have the Actor apply fixes specifically based on the Critic's feedback, retaining high-scoring sections.
6. Repeat until the threshold is met, a hard fail is triggered, or max iterations are reached.
7. Output the final result and a concise scoring summary.

## Critic Report Format
```markdown
# Critic Report

## Scores
| Dimension | Score | Evidence | Needed Improvement |
|---|---:|---|---|

## Hard Fail Check

## Priority Fixes

## Continue Or Stop
```

## Iteration Log Format
```markdown
# Iteration Log

## Iteration [N]
Actor Change Summary:
Critic Scores:
Decision: [continue | stop | hard fail]
```

## Completion Criteria
- Every round includes rubric-based evidence, not just general opinions.
- Actor revisions are directly traceable to Critic feedback.
- The process stops based on clear thresholds, limits, or hard fails.

## Output Artifacts
A final compiled result, scoring records per round, lingering risks, and optional feedback for refining the rubric.
