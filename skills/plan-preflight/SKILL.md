---
name: plan-preflight
description: Checklist to run before writing an implementation plan, a design, a brief for a sub-agent, or a code review in any code project. Use when planning or delegating code work, before the first brief or plan is written and again before each task starts. Not for non-code work.
---

# Plan preflight

Lessons from real fix rounds. Run the list before the plan or the first brief, copy the items that apply into the brief as concrete test cases, and keep project-specific rules in the project's own memory or docs.

## Before you design

1. **Fetch first.** `git fetch` and read new commits on the base branch before planning and again before each task. Teammates change rules and shared code mid-branch.
2. **Trace every value.** For each value a step consumes, name the function or port that produces it. If nothing returns it, the plan adds it.
3. **Read the event and the state machine.** For logic that reacts to an event, open the payload schema and list every status the producer can publish and every transition that reaches your trigger, including reconnect, retry, redelivery and out-of-order delivery. Paste them into the design.
4. **Probe outside platforms.** Behaviour of an external API or platform that a rule depends on is probed before the rule is written. Until then it is UNKNOWN, also in docs.
5. **Check names.** Grep for existing classes, modules and files with the name you plan to use; a clash can hide a guardrail.

## In the first brief

6. **Identity binding.** Any identity field the caller supplies (sender, actor, on-behalf-of) must match the authenticated principal; one refusal test per principal kind.
7. **Throw states.** For every external call made after a row or a slot is reserved, state the row's state when the call throws or times out, not only for documented outcomes.
8. **Concurrency and order.** Two requests with one key at once, two rules failing together, an older event arriving after a newer one, a migration running while traffic flows (take locks in the order the hot path takes them): these are test cases in the brief, not review findings.
9. **Layer and signature.** A rule like "re-read inside the transaction" names the layer that does it and the exact signature that makes it possible.
10. **Grants and consumers.** Every new table, event or job lists who may read or write it at runtime and who consumes it.
11. **Required sub-skills.** When a plan or a skill says "REQUIRED SUB-SKILL", invoke it with the Skill tool before the step it governs; reading its name is not loading it. Every implementer brief starts with: "Before writing code, invoke the `superpowers:test-driven-development` skill and confirm in your report that you did." A report without that confirmation is incomplete.

16. **Green at every task boundary.** Each task leaves the tree passing the pre-commit hook; a signature change and its callers land in the same task.

## Verifying

12. **Count the tests.** A test command is evidence only if it ran more than zero tests.
13. **Mutation-check races.** A race or ordering test must fail when the protecting code is removed; log that run.
14. **Contract changes.** Every contract change gets a failing test first, even a mechanical one.
15. **Docs links.** Committed docs never link to files that are not pushed.
