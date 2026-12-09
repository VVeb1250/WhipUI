# Interface craft and UX

Use for websites, application UI, responsive interfaces, product flows and UI polish. Preserve the useful design/engineering distinctions of WhipUI 3.0 while keeping them scoped to interfaces.

## Ground the visual world in the product

Use actual content, audience, device, workflows, brand, constraints, existing code and design system. For a new expressive surface, identify a meaningful organizing gesture from real product material (e.g. a sensor trace, a portfolio artifact, a game interaction) rather than default decoration. Operational interfaces may need quiet repeatable patterns; marketing can permit dramatic editorial pacing. A fidelity task preserves the target; extension follows incumbent conventions; polish should not silently redesign. A critique does not authorize edits.

## Structure and interaction

For a primary task identify trigger, necessary information, action, feedback, errors/recovery and completion. Prioritize content by the job, not by which components exist. Use type, grouping, position and contrast to make states legible. Only use a surface boundary when it communicates a grouping, affordance or state. Cards and grids are suitable for genuinely comparable items; don't force storytelling or relationships into them. See [information design](information.md) when the main problem is representation.

Test real text at real sizes and languages, including font fallback, long labels, numerical alignment and line breaks. Mobile is its own composition and interaction context, not a scaled screenshot. Semantic color and visible focus matter; do not convey important state only via color. Use accurate content and real assets with permission; no fabricated metrics/testimonials or placeholder masquerading as real evidence.

## Real implementation

Read the project's framework/version, tokens, components, routes and existing tests. Implement the requested flow and reachable states (loading, empty, error, success, selected, disabled, focus as relevant), not every possible state indiscriminately. Use native semantics and keyboard/pointer/touch support; avoid fake controls. Reuse semantic components where repetition is real, permit bespoke layout where the approved concept requires it. Do not replace stack or install unrelated dependencies to solve a small creative task.

For motion, tie changes to interaction or communication, preserve user control, and use [motion](motion.md) when choreography is the bottleneck. Respect reduced-motion requirements.

## Practical diagnosis

- Generic: replace the brand words hypothetically; if nothing changes, inspect whether the visual concept is tied to actual content and user job. Don't mistake unusual fonts for identity.
- Hard to scan: inspect hierarchy and grouping before increasing colors, borders and headings.
- Looks good only in mock: test actual content, loading/error cases, breakpoints and real control behavior.
- User says "still slop": use [creative partnership](partnership.md) if taste or direction is unclear; if implementation fails, compare render and reference, then address cause.

Inspect the actual served revision and relevant viewport(s); exercise primary journeys where behavior matters. A successful build does not prove visual/interaction quality. Distinguish designer heuristics from actual usability evidence; don't claim research participants when none exist. Derived from WhipUI 3.0 art-direction, visual-craft, engineering and UX practices in the same repository.
