# Information design

Use for diagrams, charts, dashboards, slides, explainers and visual essays. Ask what relationship or decision the audience must perceive, not which chart or component is fashionable. Preserve data, semantics and units independently from visual styling.

## Select representation from meaning

| Intended reading | Plausible representation |
| --- | --- |
| Compare precise magnitudes | Aligned bars/dots or a compact table |
| Change between times | Slope/dumbbell for two times; line for ordered series |
| Contribution to a total change | Waterfall or signed contributions |
| Distribution | Histogram, dot distribution, quantile view |
| Part-to-whole | Stacked marks or other appropriate proportional encoding |
| Connectivity/dependency | Graph, flow, containment or sequence diagram |
| Spatial relationship | Map, plan, section, spatially grounded illustration |
| Mechanism/explanation | Visual evidence, causal/process view, staged example |

This is a starting vocabulary; choose for audience, data size, uncertainty and task. [FT Visual Vocabulary](https://github.com/Financial-Times/chart-doctor/tree/main/visual-vocabulary) collects relationship-oriented examples. [Observable Plot marks](https://observablehq.com/plot/features/marks) supports composition from marks, scales and transformations rather than prebuilt chart types.

## Keep semantics separate from layout

Represent entities and actual edges before computing coordinates. For a complex diagram, use a suitable graph-layout or constraint solver to handle geometry, routing and overlap; use human-directed grouping and emphasis to convey purpose. [Penrose](https://penrose.cs.cmu.edu/) demonstrates separating semantic domain, instance and visual style. [VISTA](https://github.com/nice-grp/Vista) is a research system for editable diagrams; it does not establish that every artistic diagram benefits from deterministic layout. Preserve node identity and source data for edits. Do not introduce untrue edges, ordering, area or proportions merely to make the picture neater.

## Slides and storytelling

A technical explanation can make a claim and show its evidence rather than list definitions. Example: "A decision tree separates examples repeatedly" plus a real split/branch illustration. Reference [Garner and Alley](https://pure.psu.edu/en/publications/how-the-design-of-presentation-slides-affects-audience-comprehens/) for an empirical comparison in engineering instruction. Use other slide forms for reference tables, title/transition or other communication jobs. Test at viewing size; visual evidence must actually support the claim.

For an editorial visual essay, organize a sequence of questions and evidence, integrate chart labels and explanatory text, and choose interaction only where it helps. [The Pudding's AI production retrospective](https://pudding.cool/2024/07/ai/) illustrates limits of giving an agent workflow documents without deeper production expertise.

## Repair

If cards make a process unreadable, show the actual relationships; if cards help compare independent items, keep them. If a chart is misleading, correct aggregation, scales, labels or encoding before beautifying. If the audience has to hold too much in memory, use grouping, annotation or sequence. If a diagram's lines cross confusingly, fix semantic grouping and layout; don't merely shrink text. Check real values, labels, accessible reading and visible output. Models reading data successfully does not prove humans can use it.

External examples and empirical studies support specific tasks; no universal visual style or Whip benchmark.
