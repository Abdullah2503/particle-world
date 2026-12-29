# Particle world

5,000 glowing particles in your browser that you can control with your hand, using a webcam. The mouse works too.

Built with [Three.js](https://threejs.org) and [MediaPipe Hand Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker). There is nothing to install or build.

## Files

| File | What it is |
|---|---|
| `index.html` | The first version: sphere, heart, galaxy and cube shapes, a colour picker, and hand and mouse control |
| `index-glow-text.html` | Everything above, plus glow, particle trails and a text box that turns words into particles |

## Run it

1. Download or clone this repository and open the folder in VS Code.
2. Install the **Live Server** extension.
3. Right-click `index-glow-text.html` and choose **Open with Live Server**.
4. Click **Turn on camera** and allow it. The first time downloads about 10 MB.

## Controls

| Action | Hand | Mouse or keyboard |
|---|---|---|
| Rotate | Move your hand | Drag |
| Resize | Pinch, then widen the gap | Scroll |
| Scatter | Open palm | Double-click or Space |
| Gather | Fist | Double-click or Space |
| Change shape | | Buttons or keys 1 to 4 |

The webcam video is processed in your browser. The page does not save or upload it.
