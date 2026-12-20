# Prototype 2026-12-20 (black-grey paper theme)

Black-grey paper version of the Mr.Cubix portfolio: warm paper background,
barely visible cold-grey code rain, graphite/black palette (Matrix green
removed), arctic-station terminal details, IDE line numbers and the cube.
Includes Elena's fixes: CV PDF next to the contact, early banking/WCAG
signal in hero, softened TeamStorm wording. Triad upgrade 20.12.2026:
raw process artifacts in TeamStorm (labelled reconstruction), short
Banco BPM block, outcome lines on Selected Work, Behance sticker
removed from the TeamStorm cover (Behance stays a small footer link).

Published through the GitHub MCP connector, which cannot write binary
files. `assets/cube.glb`, the CV PDF and all case/archive images therefore
ship as base64 text (`*.b64`) and are decoded in the browser
(`window.__b64url` in index.html; CV links are rewired to the decoded
PDF blob); the poster is inlined as a data URI. Decoded assets were
hash-verified against the originals before publish.

To replace with clean binaries: copy the local
`~/workspace/portfolio/current/` folder over this folder and push
manually, index.html together with the assets (the published index.html
expects .b64 assets).
