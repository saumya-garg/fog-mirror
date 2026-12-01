# 🫧 Fog Mirror

Turn your laptop screen into a foggy mirror. Write on the fog with your fingers, and breathe on it to fog it back up.

**✨ Try it:** https://saumya-garg.github.io/fog-mirror/

## How to use it

1. Open the link on your **laptop in Chrome** (the camera won't work inside Instagram's browser).
2. Click **Start** and allow camera + microphone.
3. Make an **"OK" sign** 👌 (thumb and index finger touching, other fingers up) to write. Open your fingers to stop.
4. **Breathe** on your laptop to fog it back up 🌬️
5. Tap the 📷 button to save a picture.

Have a touchscreen or a mouse? You can write with those too.

| Key | What it does |
| --- | --- |
| S | Save a picture |
| R | Fog the whole mirror back |
| H | Hide the controls (for filming) |
| M | Breath detection on / off |
| Space (hold) | Fake a breath |
| [ and ] | Smaller / bigger brush |
| L | Show the hand-tracking dots |
| D | Debug numbers |

## How it works

- **The fog** is your webcam, blurred, with a soft white layer on top.
- **The pen** is AI hand tracking ([MediaPipe](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker)), which finds 21 points on your hand. When your thumb and index finger touch, the pen goes down.
- **The breath** is your mic listening for the "whoosh" of blowing, plus face tracking to find your mouth so the fog lands right there.

Everything runs in your browser. Nothing is uploaded anywhere.

## Make your own

It's a single file, `index.html`. Download it, open it in Chrome, and change anything you like: the fog colour, the blur, the brush. All the settings are at the top of the script under `CFG`.

## Credits

Inspired by the original fog mirror by Lilian. Built by chatting with Claude.
