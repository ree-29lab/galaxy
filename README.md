# galaxy 毕业星系

A 3D graduation galaxy built with three.js. Graduating students leave a star in the sky before they go; the stars orbit a central sun and carry their names.

## Run

Open `index.html` in a browser — there is no build step. three.js r128 is loaded from the unpkg CDN through an import map, so an internet connection is required.

- Drag to orbit, scroll to zoom
- Click anywhere in the scene to add a star

## Files

| File | What it is |
| --- | --- |
| `index.html` | The three.js version: lit sun with a pulsing glow, orbiting stars of random size/colour, CSS2D name labels. |
| `raw code` | The first working version, written in p5.js before moving to three.js. |
| `code1` | The p5.js sketch before it could store anything: click to drop a coloured ball. |

## Current limits

- Stars are kept in memory only. Refreshing the page clears them; there is no storage layer yet.
- Star names are drawn from a built-in word list.
