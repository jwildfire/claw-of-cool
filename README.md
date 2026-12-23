# Claw of Cool

> Steer a hand-drawn claw machine and grab the coolest prizes for big points!

**Play:** https://jwildfire.github.io/claw-of-cool/

Made by Jeremy, built with Claude. Part of the [GameOn arcade](https://jwildfire.github.io/gameon/).

![Claw of Cool](share.png)

## How to play

- You get **10 coins**. Each coin is one try. Press **DROP** (or Space) and a coin drops into the slot, then the timer starts.
- **Steer** the claw over a prize with the arrow pad (tap to nudge, hold to keep moving) or the arrow keys / WASD. The line at the bottom of the machine tells you which prize is under the claw and what it's worth.
- Press **DROP** again (or wait for the timer) and the claw drops, grabs, lifts and carries back to the chute. A prize that makes it down the chute scores its points and goes on your **collection shelf**.
- **The grip can slip.** Line the claw up right over the middle of a prize. Off-center, it slips out on the way. The cooler the prize, the smaller and more slippery it is.
- **Coolness tiers:**

  | Tier (Classic machine) | Points | Prizes | Bonus |
  |---|---|---|---|
  | COOL | 10 | Rubber Duck, Frog Plush, Piggy Plush | |
  | COOLER | 25 | Shades Bear, Shades Cat, Shades Penguin (they wear sunglasses) | |
  | SUPER COOL | 60 | Disco Ball, Ringed Planet, Rainbow Ball (they glow) | +1 coin |
  | COOLEST | 150 | Unicorn, Ice Dragon Egg, Gold Star (they glow and sparkle) | +2 coins |

- **Rounds:** win 5 prizes and the machine refills with cooler prizes for the next round, but the claw gets looser and the timer shorter.
- Out of coins: game over. Your **best score** and every prize you've ever found are saved on this device.

**Controls:** touch or mouse on the pad and buttons; keyboard **arrows** or **WASD** to steer, **Space** to drop, **V** to change the view, **P** or **Esc** to pause (Resume, Start over, Pick a machine), **M** for sound. You can also tap the coin stack, the red button and the joystick on the machine itself. Drag the machine to turn it round, **See-through** shows how the real thing works inside, and the swatches change its color. Plays upright.

### Zoom views

When the coin lands, the camera zooms way in on the prizes, and back out when the try is over. **View** (the button, the chip on the machine, or **V**) switches between four views: **Top-down**, **Front**, **Claw-cam** (riding on the claw, looking straight down) and **Side**. Your pick is remembered, and the controls are the same in all of them.

### Machines

Win 5 prizes on a machine (reach round 2) to unlock the next one. Pick an unlocked machine on the title screen: tap it, or use left and right. Odd shapes are harder to grip and worth more. Each themed machine has one rare legendary prize, which also gives 2 coins back.

| # | Machine | Prizes (points) | Twist |
|---|---|---|---|
| 1 | Classic | The first machine: plushies, disco balls and an ice dragon egg | |
| 2 | Aquarium | Rubber Duck 10, Octopus Plush 25, Toy Submarine 45 (long), Starfish 60 (flat), Treasure Chest 200 (legendary) | The pit is full of water: prizes bob and drift (the duck floats), bubbles rise, and the claw moves slower |
| 3 | Dino Dig | Dino Egg 10, Volcano Rock 15, Toy T-Rex 30, Fossil Bone 50 (long), Amber with a Bug 200 (legendary) | Prizes are half-buried in the sand; grabbing pulls them free, which is a little harder |
| 4 | Space Station | Moon Rock 10, Astronaut 25, Toy Rocket 45 (long), Flying Saucer 60 (flat), Alien Plush 200 (legendary) | Low gravity: prizes float up and down, and a slipped prize drifts down slowly |
| 5 | Snack Attack | Burger 15, Taco 30, Pizza Slice 50 (flat), Donut 60 (ring), Golden Pickle 200 (legendary) | Flat and ring-shaped snacks are the hardest to grip |

## Notes for builders

- No build step and nothing to install: open `index.html`, or serve the folder with any web server.
- `index.html` is the whole game: one self-contained page with no other files to load. The game's own script is the second `<script>` in the body, readable as is. The first one is the drawing engine.
- The machine is a [Colorfigures](https://april-zhu.com/colorfigures) figure, adapted from its claw machine example: the cabinet, glass, gantry, claw, chute, pickup bay, keypad and see-through come from it. The game adds the prizes, tiers, coins, the slipping grip, rounds, themed machines, zoom views, the shelf, saves, sound and the screens.
- Every zoom view is the same 3D machine drawn from that camera. The zoom turns the engine's camera and shrinks the SVG viewBox onto the prize pit.
- Sounds are made with WebAudio. No sound files.
- Saves live under `gameon.claw-of-cool.` in the browser. The first version's `best` and `collection` are read, never changed. The current ones are under `gameon.claw-of-cool.jeremy.v2.`: `best`, `collection`, `unlocked`, `machine` and `view`. `gameon.claw-of-cool.sound` is the sound setting. Keep these names, so nobody loses their progress.
- Phone width is 560 px and under: every button in the game is at least 48 x 48 px there. That is the last `<style>` block and script in the file.
- `window.__claw` is a small window for tests (hold the clock and step it, seed the random numbers, aim the claw, read the state).
- The two corner links (GameOn and GitHub) are part of the title screen, so they go away during play.

## Credits

- **Colorfigures** by April Zhu, MIT license (https://april-zhu.com/colorfigures). Copyright (c) 2026 April Zhu.
- Colorfigures is built on **ISO-GLOW** by April Zhu (MIT, https://isoglow.dev), which is built on **iso-figure** by Tolga Cohce (MIT, https://github.com/MrBongoC/ai-iso-skill).
- The inlined engine in `index.html` is used under the MIT license, whose notice travels with the code:

  > Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions: The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software. THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
  >
  > Copyright (c) 2026 April Zhu (Colorfigures: colour, hand-drawn style, 3D props, template, examples); Copyright (c) 2026 April Zhu (iso-glow, on which Colorfigures is based); Copyright (c) 2026 Tolga Cohce (iso-figure, on which iso-glow is based).
