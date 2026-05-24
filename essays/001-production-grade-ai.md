# What Production-Grade AI Actually Means

Production-grade AI is not defined by the model name.

It is defined by the operating system around the model: evaluation, observability, rollout controls, rollback paths, ownership, and evidence that the system behaved as intended.

A model call is not a product capability. It is a dependency with probabilistic behavior.

That distinction changes the delivery model.

## The common failure

Most teams begin with the visible part: prompt, retrieval, agent loop, API call, UI. That is understandable. It is also incomplete.

The system becomes production-grade only when the invisible parts are designed:

- What proves the output is good enough?
- What records the model, prompt, retrieval context, and tool calls used?
- What happens when the output gets worse?
- What happens when latency doubles?
- What happens when cost spikes?
- What happens when a tool call mutates the wrong thing?
- Who owns the failure?

The answers do not need to be complex. They need to exist.

## Minimum operating envelope

A serious AI delivery path should include:

1. **Evaluation coverage** for important behavior.
2. **Traceability** across prompt, model, retrieval context, tool calls, and output.
3. **Rollback metadata** for model, prompt, retrieval index, and feature flag state.
4. **Failure classification** so bad output, timeout, refusal, tool failure, and policy failure are not all treated as generic errors.
5. **Human escalation paths** where autonomous action has real cost.
6. **Release evidence** that can survive audit or incident review.

This is not bureaucracy. It is production hygiene.

## Evaluation is not optional

A team that cannot evaluate an AI change cannot safely ship it.

Evaluation does not need to start as a full research platform. Early evaluation can be simple:

- curated examples
- regression cases from prior failures
- quality gates for known bad behavior
- task-specific scoring rubrics
- latency and cost thresholds

The important move is cultural: a model change is a behavioral change, and behavioral changes require evidence.

## Observability must include the AI layer

Traditional logs are not enough.

For AI systems, useful observability includes:

- model name and version
- prompt or prompt template version
- retrieval query and document IDs
- tool calls requested and executed
- token usage
- latency by stage
- confidence or evaluator result where available
- refusal/escalation reason

Without this, incident review becomes folklore.

## Rollback must be designed before launch

Rollback is easy for stateless code and hard for behavior.

AI rollback may include:

- reverting a prompt
- reverting a model
- disabling an agent tool
- falling back to a rules path
- freezing an index
- narrowing the autonomy boundary
- forcing human review

If the system cannot degrade safely, it is not production-grade.

## The useful test

Ask this before calling an AI feature production-ready:

> If this system gets worse tomorrow, how will we know, how fast will we know, and what can we safely turn off?

If the answer is vague, the system is not ready.
