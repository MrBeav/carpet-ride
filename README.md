# Emberloom

An original browser game in the flying-carpet genre, with a cinematic look: physically based materials, a custom sunset sky with image-based lighting, reflective water, soft shadows, bloom, filmic tone mapping, lens flare and color grading. Ride a woven rug over low-poly sunset islands, burn down crystal wraiths and hilltop watch-eyes, and gather lumen seeds to raise your spire through five tiers.

**Play:** https://castone1990-hue.github.io/carpet-ride/

## Controls

| Input | Action |
| --- | --- |
| Mouse | steer and climb (click the game to capture the mouse) |
| Click / Space | ember bolt |
| Right click / F | gust: blast nearby foes, pull in seeds |
| W / S | faster / slower |
| A / D | slide sideways |
| Shift | boost (uses mana) |
| P | pause |
| G | cycle graphics quality |

## Graphics quality

Pick **Low, Medium, High or Ultra** on the start or pause screen, or press **G** in flight. Your choice is remembered in this browser. Phones and tablets start on Low, computers on High. An FPS readout sits under the minimap, and the game suggests lowering quality if it stays under 28 fps.

| Preset | Resolution | Shadows | Water | Plants | Bloom and flare |
| --- | --- | --- | --- | --- | --- |
| Low | 0.75x | off | simple, no reflections | 35% | off |
| Medium | up to 1x | 1024 | reflections at 256 | 65% | on |
| High | up to 1.5x | 2048 | reflections at 512 | 100% | on |
| Ultra | 1.5x to 2x | 4096 | reflections at 1024 | 100% | on |

On phones and tablets an on-screen stick and buttons appear.

Fly back to your spire to heal and refill mana. Each 10 seeds raises the spire one tier, and each tier wakes more wraiths.

## Running locally

It's a single `index.html` with Three.js 0.147 (and its post-processing and water add-ons) loaded from jsDelivr. Open it in a browser, or serve the folder:

```sh
python3 -m http.server 8000
```
