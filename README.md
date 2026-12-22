# Room check on laptop

A clickable prototype of a recorded room check, done with the laptop's own camera before a proctored exam.

**Open V2 (latest):** https://ramyabala07.github.io/attendee-room-check-prototype/

**Open V1:** https://ramyabala07.github.io/attendee-room-check-prototype/v1/

## What's new in V2

Pick these in the prototype controls on the left of the page.

**Variant**
- **One full video:** one slow turn in a full circle. The voice keeps reminding the candidate to turn slowly, and they press **Space** to stop when they're back where they started.
- **Angled sweeps:** one continuous video. The voice asks for one wall at a time: the wall to their left, in front of them, to their right, then behind them. It repeats each prompt until the candidate presses **Space**. Standing, the walls are named from the desk. The review has a chapter for each wall.

Space, Enter or the on-screen button all work, so a candidate holding the laptop away from them needn't find the trackpad.

**How they turn**
- **Standing (recommended):** the candidate stands, holds the laptop facing them and turns on the spot. Their face stays in view the whole time.
- **Sitting (allowed):** the candidate turns the laptop on the desk. Standing is recommended, not checked.

The example video is clearly marked as an example, with its own play controls and captions, so it can't be mistaken for the real check. It shows which wall to show next, and when to press Space.

Nothing is detected while recording. There is no turn tracking or face check: the voice gives the prompts, the candidate moves on with Space, and the video is reviewed after the session.

You can also link straight to a setup, for example `?variant=sweeps&pose=sit`. Without `pose`, it opens on standing.

## How to try it

1. Watch the short example, then select **Proceed** and allow the camera.
2. Face the camera, and press **Space** (or select **Start recording**).
3. After the countdown, follow the voice. Press **Space** when each wall is in view, or to stop the full video.
4. Review the video, then record again or submit.

Use Chrome on a laptop, with sound on. Turn off Center Stage on a MacBook.

If you can't allow the camera, turn on **Use a simulated laptop** in the controls. It turns by itself with each prompt; press Space to move on.

The video stays in your browser and is never uploaded.

## Run it locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.
