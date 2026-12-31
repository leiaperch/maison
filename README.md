<p align="center"><img src="docs/images/banner.jpg" alt="Maison: a living room furnished with a green sofa, an armchair and a lamp" width="100%"></p>

<h1 align="center">Maison</h1>

<p align="center">An empty house that fills up as you scroll.<br>
A landing page template for a homeware brand, with Three.js, GSAP and Lenis.<br>
<a href="https://www.altaxia.fr/maison/">Live demo</a> · <a href="https://www.altaxia.fr/projets/maison/">Project page</a> · <a href="README.fr.md">Lire en français</a></p>

Each room is a video of an empty space, filmed as a slow pan. Scrolling moves the camera, and furniture appears in the perspective of the shot, with its shadow on the floor. A hallway leads from one room to the next.

| | |
|---|---|
| ![Living room at the end of the day, with a green sofa](docs/images/living-room-day.jpg) | ![The same living room at night](docs/images/living-room-night.jpg) |
| **Day**, with the sun coming through the curtains. | **Night**, where every room was filmed again by lamplight. |
| ![Kitchen with a table and two chairs](docs/images/kitchen.jpg) | ![Terrace with chairs by the pool](docs/images/terrace.jpg) |
| **Kitchen**, one of five rooms. | **Terrace**, at the end of the visit. |

## What a visitor can do

- Walk through the living room, kitchen, bedroom, bathroom and terrace by scrolling
- Click an object to bring the camera closer and open its panel
- Choose its model, leather, wood, metal or fabric, and see the price change
- Move it on the floor and turn it with the mouse
- Switch the whole house to night

![Armchair panel, with leather and wood swatches and the price](docs/images/armchair.jpg)

## Making 3D sit in a video

A 3D object looks pasted on as soon as its perspective differs from the shot. Each room has its own camera match.

```mermaid
flowchart LR
    V["Room video"] --> T["Motion tracking<br>drift, frame by frame"]
    V --> C["Camera match<br>field of view, height, tilt"]
    S["Scroll"] --> F["Current frame"]
    F --> T
    T --> K["Three.js camera"]
    C --> K
    K --> R["Objects and shadows<br>over the video"]
    F --> R
```

- **Motion.** `tools/track_pan.py` measures the pan image by image with OpenCV and writes it to a JSON file, one per clip.
- **Camera.** The horizon comes from the vanishing points of two baseboards at a right angle. A known object, such as a worktop, gives the camera height in metres.
- **Light.** The sun, the ambient light and the lamps are set per room, by day and by night.
- **Scrubbing.** Videos are encoded with a keyframe every 8 images on desktop and every 4 on mobile, so scrolling back and forth stays smooth.

## Run it

```bash
npm install
python tools/fetch_assets.py   # models and lighting from Poly Haven
npm run dev                    # http://localhost:5188
npm run build
```

The 3D models are not in the repository. The script downloads them from Poly Haven.

## Adapt it

Rooms, objects, materials, prices and texts are all in [`src/content.js`](src/content.js). A new brand is a new content file. A new room also needs a clip, its tracking file and its camera match.

| File | Role |
|---|---|
| `src/content.js` | Rooms, objects, materials and texts |
| `src/scene.js` | Three.js scene, lights, shadows and camera |
| `src/scrub.js` | Video driven by the scroll |
| `src/main.js` | Visit, panel, night mode and navigation |
| `tools/` | Tracking, camera match and checks |

## Credits and rights

Design and code: Léïa Percherancier. The brand and its prices are fictional.

Models and lighting: [Poly Haven](https://polyhaven.com) (CC0). Room videos: generated with Kling. Fonts: Fraunces and Inter (SIL Open Font License).

No open source licence. You are welcome to read the code; please ask before reusing it.
