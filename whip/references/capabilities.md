# Capability catalog — discover what can be made

Selective external entry points, not a style menu, bundled dependencies or a ranking. Read only the relevant section; existing [craft recipes](INDEX.md) explain judgment and diagnosis. Reviewed public documentation and examples on 2026-12-10; links are upstream and may change. No external implementation was executed, no gallery was independently rated and no asset or code is redistributed here.

## Find a usable capability

When you do not know what to look for, or cannot turn a discovered method into usable control, read [discovery and acquisition](discovery.md). The catalog is deliberately incomplete; do not infer that missing disciplines, methods or tools are unsuitable.

Start with an expressive property or a promising demonstrated possibility, not just a tool name. Inspect the actual result (or acknowledge if only documentation is accessible) and the implementation that produces it. Find the smallest relevant example and learn its representation, meaningful artistic controls, runtime/authoring requirements, and constraints. Check whether it contributes to the whole and whether it can be adapted without inheriting incidental style, structure or assets. Existing tools, native features and proven project capabilities may be the best choice. Search beyond this catalog when an important possibility is missing. Do not install everything; use trusted, compatible versions and inspect licenses of code, media, fonts and dependencies separately.

## Vocabulary and asset discovery entry points

These are browseable collections and demonstrations, not prescribed styles or an exhaustive artistic atlas.

| Explore | Entry point and use |
| --- | --- |
| Lettering, editorial composition, graphic history and type specimens | [Letterform Archive Online Archive](https://letterformarchive.org/online-archive/): browse actual artifacts using the collection's vocabulary, compare treatments and follow unfamiliar terms. Viewing access is not blanket reuse permission. |
| Historical art, objects, costume and visual culture | [Met Open Access](https://www.metmuseum.org/hubs/open-access) and [Cleveland Museum of Art API](https://www.clevelandart.org/open-access-api): search collection terms, inspect work and metadata, obtain item-level eligible images. |
| Natural history, material culture, specimen references | [Smithsonian Open Access tools](https://www.si.edu/openaccess/devtools) and [NMNH data access](https://naturalhistory.si.edu/research/idsc/data-access): look for source photographs, specimen records and 3D data. Some records have only open metadata; verify individual media rights and scientific identity. |
| Unfamiliar computational art and visual mechanisms | [OpenProcessing](https://openprocessing.org/), [Processing examples](https://processing.org/examples/), [Book of Shaders examples](https://thebookofshaders.com/examples/): browse demonstrated outcomes and trace their construction; inspect sketch-specific rights, dependencies and actual runtime. |

## Image, marks, form and light

| Expressive possibilities | Working entry point and controls | Boundary |
| --- | --- | --- |
| Pigment washes, grain, irregular marks, print-like layering | [p5.brush gallery and library](https://p5-brush.cargo.site/) and [p5 examples](https://p5js.org/examples/); brush profile, mark path, density, color and seed. [Rendering recipe](rendering.md). | Technique does not supply anatomy or composition; match library version and renderer. |
| Painted character acting, ink contours, held drawings, stable paper | [Painted Animation starter](https://github.com/tuzhechen2005/opus-video-skills/tree/main/skills/painted-animation/template); read ANIMATION_GUIDE and core helpers, inspect a scene. Separate pose, surface treatment, camera, timing and intrinsic randomness. | Its restrictions serve a particular cartoon style, not every project. Audit bundled characters and other assets; underlying kit is described as MIT. |
| Hand-authored raster layers, painting, mixed media | [Krita scripting](https://docs.krita.org/en/user_manual/python_scripting/introduction_to_python_scripting.html) and [animation scripting example](https://scripting.krita.org/lessons/animation); document/layers, frame import, native authoring actions. | Requires compatible Krita; scripting does not replace painting ability. Existing source art or supported image tools may be better for complex forms. |
| Organic volumes, sculptural silhouettes, procedural variation | [Blender Python quickstart](https://docs.blender.org/api/current/info_quickstart.html), [Geometry Nodes hands-on course](https://studio.blender.org/training/geometry-nodes-from-scratch/); curves, mesh, node inputs, transforms, instances. [Form recipe](form.md). | Native Blender version, topology and editable controls matter; some course files require access. |
| Real-time shading, light, reflection, refraction, deformation | [Three.js examples](https://threejs.org/examples/); inspect source for the exact shader/material/lighting/animation demo. [Material recipe](materials.md). | Example is a mechanism, not a production-ready scene; check renderer and device compatibility, demo assets. |
| Physically plausible textures, object surfaces, environment lighting | [Poly Haven](https://polyhaven.com/) and [asset license](https://polyhaven.com/license); choose HDRI, texture maps, geometry and scale; integrate with art-directed lighting. | CC0 assets do not imply every website use or API is unrestricted; avoid mismatched or generic asset collections. |

## Time, motion and interaction

| Expressive possibilities | Working entry point and controls | Boundary |
| --- | --- | --- |
| Spatial navigation, typography in motion, page transitions, scroll, shader interaction | [Codrops Creative Hub](https://tympanus.net/codrops/hub/all/codrops/); filter by desired mechanism, open demo and source. [GSAP ScrollTrigger](https://gsap.com/docs/v3/Plugins/ScrollTrigger/) for progress, scrub, timing. | Do not adopt an entire demo layout by default. Preserve navigation, touch, keyboard and reduced motion; inspect each license. |
| Authored trajectories and parameter choreography | [Theatre.js sequence guide](https://www.theatrejs.com/docs/latest/manual/sequences), [Motion Canvas signals](https://motion-canvas.io/docs/signals/); keyframes, interpolation, shared progress, scene properties. | Editor/runtime and output contract differ; do not add a timeline engine for simple transitions. |
| Stateful character/UI animation | [Rive state machine examples](https://github.com/rive-app/help-center/blob/master/editor/state-machine.md), runtime docs linked from [Rive](https://rive.app/); blend states, inputs and transitions. | Requires suitable editable animation and runtime access; do not assume an agent can author a native file without tools. |
| Shot choreography, sequence, editing, sound | [Film recipe](film.md) routes to Lemo-Opuscar, Shotcraft, Remotion, HyperFrames and Blender production examples. | Distinguish interactive runtime from deterministic video time; an MP4 is not an interactive website. |

## Layout, type, graphics and information

| Expressive possibilities | Working entry point and controls | Boundary |
| --- | --- | --- |
| Typography with character and real hierarchy | [Google Design type selection](https://design.google/library/choosing-web-fonts-beginners-guide), [variable-font guide](https://googlefonts.github.io/gf-guide/variable.html), [p5 typography examples](https://p5js.org/examples/); actual text samples, axes, tracking, measure, baseline and glyph geometry. | Test exact font, language and intended size; font rights differ. Keep semantic text where needed. |
| Book, poster, editorial page and document composition | [Typst page setup examples](https://typst.app/docs/guides/page-setup/), [text controls](https://typst.app/docs/reference/text/text/); page, columns, flow, placement, rhythm, text and images. | Only use when output supports the brief; do not substitute PDF for editable slides or another required format. |
| Data-driven graphics, diagrams, visual narrative | [Observable Plot example collection](https://observablehq.com/%40observablehq/-/collection/plot-examples) (alternate [official marks documentation](https://observablehq.com/plot/features/marks)), [Penrose](https://penrose.cs.cmu.edu/), [information recipe](information.md); encoding, marks, constraints, geometry and annotation. | Data truth, source semantics and accessibility first; examples are not evidence that a chart or slide communicates effectively. |
| Interface/UX patterns and richer visual grammar | [Interface](interface.md), [UX](ux.md) recipes, [GOV.UK patterns](https://design-system.service.gov.uk/patterns/), [Codrops](https://tympanus.net/codrops/hub/all/codrops/); task flow and state, composition, transitions, recovery. | Established conventions can be excellent; judge actual user tasks separately from aesthetic quality. |

## Environments, games, sound and narrative

| Expressive possibilities | Working entry point and controls | Boundary |
| --- | --- | --- |
| World structure, land use, landscape and asset placement | [Mapgen4 interactive study and source](https://www.redblobgames.com/maps/mapgen4/), [Infinigen](https://github.com/princeton-vl/infinigen), [environment recipe](environment.md); shared spatial structure, parameters, masks and instance distribution. | A terrain demo is not a playable map or coherent world; account for traversal, style, performance and compute. |
| Gameplay feedback, particles, shaders, physics and cameras | [Godot playable demos](https://godotengine.github.io/godot-demo-projects/) with [source projects](https://github.com/godotengine/godot-demo-projects), [experience recipe](experience.md); emitters, events, lifetimes, curves, camera and response. | Match engine/version; test feedback with real gameplay rather than effect previews alone. |
| Sound design, musical arrangement, event-synchronized audio | [Tone.js examples and docs](https://tonejs.github.io/), [Strudel](https://strudel.cc/), [music recipe](music.md); transport, synthesis, envelopes, patterns, effects, dynamics. | Preview/listen to actual audio; do not treat randomized notes as composition. Check sample rights and autoplay/audio constraints. |
| Branching storytelling, character state and interactive prose | [Ink web tutorial](https://www.inklestudios.com/ink/web-tutorial/) and [runtime/source](https://github.com/inkle/ink); knots, choices, conditions, variables and diverts. [Writing recipe](writing.md) for voice and revision. | Branching representation is not literary skill; for linear prose, native text may be more expressive and efficient. |

## Use the mechanism, not the incidental style

Illustrative transfer: a painted film's identity-seeded surface variation could stabilize brush marks in an interactive gallery; its authored camera holds might inform how a visitor explores an illustration. A scientific gallery might instead use an authentic specimen image with separately authored semantic overlays. Neither requires importing the film's palette, character, timeline engine or page layout. Choose according to the intended experience, compare actual results, and keep the strongest construction. These transfers are proposals, not tested outcomes.
