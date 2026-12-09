# Motion choreography

Use when a motion piece feels like disconnected effects, identities jump, timelines break when duration changes, or the user needs purposeful animation. Do not prescribe spring, easing or morph for every task.

## Make the motion representable

Select the representation for the behavior: authored key poses and timing for deliberate choreography; derived state for related components; physics for responsive continuous behavior; procedural fields for mass variation; reference fitting or native animation tools for difficult deformations when available. A single text object cannot produce letter-by-letter motion without a representation exposing those units. Preserve accessibility, legibility and the semantic text when splitting rendered text.

For a reference, inspect actual playback if possible. Extract which objects persist or are replaced, key poses, paths, pivot, timing and spacing, dependencies, camera versus object motion, and holds. A contact sheet shows selected moments but not speed, acceleration, synchronization or readability in playback.

## Event-relative construction

If an element moves into a new role, keep identity where meaningful; update transform, geometry or parent rather than fade-and-recreate unless a cut is the intended effect. Use a shared progress or event time for dependent motions. For example, if a panel is revealed as an object arrives, make reveal depend on arrival or travel progress, not an unrelated timestamp. Expose travel duration once; derive arrival and dependent delays. Keep separate tracks for unrelated movements. Choose overlap, pauses and pacing for the communication; constant motion is not mandatory. Hard cuts and discontinuity are expressive options.

For expressive impact, define anticipation/contact/recovery when meaningful, not universal animation phases. See [experience](experience.md) for interaction and sound.

## Working external examples

For complete films, shot construction, and editing, see [film and editing](film.md). For authored interactive motion, timeline editors, graphics engines and state-driven alternatives, see [capability catalog](capabilities.md#time-motion-and-interaction). Choose by the expressive and functional controls needed, not by tool popularity.

- [Sublevel marketing-videos](https://github.com/sub-level/marketing-videos) contains Remotion compositions and reusable motion/audio primitives; inspect examples and the [launch film case](https://github.com/sub-level/marketing-videos/blob/main/docs/case-studies/launch-film.md). Use the project's compatible version; separate sample code from proprietary film assets.
- [Motion Canvas](https://motion-canvas.io/docs/signals/) shows derived values: bind a label, line endpoint and measured value to the same animated radius rather than animate three independent positions.
- [Material motion choreography](https://m1.material.io/motion/choreography.html) illustrates continuity via shared elements for interfaces, not a film-wide mandate.

## Observed production failures

Sublevel reports camera scaling affected layout/overflow in its Remotion setup. Inspect viewport bounds and layout after zoom; isolate transformed content in an appropriately sized clipping container. A whole-composition crop of landscape video did not suffice for portrait layout; recompose important objects for aspect ratio while preserving choreography. These are case-specific fixes, not generic CSS laws.

| Symptom | Check |
| --- | --- |
| Slideshow feel | Identity, transition correspondence, relationships between shots |
| All elements move together | Relative event timing, primary vs supporting motion |
| Movement has no weight | Spacing/acceleration, anticipation/contact, stopping behavior |
| Unexpected loops | Playback lifecycle and event triggers |
| Text cannot be read | Hold time, density, camera movement, viewport |
| Timing edits break scene | Duplicated timestamps and hardcoded dependent values |

Inspect real playback at intended speed, plus the moments likely to fail. In interfaces also exercise input interruption and reduced motion. Linked implementations are not bundled or run-tested by Whip.
