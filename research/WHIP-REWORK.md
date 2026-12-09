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
