---
name: product-completeness
description: Assess whether a product feature or operational journey delivers its promised capabilities, including correction and resumption. Use for feature plans, acceptance reviews, and claims of completion. For visual polish alone, use a focused interface review.
---

# Product completeness

Follow the project's language for responses and generated content. If the project has no language preference, use the user's language. Honor explicit language requests. Preserve code, identifiers and required file conventions.

## Establish the promise

Read the request, relevant product decisions and existing implementation or plan. Describe the person, starting point, intended result and boundaries in their working vocabulary. Separate explicit commitments from assumptions. Ask only when an unresolved choice materially changes the promise.

## Walk the work

1. Choose a representative, recognizable case and state the expected final record or outcome. Identify the usual entry point and the point where a choice becomes consequential.
2. Trace the actions needed across screens, services and roles. Where relevant, change a decision partway through, return from review or resume after interruption. Check that valid choices survive and the final result reflects the correction.
3. Check the capabilities the promise actually requires. For example, creation and editing need validation and persistence, while lifecycle actions may require permissions, confirmation and an audit record. Check empty, loading, failure and denied states when they affect the task. Include keyboard and narrow-screen use where applicable.
4. Compare the outcome with the promise. Record missing actions, lost context, premature commitments and gaps in recovery. Distinguish complete, partial, read-only, deferred, out of scope and unknown capabilities. A deferral needs a reason, the usable remainder and a place to track it.

## Evidence and delivery

Use a short journey report for one flow. For several independent capabilities, use a compact table with the promise, action, evidence, status and next step. Identify evidence as code inspection, automated test, rendered walkthrough or observation with a person. State what could not be verified. A walkthrough by an agent does not establish how a person in the target audience performs.

In planning, turn gaps into acceptance criteria. In a review, report findings and their impact. Implement fixes only if requested and within the authorized environment. Use test data and avoid live commitments. Claim completion only for the scope supported by evidence.

## Example

A fictional equipment desk lets staff reserve a projector. A staff member selects a room, changes the date on review, then saves. If the saved reservation retains the first date, report a correction gap and verify the same reservation after the change. A working reservation list alone does not establish that editing works.
