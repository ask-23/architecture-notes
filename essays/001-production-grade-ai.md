# What Production-Grade AI Actually Means

There's a gap between the hugely valuable and resolutely non-deterministic models and the stubborn deterministic reality of production use. Humans and the systems they build are still biased towards deterministic outcomes. So we build stuff around the models. The evaluation layer, the rollback paths, the audit trails, the question of who gets paged when the output starts drifting. The model call itself is a dependency with probabilistic behavior, which is a strange thing to put at the center of a feature, and most of the work of making it production-grade is the work of treating it like one.

That framing changes how you ship. But it's not a new paradigm. It's just platform engineering, platform thinking with an AI gloss.

## The common failure

There is a not inconsiderable effort involved in getting the solution working with the prompt retrieval steps, the agent loops, and the API calls. Good luck with your VUI. As with traditional software, reliability needs to be designed in.

The system becomes serious the moment somebody starts answering the boring questions. What proves the output is good enough? What records the model version, the prompt template, the retrieval context, the tools that got called? What happens if quality degrades — not crashes, just slowly gets worse? What happens when latency doubles? When cost spikes? When a tool call mutates the wrong record in production?

These are not new questions with complicated answers. They're the same questions that Google officially raised for everybody else when they wrote the book on reliability engineering. They aren't complicated questions; they are just questions you have to have answers for.

## Basic feature set

A serious AI delivery path covers, roughly:

- evaluation coverage for the behaviors that matter
- traceability across prompt, model, retrieval, tools, and output
- rollback metadata for the things you'd want to revert — model version, prompt, retrieval index, feature flag state
- failure classification, so that "bad output," "timeout," "refusal," "tool failure," and "policy violation" aren't all treated as one generic error type
- a defined escalation path for cases where autonomous action would have real cost
- release evidence that survives an audit or an incident review

If this looks familiar, good. Most of the effort involved in the above is in gaining agreement/mind-share on why it's needed. After that, the 'build' effort is comparatively minimal.

## Evaluation

If you can't evaluate a change, then you don't know what it is. And if you don't know what your change is, you can't put it into production 'to see what happens'.

Early evaluation can be embarrassingly simple. A curated set of examples or even better — the failures you've already seen. A few quality gates for those. Latency and cost ceilings. A scoring rubric for the specific task at hand. The cultural shift is not small and it matters more than any of these individually: once a team treats a model change as a behavioral change, the rest of the practice tends to follow.

## Observability for the AI layer

For AI systems you want, at minimum: model name and version, prompt template version, the retrieval query plus the IDs of the documents it returned, the tools the model asked to call and the ones that actually executed, token usage, latency broken down by stage, evaluator output when you have one, and the reason for any refusal or escalation.

If that reads as idealistic you can treat it as aspirational — but vital.

Without those, incident review becomes anecdotal and a pastime.

## Designing rollback before launch

Rollback isn't easy in any system. I don't buy the argument that it gets harder when the thing you're rolling back is behavior — stateless rollback fails plenty often on its own. Just the other week I rolled back a failing service and walked straight into a schema migration I'd forgotten was part of the same deploy. The rolled-back version couldn't talk to the database the new version had just changed. Classic.

AI rollback can mean reverting a prompt, reverting to a previous model version, freezing the retrieval index, disabling a particular tool, falling back to a deterministic rules path, or narrowing the autonomy boundary while you investigate. Sometimes it means forcing human review on the whole flow until you understand what changed. The specific mechanism depends on what you built. But if you can't degrade safely in production, drama will follow.

## The test I use

Before I'll let a team call an AI feature production-ready, I ask one question:

> If this thing gets worse tomorrow — not breaks, just *gets worse* — how will you know, how fast will you know, and what can you safely turn off while you figure it out?

If the answer is vague, the system isn't ready. If the answer is "we'll see it in user complaints," it definitely isn't.
