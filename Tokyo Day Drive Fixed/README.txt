TOKYO DAY DRIVE — FIXED PROJECT

CONTENTS
- index.html: browser game
- models/: the five GLB vehicle models from the supplied project

RUNNING LOCALLY
1. Extract the ZIP.
2. Open a terminal in the extracted folder.
3. Run: python3 -m http.server 8000
4. Visit: http://localhost:8000

Keep the models folder beside index.html. The game loads Three.js and fonts from CDNs, so an internet connection is required.

WHAT CHANGED
- The actual city street networks are now included in the rendered and drivable road graph, not just the race route and alleys.
- The full closed race route and shortcut segments are included in that graph.
- Building placement now tests each rotated building footprint against every road corridor before placing it. This is the main fix for buildings clipping onto the Chicago track.
- Building spacing and landmark collision footprints were improved; generated buildings and major landmarks now have collision solids.
- City generation is deterministic per city so players using the same build get the same layout.
- Scene cleanup now releases temporary geometries, textures, materials and reflection targets without disposing cached GLB model assets.
- Instanced geometry buffers are marked for upload and avoid incorrect aggregate frustum culling.
- Remote-player presence updates are throttled and remote car positions are interpolated.
- Renderer sizing adapts to the view width; output colour handling and tone mapping were improved.
- Added a Free roam option that hides lap timing and the racing line while leaving the city streets drivable.

IMPORTANT LIMITATIONS
- This is still a browser prototype, not a AAA racing game. Its vehicle physics remain a custom simplified simulation; this update does not replace them with a full commercial vehicle-physics engine.
- Multiplayer still uses the Claude Artifact room API when available. The ZIP does not include an independent multiplayer server, so a standalone website needs a backend before it can support real online rooms.
- I ran JavaScript syntax validation and static road/building-layout checks. The browser test could not be completed in this environment, so please test one Chicago lap, then Tokyo and New York, on the target browser and GPU.
