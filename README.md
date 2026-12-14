# The Living Lagoon Gauge
Gence Kutay Duman · 346 · Giardini, Castello, Venice

## Run
Open index.html in a modern WebGL 2 browser with hardware acceleration enabled. Geometry and scripts are embedded. Only external sources need a connection. No build step or server is needed. The gauge has a static fallback with an interactive elevation if WebGL 2 is unavailable. The city requires WebGL 2.

## Publish
Extract the ZIP and upload index.html and README.md to the root of the main branch. In Settings → Pages choose Deploy from a branch and select main and /(root). Save and use the published Pages URL.

## Explore
1. Living gauge — Drag to orbit. Compare three elevations, switch views, move the water slider and reveal submerged plates.
2. Lagoon atlas — Inspect the full city or focus on San Marco and Castello. Select a year and tide and transfer the change to the gauge. Use Walk at Giardini for context. Use WASD, drag and Space to explore.
3. Tidal cycle — Play one illustrative day, change amplitude and baseline, and compare immersion times.
4. Material lab — Compare theoretical capacities and enter your own paired measurements. Export to CSV before closing. Blank fields indicate missing observations. Records stay in the current page session.
5. Field notes — Review assumptions, the proposed experiment and links to the research.

## Scope
The original western CAD survey supports the mapped flood analysis. Eastern and southern additions are illustrative. At city scale the posts mark the test site. Use the local gauge scene for vertical movement. The local datum is independent of CAD zero. The +65 cm base and all rack elevations are design assumptions. The local 3D range is 0–220 cm. Higher scenarios open the time study with the sea-level shift alone. No ecological performance, access or structural certification is implied.

## Rendering
The local study uses WebGL 2, a roughness-dependent specular model, shadow mapping, planar reflections and an underwater render pass. Use Ripples for motion and Dusk to change the lighting. The atlas uses a lighter material shader in Walk and Orbit. The visual wetting, patina and water optics are illustrative. They do not contribute to measured performance or water-level calculations.
