---
name: rubric-human-review
description: 'Use when: conducting human review of a baseline, distilling issues, defining aesthetic standards, failure modes, rubric issues. Guides users to identify defects, preferences, and strong qualities from the baseline.'
argument-hint: 'Provide the baseline output and target task'
---

# Rubric Human Review

## Purpose
Guide the user to manually review the baseline and extract concrete problems, preferences, and expectations. This step translates subjective feelings into observable, citable evidence.

## When to Use
- A baseline output is available.
- User needs to identify what is wrong, missing, excessive, awkward, or off-target.
- User wants to distill personal aesthetics or domain standards into evaluable evidence.

## Workflow
1. Ask for the task, baseline output, target audience, and definitions of success.
2. Review the baseline in passes: accuracy, completeness, utility, tone, structure, constraint adherence.
3. Prompt the user to highlight what is unacceptable, generic, trying too hard, vague, risky, or misguided.
4. Translate each critique into a concrete issue statement linked to baseline evidence.
5. Distinguish between 'objective defects' and 'personal/domain preferences', but record both.
6. Do not create scoring dimensions yet; output only a raw issue inventory.

## Issue Statement Pattern
```markdown
- Issue: [specific problem]
  Evidence: [quote or described behavior from baseline]
  Impact: [why it hurts the target outcome]
  Type: [defect | preference | missing requirement | risk]
```

## Output Format
```markdown
# Human Review Notes

## Task Success Definition

## Concrete Issues

## Personal Or Domain Preferences

## Non-Issues To Preserve

## Open Questions
```

## Completion Criteria
- Each issue is concrete enough for a third-party evaluator to spot.
- Major critiques include direct baseline evidence or examples.
- The review captures both red flags to avoid and positive traits to keep.

## Next Step
Use `rubric-dimensions` to organize the issue inventory into scoring dimensions and scales.
