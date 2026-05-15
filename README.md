# Scoup × Editframe — Editorial Product Video

A 37-second product video built with [**Editframe**](https://editframe.com), demonstrating advanced animation across **GSAP**, **AnimeJS**, **Three.js**, and **advanced CSS** — entirely authored components, **zero screenshot inserts** (the one real asset is the Scoup product dashboard, used intentionally in Scene 3).

Built end-to-end by prompting Claude Code through Editframe's Agent Skills workflow:

```bash
npm create @editframe@latest
```

---

## 🎬 The output

`output/demo-final-music.mp4` — 1920×1080 · 30 fps · ~37 seconds · ~25 MB.

The piece walks through **Scoup** (a media-intelligence platform for PR & comms teams) as a 7-scene editorial spread — cream paper, ink-black type, Scoup-yellow `#F5C518` accents. The visual language is "first issue of a newspaper, not a SaaS landing page."

| # | Scene | Beat | Lib spotlight |
|---|---|---|---|
| 1 | Cold open | Typewriter wordmark on cream paper, hairline rule draws, classifier "VOL. 1 · ISSUE 01 · 2026" | **AnimeJS** easings + clip-path |
| 2 | Meet the Bureau | 5 column-format persona cards (portrait, role chip, animated yellow underline) stagger in like a magazine spread | **AnimeJS** staggered entrances |
| 3 | Same data, different eyes | Real Scoup dashboard tilts into 3D perspective with yellow wireframe overlay, then splits into Democrat-blue and Pro-Trump-red tinted clones with persona-attributed quote labels | CSS 3D transforms |
| 4 | Watch them debate | Deck-verbatim dialogue between Pro-Trump and Anti-Trump personas; messages typewriter-on with alternating columns | **AnimeJS** typewriter |
| 5 | Every role, at scale | Three.js newsroom — hero cubicle (monitor, keyboard, newspaper, mug, lamp) with camera dolly-back revealing an 8×5 grid of 40 cubicles; "Agents active" counter ticks 1→40 | **Three.js** scene, **GSAP** numeric interpolation |
| 6 | The weekly report | Real weekly-report layout with deck-verbatim findings (engagement metrics, $175B revenue figure, 157k views) and ★ STAR OF THE SHOW badge entrance | **GSAP** width tweens + rotation flick |
| 7 | End page | Editorial pull-quote ("Every newsroom asks the same question. Scoup asks it five different ways.") with drop-cap, hairline rule, yellow underline draws under the descenders | **AnimeJS** outQuart underline draw |

---

## 🛠 What it demonstrates

### `AnimeJS` (`scenes/Scene1`, `Scene4`, `Scene6`, `Scene7`)
- `eases.outCubic`, `eases.outQuart` shaping every motion curve
- Per-character typewriter driven by `Math.floor(progress * text.length)`
- Underline path-draw via `transform: scaleX()` tween in sync with Editframe clock

### `GSAP` (`scenes/Scene5`, `Scene6`)
- `gsap.utils.interpolate` for numeric counter values (agent count 1→40, engagement metrics)
- Width tweens for skeleton bar fills in the weekly report

### `Three.js` (`scenes/Scene5`)
- `MeshStandardMaterial` newsroom cubicles with detailed props (monitor + lit screen, keyboard, newspaper stack with yellow headline strip, coffee mug, notebook+pen, desk lamp, chair stem/base)
- `PointLight` + `DirectionalLight` rig for warm overhead glow
- Manual `renderer.render()` driven by Editframe's `onFrame` callback — **no requestAnimationFrame** — each captured frame matches the timeline exactly
- 40-cubicle grid built procedurally; camera dollies back over 1.4s → 6s to reveal scale

### Advanced CSS
- **Editorial palette tokens** (paper cream `#E8E6DC`, ink `#191918`, Scoup yellow `#F5C518`)
- **Clip-path mask reveals** for logo entrance
- **CSS 3D perspective + transform** for the dashboard tilt in Scene 3
- **Wireframe overlay** via `repeating-linear-gradient`
- **Drop-cap typography** with float + first-letter sizing
- **Animated skeleton bar fills** with `linear-gradient` backgrounds
- **Hairline rule + yellow underline draws** synchronized with the render clock

---

## 🔑 The Editframe pattern

The thing that took the longest to figure out: **animations have to be driven by Editframe's render clock, not browser RAF**, otherwise frames capture mid-animation incorrectly.

The pattern that works:

```tsx
import { Timegroup } from "@editframe/react";
import { eases } from "animejs";

const handleFrame = useCallback(({ ownCurrentTimeMs }) => {
  const ms = ownCurrentTimeMs;
  const opacity = eases.outCubic(Math.min(1, ms / 800));
  ref.current.style.opacity = String(opacity);
}, []);

<Timegroup mode="fixed" duration="4s" onFrame={handleFrame}>
  ...
</Timegroup>
```

Every scene uses this pattern. Renders are deterministic: same `ms` always produces the same frame.

---

## 🎵 Audio

Editframe's `<Audio>` pipeline produced silent output in this project, so the final audio bed is mixed via an FFmpeg post-process (`scripts/mix-sfx.sh`-style filter graph) using **Floating Points — "Last Bloom"** at 10% volume, intro section (0–37s), with a 1.5s fade-in and 8s fade-out so the build doesn't crest at the cut.

The `<Sfx />` component in `src/components/` is left in scenes for completeness but is non-functional with the current Editframe build.

---

## 📦 Project structure

```
editframe-demo/
├── src/
│   ├── main.tsx                   ← mounts <TimelineRoot component={Video}>
│   ├── Video.tsx                  ← composition — sequences all 7 scenes
│   ├── styles.css                 ← Tailwind v4 + editorial utilities
│   ├── components/
│   │   ├── PaperBackground.tsx    ← cream/ink slide backgrounds
│   │   ├── ScoupLogo.tsx          ← inline SVG of the Scoup mark
│   │   └── Sfx.tsx                ← (kept for reference, not functional)
│   ├── scenes/
│   │   ├── Scene1_LogoOpen.tsx
│   │   ├── Scene2_Personas.tsx
│   │   ├── Scene3_SameData.tsx
│   │   ├── Scene4_Debate.tsx
│   │   ├── Scene5_Pipeline.tsx
│   │   ├── Scene6_WeeklyReport.tsx
│   │   └── Scene7_Outro.tsx
│   └── assets/
│       ├── personas/              ← 5 generated portraits (fal.ai nano-banana-2)
│       └── scoup-dashboard.png    ← real Scoup product dashboard
├── scripts/
│   ├── gen-personas-v2.cjs        ← portrait generation
│   └── mix-sfx.sh                 ← FFmpeg post-process (audio bed mixing)
├── public/sfx/                    ← curated SFX library (unused in final cut)
├── output/
│   └── demo-final-music.mp4       ← the rendered video
└── package.json
```

---

## 🏃 Run it yourself

```bash
git clone <this-repo>
cd editframe-demo
npm install
FORCE_COLOR=0 NO_COLOR=1 npx editframe render -o output/demo.mp4
```

(`FORCE_COLOR=0 NO_COLOR=1` is needed because Editframe's CLI matches Vite's "Local: <url>" stdout line, which contains ANSI color codes on Vite v8 by default.)

---

## 👋 Why this project exists

Built as the audition demo for an Editframe contract. The brief: deliver a clientside render demonstrating GSAP / AnimeJS / Three.js / advanced CSS, in a video style "you've seen in the wild."

The aesthetic is intentionally editorial — Scoup's product framing is a newsroom of AI personas, and the deck this video is based on uses a magazine/newspaper visual language. The video carries that through: cream paper, ink black, Scoup-yellow accents, real deck content.

Same facts. Different eyes.
