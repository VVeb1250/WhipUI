# Audiovisual and interactive craft

Use when feedback feels weak, noisy, mistimed or disconnected from action. First diagnose control, physics and usability separately from amplification. [Designing Game Feel: A Survey](https://doi.org/10.1109/TG.2021.3072241) distinguishes tuning physical behavior, amplifying feedback and supporting action. Adding juice cannot repair broken control.

## Meaningful events

Have visual, sound and optional haptic responses consume a shared event or authoritative state (outcome, time, location, importance, material, magnitude where relevant). A failed action, normal success and major outcome should be distinguishable. Use a channel when it conveys or strengthens meaning, not to satisfy an effect count. Feedback intensity and frequency need restraint, user control and context. [CHI 2024 Juicy Game Feedback](https://doi.org/10.1145/3613904.3642656) investigates relationships between feedback properties and motivation; more intensity is not inherently better.

For impact, derive contact feedback from the actual contact event; keep subsequent decay and recovery related to it. Don't move game state or targeting as a side effect of a purely presentational camera offset. For a cinematic, authored sync may be the right representation instead.

## Existing camera example

[Bevy 2D screen shake](https://bevy.org/examples/camera/2d-screen-shake/) demonstrates a trauma value in [0,1], a nonlinear shake response and decay. A small adaptation is T=max(0,T-decay*dt), offset=maxAmplitude*T^2*continuousSignal(t), added to a base camera transform rather than accumulated indefinitely. Use the actual engine version; bound translation/rotation, keep input and camera logic coherent, and provide a reduced/disabled option when appropriate. This is an effect choice, not a required enhancement.

## Audio

Choose production representation for the desired sound. A synthesizer is good for stylized tones and abstract feedback; physical models require a suitable mechanism; sample-based Foley is often better for realistic footsteps or doors; native generation may provide a difficult bespoke sound. Layer by role when useful: transient (onset), body (weight/timbre), tail (decay/space), or ambience/action/narrative layers. Don't impose all layers on every sound. Align meaningful onsets, avoid clipping/masking and uncontrolled polyphony, and preserve important cues at realistic playback level.

[Game audio feel tool: jsfxr](https://sfxr.me/) offers editable retro synthesis. [Earshot](https://github.com/Leonxlnx/earshot) records both successful and unsuccessful procedural SFX methods; its author reports difficulty with realistic Foley from formulas. Treat author evaluation as case evidence, not a benchmark. [SoundStager](https://www.dgp.toronto.edu/~suhyeon423/publications/soundstager/) studies controllable layered soundscape generation.

If taste is uncertain, an audition of a few meaningful variants lets the user react without knowing DSP terms. Listen to actual output if supported; metadata, waveform or spectral checks cannot certify the sound's artistic effect. Do not claim listening you cannot perform. Consider [accessibility guidelines](https://learn.microsoft.com/en-us/xbox/accessibility/guidelines) for critical cues, audio levels, motion and flash control.
