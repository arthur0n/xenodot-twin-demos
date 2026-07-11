<p align="center">
  <img src="https://raw.githubusercontent.com/arthur0n/xenodot-twin/main/assets/full_logo.png" alt="Xenodot Twin" width="380" />
</p>

# Xenodot Twin — Live Demos

> **Real 3D digital twins, painting live data — running entirely in your browser.**
> No server. No plugins. Nothing to install. Click and watch.

<p align="center">
  <a href="https://arthur0n.github.io/xenodot-twin-demos/plant/">
    <img src="plant/hero.gif" alt="A live digital twin of a process plant — tanks, pumps and valves coloring in real time as recorded telemetry replays" width="640">
  </a>
</p>

<p align="center">
  <a href="https://arthur0n.github.io/xenodot-twin-demos/"><b>▶&nbsp;&nbsp;OPEN THE DEMOS</b></a>
</p>

---

## The demos

<table>
  <tr>
    <td align="center" width="50%">
      <a href="https://arthur0n.github.io/xenodot-twin-demos/plant/">
        <img src="plant/poster.png" alt="Plant demo — tank farm and pump skid painted by live values" width="100%"><br>
        <b>🏭 Plant</b>
      </a><br>
      Tank levels, pump temperature &amp; flow, motor RPM, valve states —
      every element painted live from a recorded run.<br>
      <sub>Synthetic demonstration model (generated tank farm / pump skid)</sub>
    </td>
    <td align="center" width="50%">
      <a href="https://arthur0n.github.io/xenodot-twin-demos/duplex/">
        <img src="duplex/poster.png" alt="Duplex demo — a real BIM building with room temperatures and equipment state" width="100%"><br>
        <b>🏠 Duplex</b>
      </a><br>
      A real building — room temperatures, boiler, solar output and the
      entrance door, live on real BIM geometry.<br>
      <sub>Real IFC/BIM model — the buildingSMART <b>Duplex_A</b> sample</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="https://arthur0n.github.io/xenodot-twin-demos/usd-plant/">
        <img src="usd-plant/poster.png" alt="USD plant demo — a process plant imported from an OpenUSD stage, painted by live values" width="100%"><br>
        <b>🧩 Plant — via OpenUSD</b>
      </a><br>
      The same process plant, imported from an <b>OpenUSD</b> (<code>.usda</code>)
      stage: each USD prim path is the tag&rarr;geometry join key, painted live
      from a recorded run.<br>
      <sub>Synthetic demonstration model — generated <code>plant.usda</code> (our own, CC0)</sub>
    </td>
    <td align="center" width="50%">
      <a href="https://arthur0n.github.io/xenodot-twin-demos/bim-schependomlaan/">
        <img src="bim-schependomlaan/poster.png" alt="Schependomlaan demo — a real BIM building painted by recorded telemetry" width="100%"><br>
        <b>🏢 Schependomlaan</b>
      </a><br>
      A larger real IFC/BIM building, every element painted live from a
      recorded run.<br>
      <sub>Real IFC/BIM model — the open Schependomlaan sample</sub>
    </td>
  </tr>
</table>

**Drag** to orbit · **scroll** to zoom · the recording **autoplays** — scrub it with the timeline bar.
Colour tells the story: tank level dark→green, temperature blue→red; labels show valve and door state.

## How this exists

Each demo is one static page: model, tag→geometry **binding map** and **recording** baked
into a single `.pck` beside a WebAssembly viewer — serves from plain GitHub Pages, no special
headers. The same viewer runs against live WebSocket feeds when deployed for real.

Every recording above is **checked, not just replayed**: the framework re-runs it twice through the
same playback engine and confirms the SHA-256 fingerprint of everything it paints matches
byte-for-byte before it ships — so what you're watching is a reproducible replay, not an animation
that approximates the data. [How the determinism gate works](https://github.com/arthur0n/xenodot-twin/blob/main/plugin-twin/skills/twin-playback/SKILL.md#the-determinism-gate-toolscheck_playbackgd--skill-twin-verify-step).

Every demo here was **built and published by an agent pipeline in one command** —
that's the actual product:

<p align="center">
  <a href="https://github.com/arthur0n/xenodot-twin"><b>⚙ xenodot-twin — the framework that builds these</b></a>
</p>
