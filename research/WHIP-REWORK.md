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
