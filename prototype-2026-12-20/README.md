# Prototype 2026-12-20 (fixed)

Fixed version of `prototype-2026-12-17/` after the studio-skills audit
(contact in hero, contrast, mobile beat gap, split assets, motion).
The old prototype stays untouched for comparison.

Published through the GitHub MCP connector, which cannot write binary
files. `assets/cube.glb` and the 32 case images therefore ship as
base64 text (`*.b64`) and are decoded in the browser
(`window.__b64url` in index.html); the poster is inlined as a data URI.
Decoded assets were hash-verified against the originals before publish.

To replace with clean binaries: copy the local `fixed-prototype/`
folder (index.html + assets/ with real .glb/.jpg files) over this
folder and push manually. Note the published index.html expects .b64
assets, so replace index.html together with the assets.
