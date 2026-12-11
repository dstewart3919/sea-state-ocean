# Sea state ocean

A real-time 3D ocean in a single WebGL2 page. FFT waves follow a Beaufort sea-state slider from flat calm to hurricane force, with whitecap foam, wind-blown spray, sea stacks and a floating buoy. You can dive under the surface, or sit half-submerged and watch the refracting waterline band where the lens cuts the water. It follows the recipe of NVIDIA's WaveWorks sea-state demo.

## Run it

Open `index.html` in any browser with WebGL2 (Chrome, Edge, Firefox, Safari 15+). There's no build step and no dependencies. It also works when served from GitHub Pages or any static host.

## Controls

| Input | Action |
| --- | --- |
| Drag | Look around |
| WASD / arrow keys | Move (Shift for faster) |
| Q / E (or Space) | Down / up |
| Mouse wheel | Camera height |
| Two-finger drag (phone) | Move |

The panel has **Above** (floats like a boat), **Waterline** (lens half-submerged) and **Underwater** presets. It also has sliders for sea state (Force 0–12), sun height, camera height and wind direction, a spray toggle and a quality menu (Auto / Low / Medium / High / Ultra).

## How it works

- **Waves:** three FFT cascades (500 m, 68 m, 9.4 m tiles). Each uses dual JONSWAP spectra (wind sea + swell) with Donelan-Banner spreading, and wind speed comes from the Beaufort force (U10 = 0.836·B^1.5). A Stockham radix-2 inverse FFT runs in fragment shaders, with 8 real fields packed into 4 complex ones. The two large cascades are rescaled so the realised wave height matches the spectrum.
- **Foam:** grows where crests fold (Jacobian below threshold), then decays. Thresholds are normalised per cascade and set per Beaufort force. It's drawn with a lacy cellular pattern and contact foam around rocks and the buoy.
- **Surface:** a CDLOD quadtree mesh with geomorphing. GGX sun glitter gets rougher with distance, crests show subsurface scattering, and the scenery underneath is refracted and absorbed.
- **Spray:** GPU particles that launch where crests break and drift with the wind.
- **Underwater:** Snell's window and total internal reflection, caustics from surface curvature, half-resolution light shafts, drifting particles and bubbles when you dive.
- **Waterline:** a virtual lens plane sits 0.9 m ahead of the camera. A per-pixel above/below mask drives a meniscus band that refracts and magnifies the image, adds a slight colour split, and leaves droplets on the lens after you surface.
- **Post:** bloom, ACES tonemapping, auto exposure from an async GPU readback, and dynamic resolution when frames run slow.

## Tuning

These constants are in `index.html`:

- `KF`: whitecap amount per Beaufort force.
- `LC`: cascade tile sizes.
- `QUAL`: FFT size, mesh density, spray count, light-shaft steps and max pixel ratio per quality level.
- `tint` / `sigma` in `computeLight()`: underwater colour and clarity.
- `LENS` / `uBand`: size of the waterline region and width of the meniscus band.
