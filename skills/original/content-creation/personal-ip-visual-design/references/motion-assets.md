# Motion and GIF Asset Playbook

## 1. Define the motion brief

Clarify only the parameters that materially affect production:
- intended action or emotional beat;
- framing and aspect ratio;
- full-body, half-body, or close-up;
- pace and loop behavior;
- target platform, duration, and file-size constraints.

Reuse known information and allow the user to delegate optional choices.

## 2. Preserve identity

Use the approved character specification and a canonical source image. Identify:
- stable structures that must not deform;
- moving parts and their pivot points;
- the motion path and key poses;
- how secondary elements follow the primary movement.

When motion conflicts with character fidelity, reduce motion amplitude.

## 3. Production plan

Choose a workflow supported by the actual environment:
- native image-to-video or image-to-GIF tool;
- generated keyframes followed by frame assembly;
- vector or rig-based animation for repeatable motion.

Do not claim a specific model, resolution, frame count, or transparency capability unless the tool exposes and confirms it. Never substitute a static storyboard for a requested playable GIF without clearly explaining the limitation.

## 4. Loop design

For a loop, design a movement arc that returns close to its starting state. Keep camera, canvas, character scale, and background stable. Avoid abrupt pose jumps, unintended trails, clipping, and changing proportions.

## 5. Export checks

Verify:
- the file is actually an animated GIF (or clearly label another format);
- frame sequence is coherent;
- loop transition is acceptable;
- background/alpha behavior is correct;
- dimensions, duration, and file size match the brief where measurable.

If transparency is unreliable, use a clean solid background and disclose the choice. Never use a checkerboard pattern to fake transparency.
