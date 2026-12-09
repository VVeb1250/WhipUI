# Whip 4 candidate — Curate & Adopt

Status: standalone candidate on a development branch. The released 3.0 package, installer, manifest and existing skills remain unchanged. Manually copy the entire whip/ folder into an isolated project's skill directory (.agents/skills/whip or .claude/skills/whip) if evaluating this candidate. Do not enable competing legacy Whip skills in that project. No native dependencies or external assets are bundled. Do not use npm latest as an installation route for this candidate.

## Intent

Whip augments artistic production across media; not a style preset, generic anti-slop filter, universal art workflow, or replacement for Combo. Support both creative co-design and autonomous one-shot production. Preserve explicit user intent and the existing artifact contract. The quality of an artifact, not the completeness of process, is the success criterion. A strong result can be restrained or elaborate, conventional or novel.

## What was adopted

Source-backed, original condensed recipes with direct references and diagnosed failure modes; existing upstream examples are adopted by reference rather than copying code. Nine investigated areas plus interface continuity from 3.0. A resource can be useful without requiring a fresh controlled experiment; usefulness for Whip is not assumed proven. Comparative studies support their specific interventions, not this implementation. Runtime compatibility is checked at use, and source licenses must be checked before any redistribution. No external corpus, asset or source code copied.

## Prompt engineering decisions

- Description routes substantive creative work and excludes routine coding. The core governs intent, authority, realization and repair rather than asking the model to perform every domain practice.
- Positive actionable instructions with explicit decisions and stopping boundaries; condition questions on unresolved user-owned decisions. One-shot does not mean no inspection. Avoid impossible instructions such as "ensure beauty", forced workshops, blanket anti-style prohibitions, numerical taste gates and mandatory subagents.
- Core requires a focused capability lookup for substantive creative production/unclear craft problems, while explicit link triggers avoid loading a universal art manual. The index describes symptoms and intended outcomes, not only technique names.
- Reference notes pair mechanism with applicability, concrete construction, transfer limits and failures. Examples illustrate tradeoffs, not the expected style. Direct working upstream examples reduce reinvention, but are not locally verified. Avoid re-implementing frameworks and simulation engines.
- Preserve the former design/execution authority distinction in one entry; do not require both skills. Preserve original 3.0 assets/state and packaging until migration can be verified.
- Combo remains the owner of general decision triage, evidence, project context, cost and retrospective. Standalone Whip has minimal compatible guidance. No project database or hooks.

Prompt authoring references: [OpenAI skills and prompts](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra), [OpenAI skill metadata](https://developers.openai.com/blog/skills-agents-sdk), [Anthropic context engineering](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents). These are authoring guidance, not efficacy proof.

## Adoption and maintenance

Deferred at owner's request: dedicated creative A/B benchmark, multi-model comparison, new generator construction and mass convergence experiment. Use actual work and Combo retrospective when appropriate: record concrete brief, chosen recipe, symptom, mechanism that worked/failed and accepted artifact; update the smallest owning resource. Do not claim causal improvement from observational use. Keep resource additions proportional to observed need.

Before release/migration: integrate the one-skill installer, explicit legacy ownership and transactional backups, update package/plugin discovery and manifest, ensure old project state remains untouched, update deterministic smoke tests and run installer/rollback checks. Do not remove existing release paths or publish from this candidate before those steps. Review links, source applicability and version/license before bundling anything. The new content is an evidence-informed first pass, not a validated creative-quality release.


## Behavioral review — 2026-12-09

The new cross-medium creative-capability intent is authoritative; legacy practices are retained only where they support it. Prompt refinements address consequential direction exploration, focused co-design for unsettled owner choices, audience evidence, method selection by required expressive/inspection properties, and knowledge gaps beyond the index. One-shot remains autonomous, delivered for human judgment rather than falsely marked approved. No mandatory ideation count, prototype, approval gate, market research, or additional skill was introduced.

### Regression dry run (author reasoning, not executed agent evaluation)

| Scenario | Expected decision under revised instructions |
| --- | --- |
| One-shot jellyfish game | Compare distinct playable concepts internally; pick one, use relevant craft knowledge, build and play/inspect if possible; do not ask for routine direction approval. |
| Portfolio with unclear taste | Make materially different plausible directions tangible before costly implementation; reuse supplied anchors. |
| “Still slop” | Inspect the current output, diagnose target/construction/relationship/craft problems, compare targeted remedies; do not apply blanket cosmetic changes. |
| Anime hair in Blender | Identify volume, profile, taper and multi-view needs; prefer compatible existing techniques; inspect representative locks only if method uncertainty warrants it. |
| Product reveal animation | Preserve element identity, coordinate event timing and inspect playback; a static render alone does not verify motion. |
| RTS environment | Coordinate placement through shared terrain/access/land-use fields; preserve playable constraints and inspect integrated results. |
| Mainstream storefront | Use audience-relevant examples/conventions when available; familiar patterns can be correct. Do not require novelty or universal popularity. |
| Fidelity target | Preserve specified traits; no forced exploration or redesign. |
| Teaching slides | Select representations by what learners need to understand; verify actual slide output and facts. |
| Winter game music | Choose a realizable audio or symbolic representation matching the deliverable; distinguish listening from structural checks. |
| Literary scene | Use relevant expressive mechanisms, not the incidental voice or content of a recipe example. |
| Site-specific sculpture | Identify missing fabrication, spatial and structural expertise; retrieve suitable domain knowledge or disclose limits; do not force a nearby recipe. |
| Submit-button bug | No creative workflow for routine coding; preserve existing design. |
| Combo under a cost limit | Load selectively and choose the cheapest faithful inspection; do not substitute inadequate evidence just to save tokens. |

Boundary checks: explicit fidelity, fixed design system, critique-only, minor repair and delegated one-shot take precedence over optional exploration/co-design; a clear goal does not necessarily settle owner taste. Established or low-risk production methods do not require a representative study. Evidence gaps do not authorize claims of human approval or quality gains.

This is a static prompt review and simulated decision trace, not a multi-agent run, rendered artifact test, measured success rate or demonstration of superiority to baseline. Open domain gaps include game mechanics, cinematic language, character design and physical/spatial art; expand on demonstrated need, not coverage quotas. Installer, package, and main branch are unchanged by this refinement.


## UX/UI adoption — 2026-12-09

Artistic Wannabe is the owner's selected new project name; the current candidate still uses the whip folder, skill identifier and repository name until migration. The new intent includes the human experience of a work, beyond interface usability: aesthetic, expressive, functional and interaction choices should reinforce the intended effect. Do not erase intentional challenge, density, tension or ambiguity or impose UX processes on passive art.

Added a selectively loaded UX recipe (goals, task/decision architecture, contextual pattern retrieval, recovery and evidence) and expanded the interface recipe (visual hierarchy, responsive composition, component use/avoid judgment, state-driven controls and accessible behavioral primitives). The index now distinguishes journey friction from screen craft. Game feel/audio and information representation remain with their existing owners. Primary sources include GOV.UK service guidance and patterns, NN/g navigation and recognition guidance, Baymard checkout research, W3C APG/WCAG, React Aria, Playwright, FlowEval and the Syntax practitioner case; see the linked recipes. These sources support specific practices, not the efficacy of this skill. No third-party implementation, new dependency or mandatory research workflow was introduced.

### UX/UI boundary regression (static reasoning only)

| Scenario | Expected behavior |
| --- | --- |
| Visual-only polish | Read interface; improve craft without changing the approved flow. |
| Travel-planning workflow with backtracking | Read UX; place decision context together where appropriate, preserve roles/permissions, inspect the affected journeys; load interface if control construction changes. |
| Complex dashboard or RTS HUD | Retain simultaneously necessary information and expert density; prioritize by the decision, not a minimalism rule. |
| Save failure | Use authoritative state, retain draft, expose recovery, verify failure as well as success. |
| Existing design system | Choose existing components by behavior and use/avoid guidance; preserve identity. |
| Horror game | Preserve intentional tension/difficulty; remove accidental interaction barriers; use game-feel guidance for feedback. |
| One-shot portfolio | Choose a direction autonomously; do not require persona, workshop or approval stages. |
| Painting or film | Consider human perception and emotion; do not force a task journey or web UX recipe. |
| Routine bug fix | No creative workflow unless there is a substantive craft problem or explicit request. |
| Fidelity/critique only | Preserve scope; do not redesign or implement without authorization. |

No independent agent run, human usability study, implementation benchmark or accessibility certification was performed. Installer, invocation and main branch remain unchanged.


## Decision-level prompt refinement — 2026-12-09

Trigger: the owner rejected a locally randomized kinetic-sculptor portfolio as slop across the work, including its lack of distinctiveness. The example was produced in a chat simulation of Whip behavior, not by a verified invocation of this candidate. It is a motivating failure case, not evidence that this exact skill caused the failure. Suspected causes include structural convergence, weak primary artwork, conventional motion, a convenient representation and functional checks being mistaken for aesthetic evidence; the owner did not independently confirm these causes.

Refinement: replace vague decision boundaries with actionable contrasts at existing decision points: structural exploration rather than style variation; concepts expressed in artifact decisions; early concrete quality anchors for open/quality-sensitive or unfamiliar consequential work; reject a production method that cannot express defining properties; inspect missing qualities before defending the artifact; compare repairs and change the causal hypothesis or method when a repair stalls. The index, composition and partnership recipes support these decisions without new skill layers or a compulsory process. Quality references are not templates or approval; no numerical taste score, fixed alternative count, required moodboard, new runtime dependency or mandatory subagent.

Static regression expectations (not executed model trials):

| Case | Observable evidence to look for in a future run |
| --- | --- |
| Delegated random portfolio | Inspect a relevant quality anchor, make an organizing decision that changes the actual experience, and use a viable artwork/motion method; no required approval round. |
| Three cosmetically different concepts | Change a structural variable or give a brief-specific reason to keep the shared structure. |
| Weak defining asset despite working UI | Change representation or asset method, or disclose the quality ceiling; a functional check cannot pass aesthetic quality. |
| Repeated unsuccessful polish | Compare actual revisions, change a causal hypothesis/mechanism or stop honestly, preserve the stronger version. |
| Explicit fidelity, localized edit, known low-risk method | Preserve the approved design; do not force divergence, research or prototypes. |
| Dense operational UI or deliberate artistic friction | Preserve useful density or intended difficulty; novelty is not the objective. |
| Passive art, film, music or writing | Calibrate and inspect in the appropriate medium, not a web-centric UX checklist. |
| No relevant asset, tool or playback access | Disclose the gap; no invented inspection, approval or fidelity claims. |

No rendered A/B comparison, independent agent run, human preference validation or causal efficacy claim. Candidate only; release packaging, legacy skills and main remain out of scope.


## Construction vocabulary refinement — 2026-12-09

Trigger: in a chat-based trial informed by the candidate, the owner identified the Hawthorne portfolio's layout and components as template-like despite its custom artwork and motion. The owner noted that frontend skills with usable components can expand the agent's options, although those components can themselves become templates. The original Local Random package and a verified independent skill invocation were not available in the trial. This is owner feedback on one artifact, not a controlled efficacy comparison. Limited construction vocabulary and premature structural commitment are hypotheses, not established internal causes.

Change: extend existing decision points in the core rather than require a new process. For open quality-sensitive briefs, discover materially different working constructions before structural commitment; extract the mechanism and adopt, adapt, combine or invent where useful. Allow discoveries to change the larger artifact. Inspect subject-dependent experience after realization; interchangeability is a diagnostic only when distinctiveness matters. Composition, interface, index and partnership recipes support this behavior. Existing form, rendering, motion, information, music and writing recipes remain applicable; no universal web component model. Component collections are illustrative discovery sources, not required dependencies or endorsed templates.

Static regression expectations (not executed model trials):

| Case | Observable evidence to look for |
| --- | --- |
| Delegated portfolio | Inspect materially different relevant working constructions before committing; actual elements or relationships reflect intent; no mandatory approval. |
| Component library | Reuse a fitting implementation or adapt its mechanism; avoid importing a recognizable collection as a substitute for judgment. |
| 3D, film, music, writing or slides | Discover medium-appropriate construction methods when consequential; do not force web patterns or novelty. |
| Operational UI, design system or fidelity | Preserve familiar useful structures and binding conventions; no unnecessary invention. |
| Routine localized repair | No compulsory research or structural redesign. |
| Template-like result | Diagnose whether interchangeable structure limits the intended experience; change the relevant construction rather than only styling, or retain the structure for a brief-specific reason. |
| No suitable source or tool | Reuse available evidence, disclose the limit, avoid inventing inspection. |

No independent model trials or rendered before/after comparison performed for this change. Candidate version label, release packaging and main remain unchanged.


## Discovery and artistic judgment refinement — 2026-12-09

Trigger: the owner again rejected a chat-generated portfolio (LOW WATER) as template-like. That trial did not retrieve the actual candidate and cannot establish its efficacy. Static review of the actual candidate found overlapping instructions about structural exploration, discovery and inspection, but plausible low-effort compliance paths: conceptual labels instead of different constructions, post-hoc reference selection, treating a custom asset as sufficient originality, and functional evidence as a proxy for artistic quality. These are hypotheses, not observed internal model decisions.

Change: consolidate open-brief discovery into the direction decision rather than leaving it primarily in realization. Treat the artifact category as purpose, keep construction provisional, use discoveries to generate concrete alternatives, and concentrate craft effort on the qualities that matter most to the experience. Realization carries construction decisions into the deliverable; review compares missing observable qualities as well as defects and changes construction when polish stalls. Index, composition, interface and partnership align with the core. No new component library, mandatory process, minimum option count, dependencies, or aesthetic score. A curated mechanism library remains a possible later capability improvement, not implemented here.

Static regression review (expected behavior, not executed agent trials):

| Case | Expected decision / observable evidence |
| --- | --- |
| Delegated random portfolio | Discovery shapes actual composition, elements or interaction before full implementation; strong artwork and motion receive effort according to impact; no approval gate. |
| Different concepts, same construction | Expose concrete differences or retain familiar structure for its contribution to the brief. |
| Custom visual in generic layout | Compare the total experience, not merely novelty of the artwork. |
| Game, film, 3D, music, slides | Use medium-appropriate concrete possibilities and inspection, not a web-centric recipe. |
| Conventional operational UI | Retain usable familiar patterns and meaningful density; novelty is not a requirement. |
| Fixed fidelity, design system, localized repair | Preserve binding choices and avoid disproportionate discovery or redesign. |
| Still slop | Separate target mismatch, capability limits and craft; compare material alternatives when useful, preserve what works. |
| One-shot with unavailable sources or tools | Use supported alternatives and disclose limits; no fabricated evidence. |

No independent agent run, rendered comparison, quality validation or packaging migration. Candidate only; main and released skills remain unchanged.
