# galaxy 毕业星系

A 3D graduation galaxy built with three.js. Graduating students leave a star in the sky before they go; the stars orbit a central sun and carry their names.

## Run

Open `index.html` in a browser — there is no build step. three.js r128 is loaded from the unpkg CDN through an import map, so an internet connection is required.

- Drag to orbit, scroll to zoom
- Click empty sky to leave a star: a small form asks for a name and an optional message
- Click a star to read the message it carries

## Files

| File | What it is |
| --- | --- |
| `index.html` | The three.js version: lit sun with a pulsing glow, orbiting stars of random size/colour, CSS2D name labels. |
| `raw code` | The first working version, written in p5.js before moving to three.js. |
| `code1` | The p5.js sketch before it could store anything: click to drop a coloured ball. |

## How stars are stored

Stars a visitor leaves are written to the browser's `localStorage` under the key `graduation-galaxy-v1`, so refreshing the page keeps them. The 80 stars that are already in the sky on load are scenery: they are regenerated each time, and only visitor stars are saved.
