# ScreenStudio Tutorial + Talking Head + Two-Way Split — Remotion Prompt Template

Use this whole file as the prompt. Replace only values inside `[BRACKETS]`; the defaults are intentionally usable. This file is standalone and does not depend on another prompt.

## Reference keyframes

| Side-effect flow | Cleanup state |
| --- | --- |
| ![White and brown two-way split showing a side-effect flow and full-height presenter](screenstudio-tutorial-talking-head-split-screen/keyframes/01-side-effects-flow.png) | ![White and brown cleanup motion graphic with a full-height presenter](screenstudio-tutorial-talking-head-split-screen/keyframes/02-cleanup-state.png) |

| Debounced API calls | WebSocket connection |
| --- | --- |
| ![White and brown API-call motion graphic with a full-height presenter](screenstudio-tutorial-talking-head-split-screen/keyframes/03-api-calls.png) | ![White and brown WebSocket motion graphic with a full-height presenter](screenstudio-tutorial-talking-head-split-screen/keyframes/04-websocket.png) |

Use these stills as visual direction for the 50/50 layout, hierarchy, warm palette, information density, caption layering, and presenter crop. Derive the actual motion-graphic concepts from the supplied tutorial and transcript.

## Objective

Create a polished, editable Remotion composition from a screen-recorded tutorial, a talking-head presenter, and a transcript. Most of the video should look like a Screen Studio export: rounded tutorial viewport, premium canvas, transcript-timed 2× focus zooms, circular presenter camera, and captions.

At a few important concepts, temporarily replace that layout with a two-way split: an original motion graphic fills the left half and the presenter becomes full-height on the right half. The tutorial narration continues uninterrupted beneath the split scene.

Build the Remotion Studio preview first. Do not render or export a video until I explicitly approve the preview.

## Inputs and canonical names

Expect these files inside `public/media/`:

- `tutorial.mp4` — required; the master timeline, screen recording, narration, and only audible source.
- `talking-head.mp4` — required; visual presenter footage. Loop it silently when it is shorter than the tutorial.
- `tutorial.srt` — strongly preferred; transcript, caption source, and semantic timing guide.

If the supplied names differ, inspect media metadata and copy or reference the correct files using the canonical names above. Never overwrite the originals. If the transcript is missing, use local transcription when available; otherwise request only the transcript.

Project variables:

- Composition ID: `ScreenStudioTutorial`
- Resolution: `[1920x1080]`
- Frame rate: `[30]` fps
- Brand accent: `[#b87423]`
- Dark accent: `[#8b571d]`
- Split-scene count: `[3–5]`
- Split-scene duration: `[4–8 seconds each]`
- Caption style: `[centered white pill, bold near-black text, warm border]`

The composition duration must exactly match `tutorial.mp4`. Preserve the tutorial’s audio, timing, and playback speed.

## Visual design system

Use a light editorial system with the restraint of an elegant SaaS landing page:

- Canvas: `#ffffff`
- Warm surface: `#f5f2e8`
- Hairline border: `#e6e1d3`
- Stronger divider: `#d3cab0`
- Primary accent: `#b87423`
- Dark accent: `#8b571d`
- Heading text: `#15120c`
- Body text: `#58513f`
- Muted labels: `#79715a`

Use Bricolage Grotesque for display headlines, IBM Plex Sans for body copy, and IBM Plex Mono for uppercase eyebrows, code fragments, and status labels. Load only the required Latin weights with `@remotion/google-fonts`.

```ts
import {loadFont as loadDisplayFont} from "@remotion/google-fonts/BricolageGrotesque";
import {loadFont as loadMonoFont} from "@remotion/google-fonts/IBMPlexMono";

export const {fontFamily: displayFontFamily} = loadDisplayFont("normal", {
  weights: ["600", "700", "800"],
  subsets: ["latin"],
});
export const {fontFamily: monoFontFamily} = loadMonoFont("normal", {
  weights: ["400", "500", "600"],
  subsets: ["latin"],
});
```

Design patterns:

- Let white dominate and use `#b87423` only for emphasis, progress, active paths, and key words.
- Use small mono eyebrows with wide tracking and a brown dot above large display headlines.
- Build cards from white or `#f5f2e8`, thin beige borders, 14–22 px radii, and subtle warm shadows.
- Use generous negative space and no more than two to five words of display copy per graphic state.
- Distinguish states using fill, border weight, opacity, motion, and layout before introducing another color.
- Avoid neon glows and unrelated purple, blue, green, or red accents.

## Base ScreenStudio treatment

- Present the tutorial in a large rounded 16:9 viewport with a subtle border and deep soft shadow.
- Place it on a restrained white-to-warm-paper canvas with a faint brown grid texture and soft brown accent glows.
- Add a circular talking-head camera near the bottom-right, approximately 280 px at 1920×1080.
- Loop and mute `talking-head.mp4`; the tutorial is the only audio source.
- Use `Interactive.Div` for the tutorial viewport, presenter camera, captions, and each split-screen stage so they remain editable in Studio.
- Keep the presenter camera as a sibling of the tutorial viewport. It must remain unchanged during tutorial zooms.

Small presenter pattern:

```tsx
<Video
  src={staticFile("media/talking-head.mp4")}
  loop
  muted
  objectFit="cover"
  style={{height: "100%", width: "100%"}}
/>
```

## Transcript-driven 2× tutorial zooms

Do not zoom continuously. Choose approximately `[12–20]` important spoken phrases from the transcript. Prefer concept names, code identifiers, warnings, diagrams, UI controls, and visible results.

For every zoom:

1. Use the exact word-level spoken timing; never invent timestamps from a broad subtitle range.
2. Inspect the tutorial frame and identify the normalized `(x, y)` coordinate of the visible highlighted item.
3. Animate the tutorial only from 1× to exactly 2×, hold briefly, then return smoothly.
4. Use about 10 frames to enter and 12 frames to exit.
5. Keep normal sections at 1×. Merge focus events that would otherwise stutter against each other.
6. Do not zoom the presenter bubble, captions, background, or composition root.

Keep zoom data declarative:

```ts
export const ZOOM_EVENTS = [
  // Replace with measured transcript timing and inspected screen coordinates.
  {start: 90.46 * 30, end: 92.8 * 30, x: 0.72, y: 0.67, label: "Important API"},
];
```

Small 2× camera pattern:

```ts
const progress = interpolate(
  frame,
  [event.start, event.start + 10, event.end - 12, event.end],
  [0, 1, 1, 0],
  {extrapolateLeft: "clamp", extrapolateRight: "clamp"},
);
const scale = 1 + progress;
const x = 0.5 + (event.x - 0.5) * progress;
const y = 0.5 + (event.y - 0.5) * progress;
```

Apply `scale`, `x`, and `y` only to `tutorial.mp4`. The circular face camera must remain the same size and position.

## Two-way split scenes

Analyze the transcript and select only `[3–5]` moments where a visual metaphor genuinely improves understanding. Good candidates include a lifecycle, comparison, transformation, cleanup, request flow, connection, architecture, or before/after result.

Each selected moment becomes a short timestamped beat:

- Left 50%: an original concept-specific motion graphic designed from React, CSS, and SVG.
- Right 50%: `talking-head.mp4` shown full-height with `objectFit="cover"` and face-safe positioning.
- Audio: `tutorial.mp4` continues playing underneath at normal volume. The full-height presenter stays muted.
- Captions: remain visible above the split at the same transcript timing.
- Transition: opposing horizontal entrance, a thin illuminated divider, and a clean exit back to the tutorial layout.
- Pacing: animate in layers, settle into a gentle ambient idle, and exit cleanly. Avoid a frozen hold.

Do not simply write the spoken sentence on the left. Translate the concept into a compact visual system with two to five words of exact on-screen copy. Examples:

- Lifecycle: `RENDER → EFFECT → SYNC` with pulsing connections.
- Cleanup: a live timer stops while a memory-pressure meter falls.
- Excess requests: five request rows collapse into one debounced call.
- Connection: client/server nodes exchange packets, then `socket.close()` ends the link.

The examples describe visual grammar, not required subject matter. Derive the actual graphic from the supplied tutorial.

Store split timing separately:

```ts
export const SPLIT_SCENES = [
  // Replace with transcript-derived timings and concepts.
  {from: 31 * 30, duration: 6 * 30, kind: "concept-flow"},
  {from: 230.5 * 30, duration: 8 * 30, kind: "cleanup"},
];
```

Mount each scene as a premounted overlay. Use explicit sequences so each concept can have custom art direction:

```tsx
<Sequence from={930} durationInFrames={180} premountFor={30}>
  <SplitStage accent="#b87423" duration={180}>
    <ConceptFlowGraphic />
  </SplitStage>
</Sequence>
```

Recommended layer order:

```ts
const layers = {
  tutorial: 1,
  presenterBubble: 10,
  splitScreen: 12,
  captions: 30,
};
```

The split overlay should cover the circular presenter camera while it is active, preventing two copies of the presenter from appearing. The tutorial video stays mounted behind the overlay so its audio is continuous and frame-accurate.

## Motion-design direction

For every left-side graphic, define a timestamped mini-beat before coding:

- Element: what appears on screen.
- Motion: what it does and in which direction.
- Layout: where it sits within the left half.
- Style: palette, typography, texture, and depth.
- Timing: entrance, transformation, ambient idle, and exit.

Design with large typography, strong hierarchy, few elements, and enough negative space. Keep every concept inside the same white-and-brown visual system; differentiate scenes through composition and motion rather than a new accent color. Favor cards, nodes, paths, counters, progress bars, code fragments, and diagrams that remain legible in half a 1920×1080 frame.

## Captions

- Parse `tutorial.srt` with `@remotion/captions`.
- Show only the active caption in a centered white pill with a warm border near the bottom.
- Fade captions in and out over a few frames.
- Keep names, numbers, and code terms exact.
- Set captions above both normal and split layouts, and avoid covering the presenter’s face.
- Make the caption wrapper editable with `Interactive.Div`.

## Remotion implementation rules

- Use `Video` from `@remotion/media`.
- Use `useCurrentFrame()`, `interpolate()`, SVG values, and Remotion easing/springs for every animation.
- No CSS transitions, CSS keyframes, wall-clock timers, or unseeded randomness.
- Premount all `Sequence` content.
- Keep split scenes seek-safe: a frame must look identical whether played continuously or jumped to directly in Studio.
- Keep zoom plans, split plans, caption parsing, presenter UI, and individual graphics in separate files or components.
- Preserve Studio-authored transforms when revising existing code.
- Keep all Remotion packages on the same installed version.

## Preview and verification

1. Run TypeScript and ESLint checks.
2. Start Remotion Studio and open `ScreenStudioTutorial`.
3. Inspect the opening, at least three ordinary 2× focus events, every split scene, caption transitions, and the ending.
4. Confirm every zoom centers the exact visible item being discussed.
5. Confirm the face bubble stays unchanged during zooms.
6. Confirm the split has motion graphics on the left and one full-height presenter on the right.
7. Confirm tutorial audio and captions continue without jumps through every split transition.
8. Confirm the left graphics are concept-specific rather than generic decoration.
9. Stop after preview. Report the Studio URL, zoom-event timestamps, and split-scene time ranges. Do not render the final video.

## Negative constraints

- No always-on zoom and no arbitrary center zoom.
- No face-camera scaling during tutorial zooms.
- No two presenters visible during a split scene.
- No audio from `talking-head.mp4` and no duplicated narration.
- No split screen for most of the video; reserve it for a few strong concepts.
- No generic stock footage, unrelated B-roll, or decorative motion without explanatory value.
- No dark neon theme or unrelated purple, blue, green, or red accents.
- No tiny left-side diagrams, excessive copy, or captions hidden under overlays.
- No frozen final states; use restrained ambient motion during holds.
- No final render before approval.

## Deliverables

- A new Remotion project or composition implementing this template.
- Canonically named media references under `public/media/`.
- A word-aligned 2× zoom plan with inspected focus coordinates.
- A transcript-derived split-scene plan and custom left-side graphic for each selected concept.
- Editable tutorial, presenter, captions, and split stages in Remotion Studio.
- A running Studio preview plus a concise timestamp list. No exported video yet.
