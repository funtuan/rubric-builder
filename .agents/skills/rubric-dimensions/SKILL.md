---
name: rubric-dimensions
description: 'Use when: Defining rubric dimensions, grouping issues, creating scoring criteria, 1-5 scales, score criteria, evaluation dimensions. Guides users to transform human review issues into repeatable scoring dimensions and scales.'
argument-hint: 'Provide human review notes or issue inventory'
---

# Rubric Dimensions

## Purpose
Transform a raw issue inventory into manageable, repeatable scoring dimensions and scales. Each dimension should represent a distinct quality axis.

## When to Use
- User has human review notes or a list of failure modes.
- User needs a structured scoring system for a Critic or evaluator.
- User wants to establish a 1-5 point (or equivalent) scoring scale.

## Workflow
1. Group issues by affected qualities (e.g., accuracy, formatting, constraints, originality, style).
2. Merge highly overlapping groups; split groups mixing multiple qualities.
3. Name dimensions using observable qualities rather than vague terms (e.g., avoid "good" or "creative").
4. Define scores 1, 3, and 5 for each dimension first.
5. Add scores 2 and 4 only if they provide necessary granularity.
6. Apply weights only if specific dimensions are critical to task success.
7. Note any hard fail conditions that override general scores.

## Scoring Guidelines
- 1 Point: Severely hurts the target outcome or violates core requirements.
- 3 Points: Acceptable but limited, generic, incomplete, or unstable.
- 5 Points: Strongly satisfies the dimension in a concrete, task-aligned way.

## Output Format
```markdown
# Rubric Dimensions

## Dimension: [Name]
Purpose: [what this dimension protects]
Weight: [optional]

| Score | Criteria |
|---|---|
| 1 | |
| 2 | |
| 3 | |
| 4 | |
| 5 | |

## Hard Fail Conditions
```

## Completion Criteria
- Each dimension is independent and observable.
- Scoring criteria are based on output evidence, not evaluator feelings.
- The rubric is concise and easy for a Critic to apply consistently.

## Next Step
Use `rubric-specific-rules` to add concrete rules, boundaries, and examples to each dimension.
