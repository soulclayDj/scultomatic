# ScultOMattic 3DVM

**Describe a part, turn the dials, pull the lever.** A retro atomic-age vending machine that builds real 3D parts right in your browser and dispenses **GLB, STL, 3MF, STEP and SVG blueprints**. Nothing to install, no account, no server.

**▶ Play it:** https://soulclaydj.github.io/scultomatic/

> **Independent community project.** ScultOMattic is built for [Sculta](https://github.com/wrong-nebula/sculta) by wrong-nebula, but it is not affiliated with or endorsed by the Sculta authors.

![ScultOMattic 3DVM](site/img/screenshot.png)

## What it does
- **20 starter capsules**: knob, fader, button, toggle and pad in rubber, walnut, chrome and gold.
- **Live dials**: every number in a part becomes a slider. Rebuilds in milliseconds.
- **Bring your own part**: ask any AI agent with the Sculta MCP (`npx -y -p sculta-3d sculta-mcp`) for a part, paste the source, pull the lever.
- **Watertight output**: ready for 3D printing (STL/3MF), CAD (STEP), web/AR (GLB) and Figma (SVG).
- **Style Lab preset**: each vend includes a `.stylelab.json` so the same control can be skinned in Style Lab (coming soon).

## Add your own capsule
Drop a `.sculta` file in `capsules/` (and `site/capsules/`) and open a pull request. Featured capsules are credited in the machine.

## More from the Sculta community
- [sculta-play](https://github.com/joey-zhou/sculta-play) by joey-zhou: a live 3D viewer, cross-section slicer and `--watch` hot-reload for people building Sculta parts with coding agents. If ScultOMattic gets you hooked, it's a great next step.

## Roadmap
- Type-to-build on the CRT with your own AI key (stored only in your browser)
- 3D turntable preview, share cards, sound and lever animation
- Community capsule gallery

## Credits and license
ScultOMattic 3DVM is free software under **GPL-3.0-or-later** (see `LICENSE`).
3D engine: [Sculta](https://github.com/wrong-nebula/sculta) by wrong-nebula, GPL-3.0-or-later, bundled unmodified in `site/engine/` (from npm `sculta-3d` 0.4.7).
ScultOMattic works with Sculta and is not affiliated with or endorsed by the Sculta project.
