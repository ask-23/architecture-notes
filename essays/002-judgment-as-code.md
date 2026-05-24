# Judgment-as-Code: Governance You Can Deploy

Judgment-as-code means turning delivery expectations into mechanical checks.

Not everything can be automated. Enough can be automated to remove ambiguity from common failure paths.

For AI-touched systems, a pull request that changes model behavior should not merge without evidence that the behavior was evaluated, observable, and reversible.

## The pattern

If a change touches an LLM call site, require:

- an eval update
- a rollback declaration
- trace and metric coverage
- a release note that explains behavioral risk

This is not a substitute for review. It makes review cheaper and more honest.

## Why it matters

Governance that lives only in meetings becomes selective under pressure.

Governance in CI is consistent.

It either passes or it does not.

## What belongs in CI

Good mechanical checks include:

- missing eval files
- deployment manifests with no rollback target
- model calls with no trace marker
- production config changed without owner metadata
- prompt changes with no version bump

Bad mechanical checks try to replace architectural judgment.

The goal is not to make CI wise. The goal is to make common negligence difficult.
