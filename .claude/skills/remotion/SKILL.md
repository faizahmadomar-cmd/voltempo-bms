---
name: remotion
description: Building programmatic videos with Remotion (React-based video framework). Use when creating, editing, or rendering Remotion compositions, working with animations, sequences, timing, audio, images, or deploying renders via Lambda/Cloud Run.
---

# Remotion Development

Remotion lets you create videos programmatically using React. Every frame is a React component rendered at a specific `currentFrame` value.

## Core Concepts

### useCurrentFrame
```tsx
import { useCurrentFrame } from "remotion";

const MyComp = () => {
  const frame = useCurrentFrame(); // 0-based frame number
  return <div style={{ opacity: frame / 30 }}>Hello</div>;
};
```

### interpolate
Maps a range of input values to output values with optional extrapolation control:
```tsx
import { interpolate } from "remotion";

const opacity = interpolate(frame, [0, 30], [0, 1], {
  extrapolateLeft: "clamp",
  extrapolateRight: "clamp",
});
```

### spring
Physics-based animation (preferred over linear interpolate for natural motion):
```tsx
import { spring, useVideoConfig } from "remotion";

const { fps } = useVideoConfig();
const scale = spring({ frame, fps, config: { damping: 10 } });
```

### useVideoConfig
Access composition metadata:
```tsx
const { width, height, fps, durationInFrames } = useVideoConfig();
```

## Project Structure

```
src/
  Root.tsx          # registerRoot + all compositions
  MyComp.tsx        # individual composition components
  index.ts          # entry: import Root, call registerRoot
remotion.config.ts  # webpack/bundler overrides
package.json
```

### Root.tsx pattern
```tsx
import { Composition } from "remotion";
import { MyComp } from "./MyComp";

export const RemotionRoot = () => (
  <>
    <Composition
      id="MyComp"
      component={MyComp}
      durationInFrames={150}
      fps={30}
      width={1920}
      height={1080}
      defaultProps={{ title: "Hello" }}
    />
  </>
);
```

### index.ts
```ts
import { registerRoot } from "remotion";
import { RemotionRoot } from "./Root";
registerRoot(RemotionRoot);
```

## Sequences & Timing

```tsx
import { Sequence } from "remotion";

// Renders children only during frames [from, from+durationInFrames)
// useCurrentFrame() inside returns 0-based within the sequence
<Sequence from={30} durationInFrames={60}>
  <Title />
</Sequence>
```

## AbsoluteFill

```tsx
import { AbsoluteFill } from "remotion";
// Equivalent to: position:absolute, top/left/right/bottom: 0
<AbsoluteFill style={{ backgroundColor: "white" }}>
  {children}
</AbsoluteFill>
```

## Audio & Video

```tsx
import { Audio, Video, staticFile } from "remotion";

<Audio src={staticFile("voiceover.mp3")} startFrom={0} endAt={90} />
<Video src={staticFile("clip.mp4")} startFrom={0} />
```

Place assets in `public/` folder; reference with `staticFile("filename")`.

## Images

```tsx
import { Img, staticFile } from "remotion";
<Img src={staticFile("logo.png")} />
// or remote:
<Img src="https://..." />
```

## OffthreadVideo (performance)

For complex compositions, prefer `OffthreadVideo` over `Video` — it renders frames on a separate thread:
```tsx
import { OffthreadVideo, staticFile } from "remotion";
<OffthreadVideo src={staticFile("clip.mp4")} />
```

## Easing

```tsx
import { interpolate, Easing } from "remotion";

interpolate(frame, [0, 30], [0, 1], {
  easing: Easing.bezier(0.8, 0, 0.2, 1),
  extrapolateLeft: "clamp",
  extrapolateRight: "clamp",
});
```

## Series

Lay out sequences one after another automatically:
```tsx
import { Series } from "remotion";

<Series>
  <Series.Sequence durationInFrames={40}><Intro /></Series.Sequence>
  <Series.Sequence durationInFrames={60}><Main /></Series.Sequence>
  <Series.Sequence durationInFrames={30}><Outro /></Series.Sequence>
</Series>
```

## Loop

```tsx
import { Loop } from "remotion";
<Loop durationInFrames={30} times={3}><Spinner /></Loop>
```

## Freeze

Freeze a child component at a specific frame:
```tsx
import { Freeze } from "remotion";
<Freeze frame={15}><Background /></Freeze>
```

## Noise / Random

Deterministic random values (same seed = same value per render):
```tsx
import { random, noise2D } from "remotion";
const val = random("my-seed"); // 0–1
const n = noise2D("seed", x, y); // -1 to 1, useful for organic motion
```

## Prefetch / delayRender

For async data or fonts:
```tsx
import { delayRender, continueRender } from "remotion";

const handle = delayRender();
useEffect(() => {
  fetchData().then(() => continueRender(handle));
}, []);
```

## CLI Commands

```bash
npx remotion studio          # open preview in browser
npx remotion render MyComp   # render to MP4
npx remotion render MyComp --output=out.mp4 --codec=h264
npx remotion render MyComp --props='{"title":"Hi"}'
npx remotion still MyComp --frame=30 --output=thumb.png
npx remotion bundle          # create deployable bundle
npx remotion upgrade         # upgrade all remotion packages
```

## remotion.config.ts

```ts
import { Config } from "@remotion/cli/config";

Config.setVideoImageFormat("jpeg"); // "jpeg" | "png" | "none"
Config.setOverwriteOutput(true);
Config.setConcurrency(4);
Config.setCodec("h264");
```

## Props & Schema (Zod)

Type-safe props with Remotion's Zod integration:
```tsx
import { z } from "zod";
import { zColor } from "@remotion/zod-types";

export const schema = z.object({
  title: z.string(),
  color: zColor(),
});

export const MyComp: React.FC<z.infer<typeof schema>> = ({ title, color }) => ...;

// In Root.tsx:
<Composition schema={schema} defaultProps={{ title: "Hi", color: "#fff" }} ... />
```

## Lambda Rendering

```bash
npm i @remotion/lambda
npx remotion lambda functions deploy
npx remotion lambda sites create src/index.ts --site-name=my-site
npx remotion lambda render my-site MyComp --props='{}' --region=us-east-1
```

Programmatic Lambda render:
```ts
import { renderMediaOnLambda } from "@remotion/lambda/client";

const { renderId, bucketName } = await renderMediaOnLambda({
  region: "us-east-1",
  functionName: "remotion-render-...",
  serveUrl: "https://...",
  composition: "MyComp",
  inputProps: { title: "Hello" },
  codec: "h264",
});
```

## @remotion/media-utils

```ts
import { getAudioData, getVideoMetadata, visualizeAudio } from "@remotion/media-utils";

const data = await getAudioData(staticFile("track.mp3"));
const viz = visualizeAudio({ audioData: data, frame, fps, numberOfSamples: 32 });
```

## @remotion/google-fonts

```tsx
import { loadFont } from "@remotion/google-fonts/Roboto";
const { fontFamily } = loadFont();
<p style={{ fontFamily }}>Hello</p>
```

## Tailwind CSS

Install `@remotion/tailwind`, then in `remotion.config.ts`:
```ts
import { enableTailwind } from "@remotion/tailwind";
Config.overrideWebpackConfig((c) => enableTailwind(c));
```

## New Project Setup

```bash
npm init video@latest            # interactive scaffold
# or:
npm init video@latest -- --template=blank my-video
cd my-video
npm i
npx remotion studio
```

## Best Practices

- Keep compositions focused: one composition = one export
- Use `spring()` for UI animations, `interpolate()` for data-driven values
- Memoize expensive calculations with `useMemo`
- Avoid `Math.random()` — use `random("seed")` for determinism
- Use `delayRender` / `continueRender` for async assets
- Keep `durationInFrames` as a round number (e.g. fps * seconds)
- Prefer `OffthreadVideo` over `Video` for performance
- Test with `npx remotion studio` before rendering
- Use `--props` JSON or an input-props file for parametric renders
