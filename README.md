<p align="center">
  <img src="icon.png" width="96" alt="Trace icon">
</p>

<h1 align="center">Trace</h1>

<p align="center">
  Hold your phone over a sheet of paper and draw what's on the screen.
</p>

<p align="center">
  <a href="https://fumesmoker.github.io/trace/"><b>Open Trace</b></a>
  &nbsp;·&nbsp;
  <a href="#how-it-works">How it works</a>
  &nbsp;·&nbsp;
  <a href="#notes">Notes</a>
</p>

<br>

Trace is a small web app for drawing by tracing. You pick a picture, and it floats on top of your phone's live camera, half see-through, so you can follow the lines with a pencil onto real paper. It's the old projector-and-wall trick, but on your phone.

There's no account, no upload and nothing to install. It's one HTML file.

<br>

## Using it

1. Prop your phone up above the paper. A glass on each side, a stack of books or a phone stand all work.
2. Open **[fumesmoker.github.io/trace](https://fumesmoker.github.io/trace/)** and choose an image.
3. Line it up: **drag** to move it, **pinch** to resize it, **twist** to rotate it.
4. Tap **Lock** so a stray thumb can't knock it out of place.
5. Draw. Look at the screen, not your hand.

<img align="right" src="qr.svg" width="120" alt="QR code for Trace">

To get it on your phone, scan the code on the right.

To add it to your home screen, use *Share → Add to Home Screen* on iPhone or *Install app* on Android. After that it opens full screen, like a normal app, and works offline.

<br clear="right">

## Controls

|  |  |
|---|---|
| **Opacity** | How much of the picture shows through, from 5% to 100% |
| **Lock** | Pins the image in place. Tap it again to move the image |
| **Outline** | Turns the picture into black line art, which is much easier to trace from a photo |
| **Mirror** | Flips the image left to right |
| **Rotate** | Turns the image a quarter turn |
| **Grid** | Shows rule-of-thirds lines to help with proportions |
| **Hide** | Clears the screen except the camera and your image. Double-tap to bring the controls back |
| **Switch camera** | Swaps between the front and back camera |

<br>

## How it works

The camera feed fills the screen behind a transparent layer. Your image sits on that layer, and your fingers move it with ordinary CSS transforms. One finger pans, and two fingers pan, scale and rotate together.

**Outline mode** runs edge detection (a Sobel filter) over the image in a canvas. It keeps the strong edges as black lines on a transparent background, so a busy photo turns into something you can trace.

Trace also takes care of a few details:

- It asks the phone to **keep the screen awake**, so it doesn't dim halfway through a line.
- It **remembers your image, position and settings** in the browser's own storage, so closing the app and coming back puts everything where you left it.
- A small **service worker** caches the app, so it still opens without a connection.

<br>

## Notes

- **Your picture never leaves the phone.** The image is read and stored locally, and the camera feed goes straight to the screen.
- The camera only works over **HTTPS**, which is why it's hosted on GitHub Pages and not opened as a local file.
- On iPhone, if the camera is blocked, allow it under *Settings → Safari → Camera*.
- A steady phone matters more than anything else. If the phone moves, unlock the image, line it up again and lock it.

<br>

## Running it yourself

```bash
git clone https://github.com/fumesmoker/trace
cd trace
python -m http.server 8000
```

Then open `http://localhost:8000` (browsers allow the camera on `localhost`). To try it on your phone, host it anywhere with HTTPS. Any static host works.

```
index.html     the whole app (markup, styles and script)
sw.js          offline cache
manifest.json  home-screen install info
icon.png
```

<br>

<p align="center"><sub>Made by <a href="https://github.com/fumesmoker">fumesmoker</a></sub></p>
