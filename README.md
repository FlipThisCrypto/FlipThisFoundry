# FlipThisFoundry

**An all in one NFT collection studio, by Fiend Studios.**

Draw art, spin off recolored variants, compose weighted layers, then generate and export a complete, metadata rich NFT collection. It runs entirely in your browser. Nothing is uploaded, and there are no dependencies to install.

Live app: enable GitHub Pages on this repo, then open `https://flipthiscrypto.github.io/FlipThisFoundry/`.

## Run it locally

Just open `index.html` in any modern browser. That is the whole app: a single self contained HTML file with no build step and no external requests.

## The pipeline

1. **Studio** draw art with a full raster paint toolset (brushes, shapes, text, stickers, fill, effects, cutout).
2. **Recolor** swap colors to spin off variants, with soft feathered blending and shading preservation.
3. **Layers** organize traits into weighted layers and tune rarity plus reward points.
4. **Generate** produce a unique collection with live preview and analytics.
5. **Export** download images, standards compliant metadata, a rarity sheet, and a portable project file.

## Features

- Fully offline and private. All work stays in your browser.
- Autosave to local storage, plus a portable `.ftf` project file that includes your trait images.
- Metadata standards: Chia CHIP-0007, CHIP-0015, CHIP-0021, and EVM / OpenSea ERC-721.
- Rarity and reward points system with a live preview and CSV export.
- Custom, dependency free ZIP writer so exports work offline.
- Canvases up to 4096 by 4096.

## Roadmap

- 3D art tools (3D doodle, primitives, scene lighting) as a follow up track.
- Trait incompatibility rules and per layer "none" slots.
- 1 of 1 manual override slots.

## License

MIT. See [LICENSE](LICENSE).
