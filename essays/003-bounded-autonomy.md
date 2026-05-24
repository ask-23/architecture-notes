# Bounded Autonomy: Designing Agents That Fail Well

An agent should not be judged by how much it can do.

It should be judged by whether its authority matches its evidence.

Bounded autonomy means the system knows when to act, when to ask, when to stop, and when to leave an audit trail for a human.

## Useful boundaries

A production agent needs boundaries around:

- data it can read
- tools it can call
- records it can mutate
- cost it can incur
- time it can spend
- confidence required to proceed
- conditions requiring human approval

## Failure is part of the design

The serious question is not whether the agent can complete the happy path.

The serious question is what happens when it cannot.

A good agentic workflow should have explicit states for:

- insufficient evidence
- conflicting evidence
- unsafe tool request
- evaluator failure
- timeout
- human escalation
- rollback

Those states are not edge cases. They are the product boundary.
