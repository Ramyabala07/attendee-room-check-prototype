# Room check on laptop

A clickable prototype of a recorded room check, done with the laptop's own camera before a proctored exam.

**Open the prototypes:** https://ramyabala07.github.io/attendee-room-check-prototype/

The landing page links to each version:

- **V3 (latest):** https://ramyabala07.github.io/attendee-room-check-prototype/v3/
- **V2:** https://ramyabala07.github.io/attendee-room-check-prototype/v2/
- **V1:** https://ramyabala07.github.io/attendee-room-check-prototype/v1/

## What's new in V3

One continuous recording, with a photo at each wall:

- The voice asks for one wall at a time. Standing, it says only "Turn right to face the next wall", with no amount, since nothing measures the turn. The walls are numbered 1 to 4. The speaker button in the header mutes the voice. A small top-down guide in the preview shows which way to face: a cone towards the desk before recording, then a blue sweep turning right each time. The example video starts with the candidate standing up and picking up the laptop.
- The candidate presses **Space** to take a photo of each wall. The prompt repeats until they do. Enter or the **Take photo** button also work.
- After the fourth photo, the recording stops.
- In review they play the video in the player, and select any of the four photos to see it large.
- The camera widget can be dragged and maximised. **Need Help?** opens a side panel that switches between Help Center, Diagnostics (camera and speaker checks) and Chat.

The candidate stands and turns on the spot. A sitting version is still at `?pose=sit`.

Nothing is detected while recording: the voice gives the prompts, the candidate moves on with Space, and the video and photos are reviewed after the session.

## V2

Two variants, picked in the prototype controls: **One full video** (one slow turn, Space to stop) and **Angled sweeps** (one video, Space after each wall). Link straight to one with `?variant=full` or `?variant=sweeps`.

## How to try it

1. Open V3, watch the short example, then select **Proceed** and allow the camera.
2. Stand up holding the laptop, face your desk, and press **Space**. There is no button: the band at the top of the preview says when to press Space.
3. Recording starts straight away. Follow the voice and the small room map. Press **Space** to take a photo when each wall is in view.
4. Check the video and photos, then record again or submit.

Use Chrome on a laptop, with sound on. Turn off Center Stage on a MacBook.

If you can't allow the camera, turn on **Use a simulated laptop** in the controls. It turns by itself with each prompt; press Space to move on.

The video stays in your browser and is never uploaded.

## Run it locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000 for the landing page.
