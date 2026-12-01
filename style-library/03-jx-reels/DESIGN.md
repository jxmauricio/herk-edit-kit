# JX Reels — Design Spec

> Source of truth: the inspo reels in `~/Video Editor/References/` (contact sheets in `references/`, kept local and never committed). Everything below comes from them.

## Style Prompt

Vertical 1080x1920 talking-head reels about coding, AI and learning tech. The speaker owns the frame the whole time and nothing ever fully replaces them. Graphics are evidence: the website, repo or course being named pops into the **top third**, above the speaker's head, while they keep talking. Captions sit at **chest height**, one word or one short phrase at a time, in heavy white sans with a single **yellow keyword**. It feels quick, clear and casual, like a friend showing you their screen, not a produced ad. Every reel opens on a big hook title and closes on a "Comment X" call to action.

## Colors

- Foreground / captions: `#FFFFFF`
- Accent (keyword yellow): `#FFE14D`, used for one word per caption, numbered bars, hook word, CTA keyword
- Panel (screenshots / windows): `#0D1117` with a 14% white edge
- Ink on yellow (rare chip text): `#0B0B0B`

There's no background color. The footage is the background.

## Typography

- **Inter 800–900**: captions, top bars, hook headlines, CTA. Tight tracking (-0.02em), uppercase only for bars.
- **Instrument Serif italic**: one accent word inside a hook (the "*code*" move). Never a whole line.
- **Caveat 700**: handwritten hook lines (the "Learn / 1 week" move). Hooks only.
- **JetBrains Mono 700**: the "technical" middle line of a handwritten hook.

## Motion

- Entrance: snappy. Words pop from 85% scale with `back.out(2.2)` in about 0.14s. Panels and bars rise 40px with `power3.out` in about 0.32s.
- Exit: quick `power2.in` fade/drop in about 0.2s, or a hard cut on the next beat.
- Ambient: screenshot panels drift up a few pixels while held, so they never freeze.
- Timing: caption words follow real word onsets from the transcript. Screenshot beats last 2–5s and change with each new item the speaker names.

## Card kinds in this style

- captions: `cap.word` (one word at a time), `cap.phrase` (two-line phrase, keyword in yellow)
- tier2: `label.topbar` (numbered yellow list title), `screenshot.popin` (evidence panel, top third)
- custom: `hook.stack` (big yellow hook + serif accent), `hook.handwritten` (three-line handwritten/mono hook), `cta.comment` (end call to action)
- tier1: none yet. These reels never take over the frame.

## What NOT to do

- No caption boxes or pills behind words. Legibility comes from weight and shadow.
- Don't yellow more than one word per caption, or yellow stops meaning anything.
- Don't cover the face. Keep panels in y 200–760 and captions around y 1180.
- Don't fake brand logos. Use real screenshots and assets the user supplies.
- No slow, floaty, cinematic easing. This style is punchy.
