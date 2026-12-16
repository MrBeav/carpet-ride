# Emberloom

An original browser game in the flying-carpet genre, with a cinematic look: physically based materials, a custom sky with image-based lighting, reflective water, soft shadows, bloom, filmic tone mapping, lens flare and colour grading.

**Play:** https://mrbeav.github.io/carpet-ride

## How it plays

- **Claim seeds.** Fly through a glowing lumen seed to claim it. A moth leaves your spire, picks it up and carries it home. Every 10 seeds delivered raises your spire one tier.
- **Rival weavers.** From isle 2 on, Saffra, Corvin and Ilka have spires of their own. They race you for seeds, shoot at you and raid your spire. They start gentle and get sharper on each isle, and only cast swarms from isle 4. Knock them out of the sky and they return to their spire after a while.
- **Steal.** Shoot down a rival's moth and the seed it carries drops free. Fly through a seed a rival has claimed and it becomes yours.
- **Sieges.** Every spire has health. Damage costs it tiers and spills seeds. A tier-0 spire can fall for good, which knocks a rival out, or loses you the isle if it's yours.
- **Spell scrolls.** Each tier you gain unlocks the next spell, and unlocks carry across isles.
- **Living land.** Bolts scorch small craters, Rise lifts hills and crushes turrets and golems, and Sunder blasts deep craters.

| Key | Spell | What it does |
| --- | --- | --- |
| 1 | Gust | Blast nearby foes, clear incoming shots, claim seeds around you |
| 2 | Shield | Seven seconds of protection |
| 3 | Ember swarm | Six homing embers |
| 4 | Rise | Raise a hill where you aim; crushes turrets and golems |
| 5 | Chain lightning | Arcs between up to five enemies |
| 6 | Blink | Jump forward |
| 7 | Sunder | Blast a crater; hurts everything there, spires included |
| 8 | Guardian | An ember hawk fights at your side for 30 seconds |

**Foes:** crystal wraiths (some besiege spires), hilltop watch-eyes, diving sky-eels, golems that walk to spires and smash them, and the Ashen Wraith boss.

## Campaign

| Isle | Goal | Rivals |
| --- | --- | --- |
| 1. Ember Shallows | Reach tier 3 (no rivals, learn the game) | 0 |
| 2. Greenwake | Reach tier 4 before any rival | 2 |
| 3. Duskfen | Topple both rival spires | 2 |
| 4. Cinder Steppe | Slay the Ashen Wraith | 1 |
| 5. Frostloom | Reach tier 5 | 3 |
| 6. Night Weave | Topple every rival and slay the Ashen Wraith | 3 |

Claiming an isle unlocks the next. Progress and spells are saved in your browser.

## Controls

| Input | Action |
| --- | --- |
| Mouse | steer and climb (click the game to capture the mouse) |
| Click / Space | ember bolt |
| Right click / F | cast the chosen spell |
| 1–8, Q / E, mouse wheel | choose a spell |
| W / S | faster / slower |
| A / D | slide sideways |
| Shift | boost (uses mana) |
| P | pause and isle select |
| G | cycle graphics quality |

Your spire heals you and refills mana when you fly close.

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
