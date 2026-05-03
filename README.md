# Hollow Purple AR Simulator 🔴🤞🔵

A web-based Augmented Reality (AR) experience that simulates the iconic "Hollow Purple" technique using your device's webcam. Built entirely in a single HTML file with Vanilla JavaScript, Three.js, and MediaPipe Hands.

## Features

- **Real-Time Hand Tracking:** Uses Google's MediaPipe to accurately track your hands without any visible "skeleton" UI.
- **Physical Hand Recognition:** The AI recognizes your physical left and right hands independently of where they are on the screen.
- **Dynamic Energy Particles:** 
  - **Left Hand (Blue):** Smooth, gravitational particles that orbit your hand.
  - **Right Hand (Red):** Chaotic, fiery particles that burst upwards.
- **Hollow Purple Fusion:** Bring both hands together to trigger the ultimate fusion! Features screen flash, violent camera shake, intense haptic vibration, and a custom synthesized sub-bass audio drop.
- **Zero External Assets:** All textures, particle systems, and sound effects are generated programmatically via the HTML5 Canvas API, WebGL, and the Web Audio API.

## How to Use

1. Open `index.html` in a modern web browser. (Note: Due to camera permissions, you must serve this file via a local web server, e.g., `npx http-server`).
2. Click **Tap to Start** to grant Camera and Audio permissions.
3. Make the **Finger Heart** pose (pinch your index finger and thumb together) to summon the energy.
4. Bring your glowing hands close together to trigger the **Hollow Purple** explosion!

## Tech Stack

- **HTML/CSS/JS:** Pure Vanilla Web Tech
- **Three.js:** GPU-accelerated particle rendering and additive blending
- **MediaPipe:** Machine learning hand-tracking via CDN

## Local Development

You can run this locally without any build steps! Just use any static file server:

```bash
# Using Node.js
npx http-server ./

# Using Python
python -m http.server 8000
```
Then visit `http://localhost:8080` or `http://localhost:8000`.

## License
MIT License. Feel free to use, modify, and distribute!
