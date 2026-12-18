# Windkeeper

A browser game where you control the air. Bend the wind to carry drifting dandelion seeds into the glowing nests on floating sky islands.

**Play it:** open `index.html` in any modern browser. No install or build step.

## Air powers

| Power | How | What it does |
|---|---|---|
| Gust | Key `1`, then drag | The air follows your stroke. Faster swipes push harder. |
| Whirlwind | Key `2` and hold, or hold `Space` | Spins a vortex that gathers seeds. Let go to fling them. |
| Burst | Key `3` and tap, or press `B` | Blasts air outward. Recharges in 1.5 seconds. |

On a phone or tablet, pick a power with the buttons under the game, then touch the sky.

## Levels

- **Level 1:** fill two nests.
- **Level 2:** thorn patches appear. Seeds that touch them are lost.
- **Level 3 and up:** storm clouds drift in and zap seeds. The wind moves them too, so blow them away.
- Each level after that adds nests and more seeds per nest. Lose too many seeds and the level restarts.

Your best level is saved in your browser.

## How it works

The whole sky is a simulated wind field (a grid of air velocities that drift, spread and fade). The white streaks show where the air is moving, and seeds, clouds and the windmills all react to it. Everything is drawn on an HTML canvas in one file with no libraries.
