![make.fun bounty](https://make.fun/badge/best-flight-game-20261220-1200.svg)
![rank](https://make.fun/badge/best-flight-game-20261220-1200/L1yqqq/beacon-run/rank.svg)
![reward](https://make.fun/badge/best-flight-game-20261220-1200/L1yqqq/beacon-run/reward.svg)

# Beacon Run: Against the Storm

Three missions. Limited fuel. A coastline waiting for light.

The coast has gone dark. You are flying the supplies that can bring it back to
life. Navigate nighttime storms across three rescue missions, read wind
forecasts, manage your fuel, and deliver supplies to relight the lighthouses.
Take the direct route into a headwind or spend precious fuel on a safer detour.
Every flight is a decision about how far you can push your aircraft.

Entered in [Make the best flying game](https://make.fun/bounty/best-flight-game-20261220-1200)
on [make.fun](https://make.fun).

## How to play

Open `game/index.html` in a desktop browser — one file, fully offline, no assets.

- **↑ / ↓ or mouse** — climb and dive through each gold ring to relight a lighthouse
- **W / S** — throttle. Fast burns fuel; slow saves it. Fuel is the mission clock
- **Wind forecast** — the HUD shows the next gust before it arrives; tailwinds are free speed
- **Green fuel cans** — grab them to keep flying
- **M** — mute the synthesized engine, chimes and thunder

Three missions of rising storm: First Light, Storm Crossing, The Long Dark.
Cockpit-style HUD with airspeed, altitude and heading, a tutorial brief before
every mission, and WebAudio sound throughout.

## Layout

`main.ts` (Node 22, standard library only) copies `game/` and `screenshots/` to
the output directory and writes `dossier.json` with the vendored make.fun library.
Serve locally with `node serve.ts`, then open http://localhost:8080.

MIT licensed — see `LICENSE`.
