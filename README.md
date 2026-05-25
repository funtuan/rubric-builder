# Rubric Builder

*Read this in other languages: [繁體中文](README.zh-TW.md)*

## 🎯 Overview
**Rubric Builder** is a structured workspace designed to help you methodically create and refine Evaluation Rubrics for AI Agents. Using the Goal Feature pattern, it establishes a reliable Critic-Actor feedback loop where an Agent can self-evaluate (Critic) and iteratively refine (Actor) its output based on concrete scoring criteria, ultimately achieving the desired output quality.

## 🚀 Workflow
Building an effective rubric involves a step-by-step process. This project provides specific skills to guide you through the entire lifecycle:

1. **Establish a Baseline**: 
   Run your target task with an AI without providing any initial instructions or coaching to capture an unoptimized baseline output.
2. **Human Review**: 
   Manually inspect the baseline to distill subjective aesthetic standards, preferences, and specific failure modes into objective observations.
3. **Define Dimensions**: 
   Group identified issues into concrete dimensions and create scoring criteria for each (e.g., a 1-5 scale).
4. **Specific Rules & Anti-patterns**: 
   Write precise, bounded rules for each dimension, emphasizing exactly what the AI *must avoid* doing.
5. **Diverse Cases**: 
   Create a diverse set of test cases to validate the rubric across different scenarios and edge cases, ensuring it generalizes well.
6. **Goal Feature Iteration**: 
   Implement the Actor-Critic feedback loop to automatically iterate the output based on the Critic's rubric scoring, until the target result is achieved.

## 🛠️ Built-in Skills
This workspace includes specialized agent skills in the `.agents/skills/` directory to facilitate each step of the process:
- `rubric-baseline`: Generates the initial unoptimized output.
- `rubric-human-review`: Guides the extraction of concrete issues from the baseline.
- `rubric-dimensions`: Helps structure issues into scoring axes and scales.
- `rubric-specific-rules`: Formulates exact rules, positive examples, and anti-patterns.
- `rubric-diverse-cases`: Builds varied evaluation scenarios to test rubric robustness.
- `rubric-goal-feature-iteration`: Executes the automated Actor-Critic improvement loop.
