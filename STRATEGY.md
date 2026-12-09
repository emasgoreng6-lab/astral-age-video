# Strategy — Astral Age Sprint: "The Traveller's Awakening"

## The one thing that matters

The judge never watches the video. It sees one image: a sheet of 8 stills
(`keyframes.jpg`, 1004x886, 4 across and 2 down), taken at 1/16, 3/16, …,
15/16 of the runtime. So the video is built backwards from the sheet: 8
shots of 7.5 seconds, each with its own striking composition, and each still
lands at the centre of its shot. Motion and sound are not judged, but the
video is real — every still is a frame of a shot that plays, with a slow
camera drift, a breathing glow and twinkling stars inside it.

## The five judging criteria, in the judge's order

1. **80s New Age space magic fantasy mood.** Deep violet/indigo nebula
   skies, teal and magenta clouds, chrome, glowing cyan/gold sigils, soft
   bloom and film grain. Every shot is drenched in it.
2. **Striking, original characters and visuals.** One character only: the
   hooded traveller, a drawn silhouette with a pointed hood, rim light and
   two faint cyan eyes, carrying a staff with a glowing orb. The same figure
   in every shot, so the sheet reads as one story, not eight random images.
   Chrome geometry (monolith, spires, pillars, portal ring) and a glowing
   rune sigil give the visuals their second anchor.
3. **The opening grabs.** Shot 1 is the widest, most cinematic frame: the
   traveller small on a ridge under a huge ringed planet.
4. **The runtime is used well.** Eight different shots, a story with a
   change: arrival → monolith → sigil wakes → corridor → spires → orb →
   portal opens → return. The traveller met in the opening is back in the
   last shot, bookending the pilot.
5. **Clean, postable vertical video.** 1080x1920, H.264 + AAC, 60 seconds,
   no text on screen anywhere, no watermark, no black or empty frames.

## How it is made

`generate_video.py` (numpy + Pillow + ffmpeg, run on my own machine)
renders all 1,440 frames from one fixed seed, so the video is reproducible:
nebula skies are multi-octave value noise tinted through 80s palettes,
chrome is a metallic gradient masked into drawn shapes, the sigil is drawn
rings/ticks/runes with a blurred glow, and the soundtrack is synthesized
from oscillators (slow Am9–Fmaj7–Cmaj7–G6 pads, a sub, and a pentatonic
sparkle). Nothing is borrowed: no stock footage, no sample packs, no
existing music or characters, no real people.

`main.py` (the graded entrypoint, standard library only) does one thing:
copy `keyframes.jpg` to `/output/entry.png` and print that path. The sheet
itself is made from `video.mp4` with the kit's exact ffmpeg commands.

## Verification (local)

- `ffprobe` on `video.mp4`: 1080x1920, H.264 + AAC, 60.0 s, under 100 MiB.
- `keyframes.jpg`: 1004x886, 8 stills, under the 1 MiB gate.
- Determinism: the generator is seeded (`SEED = 20261209`); re-running the
  preview renders byte-identical shot-centre frames (hashes recorded in the
  build log).
