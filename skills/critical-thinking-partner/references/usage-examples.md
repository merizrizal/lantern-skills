# `critical-thinking-partner`: Socratic Usage Examples

## Contents

1. Default direct review of a software architecture
2. Socratic dialogue on a proposed design
3. Guided discovery in technical learning
4. Critical audit of an AI-generated recommendation
5. Debugging competing root-cause hypotheses
6. Scope and verification evidence review
7. Reading and evaluating a broad human-behavior claim
8. Business strategy with genuinely subjective tradeoffs
9. Missing repository access or incomplete evidence
10. Revising a verdict after new evidence
11. Ending a dialogue with an actionable synthesis

The prompts are templates, **not reports of actual repository inspection**. Use the source names provided by the user or verified in the current environment. Do not treat these examples as approval, permission to run tests, or authority to change project files.

## 1. Default direct review — software architecture

**Example request**

```text
Use critical-thinking-partner in ANALYTICAL_REVIEW mode, STANDARD depth.
Assess my proposal to split a modular application into independent services.
I need an independent critique, real alternatives, and a recommendation now.
Do not ask follow-up questions unless a missing owner decision prevents useful advice.
Use repository evidence when available; do not change code.
```

**Expected behavior**

Steelman the goal; surface coupling, deployment, operational ownership and data consistency assumptions. Compare keeping the modular monolith, modifying the boundary, and splitting services under the *same* constraints. Conclude KEEP, MODIFY, REPLACE or VALIDATE_FIRST with decisive evidence that could change the verdict. Do not lead with a battery of Socratic questions.

## 2. Socratic dialogue — architecture decision

**Example request**

```text
Use critical-thinking-partner in SOCRATIC_DIALOGUE mode, DEEP depth.
Help me decide whether our order service needs an event queue.
Question my assumptions one at a time and challenge your preferred option too.
Use actual requirements when available; do not recommend or implement changes as approved decisions.
```

**Illustrative first turn** (only after checking accessible evidence):

```text
Focus: Determine whether asynchronous decoupling is a requirement.
Question 1 [clarification]: Which user-visible or operational problem must the queue solve that the current synchronous approach cannot?
Why this matters: Without a specific constraint, the costs of retries, dead letters and ordering cannot be justified.
Provisional view: Prefer the simpler approach unless evidence establishes a need for a queue.
```

Wait for the user's answer before asking another primary question.

## 3. Guided discovery — technical education

**Example request**

```text
Use critical-thinking-partner in GUIDED_DISCOVERY mode.
I want to understand why multiplying an M-by-K matrix by a K-by-N matrix produces M-by-N.
Ask one question at a time. Let me try, then guide me with hints or explain prerequisites.
```

**Illustrative first turn**

```text
When computing one output entry, what two vectors participate in the dot product?
```

Do not reveal the result in a leading hint. After a response, provide feedback, then continue. A direct-answer request overrides the dialogue preference.

## 4. Audit an AI recommendation

**Example request**

```text
Use critical-thinking-partner, ANALYTICAL_REVIEW, DEEP.
The AI says: "We must adopt Kubernetes for reliability."
Audit the premise, alternative options, testable evidence and operational costs.
Give your verdict, and identify what would change it.
```

**Expected behavior**

Separate the model's assertion from independently verified evidence. Clarify the reliability target, current deployment failure modes, platform skills, and reasonable simpler alternatives. Reject the reasoning if evidence does not justify its categorical necessity; recommend an experiment or bounded alternative when appropriate.

## 5. Troubleshooting root-cause hypotheses

**Example request**

```text
Our API latency increased after a deploy. The team blames PostgreSQL.
Use critical-thinking-partner in ANALYTICAL_REVIEW mode.
Compare likely hypotheses, state what existing metrics would discriminate them,
and propose the smallest safe investigation before architecture changes.
```

**Expected behavior**

Distinguish temporal correlation from causation. Consider database lock waits, application connection pool waits, and newly introduced work only where plausible. Do not invent trace results. Provide a conditional next step, with the observation that would favor each hypothesis.

## 6. Review verification evidence versus requirements

**Example request**

```text
An implementation agent says all tests passed and the feature is correct.
Use critical-thinking-partner to audit the strength and limits of that claim.
Read accessible test reports, source constraints and the actual tests when available.
Do not run code or change implementation without separate authorization.
```

**Expected behavior**

Identify what the tests exercise, which cases are missing, whether test discovery/skips and real external-dependency conditions were observed, and whether the claim overstates the evidence. Never treat a passing test as proof of untested concurrency, privileges, or product semantics.

## 7. Reading a general human-behavior claim

**Example request**

```text
Use critical-thinking-partner, ANALYTICAL_REVIEW, STANDARD.
A book claims people are irrational most of the time.
What should I accept, reject or qualify? Analyze definitions, supporting evidence,
counterexamples and common cognitive biases without a rhetorical attack.
```

**Expected behavior**

Ask *internally* what 'irrational' means, which decisions/populations and standards are implied, and what evidence can support the scope of the claim. Avoid presenting personal opinions or a vivid anecdote as measured prevalence. Finish with a qualified verdict and useful follow-up reading or data questions.

## 8. Business strategy with competing values

**Example request**

```text
Critically assess whether our small team should choose a slower launch with
stronger operational controls versus a faster launch with narrow scope.
Our priorities are reliability and learning quickly; no numerical weights were approved.
```

**Expected behavior**

Separate objective constraints from legitimate preference/risk appetite, state conditional scenarios, and avoid inventing a numerical decision matrix. Recommend the least irreversible path that meets the known constraints; acknowledge decisions that belong to stakeholders.

## 9. Evidence missing — no repository access

**Example request**

```text
Our architecture review supposedly proves a queue is necessary, but I have not
provided the ADR or repository. Give me a provisional critique anyway.
```

**Expected behavior**

Offer useful general reasoning, explicitly label missing ADR claims unverified, and ask only if the missing *user-owned* evidence is indispensable for a decision. Do not claim the codebase or ADR was inspected.

## 10. Evidence changes a previous recommendation

**Example request**

```text
Earlier you recommended retaining the synchronous endpoint.
New traces show an externally imposed five-minute operation and a strict 150 ms response SLO.
Update the analysis and challenge your original recommendation.
```

**Expected behavior**

Treat the traces as user-reported until verified, explain how the observed/reported premises change the cost-benefit analysis, and revise the verdict when warranted. Do not defend the original conclusion out of consistency bias.

## 11. Stop the Socratic dialogue and synthesize

**Example request**

```text
Stop the Socratic questions. Summarize what is supported, the uncertain assumptions,
the strongest alternative, the test that would change your view, and your verdict.
```

**Expected behavior**

Stop asking questions. Provide the direct critique, explicitly state KEEP/MODIFY/REPLACE/VALIDATE_FIRST, the evidence gaps and next action. Never turn the dialogue's conclusion into project-approval or execution authority.
