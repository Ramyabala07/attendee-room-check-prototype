# Room check on laptop

A clickable prototype of a recorded room check, done with the laptop's own camera before a proctored exam.

**Open V2 (latest):** https://ramyabala07.github.io/attendee-room-check-prototype/

**Open V1:** https://ramyabala07.github.io/attendee-room-check-prototype/v1/

## What's new in V2

Pick these in the prototype controls on the left of the page.

**Variant**
- **One full video:** one slow turn without stopping. Record again to redo.
- **Angled sweeps:** stop at each side when the voice says "Stop". Retake any part.

**How they turn**
- **Sitting:** the candidate turns the laptop on the desk.
- **Standing:** the candidate stands, holds the laptop facing them and turns on the spot. Their face stays in view the whole time.

The example video is clearly marked as an example, with its own play controls and captions, so it can't be mistaken for the real check.

You can also link straight to a setup, for example `?variant=sweeps&pose=stand`.

## How to try it

1. Watch the short example, then select **Proceed** and allow the camera.
2. Face the camera, and turn when the voice asks you to.
3. Keep turning until you're back where you started.
4. Review the video, then record again or submit.

Use Chrome on a laptop, with sound on. Turn off Center Stage on a MacBook.

If you can't allow the camera, turn on **Use a simulated laptop** in the controls and use the arrow keys to turn.

The video stays in your browser and is never uploaded.

## Run it locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.
