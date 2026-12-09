# Procedural environments

Use for constructed landscapes, spatial scenes, generated maps or inconsistent placement. Build the relationships needed for the intended experience, not an unnecessarily complete simulation of nature.

## Shared spatial structure

Define only the context fields that matter: e.g. elevation/slope, drainage, paths/access, regional density, land use, obstacles and intended landmarks. Components read and refine consistent context. Distinguish hard constraints (must not intersect; traversable required route) from soft preferences (trees cluster here; road prefers low grade). Separate asset generation from placement without losing their coupling.

For terrain, build major landforms before details; align new ridges, channels or surface detail with the underlying structure where credibility requires it. Water needs a connected drainage model if hydrology is part of the experience. In a stylized still image, a plausible composition may be enough. [Mapgen4](https://www.redblobgames.com/maps/mapgen4/) and its [source](https://github.com/redblobgames/mapgen4) demonstrate connected height, rainfall, water flow and biome information. The [de-optimization retrospective](https://www.redblobgames.com/blog/2025-04-22-de-optimizing-mapgen4/) is a reminder to keep exploration adaptable before performance specialization.

For settlements, infer why access, land suitability, paths and buildings relate. Use road cost from terrain and access; route and building placement should influence each other where relevant. Do not impose one historical settlement pattern on every setting. [Procedural villages](https://perso.liris.cnrs.fr/apeytavi/website/publication/hal-00694525/) is a concrete small-village method, not a universal urban model.

## Placement and variation

Specify semantic relationships (rooted on ground, attached to wall, beside route, inside region, oriented to access) then use actual geometry/raycast/constraints to calculate transforms. Use extents and contact surfaces, not only object centers. For scatter, compute allowed masks, region density, clearance and varied group shape; sample within them, not uniformly across all land. Use stable seeds for intrinsic variants and keep structural variation separate. Do not blindly exclude all overlaps; some are deliberate and credible.

[InfiniDream](https://arxiv.org/abs/2610.26853) compares procedural assets and semantic/constraint-driven placement with agent placement; [project examples](https://yichuanh.github.io/infinidream-page/) illustrate its photorealistic scene target. Its placement and camera assumptions are not sufficient for all-angle playable worlds. [Horizon Zero Dawn GDC placement talk](https://www.gdcvault.com/play/1024120/GPU-Based-Run-Time-Procedural) is an artist-directed rule-based production case. Use existing generators such as [Infinigen](https://github.com/princeton-vl/infinigen) only when their environment and asset goals match.

| Symptom | Check |
| --- | --- |
| Floating/sunken props | Contact geometry, anchoring and terrain sample |
| Roads ignore landscape | Grade, crossing and access costs |
| Rivers look painted on | Drainage, banks, terrain relation |
| Forest is random confetti | Region masks, group density and boundaries |
| Repeated village identity | Layout and land-use variation, not only asset color |
| One beautiful seed | Structural diversity and overfit |

Inspect integrated output, junctions, scale and relevant viewpoints/seeds when generating procedural assets. For games check the actual mobility, navigation and visibility contract; don't sacrifice playability for a screenshot. Avoid ecological or geological simulation beyond the task's needs. External demonstrations do not establish Whip's quality gains.
