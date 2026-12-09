# Materials and lighting

Use for plastic-looking surfaces, weak material distinction, stylized shading or an environment whose light obscures form. Appearance depends on form, material, lighting, camera and color pipeline; diagnose before changing sliders.

## Build a material from structure

Separate material substrate, surface features, coating/state, and how these affect color, relief and scattering. Use a shared structure or mask where properties physically or artistically correspond, with channel-specific remapping and independent microstructure when needed.

Example: wood has directional grain and knots. Generate or obtain its structure; map it to base color and small relief with different ranges. A painted coating can cover some grain; a wear mask can expose substrate and change reflectance, roughness and height coherently. Do not feed identical unmodified noise to every socket. Inspect scale at intended viewing distance. [Procedural Wood Material](https://not-lonely.com/blog/tutorials/procedural-wood-substance-designer/) is an artist workflow with layer/mask examples.

[Material Apprentice](https://materialapprentice.github.io/) investigates retrieval of artists' construction processes rather than just final node graphs. Use the sequence, intended effect, dependencies and adjustable ranges of a source recipe; preserve its useful invariants when adapting. Its comparative findings concern a specialized system, not proof of this text-only skill.

## Art-directed shading

For photorealistic output use renderer-appropriate physically based material conventions and plausible lighting. For stylized output, identify which physical response conflicts with the intended image and expose a local artistic control. A simple toon lighting term is a threshold of dot(N,L); changing light vector, normals or threshold changes the shadow boundary. If a face has the wrong shadow shape, changing a global ramp alone may be insufficient. Consider artist-authored normals, region masks, local light direction or shadow colors where the medium allows. [Arc System Works GDC talk](https://www.gdcvault.com/play/1022031/GuiltyGearXrd-s-Art-Style-The) documents controls in Guilty Gear Xrd. Its tightly directed presentation differs from a freely relit world. [Pixar stylization](https://renderman.pixar.com/stories/stylization-at-pixar) shows examples of intentionally art-directed effects, not a universal shader.

## Lighting construction

Establish readable masses in grey or basic materials if the lighting relationship is unclear. Give each relevant light a purpose (reveals form, establishes mood, separates planes, indicates a task/route); unnecessary lights can reduce useful contrast. Control size/direction/color/intensity as appropriate, exposure and view transform together. Do not assume three-point lighting, high contrast, bloom or rim light is required.

| Symptom | Check |
| --- | --- |
| Plastic skin | Highlight size/direction, roughness/specular, scattering, light and form |
| Metal looks painted | Metallic response, actual environment reflections, roughness |
| Cloth looks rubbery | Fiber-scale anisotropy/sheen when relevant, folds and lighting |
| Every material looks alike | Distinct response to light, not only different color |
| Shadow looks wrong on stylized face | Normals, threshold, region control, light vector |
| Export differs | Color vs non-color data, normal convention, supported extensions, view transform |

Use [Khronos glTF sample assets](https://github.khronos.org/glTF-Assets/) to isolate renderer compatibility where glTF is relevant, and [Blender color management](https://docs.blender.org/manual/en/latest/render/color_management.html) for version-specific setup. Compare material under relevant shape/view/light variation, not only a favorable preview sphere. Hand-painted shadows are valid when intended; don't erase them to satisfy a PBR rubric. No shaders or external assets bundled.
