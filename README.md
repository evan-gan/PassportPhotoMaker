# Passport Photo Maker

A single-page web app that turns a regular photo into a properly sized passport photo. Pick a passport format, upload a picture, and it finds the face, crops it to the right proportions, and gives you a file to download.

Everything runs in your browser. Your photo is never uploaded anywhere.

## How to use it

1. Open `Passport Photo Cropper.html` in a web browser. That's the whole app, no install needed.
2. Choose a passport type (EU or US).
3. Upload a photo, or drag and drop one onto the upload area.
4. Confirm it's the right photo and hit "Process Photograph".
5. Download the result.

## Supported formats

- **European Union** — 35mm x 45mm
- **United States** — 2" x 2"

Output is generated at 300 DPI, which is the resolution most passport offices expect.

## How it works

The app uses TensorFlow.js and Google's MediaPipe FaceMesh model to detect the face in your photo. From the face it works out where the head sits, then crops and scales the image so the head takes up the correct portion of the frame for the chosen passport type.

A couple of notes on the technical side:

- Face detection prefers the WebGL backend for speed, but falls back to the CPU backend if WebGL can't compile its shaders (this happens on some browsers, notably Firefox on macOS). That fallback is slower but works everywhere.
- All the AI and image processing happens locally. Nothing leaves your device.

## Requirements

- A modern web browser with JavaScript enabled.
- An internet connection the first time you load the page, since the TensorFlow.js and face model libraries are pulled from a CDN.
- A reasonably high-resolution photo. The app rejects images that are too small (the face needs enough pixels and enough space around it to crop correctly).

## Tips for a good result

- Use a clear, front-facing photo with one person in it.
- Leave some space around the head so there's room to crop.
- Higher resolution photos work better than small or heavily compressed ones.

## A note on compliance

This tool sizes and positions the photo to match common passport requirements, but it does not check things like lighting, background color, expression, or shadows. Always review the official requirements for your country before submitting.
