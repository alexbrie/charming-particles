# Muse Charm Particle Zen

A particle simulator for the Muse Charm, with a Zen breathing mode.

Hold your finger on the screen and material particles with mass and inertia swirl into vortexes around your touch. Double-tap for the menu: field mode, tilt gravity, particle count and size, colour, trail size, touch glow — and Zen mode.

## Zen mode

A target appears at the border. Guide the particles to it with your touch: as they gather, a soft glow is revealed radially around the border, clockwise from the top, over a 5.4-second breathe-in. When about 70% of the particles have gathered there, the glow unfills in the same direction over a 4.3-second breathe-out, while the next target glides along the border to its new spot. If you don't guide the particles, the progress waits — the pace is yours.

Zen mode includes a quiet generative soundscape (Off / Whisper / Soft) and optional haptics.

## Screenshots

![Zen fill](screenshots/zen-fill-framed.png)
![Zen unfill](screenshots/zen-unfill-framed.png)
![Zen target glide](screenshots/zen-glide-framed.png)
![Particle field](screenshots/particle-field-framed.png)

## Video

`particle-zen-demo.mp4` — Zen mode running on a Charm render, landscape, with sound.
`particle-field-demo.mp4` — the regular particle field mode, two touches swirling.

## Run it

Open `index.html` — it's a single self-contained file, designed for the Charm's 480×480 screen. Ask your Muse to install it from this repo. Key instructions for agents are in `AGENTS.md`.
