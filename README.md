# Sea state ocean

A real-time 3D ocean in a single WebGL2 page. FFT waves follow a Beaufort sea-state slider from flat calm to hurricane force, with whitecap foam, wind-blown spray, sea stacks and a floating buoy. You can drive a patrol boat across it and watch its wake spread behind you. You can also dive under the surface, or sit half-submerged and watch the refracting waterline band where the lens cuts the water. It follows the recipe of NVIDIA's WaveWorks sea-state demo.

## Run it

Open `index.html` in any browser with WebGL2 (Chrome, Edge, Firefox, Safari 15+). Keep `boat.js` next to it; that file holds the boat model, which also needs `DecompressionStream` (Safari 16.4+, Firefox 113+). There's no build step and no dependencies. It also works when served from GitHub Pages or any static host.

## Controls

**Boat** view (the default once the boat has loaded):

| Input | Action |
| --- | --- |
| W / S or ↑ / ↓ | Throttle ahead / astern |
| A / D or ← / → | Steer the jets |
| Shift | Boost |
| Space | Brake |
| Drag | Orbit the camera (it swings back behind the boat after a couple of seconds) |
| Mouse wheel | Camera distance |
| Stick, **Boost**, **Brake** (phone) | Drive with the left thumb, boost or brake with the right |

Pitch the camera up past the hull and it goes under the water, so you can watch the boat from below.

**Above**, **Waterline** and **Underwater** views:

| Input | Action |
| --- | --- |
| Drag | Look around |
| WASD / arrow keys | Move (Shift for faster) |
| Q / E (or Space) | Down / up |
| Mouse wheel | Camera height |
| Two-finger drag (phone) | Move |

**Above** floats like a boat, **Waterline** half-submerges the lens and **Underwater** dives. The panel also has sliders for sea state (Force 0–12), sun height, camera height and wind direction, a spray toggle and a quality menu (Auto / Low / Medium / High / Ultra). The top right shows boat speed in knots and throttle.

## How it works

- **Waves:** three FFT cascades (500 m, 68 m, 9.4 m tiles). Each uses dual JONSWAP spectra (wind sea + swell) with Donelan-Banner spreading, and wind speed comes from the Beaufort force (U10 = 0.836·B^1.5). A Stockham radix-2 inverse FFT runs in fragment shaders, with 8 real fields packed into 4 complex ones. The two large cascades are rescaled so the realised wave height matches the spectrum.
- **Foam:** grows where crests fold (Jacobian below threshold), then decays. Thresholds are normalised per cascade and set per Beaufort force. It's drawn with a lacy cellular pattern and contact foam around rocks and the buoy.
- **Surface:** a CDLOD quadtree mesh with geomorphing. GGX sun glitter gets rougher with distance, crests show subsurface scattering, and the scenery underneath is refracted and absorbed.
- **Boat:** the patrol boat from [Rig & Motion Lab](https://dstewart3919.github.io/rig-motion-lab/), loaded from its compressed glTF with the same materials: tri-planar gelcoat, the photo-textured deck, carbon, chrome and tinted glass. The jet nozzles are skinned bones that swing as you steer. The hull floats on cell buoyancy from [roll-pit](https://github.com/dstewart3919/roll-pit): 28 columns are ray-cast through the hull mesh at load. Each one feels the real wave height under it, read back from the GPU, plus damping. On top of that sit hull drag, planing lift that raises the bow as speed builds, jet thrust that only bites while the stern is wet, and a planing-hull roll moment that leans the boat into turns. It bounces off rocks and the buoy, and it rights itself if it capsizes. The touch stick and hold buttons follow roll-pit's controls.
- **Wake:** an iWave height field (Tessendorf) on a grid that follows the boat and scrolls by whole cells, so the wake stays put in the world. The hull pushes into it as a moving pressure patch shaped from the hull's own outline. The convolution kernel is built for deep-water dispersion down to a few cells and stays stable once truncated, so a feathered V spreads behind the boat. Foam comes from the jet wash, the bow wave along the hull, slamming and steep wake crests, then fades over a few seconds. Bow and jet spray are GPU particles. The ocean mesh, its normals, the foam, the waterline lens and the boat's wet line all read the wake, and the ocean is clipped inside the hull so the deck stays dry.
- **Spray:** GPU particles that launch where crests break and drift with the wind.
- **Underwater:** Snell's window and total internal reflection, caustics from surface curvature, half-resolution light shafts, drifting particles and bubbles when you dive.
- **Waterline:** a virtual lens plane sits 0.9 m ahead of the camera. A per-pixel above/below mask drives a meniscus band that refracts and magnifies the image, adds a slight colour split, and leaves droplets on the lens after you surface.
- **Post:** bloom, ACES tonemapping, auto exposure from an async GPU readback, and dynamic resolution when frames run slow.

## Tuning

These constants are in `index.html`:

- `KF`: whitecap amount per Beaufort force.
- `LC`: cascade tile sizes.
- `QUAL`: FFT size, mesh density, spray count, light-shaft steps, max pixel ratio, and wake grid size (`wakeN`), cell size (`wakeDx`) and kernel radius (`wakeP`) per quality level.
- `BOAT`: jet thrust (`Tmax`), drag (`cFwd`, `cLat`), planing lift (`cLift`, `liftX`) and yaw damping (`cYaw`).
- `tint` / `sigma` in `computeLight()`: underwater colour and clarity.
- `LENS` / `uBand`: size of the waterline region and width of the meniscus band.
