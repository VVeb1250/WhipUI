# Expressive marks and surfaces

Use for programmatic illustration, natural marks, painterly fills or inconsistent procedural details. Do not assume every style needs texture.

## Choose a suitable drawing representation

For crisp diagram or graphic shapes, ordinary paths can be ideal. For brush-like marks, use an existing pressure/profile or paint-layer system so each mark has a path, width/pressure, medium and edge behavior. For form-aligned hatching, derive stroke directions from the surface or field rather than overlaying arbitrary screen-space lines. An illustrative renderer can change how a shape reads, but cannot repair a wrong silhouette.

**Watercolor construction study** (Tyler Hobbs): begin with a base silhouette; subdivide edges and displace newly created vertices with controlled randomness. Use a shared deformed base so translucent variations still describe the same shape. Generate several further variations and composite them at low opacity; the number of layers and edge-displacement scale control how dark the interior and how diffuse the perimeter become. His demonstration suggests roughly 30–100 layers near 4% opacity as one starting regime, not a universal preset. Vary edge roughness locally and add pigment/paper variation only when appropriate. Compare the undistorted base, a single deformed layer and the accumulated wash; if the shape disappears, reduce deformation before adding color noise. Source: [A Guide to Simulating Watercolor Paint](https://www.tylerxhobbs.com/words/a-guide-to-simulating-watercolor-paint-with-generative-art), an artist demonstration, not an agent benchmark.

**Scale:** establish broad masses and directional marks before fine accents. Add finer marks where they reveal shape or meaningful contrast; avoid filling every surface by uniform density. See [Hertzmann, Painterly Rendering with Curved Brush Strokes](https://mrl.cs.nyu.edu/publications/painterly98/) for an image-driven coarse-to-fine method; not a rule for all drawing.

## Existing capability: p5.brush

[Repository and examples](https://github.com/acamposuribe/p5.brush), [agent documentation](https://github.com/acamposuribe/p5.brush/blob/main/llms.txt), [release notes](https://github.com/acamposuribe/p5.brush/releases). Use when native brush fills, pressure and hatching matter. Read the installed version's matching docs: p5-integrated and standalone builds differ in initialization, seeding and rendering. Do not combine snippets across versions. Look for a minimal example from the appropriate build and preserve its initialization/render sequence. Use one continuous path for a continuous mark when repeatedly overlapping segment endpoints would darken the joins.

**Stable variation:** derive intrinsic brush properties from stable object/mark identity, not the render frame. Use time separately for motion. Re-seeding the same identity gives stable variation across frames; intentionally boiling line animation can use held, deliberately changed seeds. This applies equally to vegetation, hair and procedural surface features.

## Expand the production representation

If the target depends on convincing form, texture or a particular illustration tradition, a drawing library alone may not supply it. Consider authored raster layers, licensed source imagery, suitable image authoring capabilities, 3D projection, or mixed media within the deliverable's requirements. Use [capability catalog](capabilities.md#image-marks-form-and-light) to explore practical examples and compare alternatives. Inspect silhouette, material and composition before adding detail; a brush engine is not a substitute for drawing judgment. Preserve source layers and masks when editability or interaction matters.

## Diagnose and adapt

| Symptom | Likely cause to check |
| --- | --- |
| Wash looks like hard vector fills | Layers too similar or opaque, missing edge variation |
| Wash shape becomes a fuzzy blob | Deformation overwhelms base shape |
| Hatching cuts across curved form | Screen-space direction unrelated to surface |
| Ink pools at every join | Multiple separately stamped segments |
| Details shimmer in motion | Per-frame resampling, undersampling, or temporal aliasing |
| All art looks like one example | Reused subject/composition/palette instead of just the mark mechanism |

Transfer: change shape, palette, scale and composition independently. A brush mechanism is not an art direction. Linked examples are externally demonstrated; this synthesis has not been rendered or compared in Whip.
