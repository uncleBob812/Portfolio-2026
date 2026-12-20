# Prototype 2026-12-20 (light paper theme)

Light paper version of the Mr.Cubix portfolio, next to the dark
`prototype-2026-12-20-elena/` for comparison: warm paper background,
barely visible light-grey code rain, IDE line numbers and the cube kept,
no neon/cyberpunk. Includes Elena's fixes: CV PDF next to the contact,
early banking/WCAG signal in hero, softened TeamStorm wording.

Published through the GitHub MCP connector, which cannot write binary
files. `assets/cube.glb`, the CV PDF and the 32 case images therefore
ship as base64 text (`*.b64`) and are decoded in the browser
(`window.__b64url` in index.html; CV links are rewired to the decoded
PDF blob); the poster is inlined as a data URI. Decoded assets were
hash-verified against the originals before publish.

To replace with clean binaries: copy the local
`~/workspace/portfolio/current-light/` folder over this folder and push
manually, index.html together with the assets (the published index.html
expects .b64 assets).
