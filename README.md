# Neon Air Drawing App 🎨✨

A touch-less, web-based drawing application that uses your webcam and MediaPipe Hands to let you draw glowing neon trails in the air! 

## Features
- **Real-Time Hand Tracking:** Powered by Google's MediaPipe framework.
- **Neon Glow Effect:** Draw with realistic, beautiful glowing strokes using dual-layer rendering.
- **Natural Gesture Controls:**
  - ☝️ **Index Finger:** Draw your trail in the air
  - ✊ **Closed Fist:** Pause your brush (perfect for moving to a new spot)
  - 🖐️ **Open Palm:** Wield a large eraser brush to fix mistakes intuitively
- **Customizable:** Change your neon color and brush thickness on the fly with the sleek UI.
- **Privacy First:** All processing is done entirely locally in your browser. No video is ever recorded or sent to a server.

## Screenshots

*(Add your screenshots here! Replace these placeholders with your actual images).*

![App Interface](screenshot_interface.png)
*The main interface with the camera feed and dark canvas.*

![Drawing in action](screenshot_drawing.png)
*Drawing a glowing neon trail using the index finger.*

## How to Run locally

1. Clone this repository or download the files.
2. Because this app uses the webcam and fetches external ML models, your browser might require it to be run from a local server.
3. If you have Python installed, open your terminal in this folder and run:
   ```bash
   python3 -m http.server 8000
   ```
4. Open [http://localhost:8000](http://localhost:8000) in your web browser.
5. Allow camera permissions and start drawing!

## Technologies Used
- HTML5 Canvas (2D rendering)
- Vanilla JavaScript
- [MediaPipe Hands](https://google.github.io/mediapipe/solutions/hands.html)
