---
name: research-learning-course-designer
description: Create, implement, evaluate, and iteratively improve personalized research learning courses for a learner's project direction. Use when the user asks for a detailed study roadmap, daily todolist, beginner-friendly curriculum, software-only learning plan, paper/lab-aligned learning project, or asks to analyze external feedback and keep improving a learning course or teaching repository.
---

# Research Learning Course Designer

## Purpose

Turn a learner's research direction, supervisor/lab context, background level, time constraints, and available resources into a concrete learning course with daily tasks, outputs, evaluation criteria, and an iteration loop. Prefer plans that can become runnable artifacts: Markdown course docs, notebooks, scripts, small simulations, tests, figures, reports, and review checkpoints.

Use this skill especially when the learner is a newcomer or has an unstable foundation. Keep the course rigorous, but make the first actions executable and confidence-building.

## Core Workflow

### 1. Build Context Before Planning

Read the materials the user provides, such as:

- project README files, existing learning notes, todo lists, reports, and code
- supervisor/lab papers, summaries, documents, and requirements
- user constraints: time span, daily hours, hardware/software access, current background, target deliverables

If the user asks to use current public datasets, recent libraries, or changing external resources, verify with browsing or primary sources. Otherwise, prefer local files and provided context.

When context is thin, ask at most one concise clarifying question. If a reasonable assumption is safe, proceed and state the assumption.

### 2. Convert Research Goals Into Capability Blocks

Map the target research direction into a small set of capabilities. For sensor/AI research, a useful pattern is:

```text
domain papers -> data shapes -> preprocessing -> baselines -> deep models -> evaluation -> migration to the future project
```

For each capability, define:

- what the learner must understand
- what they must run or build
- what artifact proves progress
- how it connects to the future research task

Avoid making "learn everything" plans. Prefer capability blocks that directly serve the user's upcoming project.

### 3. Design The Course Spine

Create a course spine with weeks or phases. Each phase should include:

- goal in plain language
- key concepts
- files/scripts/notebooks to use or create
- expected output
- self-check questions
- "why this matters for the research project"

For a beginner, place basic data handling, visualization, metrics, and simple baselines before neural networks. Do not introduce advanced models before the learner has a way to inspect data and evaluate mistakes.

### 4. Create A Daily Todo List

When the user asks for `todolist.md` or daily tasks, make each day executable:

- one or two runnable commands when relevant
- exact files to open
- concrete observations to record
- a short written reflection prompt
- a visible output such as CSV, PNG, notebook cell, model file, or report paragraph

Use checkbox Markdown. Keep tasks granular enough that a weak-background learner can make progress without guessing the next move.

### 5. Build Runnable Teaching Artifacts When Asked

If the user wants implementation, create or update the learning project, not just prose. Good teaching artifacts include:

- simulated datasets with stable seeds
- simple baselines before complex models
- notebooks for exploration
- scripts that save CSV/PNG outputs
- tests that assert learning claims, not only "does not crash"
- report templates that force interpretation

Keep optional heavy dependencies optional. If a course can run early weeks without PyTorch or similar packages, preserve that path.

### 6. Evaluate Like A Reviewer

When the user provides feedback or asks "what do you think", classify issues before editing:

1. Methodology correctness: leakage, invalid splits, misleading metrics, unproven claims
2. Teaching correctness: beginner confusion, prose-code mismatch, hidden assumptions
3. Engineering reliability: tests, CLI parameters, reproducibility, plotting, dependencies
4. Polish: naming, organization, convenience, visual presentation

Fix in that order. A course that teaches a wrong lesson is worse than a course with rough edges.

For detailed evaluation criteria, read `references/course-evaluation-rubric.md` when doing a review or major revision.

### 7. Iterate From External Critique

When the user pastes an external evaluation:

1. Extract each claim into a short issue.
2. Verify the claim against local artifacts when possible.
3. Decide whether it is a real bug, a teaching gap, a design tradeoff, or out of scope.
4. Implement high-priority fixes.
5. Update docs and todo lists so prose matches code.
6. Run relevant tests or commands.
7. Summarize what changed and what remains optional.

Do not blindly implement every suggestion. Preserve the course's learning arc and the user's constraints.

### 8. Keep Beginner Accessibility Explicit

For zero-foundation or weak-foundation learners:

- define terms before using them heavily
- explain why a command is run, not just what it runs
- include "what file should I look at next?"
- include "what result would be surprising?"
- separate required path from optional advanced path
- avoid implying that a model is "better" without naming the metric and tradeoff

When revising docs, check that a newcomer can answer:

- Where do I start?
- What should I run today?
- What output should appear?
- How do I know whether it worked?
- What should I write down?

## Output Patterns

### Course Plan

Use this structure unless the user requests another format:

```markdown
# Course Title

## Assumptions
## Learning Goals
## Weekly/Phase Plan
## Data And Tools
## Deliverables
## Evaluation Plan
## Risks And Adjustments
```

### Daily Todo

Use this structure:

```markdown
# Todo List

## Before Day 1
## Week 1: ...
### Day 1: ...
- [ ] ...

## Daily Learning Log Template
## Weekly Review Template
```

### Feedback Response

Lead with the diagnosis, then action:

```markdown
## Diagnosis
## What I Will Change
## What I Will Leave Optional
## Verification
```

## Design Preferences

- Prefer simple, inspectable baselines before complex AI.
- Prefer condition holdout and generalization tests over random splits when the research claim is about robustness.
- Prefer metrics that match the downstream task, even if they expose uncomfortable tradeoffs.
- Prefer scripts/notebooks that save reusable artifacts over tasks that require the learner to manually recreate plots every day.
- Prefer prose that names limitations honestly.

## Stop Conditions

Stop and ask the user only when:

- the target research direction is unknown
- the time/hardware constraints are contradictory
- implementing the requested course would require deleting or overwriting important user files
- a proposed dependency or external resource materially changes the user's setup burden

Otherwise, make a reasonable assumption, proceed, and state it.
