# Suite Tycoon

A salon tycoon game for Manhattan Beauty Shop, played at manhattanbeautyshop.com/thegame.

- `public/index.html` is the whole game (one self-contained page).
- `public/mbs-sign.jpg` is the shop sign used as the logo.
- Cloudflare Workers Builds deploys `public/` to the `patient-sound-8694` Worker on every push to `main`.

Saves live in each player's browser (localStorage key `suite-tycoon-v3`). Changing that key or the save format resets everyone's progress.
