---
name: rubric-diverse-cases
description: 'Use when: creating diverse examples, rubric test cases, edge cases, scenario coverage, originality examples, evaluation examples. Guides users to create varied cases to test if the rubric generalizes well.'
argument-hint: 'Provide the rubric draft and target task type'
---

# Rubric Diverse Cases

## Purpose
Build a varied set of evaluation cases to test the rubric against normal cases, edge cases, tricky prompts, and different acceptable styles. This prevents the rubric from overfitting to a single example.

## When to Use
- A rubric draft is ready and needs validation across scenarios.
- The user wants to express abstract qualities using concrete cases.
- The rubric evaluates subjectivity, aesthetics, or originality that rely on examples.

## Workflow
1. Ask for the task type, target audience, and realistic input ranges.
2. Create cases along multiple axes: easy/hard, common/edge, short/long, vague/specific, high/low risk, diverse styles.
3. Include cases that should score highly, as well as cases that expose known anti-patterns.
4. Define what a strong output should demonstrate for each case (without writing the full ideal answer).
5. Map each case to the rubric dimensions it tests.
6. Note warning signs for weak outputs.
7. Remove duplicate cases that test the exact same boundaries.

## Case Pattern
```markdown
## Case: [Name]
Prompt: [input to evaluate]
Tests: [rubric dimensions]
Strong Output Should: [observable expectations]
Weak Output Warning Signs: [failure modes]
Notes: [optional]
```

## Completion Criteria
- Cases cover diverse real-world scenarios, not just happy paths.
- Every major rubric dimension is tested by at least one case.
- Cases include negative/vague contexts to test rubric generalization.

## Next Step
Use `rubric-goal-feature-iteration` to test the rubric in a multi-round Critic/Actor loop.
