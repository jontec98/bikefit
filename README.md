# Bike fit analyser

A single-page bike fit tool that runs entirely in the browser. Film yourself side-on on a trainer (or take a couple of photos), and it tracks your joints, finds the top and bottom of each pedal stroke, and checks your angles against common fitting ranges, with saddle height and reach suggestions.

Nothing is uploaded: pose detection runs locally with MediaPipe Pose Landmarker (WebAssembly), so your video never leaves the device.

## What it measures

- Knee angle at the bottom and top of the stroke
- Hip angle at the top (most closed point)
- Torso angle to horizontal
- Elbow and shoulder angles
- Knee position over the pedal spindle at 3 o'clock (KOPS)
- Ankle movement through the stroke

Ranges depend on the riding style you pick: road performance, road endurance, TT / triathlon, or mountain / gravel. Set your crank length (default 172.5 mm) for the saddle height suggestion.

## Using it

1. Open the page and pick your riding style and crank length.
2. Choose a video (5, 8 or 12 seconds are analysed) or a photo. For a photo, say where the crank is: bottom (6 o'clock), forward (3 o'clock) or top (12 o'clock).
3. Review the key moments. You can correct the detected top and bottom frames if needed.
4. Read the results and suggestions.

### How to film for a good result

- **Bike on a trainer:** level the bike, front wheel block in. Wear tight clothing and the shoes you ride in.
- **Camera side-on:** 3 to 4 m away, lens at saddle height, phone level and square to the bike. Landscape, whole bike in frame.
- **Light and background:** bright, even light on the side facing the camera. A plain wall behind helps the tracking.
- **Ride normally:** warm up, then 30 s at your usual cadence and effort, hands where you ride most. Use 60 fps if your phone offers it.
- **Photos instead?** Take one with the near pedal at 6 o'clock and one at 3 o'clock, pedalling slowly or holding still.

A side-on view can't see knee tracking, hip rocking from behind, cleat rotation or leg length differences.

## Running locally

The page loads an ES module and fetches the model, so it has to be served over HTTP rather than opened as a file:

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

To use it on a phone, host the folder anywhere that serves static files over HTTPS (GitHub Pages works).

## Troubleshooting

**The video won't load or analyse on a computer, but works on the phone.** iPhones record in HEVC (H.265) by default. Safari plays it, but most desktop browsers can't decode it. The app shows a message when this happens. Either:

- Convert the clip to H.264 MP4. A 720p or 1080p export works fine, or use ffmpeg:
  ```sh
  ffmpeg -i input.mov -c:v libx264 -crf 20 -an output.mp4
  ```
- Set the iPhone to record H.264 for next time: Settings → Camera → Formats → **Most Compatible**.
- Or just open the page on the iPhone itself.

## Project layout

```
index.html                 the whole app: UI, analysis and styling
vendor/vision_bundle.mjs   MediaPipe Tasks Vision bundle
vendor/wasm/               MediaPipe WebAssembly runtime
vendor/pose_model.b64.txt  Pose Landmarker model, base64-encoded
```

Fonts (Barlow, Barlow Condensed) load from Google Fonts; everything else is local.

## Disclaimer

The fitting ranges are common starting points, not a substitute for a professional fit. If you have pain or injury, see a qualified bike fitter or physio.

## Credits

Pose detection by [MediaPipe](https://github.com/google-ai-edge/mediapipe) (Apache 2.0).
