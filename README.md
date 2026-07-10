# xenodot-twin — live demos

Data-bound 3D digital twins that run **entirely in your browser**. Each demo is a
Godot / WebAssembly viewer that loads a model, joins live tag values to its geometry,
and replays recorded telemetry — painting temperatures, levels, flows and states onto
the model as it plays. No server, no plugins, nothing to install.

**▶ [View the demos](https://arthur0n.github.io/xenodot-twin-demos/)**

## The demos

| Demo                                                                | What you're seeing                                                                                                             | Model                                                             |
| ------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------- |
| **[Plant](https://arthur0n.github.io/xenodot-twin-demos/plant/)**   | A process plant — tank levels, pump temperature and flow, motor RPM and valve position, each painted live from a recorded run. | Synthetic demonstration model (a generated tank farm / pump skid) |
| **[Duplex](https://arthur0n.github.io/xenodot-twin-demos/duplex/)** | A residential building — room temperatures, boiler, solar output and the entrance door state.                                  | Real IFC/BIM model — the buildingSMART **Duplex_A** sample        |

Colour ramps encode each value (e.g. tank level dark→green, temperature blue→red);
a floating label shows valve/door state. The timeline bar at the bottom scrubs the
recording.

## Controls

- **Drag** to orbit, **scroll** to zoom.
- The recording **plays automatically** on load; use the timeline bar to scrub or pause.

## How it works

Each demo ships as a single static page. The model, the tag→geometry **binding map**,
and the **recording** are all baked into one `.pck` next to a no-threads WebAssembly
build — so it needs **no cross-origin-isolation headers** and serves straight from
GitHub Pages. The live data source is turned off in these builds; the baked recording
drives every visual (the same viewer runs against a live WebSocket feed when deployed
for real).

Built with **[xenodot-twin](https://github.com/arthur0n/xenodot-twin)** — an
agent-built pipeline that turns a 3D/BIM model into a data-bound twin viewer and
publishes it here via `tools/twin_publish_web.sh`.
