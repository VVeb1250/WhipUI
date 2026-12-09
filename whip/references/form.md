# Organic form construction

Use when geometry reads as stacked primitives, flat ribbons, tubes or unrelated pieces; e.g. hair, petals, horns, stylized anatomy and sculptural objects. Decide which visible property the representation must express.

## Mass and representation

Block primary volumes and their overlap against the intended silhouette and relevant views. Segment according to real form or artistic structure (hair cap, fringe, sides, back, secondary locks), not a grid of equal primitives. For a continuous mass use sculpting, subdivision or a smooth implicit blend where appropriate; for controllable elongated forms use variable-section sweep/loft; for thin curved surfaces use a deformed mesh. Hair cards and guide-child strands are useful where texture/individual strands are intended. None is the universal anime hair method.

## Swept forms

A centerline alone defines flow, not volume. For a simple elliptical cross-section:
P(s,theta) = C(s) + a(s) cos(theta) U(s) + b(s) sin(theta) V(s).
C is the guide; a and b control half-width and half-thickness independently; U,V are perpendicular axes in the local cross-section plane. Choose a stable transported frame or a deliberately constrained orientation; rotate the section around its tangent for authored twist. Treat a circle section as only one option. A custom flattened/ridged profile may work for stylized hair; a thinner asymmetrical one may work for leaves.

Set root attachment, width growth, thickness, curvature and taper separately. A tip can narrow before the final curl; do not just scale every axis uniformly. Sample enough along curvature to avoid faceting, weld/cap as required, check normals and continuity. This is mathematical construction guidance, not an implemented mesh generator.

## Real agent case: anime hair

[AI × Blender hair modeling retrospective (Japanese)](https://zenn.dev/yy7613/articles/921a7fe3ffffc7). The author describes repeated procedural construction, shape problems and checks. The transferable lesson is that valid silhouette/intersection checks alone did not settle artistic quality. Thick tips combined with curling produced undesirable shapes; moving taper earlier and changing profile/orientation helped the author's chosen hair but introduced a gap tradeoff. Do not copy the case-specific dimensions. Compare root-to-tip width at consistent relative positions and inspect overlap after thinning. Prefer a few representative locks in context before expanding a bad generator.

[Artist curve examples](https://pancake_manicure.artstation.com/projects/PmmLgL) and [flat modeling / deformation discussion](https://blenderartists.org/t/flat-modeling-anime-toon-hair/1204349) show alternative representations. Use the current Blender API docs for exact calls. No external mesh or code bundled.

| Symptom | Check / change |
| --- | --- |
| Rubber hose | Constant circular section; width/thickness relationship |
| Plastic sheet | Insufficient curvature across width, thickness or profile |
| Octopus-like curled tips | Tip width before bend, curl shape, end orientation |
| Twist jumps | Frame degeneracy or unintended normal flip |
| Parallel curtains | Same guide/width repeated, weak parent mass and overlap |
| Gaps after taper | Supporting volume, root and neighboring coverage |
| Fine details but poor form | Primary silhouette/mass; details cannot fix it |

Inspect current real renders from relevant views and intended scale. For a rigged asset, inspect deformation in use, not just the rest pose. Transfer the sweep mechanism to other forms, not hair proportions. Sources demonstrate particular approaches; no Whip transfer result.
