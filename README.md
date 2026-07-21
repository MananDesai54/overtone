# Overtone

**A signal-reactive stage for your instrument.** Point a microphone at your piano or guitar, and Overtone turns every note you play into sci-fi light — live, in the browser. Built as an animated backdrop for recording playing videos.

Nothing is pre-rendered: pitch → color (mapped on the circle of fifths, so harmonically close notes get close colors), dynamics → motion, silence → stillness.

| GRID | TUNNEL | SCOPE |
|---|---|---|
| ![Grid](shots/grid.jpeg) | ![Tunnel](shots/tunnel.jpeg) | ![Scope](shots/scope.jpeg) |

## Scenes

- **GRID** — synthwave horizon: your live spectrum becomes the mountain ridge, note onsets ripple shockwaves across the neon floor, the sun rises with your loudness.
- **TUNNEL** — warp tunnel whose speed follows your dynamics; the walls breathe with the spectrum; each note fires a colored ring down the bore.
- **SCOPE** — arc-reactor HUD: a 64-band circular equalizer, rotating dashed arcs, and expanding note shockwaves.

## How it works

- **Pitch detection** — Web Audio `getUserMedia` → [pitchy](https://github.com/ianprime0509/pitchy) (McLeod pitch method) per animation frame, with a median-stability filter and attack detection for note onsets.
- **Visuals** — [three.js](https://threejs.org) rendering a single full-screen GLSL shader (three scene branches) + UnrealBloom post-processing. Spectrum is fed in as a 64-bin log-spaced `DataTexture`.
- **Shimmer** — an optional synthesized bell (WebAudio oscillators + generated-impulse convolution reverb) softly echoes each detected note. Keep it low or wear headphones while recording, or it will feed back into the mic.

## Run

Mic access needs a secure context — `localhost` counts:

```sh
python3 -m http.server 8080
# open http://localhost:8080
```

## Controls

| Key | Action |
|---|---|
| `1–3` | Switch scene (GRID / TUNNEL / SCOPE) |
| `H` | Hide interface (UI also auto-hides after 4 s) |
| `F` | Fullscreen |
| `N` | Toggle the note readout |

Sliders: **SENS** (mic sensitivity / noise gate) and **SFX** (shimmer volume). *Run preview* plays a built-in arpeggio so you can check scenes without an instrument.

## Recording tips

- Fullscreen (`F`), let the UI auto-hide, and frame your camera over the screen.
- Set **SFX** to zero if your mic picks up the speakers.
- Raise **SENS** for soft playing or a distant mic; lower it in a noisy room.
