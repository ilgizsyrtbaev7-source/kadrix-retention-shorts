# Production playbook

## Episode card
Create a folder for a new episode using the creator's usual workspace and name. Keep source, brief, confirmed facts, references, editable project and export organized. Reuse the approved designs and tooling. Do not install paid software or execute scripts from untrusted sources merely because a reference mentions them.

Use the following timecoded shot table:

| Time | Spoken line or silence | Visible action and prop | Framing and camera | Actor performance | Light, caption and sound |
|---|---|---|---|---|---|

A possible example: a character disappears in an impossible-looking cinema shot. This is a fictional demonstration, not a recreation of existing footage.
- 00–02: character vanishes; clear silhouette and brief impact cue.
- 02–06: narrator reacts and asks how; push toward the empty mark.
- 06–10: introduce a locked camera and explain two separate takes.
- 10–15: show take A with actor and take B without, matching the environment.
- 15–20: compare frames and reveal the cut, keeping timing and direction readable.
- 20–25: replay the illusion at speed and return to the opening composition if it loops naturally.

Use an accurate explanation for the chosen trick; not every disappearance is a simple edit. Show what changes and what remains the same.

## Character, scene and camera
Reference the creator's approved art. Preserve visual identity, proportions, palette and wardrobe. Plan an intentional visible verb for each clause. Gaze leads gestures; feet stay planted; hands touch props where relevant. Animate blending, anticipation, action and settle. Use directional art for 2D puppets in 3D to prevent unintended flipping or flattening. Add geometric props, backgrounds and contacts so depth is clear. Cut when the viewer needs new information, use controlled camera easing and keep screen direction legible.

## Sound and captions
Choose the approved narrator or creator's voice. Reuse existing authorized takes, align on recorded words, and animate mouth movement only for the correct speaker. If a video is meant to be silent, tell the story visually. Build Foley around actor movement, impacts and edits; add low-level ambience, effects and original or licensed music. Use 2–5 words per subtitle chunk as a starting point, highlight meaningful terms, and review on a phone-sized preview. Ensure dialogue is intelligible and sound is not clipped.

## Quality checks
- Opening works without audio and is clear within two seconds.
- Each shot contributes to the mechanism; demonstrate the payoff, not just describe it.
- No missing actors, dead eyes, false lip sync, floating props, penetration, unintentional freeze, bad shadows or random camera motion.
- Captions fit safe zones and match recorded words.
- Compare exact effect frames, beginning, transitions, payoff and final frame. Watch the exported sequence.
- If FFmpeg/ffprobe are installed, inspect media using:
  `ffprobe -v error -show_streams -show_format output.mp4`
  `ffmpeg -v error -i output.mp4 -f null -`
  A clean decode does not prove visual quality or true unique-frame rate, so inspect motion separately.
- Keep the source and verified export. Report dimensions, actual duration, FPS and any known limitations. No unapproved credit use or uploads.
