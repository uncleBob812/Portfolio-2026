# Prototype 2026-12-20 (Elena upgrade)

Elena upgrade of `prototype-2026-12-20/` after the Synthers persona test
(Elena, Milan bank hiring manager, 18.12.2026): PRODUCT RATIONALE blocks in
both cases (problem / role / wireframe logic / decisions / target KPI),
banking & fintech proof block in About, contact in hero, Behance demoted.
Older prototypes stay untouched for comparison.

Published through the GitHub MCP connector, which cannot write binary
files. `assets/cube.glb` and the 32 case images therefore ship as
base64 text (`*.b64`) and are decoded in the browser
(`window.__b64url` in index.html); the poster is inlined as a data URI.
Decoded assets were hash-verified against the originals before publish.

To replace with clean binaries: copy the local `~/workspace/portfolio/current/`
folder (index.html + assets/ with real .glb/.jpg files) over this
folder and push manually. Note the published index.html expects .b64
assets, so replace index.html together with the assets.
