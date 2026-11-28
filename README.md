# galaxy 毕业星系

A 3D graduation galaxy built with three.js. A visitor clicks the empty sky to leave a star with their name; the star takes its place in a two-arm spiral galaxy, orbits the galactic centre and carries that name. Click any star to read what it says.

## Run

Open `index.html` in a browser — there is no build step. three.js r128 is loaded from the unpkg CDN through an import map, so an internet connection is required.

- Drag to orbit, scroll to zoom
- Click empty sky to leave a star: a small form asks for a name and an optional message
- Click a star to read the message it carries

## How it is drawn

Everything is generated in code; there are no image files.

- **The galaxy** is a two-arm logarithmic spiral of about 7,400 stars, drawn as five batched `Points` layers, with a warm bulge, diffuse haze along the arms and pink/blue knots standing in for ionised hydrogen regions.
- **Star colour follows spectral class**: warm orange near the core, blue-white out in the arms, with a power-law brightness spread so most stars are faint.
- **The sky** behind it is four further `Points` layers plus a few very faint nebula sprites, so the black is not empty.
- **The brightest grains get six-spike diffraction** from a canvas texture — what a telescope does to a bright star.

## The star bodies

The central star and every visitor star are real geometry, not billboards: five meshes each.

- **Photosphere** — a sphere with a fragment shader that runs fbm noise over its surface, so it has moving plasma, granulation and limb darkening. Orbiting around one shows a surface, not a decal.
- **Corona** — two larger spheres with an additive shader. Brightness is computed from the distance between the view ray and the star's centre, so the glow is centred on the star and fades outward, and is suppressed in front of the photosphere so the surface stays visible. Because it lives in 3D, it occludes and parallaxes correctly.
- **No post-processing.** An `UnrealBloomPass` pass was tried and removed: in r128 the composer bypasses the renderer's sRGB output and lifts the whole background to a grey haze.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The three.js version: spiral galaxy, central star, orbiting visitor stars with CSS2D name labels, and the form for leaving one. |
| `raw code` | The first working version, written in p5.js before moving to three.js. |
| `code1` | The p5.js sketch before it could store anything: click to drop a coloured ball. |

## How stars are stored

A visitor's stars are written to the browser's `localStorage` under the key `graduation-galaxy-v1`, so refreshing the page keeps them. The galaxy's own ~7,400 stars are scenery: they are regenerated on every load and never stored.
