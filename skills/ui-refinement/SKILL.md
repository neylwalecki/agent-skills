---
name: ui-refinement
description: Refine an existing interface through targeted visual and interaction improvements. Use for polishing or reviewing rendered screens, forms, navigation and controls while preserving the product's design system and task flow.
---

# UI refinement

Follow the project's language for responses and generated content. If the project has no language preference, use the user's language. Honor explicit language requests. Preserve code, identifiers and required file conventions.

## Inspect the experience

Identify the audience, primary task, current design system and constraints. Inspect the rendered interface and relevant components when available. Use representative content and note where the person hesitates, loses orientation or lacks feedback. If only source or screenshots are available, state that limitation.

Choose changes that address observed friction. Preserve the product's visual identity, information density and established controls. Prefer existing components and tokens. A request to review produces findings and proposed changes. Implement only within the requested scope and authorized environment.

## Refine deliberately

- Make hierarchy legible. Give the main action a clear place, keep related information together and use spacing, type and contrast to distinguish levels. Avoid introducing containers or decoration without a functional reason.
- Make interaction states understandable. Show pending, confirmed and failed outcomes near the action when useful. Preserve entered values and focus on errors. Prevent duplicate submissions where relevant. Offer undo only when the underlying action can reliably be reversed.
- Make input forgiving. Accept equivalent unambiguous formats where the data contract permits them. Explain errors at the field and preserve exact meaningful values. Keep consequential confirmations and permission boundaries intact.
- Use motion when it explains continuity or state. Keep controls stable and provide a reduced-motion experience. Ensure keyboard, touch, focus visibility and assistive technology remain usable.
- Check the layout at supported widths with long text, empty content and relevant states. Keep important actions discoverable without relying on hover.

## Verify and report

Use test records in a suitable environment. Avoid real purchases, submissions or notifications when testing. If the only way to confirm saving creates a real commitment, stop before it and report the unverified step.

Exercise the affected task in the rendered interface when possible, including a relevant error or correction. Compare before and after at the widths and states affected. Verify persisted outcomes when the change touches saving. Run focused checks appropriate to the change.

Report the changes, observed evidence and any limits. For consequential design choices, briefly record the chosen approach, the reason and any remaining uncertainty. Avoid creating a decision log for trivial changes. Do not claim interactive or accessibility verification from a static image alone.

## Example

A fictional library desk has a return form whose error clears the scanned book code. Preserve the code, associate the message with the field and return focus to it. Check a failed scan followed by a corrected submission at a narrow width and with a keyboard. Keep the confirmation required for a disputed return.
