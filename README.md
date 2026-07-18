# Voxel Vows

A cinematic wedding invitation built as a real-time voxel universe — ~50,000 glowing
cubes assemble galaxies, floating islands, the couple, every ceremony and a night city
as you scroll, then collapse back into the single cube they came from.

**Live:** https://global0809.github.io/voxel-vows/

- Pure Three.js (vendored, no CDN), one instanced-cube shader drives every block
- Scroll-scrubbed camera flight through 10 chapters; cursor fields, click shockwaves
- Optional generative audio (ambient pad + beat-synced sangeet)
- Edit all names / dates / venues / RSVP in the `CONFIG` object at the top of `index.html`

Serve any static server from this folder (ES modules need http), e.g. `npx serve`.
