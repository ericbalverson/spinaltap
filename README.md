# SpinalTap

SpinalTap is an arcade fighting game prototype starring Hakan, a self-taught hacker who fights using his NL-7 bionic spine. It's a single HTML file with no build step.

## Play

The live site opens the 3D game (`3d/`). The original 2D version is in `2d/`.

To run it yourself, serve the folder (it uses JavaScript modules, so opening the file directly won't work): run `python3 -m http.server` in the repo folder, then go to `http://localhost:8000/`. Plug in a fight stick or gamepad and press a button, and it will show up on the title screen. Use Chrome or Edge.

## 3D version

`3d/index.html` uses three.js (WebGL), bundled in `3d/lib` so it runs offline. three.js is MIT licensed (see `3d/lib/THREE-LICENSE.txt`).

- Look: cel-shaded anime fighters with ink outlines, a golden-hour warehouse arena with bloom, shadows, neon signs and caution-stripe walls.
- Presentation: VS screen, round-intro camera with name cards, announcer voice (uses the browser's speech voice), hit sparks, counter-hit flashes, slow-motion K.O. camera, cinematic super camera, Tekken-style HUD. The announcer can be turned off on the title screen.
- Motion capture: the idle stance, punches, hooks, body shot, high kicks, lunge punch, hit reactions and KO collapses are driven by motion-capture data retargeted from Mixamo animations (Fist Fight A/B, Punching Bag, Fighting Idle, Boxing, Reaction, Taking Punch, Stunned, Dying), blended with the hand-made animation for everything else. A standing KO crumples (Stunned); the match-winning KO plays the slow Dying collapse. The source FBX files are not in the repo; only the retargeted joint rotations are embedded in `3d/index.html`. Test views: `?mot=SECONDS#shot260` (pose at a clip time), `?hit=hitHigh|hitHigh2|hitMid#shot14`, `?ko=stun|die#shotN`.
- Movement: tap up or down to sidestep, hold up to sidewalk, dash into a run, backdash (tap back twice again to chain backdashes); walking has momentum and attacks blend smoothly. Homing moves catch sidesteps.
- Moveset (about 60 commands): strings, forward/back/down/diagonal + 1-4 moves, crouch dash (→ N ↓ ↘) with its own moves, Glitch Stance (3 + 4, or hold → after certain moves), while-rising moves (hold ↓, let go, press a button), sidestep attacks, spinning and jumping attacks. The full list is under Move list in the game; in Training the name of each move you do appears on screen.
- Throws: Byte Suplex (1 + 3 or Throw, flips over and switches sides, break with 1), Data Toss (2 + 4, knee then toss, can wall splat, break with 2), and an unbreakable back throw when you grab them from behind or the side.
- Tekken-style systems: wall splats (knock the opponent into the barrier for a free combo), quick get-up roll (1 or 2 as you land), get-up kick (3 or 4 while down), juggles, Voltage Uppercut (→ N ↓ ↘ + 2), and Rage at low health with a red aura and a free NL-7 Overclock.
- URL options: `?low` for slower computers (no shadows or outlines), `#selftest` for a headless CPU-vs-CPU check, `#shotN` to render frame N for screenshots (add `?thr=13`, `?thr=24` to start a throw).

## Controls

Tekken-style four-limb layout: 1 and 2 are left and right punch, and 3 and 4 are left and right kick. The default layout for an 8-button stick (XInput) is:

| Top row | 1 | 2 | Spine Sync | Ctrl+Z |
|---|---|---|---|---|
| **Bottom row** | **3** | **4** | **Overclock** | **Throw** |

If your stick is laid out differently, use **Button setup** to remap it. The game saves your mapping in the browser.

Keyboard: WASD to move. U, I, J and K are 1 to 4. L is throw, O is Spine Sync, H is Ctrl+Z, P is Overclock, and Enter pauses. Player 2 moves with the arrow keys and uses numpad 4, 5, 1 and 2 for 1 to 4.

## Systems

- Blocking: stand still or hold back to block highs and mids. Crouch to block lows and duck highs.
- Strings (1,1,2 / 1,2,4 / 2,3), launcher into juggles (↘+2), sweep, Glitch Dash (→→+2), Byte Bite projectile (↓↘→+1), Firewall parry (←+3+4), and throws with breaks (press 1 or 2 when grabbed).
- NL-7 meter: 7 spine lights. Spine Sync slows the opponent (3 lights), Ctrl+Z rewinds one second (1 light), and NL-7 Overclock is the super (7 lights, or once per round at low health).
- Modes: Versus CPU (3 levels), 2 players, CPU vs CPU (watch mode: both fighters AI-controlled, move names shown, Enter to pause), Training (with dummy settings and an input display).

`2d/index.html#selftest` and `3d/index.html#selftest` run a CPU-vs-CPU match headlessly and print the results, which is handy for catching errors.
