---
name: rubric-specific-rules
description: 'Use when: adding specific rules, examples, anti-patterns, what not to do. Guides users to create concrete rules, edge cases, and positive/negative examples for rubric dimensions.'
argument-hint: 'Provide rubric dimensions and scoring scales'
---

# Rubric Specific Rules

## Purpose
Make rubric dimensions actionable by defining concrete rules, examples, boundaries, and anti-patterns. This helps Critics score consistently instead of relying on vague labels.

## When to Use
- Rubric dimensions and scales exist but are too abstract.
- User wants to emphasize what *not* to do.
- Evaluators need concrete examples for consistent scoring.

## Workflow
1. For each dimension, identify specific behaviors that raise or lower the score.
2. Write anti-patterns in observable language, particularly targeting common baseline failures.
3. Define acceptable ranges, required details, forbidden shortcuts, and edge cases.
4. Add positive examples only if they clarify standards; avoid making one style the only correct answer.
5. Add negative examples to illustrate what to avoid and why it fails.
6. Tag a rule as 'mandatory' only if breaking it severely impacts the score.
7. Remove vague rules that merely repeat the dimension's name.

## Rule Pattern
```markdown
### Dimension: [Name]

Rules:
- Award higher scores when [observable behavior].
- Penalize outputs that [observable failure].
- Do not accept [specific shortcut or vague behavior] as sufficient.

Examples:
- Strong: [brief example and why]
- Weak: [brief example and why]
```

## Completion Criteria
- Rules focus on concrete, observable behaviors in the output.
- Anti-patterns specifically capture recurring failures.
- Examples cover success and failure without enforcing a single visual or writing style.

## Next Step
Use `rubric-diverse-cases` to build diverse scenarios that test if the rubric generalizes.
