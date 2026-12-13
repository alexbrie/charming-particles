# AGENTS.md — Muse Charm Particle Zen

Key instructions for AI agents installing or modifying this app.

## What this is

A single-file particle simulator for the Muse Charm (480×480 screen), with a Zen breathing mode. The whole app is `index.html` — no build step, no dependencies, no external assets. Sounds are generated with WebAudio.

## Install on a Charm

1. Take `index.html` from this repo as-is.
2. Create a Space from it for the user's Charm, at exactly 480×480.
3. Do not wrap it in extra UI, headers, or scroll containers — it is full-screen canvas.
4. The page declares a dark color scheme; keep that, the Charm WebView is locked dark.

## How it works

- Particles have mass and inertia; touch creates magnetic-like fields that swirl them into vortexes. Multi-touch works.
- Double-tap opens the menu (field mode, tilt gravity, particle count/size, colour, trails, touch glow, Zen, haptics, sound).
- Zen mode: a target spawns at a random border position. The fraction of particles gathered near it drives everything — a soft border glow is revealed radially clockwise from the top over a 5.4s breathe-in, then unfills in the same direction over a 4.3s breathe-out while the next target glides linearly along the border to its new spot. Filling only counts during breathe-in, and breathe-in extends if the user doesn't guide the particles there.
- The border sweep skips the camera notch segment and feathers into/out of it, so progress moves at constant visible speed.
- Sound: Off / Whisper / Soft (default Whisper — effectively silent at minimum device volume). Haptics can be toggled.

## If you modify it

- Keep the Zen pacing rules: progress is driven by actual particle convergence (~70% gathered to complete), never by a timer alone; the sweep pace is capped so it cannot rush.
- Keep touch and target as single soft shapes — no rings, loader circles, or labels. The border glow is the only progress indicator.
- Keep the glide of the next target linear across the whole breathe-out.
- Test at exactly 480×480, clear of the rounded corners and the top-center camera notch.
- Bump the MENU version badge in the menu when you change behaviour, so the user can tell which build is on the device.
