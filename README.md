# MACHINE PORTRAIT

Generative art painted from your browser fingerprint.

Open the page and it reads what your browser can tell about your machine: CPU cores, GPU, fonts, screen, battery, time zone, audio and canvas fingerprints and more. It turns them into a living kaleidoscope eye. The same machine always draws the same piece, and no two machines draw the same one.

Live at **https://badprompts.pages.dev/machine-portrait/**

> **The original prompt:** im thinking about more of an interactive digital artpiece, inspired by the dynamic art made with touchdesigner. where the user opens the url, and our app renders a cool visual based on the numbers and values of the data that we can pull from the local machine viewing the url.

**Nothing leaves your browser.** There is no server, no analytics and no storage beyond your patch-bay wiring in `localStorage`. The face tracker runs on your device from files in this repo.

## How it works
1. **The reading.** The intro lists every value it read and ends with your machine's signature, a hash of the stable values.
2. **The piece.** WebGL2 particles are drawn as a true kaleidoscope: each motif lives in one wedge and is mirrored and rotated around the circle. They are added into a feedback buffer that flows through curl noise, zooms, spins and fades, like TouchDesigner's Feedback TOP. Then come glow, chromatic split, grain and a vignette.
3. **The patch bay.** Thirteen visual settings are each wired to one machine value. The defaults:

| Visual | Wired to |
| --- | --- |
| Symmetry | CPU cores |
| Palette | GPU model |
| Density | fonts found |
| Grain size | pixel ratio |
| Flow speed | network speed |
| Turbulence | canvas fingerprint |
| Trails | device memory |
| Pulse | battery level (charging pulls the particles inward) |
| Hue drift | local time |
| Kaleido | languages |
| Tunnel | screen aspect |
| Petals | audio fingerprint |
| Spin | time zone |

Drag a cable, or tap a value and then a visual, to rewire it. SHUFFLE picks a random patch.

## Things to do
- **Stir it.** Move the mouse or drag a finger.
- **MIC.** The piece pulses and tunnels with sound.
- **TILT** (phones and tablets). Tip the device and the trails slide downhill.
- **CAM.** On-device face tracking. The camera image itself stays hidden unless you turn on CAM VIEW.
  - Open your mouth and the pupil dilates.
  - Turn and tilt your head and the eye follows, in 3D.
  - Blink for a new palette, and the rings morph into the next shape (rose, polygon, star, gear, spiral, zigzag) while the old one flies off and fades.
  - Wink to step the shape back or forward.
  - Raise your eyebrows to spin, shake and glitch it.
  - Smile and it warms up and throws sparks. Frown and it drains to grey.
  - With two faces on camera, each person gets their own eye.
- **SAVE** downloads a PNG named after your signature.

Keys: `P` patch bay, `S` save, `C` clear, `H` hide the interface, `B` blink, `[` `]` wink, `V` camera view.

## Run it
It's static files with no build step:
```bash
python3 -m http.server 8000
```
Then open http://localhost:8000. Camera, mic and tilt need `localhost` or HTTPS.

Files:
- `index.html`: the whole piece (inline CSS, JS and GLSL).
- `face-worker.js`: face tracking in a Web Worker, so loading the model never freezes the art.
- `vendor/`: MediaPipe runtime and model (see the credits below).

## Credits
- **[MediaPipe](https://github.com/google-ai-edge/mediapipe) Tasks Vision** by Google: the face landmarker runtime (`vendor/vision_bundle.js`, `vendor/wasm/`). Apache License 2.0.
- **[MediaPipe Face Landmarker model](https://ai.google.dev/edge/mediapipe/solutions/vision/face_landmarker)** by Google (`vendor/face_landmarker.task`). It provides the face blendshapes (jaw, blinks, brows, smile, frown) and the head pose. Apache License 2.0.
- The vendored files are unchanged. Their license text is in [`vendor/LICENSE-APACHE-2.0.txt`](vendor/LICENSE-APACHE-2.0.txt), with details in [`vendor/README.txt`](vendor/README.txt).
- The colour palettes use the cosine-palette technique described by **[Inigo Quilez](https://iquilezles.org/articles/palettes/)**.
- The canvas and audio fingerprinting methods follow well-known browser fingerprinting research, used here to make art rather than to track anyone.
- Inspired by **TouchDesigner** generative art. This project is not affiliated with Derivative.
- Built with [Claude Code](https://claude.com/claude-code).

Part of [badprompts](https://badprompts.pages.dev): small, silly, occasionally useful AI projects.
