# SpinalTap

SpinalTap is an arcade fighting game prototype starring Hakan, a self-taught hacker who fights using his NL-7 bionic spine. It's a single HTML file with no build step.

## 3D version

`3d/index.html` is a 3D rebuild using three.js (WebGL), which is bundled in `3d/lib` so it runs offline. It has a lit warehouse arena with bloom and shadows, 3D fighters, and Tekken-style movement: tap up or down to sidestep, hold up to sidewalk, a camera that tracks around the fight, and attacks that sidesteps can dodge (some moves home in). Because it uses JavaScript modules, it has to be served rather than opened as a file: run `python3 -m http.server` in the repo folder, then go to `http://localhost:8000/3d/`. Add `#selftest` to the URL for a headless CPU-vs-CPU check. three.js is MIT licensed (see `3d/lib/THREE-LICENSE.txt`).

## Play (2D)

Open `index.html` in Chrome or Edge, or serve the folder with any static server (for example `python3 -m http.server`). Plug in a fight stick or gamepad and press a button, and it will show up on the title screen.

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
- Modes: Versus CPU (3 levels), 2 players, Training (with dummy settings and an input display).

`index.html#selftest` runs a CPU-vs-CPU match headlessly and prints the results, which is handy for catching errors.
