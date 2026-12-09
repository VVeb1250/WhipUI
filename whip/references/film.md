# Film and editing — construct meaning over time

Use for short films, animation, product films, video essays and audiovisual sequences. Film can be made with code, native animation tools, generated or licensed media, practical footage, or combinations. Keep the actual deliverable and creative intent authoritative.

## Direct the experience

A shot is a perceptual and narrative choice: what changes, what is seen or withheld, how the viewer's attention travels, and what the next shot gains from it. Consider staging, shot scale, framing, viewpoint, depth, performance, contrast, rhythm, continuity, deliberate discontinuity and sound. Use holds, stillness, silence or repetition when they serve the effect. Do not force every shot to move, cut to every beat, use a single focal point or follow one genre's shot grammar. Inspect accomplished films in playback for the relevant quality, not just static frames.

## Make time and scenes controllable

Use a representation suited to the work: a frame-addressable render function for deterministic code animation, an authored timeline/rig for controlled performance, or source clips and an edit timeline for footage. Give meaningful controls to the agent/human (pose, framing, lens, timing, layers, edit points, sound cues) instead of manually encoding every pixel or baking the entire film before revision. Keep related picture, audio, captions and events synchronized through common timing data where practical. Distinguish native project/source, preview and final export. Do not require a custom engine if a compatible one exists.

Illustrative design: represent shot start, duration, scene state and cue offsets in shared time units. At an arbitrary output frame, derive scene-local time and evaluate that scene; place audio cues from the same boundaries. Changing a shot's duration then moves dependent cues intentionally. A live-action editor may instead preserve source in/out points and use native timeline operations. This is a conceptual mechanism, not executable code.

## Demonstrated production routes

| Route | Start here / transferable capability | Constraints |
| --- | --- | --- |
| Original code-driven visual film | [Lemo-Opuscar gallery](https://lemomo-ai.github.io/lemo-opuscar/), [technique guide](https://github.com/lemomo-ai/lemo-opuscar/blob/main/TECHNIQUE.md), [source](https://github.com/lemomo-ai/lemo-opuscar). Inspect a chosen demo's scene/render construction alongside its finished result. Shared time for picture, voice, score, effects and subtitles. | Mixed rights: check repository LICENSE for the specific code, style prose and media. Do not redistribute noncommercial material or assume all assets are MIT. |
| Painterly 2D character animation | [Painted Animation starter](https://github.com/tuzhechen2005/opus-video-skills/tree/main/skills/painted-animation/template), ANIMATION_GUIDE, core helpers and scene. Draw poses, maintain stable character/world identity, layer controlled variation and preview selected ranges. | A particular watercolor cartoon implementation; its bans on 3D or typography are style-specific. |
| Product motion and shot vocabulary | [Video Shotcraft](https://github.com/Vincentwei1021/video-shotcraft), [preview gallery](https://vincentwei1021.github.io/video-shotcraft/); inspect recipe and matching Remotion demo. Real product captures, editable shot logic, timing, sound design. | Apache-2.0 repo; Remotion and media have separate terms. Shot recipes can homogenize the whole when used as assembly defaults. |
| React composition or HTML-based edit | [Remotion render guide](https://www.remotion.dev/docs/render), [HyperFrames](https://github.com/heygen-com/hyperframes), [HyperFrames registry discovery](https://github.com/heygen-com/hyperframes/blob/main/skills/hyperframes-registry/references/discovery.md) and [launch project source](https://github.com/heygen-com/hyperframes-launches). Select an example or inspect catalog metadata, then adapt scene controls and render only as needed. | Check current CLI and [Remotion terms](https://www.remotion.dev/docs/license/pricing). HyperFrames launch code license excludes third-party media, brands and fonts. No automatic installation. |
| Native 3D / 2D animation | [Blender Studio films](https://studio.blender.org/films/) and [Blender Python API](https://docs.blender.org/api/current/); inspect production art, staging, rig, lighting, animation and compositing where accessible. | Access and licenses vary; realistic production can be costly. Use available rig and scene tools instead of approximating everything in browser shapes. |
| Editing and finishing existing clips | Native editor if accessible; [FFmpeg filters](https://ffmpeg.org/ffmpeg-filters.html) for trims, concat, crossfades, audio filtering and export. | FFmpeg alone does not provide visual direction; check exact media formats, frame rates, audio and export requirements. |

## Inspect the work before scaling

For costly or uncertain production, preview the smallest useful sequence that exposes the decisive qualities: acting and readability, continuity between shots, camera motion, timing against audio, or the actual compositing treatment. Do not infer motion or sound quality from contact sheets. Compare the final film in playback at intended pace where possible; inspect cut points, continuity, captions, sound balance and export duration/format as relevant. Frame strips are useful for diagnosing specific visual defects. Disclose unavailable playback or listening evidence. See [motion](motion.md), [rendering](rendering.md), [music](music.md), and [experience](experience.md) selectively.

Public source guides inspected on 2026-12-10. External projects were not run or benchmarked here; these are starting points, not proven superiority or bundled assets.
