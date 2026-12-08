# POIDH! Snap & Claim 🕹️📸

A 60-second poidh-themed arcade game you play with one thumb in your phone's browser.

**pics or it didn't happen** — so you shoot. Real bounty proof cards drift through the
viewfinder: **tap** them to snap the proof and bank the ETH. Fake **AI slop** claims drift
in next to them: **swipe** them off the screen before they get accepted and voters take a
reputation point off you. A golden **open pool** card is worth +5 seconds and a fat
multiplier. Chain snaps and rejections to build a combo, fill the open bounty pool, and
beat your best score.

▶ **Play:** https://parksiihu7.github.io/poidh-snap-and-claim/

Built for [poidh bounty #1584 — "Make the best poidh mobile game 🕹️"](https://poidh.xyz/base/bounty/1584)
(Base, 0.004 ETH).

![POIDH! Snap & Claim gameplay](screenshot.png)

## How to play

| Card | What it is | What you do |
| --- | --- | --- |
| White card, green **PROOF** ring, `0.0040 ETH` | A real poidh bounty claim | **Tap** to snap it — points × your combo multiplier |
| Dark card, red **AI SLOP** glitch | A fake / AI-slop claim | **Swipe** it away (any direction) for points. Tap it and you lose points; let it reach the bottom and it gets "accepted" — you lose one of five reputation votes |
| Golden **OPEN POOL** card | The pooled bounty | **Tap** for +5 seconds, 150 points and a combo push |

* Combo: every 4 successful actions raises your multiplier, up to **x8**. Missing a bounty resets it.
* Reputation: 5 votes. Five slop claims slipping through ends the run.
* **SLOP SURGE** events double the spawn rate and flood the screen with slop — swipe fast.
* BEST score is saved locally (`localStorage`).

## Controls

* **Phone:** tap to snap, drag/flick to reject slop. Multi-touch supported (two thumbs work).
* **Desktop:** mouse works exactly like a finger. Keyboard: arrow keys (or WASD) move the
  crosshair, `Space`/`Enter` snaps whatever is under it, `X` flicks a slop card away,
  `Esc`/`P` pauses.

## Tech

Single static file, no build step and no dependencies:

* Canvas 2D at device-pixel-ratio, one `requestAnimationFrame` loop with clamped delta time,
  DOM HUD on top for crisp text → smooth 60 fps on phones.
* All art is drawn procedurally on the canvas at runtime — no image assets, nothing to
  license, no network requests after the first load.
* All sound effects are synthesized with the Web Audio API (shutter, claim chime, fling
  whoosh, rejection buzz, pool arpeggio, countdown ticks) and can be muted with the ♪ button.
* Haptic feedback via `navigator.vibrate` on supported phones.
* Auto-pauses when the tab goes to the background; respects `prefers-reduced-motion`.
* Open Graph / Twitter card metadata with a 1200×630 `og-image.png`.

## Run locally

```sh
# any static server works
python3 -m http.server 8080
# then open http://localhost:8080
```

`index.html?auto=1` starts an attract-mode demo that plays itself (add `&ai=0` to start a
round without the demo pilot). `preview/mobile.html` renders the game in 390×844 and
360×740 phone frames so the mobile layout can be checked on a desktop.

## Files

```
index.html          the whole game (markup, styles, canvas engine, audio)
og-image.png        1200×630 social card
screenshot.png      gameplay screenshot used for the poidh claim
preview/mobile.html phone-sized iframe harness for checking the mobile layout on desktop
LICENSE             MIT
```

## License

MIT — see [LICENSE](LICENSE). Code, canvas artwork and synthesized audio are original to
this project; there are no third-party assets.

Per the bounty terms, poidh is free to use, modify, host and redistribute this game.
