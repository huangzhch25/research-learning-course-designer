# Course Evaluation Rubric

Use this reference when reviewing or improving a research learning course, teaching repo, daily todo list, or external critique.

## Priority Order

1. Methodology correctness
2. Teaching correctness
3. Engineering reliability
4. Beginner accessibility
5. Polish and convenience

## Methodology Checks

- Does each major claim have an experiment or artifact that supports it?
- Are train/test/validation splits appropriate for the claim?
- If the claim is about generalization, is there a condition holdout or domain shift test?
- Are metrics aligned with the downstream task?
- Are there hidden leakage paths, such as labels derived deterministically from features?
- Are simulation constants clearly marked as simulation-specific rather than universal physical formulas?
- Are negative results or tradeoffs documented rather than hidden?

## Teaching Checks

- Does the learner see data before training models?
- Are simple baselines present before neural networks?
- Are plots or summaries generated for tasks that ask the learner to observe curves or patterns?
- Are outputs named and located clearly?
- Does prose match the actual code behavior?
- Are optional advanced sections separated from required beginner tasks?
- Does each day produce something visible?

## Engineering Checks

- Can the course run from a clean checkout with documented commands?
- Are heavy dependencies optional when possible?
- Are random seeds stable enough for teaching?
- Are tests checking numeric expectations, not only process success?
- Are scripts parameterized for common experiments instead of forcing source edits?
- Are generated outputs placed in predictable directories?
- Are file formats consistent with future real-data ingestion?

## Beginner Accessibility Checks

- Does the README tell the learner where to start?
- Are common file types explained?
- Are key terms defined in plain language?
- Does the todo list avoid vague verbs such as "learn X" without an action?
- Are troubleshooting steps available for path, dependency, missing-file, and plotting problems?
- Are reflection prompts concrete enough to guide note-taking?

## External Critique Triage

For each critique item, classify it as:

- real correctness issue
- teaching gap
- engineering improvement
- documentation mismatch
- optional extension
- out of scope

Then decide:

- fix now
- document as limitation
- move to optional extension
- reject with reason

## Useful Course Extensions

Consider adding these only after the main course is stable:

- sim-to-real domain shift and few-shot calibration
- uncertainty and prediction intervals
- online/causal prediction instead of after-the-fact classification
- spatial models for sensor arrays
- sensor degradation and missing-channel robustness
- downstream control demo
- real public dataset adapter
- edge deployment measurements
- self-supervised pretraining for scarce labels
