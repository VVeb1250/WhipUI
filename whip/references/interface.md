# Interface craft — visual design and real interaction

Use for websites, apps, game interfaces, responsive screens and UI polish. If the main uncertainty is what people need to accomplish, find or decide, start with [UX](ux.md). For visual explanation rather than interface controls see [information design](information.md).

## Give the product a visual identity

Use actual content, audience, device, brand, workflows, constraints and existing design system. For an open brief, derive an organizing gesture from real material (e.g. a sensor trace, portfolio artifact, game interaction), not default decoration. Operational UI may need restrained repeatability; editorial or entertainment surfaces can be dramatic. Fidelity preserves the target; extension follows incumbent conventions; polish does not silently redesign.

Establish content hierarchy and relationships before styling every element. Use type scale, weight, line length, alignment, grouping, spacing, surface contrast and imagery to express roles. Align comparable values; use consistent spacing within related groups and meaningful separation between them. Cards are appropriate for genuinely comparable items; a boundary should convey grouping, state or affordance. See [composition](composition.md) for broader visual construction.

**Illustrative construction:** for an inventory screen, make item identity and the available action legible at scanning distance. Align quantities for comparison, group variant details with the item, and distinguish unavailable from selected states without relying on color alone. Repeated rows may serve an operational list better than elaborate individual cards; a collectible gallery may instead benefit from expressive tiles.

Inspect actual text in relevant languages, font fallback, long labels, numerical alignment and line breaks. Recompose at breakpoints around the task and input method, rather than shrinking a desktop screenshot. Preserve meaningful identity and appropriate density. Use real content and assets with permission; no fabricated metrics/testimonials.

## Discover and construct components

For an open, quality-sensitive interface, treat the artifact type as a purpose, not a page skeleton. While page structure is provisional, investigate ways to represent content, navigate or act; derive possible constructions from the discovered mechanisms and intended experience. Inspect relevant working interfaces, component implementations or interaction experiments for the mechanism: geometry, input/state, transitions, content relationships and responsive behavior. Existing product components, experimental web work (e.g. Codrops), and creative component collections (e.g. React Bits or Aceternity UI) are starting points, not required libraries or quality guarantees. Use local project examples first when suitable; check compatibility and reuse rights before adopting code or assets.

Adopt a suitable component as-is, adapt its behavior, combine mechanisms, or construct a new element when the brief warrants it. Compare what the resulting constructions let visitors see, understand or do, not only their appearance. Let a useful discovery reshape the surrounding layout, content relationships, interaction and motion rather than slotting it into a predetermined hero, grid or panel. A custom artwork or elaborate animation inside an interchangeable page does not by itself resolve a structural limitation; neither does an unusual layout establish visual quality. Preserve discoverable navigation, semantic content, accessibility and input alternatives; do not sacrifice a functional convention merely to look distinctive. When an existing design system or fidelity target binds the work, use that vocabulary unless a change is authorized.

## Choose components for behavior, not appearance

Read the project's framework/version, tokens, components, routes and tests. Look up existing components and their intended use, unsuitable cases, states and constraints before creating a replacement; use the project's supported primitives. For a new system, share semantic roles and tokens where repetition warrants it; allow bespoke expressive layout. Do not build a whole design system for a small artifact or replace the stack just to polish a screen.

The [Syntax agent-ready design-system case](https://youcancallmeben.design/case-studies/syntax-agents) reports a small prototype experiment with curated component selection guidance. Transfer its use/avoid judgment, not its entire harness; this is practitioner evidence, not general causal proof.

Retrieve relevant established patterns by function. [GOV.UK patterns](https://design-system.service.gov.uk/patterns/) provide public-service examples for forms, review and recovery. [ARIA APG](https://www.w3.org/WAI/ARIA/apg/patterns/) describes keyboard, semantics and focus expectations for common widgets. Prefer suitable native controls. In compatible React projects, [React Aria](https://react-aria.adobe.com/) offers behavior and accessibility primitives that can be styled independently. Check actual version and existing capabilities; do not install it by default or treat a library as proof of accessibility.

## State-driven implementation

For each important control, relate trigger, authoritative state, pending operation, outcome and possible recovery. Implement relevant reachable states, not every hypothetical state. Make available actions and consequences intelligible; avoid fake controls or premature success feedback. Preserve user work when appropriate; handle interruption, duplicate submissions, permissions and conflicts where relevant.

**Illustrative save interaction:** draft changes remain local during a pending save; successful confirmation follows the authoritative result. On failure retain the draft, expose a retry or alternative, and explain what is still unsaved. Do not display "Saved" because a button was pressed. If the artifact is explicitly a prototype, simulate meaningful states and disclose what is not wired.

Use appropriate semantics, accessible names, keyboard/pointer/touch support, visible focus and logical focus order. For example, a custom dialog needs opening/closing behavior, appropriate focus management and keyboard support, not just an overlay. Consult [WCAG 2.2](https://www.w3.org/TR/WCAG22/) for applicable web criteria. Tie motion to interaction or communication; preserve control and respect reduced-motion needs (see [motion](motion.md)). Use [experience](experience.md) for game or audiovisual feedback.

## Repair with evidence

| Symptom | Check / change |
| --- | --- |
| Generic visual world or interchangeable template | Would unrelated content fit with essentially the same experience? Where distinctiveness matters, inspect the component vocabulary and structure; change the representation, interaction or composition rather than only the font. Keep reusable patterns that serve the task. |
| Hard to scan | Test actual content at use size; correct hierarchy, grouping and alignment before adding surfaces |
| Lost in the product | Trace decisions and navigation with [UX](ux.md); relabeling alone may not repair the architecture |
| Looks good only in mock | Inspect actual rendering, relevant breakpoints and reachable state transitions |
| Custom control is fragile | Use native or compatible behavioral primitives; verify focus, input and state |
| Still slop | Diagnose target, relationships or craft failure; use [creative partnership](partnership.md) if taste remains unclear |

Inspect the actual delivered revision at relevant viewing sizes. Exercise representative actions and recovery; use existing browser tests or [Playwright accessibility checks](https://playwright.dev/docs/accessibility-testing) when compatible. Automated scans catch only some issues; manual interaction and human studies serve different purposes. A passing build, screenshot or scan does not certify usability, aesthetic approval or accessibility conformance. Disclose evidence limits. Repair within the authorized scope.

Original synthesis of practitioner workflows, standards and earlier WhipUI interface practices; no external component code or assets bundled, no measured quality claim.
