# Challenge Framework

Use this reference for STANDARD and DEEP pressure-testing. Select only dimensions that can change the decision.

## 1. Problem and Goal Fit

Ask:

- What problem is actually being solved?
- Is the proposed solution addressing the root problem or a symptom?
- Is the stated goal measurable enough to know whether the idea worked?
- Has the solution become more important than the outcome?

Warning signs:

- technology chosen before the problem is defined
- optimizing a metric that is not the actual goal
- solution complexity exceeds the cost of the problem

## 2. Assumption Quality

Identify assumptions with high consequence and low evidence.

Useful categories:

- user behavior
- traffic or scale
- platform capability
- team skill or availability
- latency/performance expectations
- data quality
- external dependency behavior
- operational ownership
- security/trust assumptions
- future requirements

Prioritize assumptions by:

```text
risk = consequence if wrong x uncertainty
```

Do not spend equal effort on harmless assumptions.

## 3. Failure and Recovery

Ask both:

```text
How does this fail?
How does it recover?
```

Consider:

- partial failure
- retries and duplication
- stale state
- concurrency
- dependency outage
- network partition
- corrupted or malformed input
- credential expiry
- restart/reboot
- rollback
- operator mistakes

A design that handles the happy path but has no recovery model is incomplete.

## 4. Complexity Test

Challenge every major component with:

```text
What becomes impossible if we remove this?
```

Look for:

- speculative abstractions
- layers that only delegate
- premature multi-provider support
- generalized schemas before a second use case exists
- infrastructure introduced to solve a hypothetical scale problem
- custom mechanisms replacing a reliable existing primitive

Prefer accidental complexity removal over clever simplification claims.

## 5. Reversibility

Classify the decision:

- easy to reverse
- moderately expensive to reverse
- difficult to reverse
- effectively irreversible

Spend more analytical effort on difficult-to-reverse decisions.

Examples include:

- public API contracts
- data models with large persisted history
- provider lock-in
- security boundaries
- organization-wide workflow changes
- expensive infrastructure choices

For reversible decisions, favor learning speed over exhaustive prediction.

## 6. Operational Reality

For systems intended to run continuously, test the proposal from the operator's point of view.

Ask:

- How is it observed?
- How is failure diagnosed?
- How is it restarted or recovered?
- How is configuration changed?
- How are upgrades performed?
- What state must survive restart?
- Who receives alerts?
- What manual intervention remains?

A design that is easy to build but hard to operate may be the wrong design.

## 7. Security and Trust

Identify:

- who can initiate actions
- where authentication occurs
- where authorization is enforced
- what secrets or capabilities cross boundaries
- what runs with elevated privileges
- which inputs cross trust boundaries
- what happens if a component is compromised

Challenge security claims that depend mainly on obscurity, trusted input, or ideal operator behavior.

## 8. Opportunity Cost

Compare the proposal not only with technical alternatives but with doing less.

Ask:

- What will the team not build because it builds this?
- Is this capability on the critical path?
- Can a manual or narrower approach validate demand first?
- Is the proposed quality level needed now?

The best alternative can be postponement rather than another architecture.

## 9. Second-Order Effects

Look beyond the immediate benefit.

Examples:

- automation increases volume and therefore failure frequency
- convenience weakens an important control
- abstraction hides information operators need
- a reusable platform creates support obligations
- a new integration becomes a permanent compatibility surface
- a faster workflow increases load on a downstream bottleneck

Do not speculate endlessly. Include only effects with a plausible causal chain.

## 10. Counterfactuals

Useful tests:

```text
If this constraint disappeared, would we still choose this design?
If traffic were 10x lower, would we still need it?
If traffic were 10x higher, what breaks first?
If we had to remove one component, which one would it be?
If this approach failed in six months, what would most likely have caused it?
```

Counterfactuals expose assumptions hidden by the current framing.

## 11. Alternative Quality

A serious alternative must satisfy the same important constraints as the original proposal.

Reject strawman alternatives.

Compare options on decision-relevant dimensions such as:

- correctness
- delivery speed
- implementation complexity
- operational complexity
- security
- reliability
- cost
- reversibility
- maintainability
- required expertise

Avoid weighted scoring unless the weights represent real priorities. Narrative tradeoff comparison is often more honest.

## 12. Validation Before Commitment

Recommend VALIDATE_FIRST when one uncertain premise dominates the decision.

Prefer the cheapest experiment that resolves that uncertainty, such as:

- short prototype
- benchmark
- spike against a real API
- failure-injection test
- user interview
- sample data analysis
- operational rehearsal
- cost measurement

The experiment should have a decision rule:

```text
If X is observed, choose A.
If not, choose B.
```

Without a decision rule, experimentation can become indefinite research.

## Depth Guidance

### LIGHT

Use roughly 3 questions:

1. What is the biggest hidden assumption?
2. What is the most realistic failure or downside?
3. Is there a materially simpler alternative?

Then recommend.

### STANDARD

Cover:

- strongest version of the proposal
- key assumptions
- 2-5 material challenges
- credible alternatives
- recommendation
- important falsifiers

### DEEP

Add:

- first-principles goal analysis
- assumption risk ranking
- realistic failure/recovery scenarios
- second-order effects
- reversibility
- operational/security implications
- counterfactuals
- explicit validation experiments
- conditions under which each alternative wins

DEEP does not mean "long for its own sake." Omit dimensions that cannot affect the decision.
