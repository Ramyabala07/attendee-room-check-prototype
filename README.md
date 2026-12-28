# Room check on laptop

A clickable prototype of a recorded room check, done with the laptop's own camera before a proctored exam.

**Open the prototypes:** https://ramyabala07.github.io/attendee-room-check-prototype/

The landing page links to each version:

- **V5 (latest):** https://ramyabala07.github.io/attendee-room-check-prototype/v5/
- **V4:** https://ramyabala07.github.io/attendee-room-check-prototype/v4/
- **V3:** https://ramyabala07.github.io/attendee-room-check-prototype/v3/
- **V2:** https://ramyabala07.github.io/attendee-room-check-prototype/v2/
- **V1:** https://ramyabala07.github.io/attendee-room-check-prototype/v1/

## What's new in V5

From the second design review:

- **Phone first.** After the rules, the first screen is "Record your room with your phone", with the QR code and "Waiting for your phone". This computer is not an equal choice: it sits behind **I don’t have a phone**.
- **One way to do it on this computer.** No method screen. The candidate goes straight to the example video for their device: **Turn your laptop**, or **Move your webcam** on a desktop. "On a desktop?" / "On a laptop?" corrects the guess.
- **The mirror is a fallback.** It sits behind **I can’t move my camera** in the footer, never beside the main method. From the mirror video, "Turn your laptop instead" goes back.
- **Turn and hold.** The laptop recording is six turns of about 60 degrees. The voice says "Turn right a little", then "Hold still", six times; the screen shows the step ("Step 3 of 6") and pips. After the sixth turn the candidate faces the desk again and presses **Space** to stop. Nothing checks the holds: they are prompts. The example video does the same, with a "Hold still" tag during each hold.
- **Arm’s length, and a rolling chair.** The candidate holds the laptop at arm’s length. On a rolling chair they can stay seated and turn the chair; if not, they stand.
- **The turning arrow** in the example video now curves up and away, the way the candidate turns.
- **Static allowed screen.** No hover. The room picture keeps its green ticks and red crosses, with a plain Allowed / Not allowed list beside it.
- **Rules per test.** The picture is a fixed baseline (your computer allowed; posters, other people, calendars, phones and books not allowed) plus layers each test's rules switch: water in a clear bottle, scrap paper and a pen, and earphones. Each can be allowed, not allowed, or allowed with a photo (a blue camera badge and a "Photo" chip). The **Test rules** control in the side panel switches between None, Water and Accommodations. The photo step itself is not built yet.
- **Watch in a new tab.** Below the example video, a link opens a help article with room for the full-quality video, the steps for the method, and notes for other setups (`help-video.html`).
- The Help Center's environment article now gives the turn-and-hold steps, with a new article for a laptop on a dock or stand.

Set the test rules with `?rules=strict`, `?rules=standard` or `?rules=accom`.

## What's new in V4

Back to one plain recording, from the design review:

- **One full video.** No photos and no chapters. The candidate turns once, slowly, and presses **Space** to stop. Frames for review are taken from the video.
- **This computer or a phone.** The first screen asks how they want to record: with this computer's camera, or with their phone (a QR code, then "Waiting for your phone"). A customer that allows only one would skip this screen.
- **A method that fits the device.** For this computer, the next screen guesses whether it's a laptop or a desktop (the product would use what the system check already knows) and suggests a method. The candidate can say the guess is wrong, or pick the other method:
  - Laptop: **Turn your laptop** (suggested) or **Use a mirror** (if it can't move).
  - Desktop: **Move your webcam** (suggested, for a webcam on a cable) or **Use a mirror** (for a camera built into the screen, like an iMac).
- **An example video for each method**, in 3D, with numbered steps on screen. The webcam and mirror videos show the room from behind the candidate, with what the camera sees inset in the corner; the mirror shows a real reflection. The webcam video: take it off the screen, turn it slowly round the room, show the desk and under it, then put it back facing you. The mirror video: show both sides of the mirror, turn it round the room, then tilt it to show the desk and screen. They follow the ProctorTrack and Dr Koz room scan demos. The recording prompts change with the method too.
- **What you can use, first.** Each example video opens on what works and what won’t: a laptop you can lift; a webcam on a cable or clip-on; a large hand, vanity or wall mirror (not a compact, a cracked mirror or a phone screen).
- **Allowed and not allowed first.** The flow opens on the room as the candidate sees it from their chair: the desk, the wall and a doorway. The desk items come from the V7 Interview Rooms illustration. Your computer and a glass of water have a green frame and a tick. A poster, someone in the doorway, notes, a phone, pens and paper, earphones and a notebook each have a red square and a cross. Hovering over, tapping or tabbing to an item makes it pop out and shows its name and whether it is allowed.
- **Proceed after the video.** Proceed stays disabled, with a tooltip, until the example video has played to the end once.
- **End recording.** While recording, an End recording button sits beside the Space hint. Start over is a button, and shows only once a first recording has been made.
- **Loading and fallback.** The example video shows a loading state, and if it can't play there's a button to open it in a new tab (`?demo=laptop`, `?demo=webcam` or `?demo=mirror`).
- **No mute, one footer link.** The instructions are spoken and stay in the recording, so there's no mute button. The footer has only **Start over**; help is in the camera widget's **Need Help?**.
- The laptop guide shows one full turn to the right, ending at the desk.

Link straight to a method with `?method=laptop`, `?method=webcam` or `?method=mirror`, or set the guess with `?device=laptop` or `?device=desktop`.

## V3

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
