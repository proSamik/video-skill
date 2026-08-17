# ScreenStudio Tutorial + Talking Head — Remotion Prompt Template

Use this whole file as the prompt. Replace only values inside `[BRACKETS]`; the defaults are intentionally usable.

## Reference keyframes

| Default ScreenStudio layout | Exact transcript-timed 2× focus |
| --- | --- |
| ![White and brown ScreenStudio tutorial layout with circular talking-head presenter](screenstudio-tutorial-talking-head/keyframes/01-default-layout.png) | ![Tutorial focused at 2× while the presenter camera remains unchanged](screenstudio-tutorial-talking-head/keyframes/02-exact-2x-focus.png) |

Use these stills as visual direction for composition, spacing, palette, caption treatment, and camera behavior. They are references rather than fixed content; adapt the focus coordinates and tutorial imagery to the supplied media.

## Objective

Create a polished, editable Remotion composition that combines a screen-recorded tutorial with a looping talking-head presenter. The result should feel exported from Screen Studio: a clean desktop canvas, rounded screen recording, soft depth, transcript-timed 2× focus zooms, a stable circular presenter camera, and readable captions.

Build the editor preview first. Do not render or export a video until I explicitly approve the preview.

## Inputs and canonical names

Expect these files inside `public/media/`:

- `tutorial.mp4` — required; the master timeline, screen recording, narration, and authoritative audio.
- `talking-head.mp4` — required; the presenter visual. It may be shorter than the tutorial, so loop it silently until the end.
- `tutorial.srt` — strongly preferred; the tutorial transcript and caption source.

If supplied files have different names, inspect them by duration, resolution, frame rate, and audio streams, then copy or reference them using the canonical names above. Never overwrite the originals. If the transcript is missing, create one with local transcription when available; otherwise ask only for the transcript.

Project variables:

- Composition ID: `ScreenStudioTutorial`
- Resolution: `[1920x1080]`
- Frame rate: `[30]` fps
- Brand accent: `[#b87423]`
- Dark accent: `[#8b571d]`
- Canvas mood: `[white with warm paper surfaces and restrained brown details]`
- Caption style: `[centered white pill, bold near-black text, warm border]`

The composition duration must match `tutorial.mp4`. Keep the tutorial audio unchanged and at normal speed.

## Visual design system

Use a light editorial system with the discipline of an elegant SaaS landing page:

- Canvas: `#ffffff`
- Warm surface: `#f5f2e8`
- Hairline border: `#e6e1d3`
- Stronger divider: `#d3cab0`
- Primary accent: `#b87423`
- Dark accent: `#8b571d`
- Heading text: `#15120c`
- Body text: `#58513f`
- Muted labels: `#79715a`

Use Bricolage Grotesque for large display text, IBM Plex Sans for body copy, and IBM Plex Mono for small uppercase labels. Load them through `@remotion/google-fonts` with only the required Latin weights.

```ts
import {loadFont as loadDisplayFont} from "@remotion/google-fonts/BricolageGrotesque";
import {loadFont as loadSansFont} from "@remotion/google-fonts/IBMPlexSans";

export const {fontFamily: displayFontFamily} = loadDisplayFont("normal", {
  weights: ["600", "700", "800"],
  subsets: ["latin"],
});
export const {fontFamily: sansFontFamily} = loadSansFont("normal", {
  weights: ["400", "500", "600", "700"],
  subsets: ["latin"],
});
```

Design patterns:

- Treat white as the dominant color and `#b87423` as punctuation, not a full-screen fill.
- Use small mono eyebrows with wide tracking and a brown dot.
- Use generous negative space, large display headlines, concise body copy, and clear hierarchy.
- Prefer 14–22 px radii, thin warm borders, and soft brown-tinted shadows.
- Use warm paper cards rather than dark glass panels.
- Keep decorative grids extremely faint and brown-tinted.
- Avoid neon glows and unrelated purple, blue, green, or red accents.

## Required build

### 1. ScreenStudio-style stage

- Place the tutorial inside a large 16:9 viewport with rounded corners, a subtle white border, and a deep soft shadow.
- Leave a small canvas margin around the viewport so the background is visible.
- Use a restrained white-to-warm-paper gradient, a faint brown grid, and one or two very soft brown glows. The screen recording remains the visual priority.
- Make the main tutorial viewport editable in Remotion Studio using `Interactive.Div`.
- Do not crop important tutorial UI in the default 1× state.

### 2. Stable presenter camera

- Place `talking-head.mp4` in a circular camera bubble near the bottom-right.
- Default size: about 280 px on a 1920×1080 composition.
- Add a light border, a soft shadow, and a small live-status dot.
- Use `objectFit="cover"`; choose an `objectPosition` that keeps the face centered.
- Loop the talking-head video and keep it muted. `tutorial.mp4` is the only audio source.
- The presenter bubble must be a sibling of the tutorial viewport, never a child of the zoomed screen. Tutorial zooms must not move, scale, crop, or distort the face camera.

Small implementation pattern:

```tsx
<Video
  src={staticFile("media/talking-head.mp4")}
  loop
  muted
  objectFit="cover"
  style={{height: "100%", width: "100%"}}
/>
```

### 3. Transcript-driven 2× focus zooms

Do not zoom continuously. Analyze the transcript and choose approximately `[12–20]` genuinely important phrases: the concept name, an API, a code line, a warning, a diagram label, or the result being explained.

For every focus moment:

1. Align the event to the exact spoken word or phrase. Use word-level timestamps when available; never guess timing from paragraph-level subtitles.
2. Inspect the tutorial frame at that timestamp.
3. Record the normalized `(x, y)` position of the visible item being discussed.
4. Animate from 1× to exactly 2× around that position, hold briefly, then return to 1×.
5. Use roughly 10 frames to enter and 12 frames to exit, with smooth easing.
6. Keep each event short—normally 2.0 to 2.8 seconds—and leave ordinary sections completely unzoomed.
7. If two important phrases are too close together, merge them into one intentional focus move instead of rapidly punching in and out.

Store focus data separately so the timing can be edited without touching the component:

```ts
export type ZoomEvent = {
  start: number;
  end: number;
  x: number;
  y: number;
  label: string;
};

export const ZOOM_EVENTS: ZoomEvent[] = [
  // Replace with timings measured from tutorial.srt / word alignment.
  {start: 12.6 * 30, end: 15 * 30, x: 0.5, y: 0.66, label: "Key concept"},
];
```

The camera state should interpolate position and scale from the current frame:

```ts
const progress = interpolate(
  frame,
  [event.start, event.start + 10, event.end - 12, event.end],
  [0, 1, 1, 0],
  {extrapolateLeft: "clamp", extrapolateRight: "clamp"},
);

const scale = 1 + progress; // exactly 1× → 2×
const x = 0.5 + (event.x - 0.5) * progress;
const y = 0.5 + (event.y - 0.5) * progress;
```

Apply that camera only to the tutorial video:

```tsx
const left = (0.5 - x * scale) * 100;
const top = (0.5 - y * scale) * 100;

<Video
  src={staticFile("media/tutorial.mp4")}
  volume={1}
  style={{
    position: "absolute",
    width: `${scale * 100}%`,
    height: `${scale * 100}%`,
    left: `${left}%`,
    top: `${top}%`,
  }}
/>
```

Optionally show a tasteful cursor and one soft click ring at the focus coordinate. It must support the explanation, not become a repeated gimmick.

### 4. Captions

- Parse `tutorial.srt` with `@remotion/captions`.
- Display only the currently active caption.
- Use a centered white caption pill with a warm border and soft brown-tinted shadow near the bottom, while avoiding the face bubble.
- Fade each caption in and out over a few frames.
- Keep terms, names, and code identifiers exactly as spoken or shown.
- Make captions editable with `Interactive.Div` and keep them above the tutorial and presenter layers.

### 5. Remotion implementation rules

- Use `Video` from `@remotion/media` for video playback.
- Use `useCurrentFrame()`, `interpolate()`, and spring/easing functions for animation.
- Do not use CSS transitions, CSS keyframe animations, wall-clock timers, or unseeded randomness.
- Premount any timed sequences.
- Keep timing data, captions, the presenter, and the tutorial camera in separate components.
- Preserve any position, scale, or rotation changes saved through Remotion Studio.
- Keep all Remotion packages on the same installed version.

## Preview and verification

1. Run TypeScript and ESLint checks.
2. Start Remotion Studio and open `ScreenStudioTutorial`.
3. Inspect at least the beginning, three 2× focus events, one caption transition, and the final seconds.
4. Confirm the focus target is visible at the center of each 2× crop.
5. Confirm the talking head never zooms and never contributes audio.
6. Confirm there are no long stretches of unnecessary zooming.
7. Stop after preview. Report the Studio URL and the exact focus-event timestamps. Do not render the final video.

## Negative constraints

- No permanent or always-on zoom.
- No arbitrary center zoom when the highlighted item is elsewhere.
- No zoom applied to the composition root or presenter camera.
- No presenter audio, duplicated narration, or changed tutorial speed.
- No generic stock footage, extra music, or unrelated decorative scenes.
- No dark neon theme or unrelated purple, blue, green, or red accents.
- No tiny unreadable captions or captions covering the presenter’s face.
- No final render before approval.

## Deliverables

- A new Remotion project or composition implementing this template.
- Canonically named media references under `public/media/`.
- A dedicated zoom-plan file with exact word-aligned events and 2× target coordinates.
- Editable captions and presenter layers in Remotion Studio.
- A running Studio preview and a concise list of the implemented timestamps.
