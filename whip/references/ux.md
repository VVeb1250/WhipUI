# UX — human goals, journeys and evidence

Use when people struggle to find, understand, decide, act, recover or coordinate; when designing an interactive journey; or when the brief asks for better UX. For visual craft and implementation of controls, see [interface](interface.md); for game feel and audiovisual feedback, see [experience](experience.md). Do not apply a service-design workflow to passive art or invent user research.

## Reconstruct the experience

Use the actual product, audience, roles, device, environment and evidence. Identify the outcome a person seeks, trigger, decisions, information needed at each decision, actions, feedback and completion. Include handoffs, interruptions and recovery when they matter. Distinguish observed behavior, stated preference, constraints and your hypotheses. A clear feature list does not establish a good workflow.

Group information and actions by the work people do, not the database schema. Keep related information near its decision; preserve context across steps. Separate steps when complexity, permissions, consequence or timing justify it. For repeated expert tasks, keep useful comparisons and shortcuts visible; for novice tasks, make unfamiliar options discoverable. Do not assume fewer screens, clicks or visible elements means less effort. Maintain essential capability and user agency.

[Government service user needs](https://www.gov.uk/service-manual/user-research/start-by-learning-user-needs) and [GOV.UK patterns](https://design-system.service.gov.uk/patterns/) provide task-focused examples in public services. [NN/g tree testing](https://www.nngroup.com/articles/tree-testing/) isolates navigation labels and categorization from visual styling; [recognition and recall](https://www.nngroup.com/articles/recognition-and-recall/) explains the value of contextual cues. These are not universal layouts.

## Worked repairs (illustrative, not tested)

- Travel planning: if changing an itinerary requires switching repeatedly between schedule, budget and comments, put cost consequences and relevant comments beside the affected day or item; keep version history and permissions intact. Compare both roles' actual edit/review journeys; a dense shared workspace is not always appropriate on a phone.
- Checkout: count required input, repeated entry, uncertainty and recovery burden rather than only screens. Remove truly unnecessary fields; reuse known information with consent, allow correction and preserve data after errors. [Baymard's checkout field research](https://baymard.com/research-articles/checkout-flow-average-form-fields) supports this mechanism in ecommerce, not a maximum field count for every workflow.
- Game HUD: map cues to time-critical decisions, glance frequency and cost of missing them. Keep simultaneous essentials visible; defer secondary diagnostics only if safe. Preserve expert density and deliberate gameplay challenge. Do not confuse difficulty with unreadable controls.

## Retrieve a relevant pattern

Find examples by user goal, context and failure (e.g. recover an interrupted upload, compare variants, resolve conflicting edits), not visual resemblance alone. Inspect the actual sequence, behavior and constraints. Transfer the mechanism; adapt it to permissions, data, input devices and audience. For unfamiliar domains, use relevant practitioner evidence rather than forcing a web pattern. For game accessibility, consult the [Xbox guideline archive and current-docs pointer](https://learn.microsoft.com/en-us/xbox/accessibility/guidelines).

| Symptom | Investigate / repair |
| --- | --- |
| Cannot find a feature | Labels, categories, entry points; assess a representative navigation task |
| Repeated backtracking | Missing decision context, duplicated input, poor handoffs; regroup or preserve context |
| Overwhelming interface | Competing priorities; retain necessary density, move secondary material to appropriate context |
| Unexpected outcome | Affordance, misleading label, action/state mismatch; clarify consequence or change behavior |
| Work lost or blocked | Persistence, recovery, permissions or system constraints; repair the cause, not just the message |
| Pretty but unpleasant to use | Trace realistic actions, delays, interruption and feedback; isolate visual vs workflow defects |

## Evidence proportional to the decision

For a consequential journey, define a realistic task, starting state and observable outcome. Walk through or execute it at the intended device/input, including a relevant failure or interruption. Observe whether the person can find the next action, understand its consequence, preserve work and complete the goal. Compare before/after when revising. Use existing tests, logs and research where available; do not create personas or workshops by default.

A screenshot supports appearance and grouping; an interaction trace supports observed behavior and completion; a cognitive walkthrough generates hypotheses about discoverability; automated accessibility checks detect only some barriers; human observation supports claims about those participants. Do not equate simulated users with human research. [FlowEval](https://arxiv.org/abs/2605.04165) studies reference-based interaction traces in a small expert evaluation; it supports inspecting flows, not adopting a universal score or copying a competitor's sequence.

Respect deliberate friction, ambiguity and tension when part of the brief; remove unintended barriers and deceptive interactions. Repair within scope, inspect the result and disclose missing evidence. This recipe is source-informed, not a validated improvement over an agent baseline.
