# Cluepuff voice casting — round 2

> **Casting tests only.** These recordings are for exploration and are **not** for use in the project.

Comparison of round-2 voice auditions for **Cluepuff** (Cluepuff's Adventures, Astrapuffs) against the reference video `cluepuff_adventures_invite_v1.mp4`. Each actor's read was cut into the reference video, which keeps the original music, SFX and director lines. Each read was then measured against the original Cluepuff voice to choose who to direct.

**Result:** Brianna Kelley is the closest match. Her take doesn't fully land as Cluepuff yet, so the plan is to direct her toward the character rather than reopen casting. The full analysis and direction notes are in `index.html`.

## Start here

| Open | What it is |
|---|---|
| `index.html` | Analysis page: the pick, the measurements table, why not the others, direction notes for Brianna, caveats. The original video is embedded for reference. |
| `output/voice_switcher.html` | Plays the reference video on loop and switches between every actor's voice at the same moment. You can also loop a single line and cycle through the voices. |

Both work from GitHub Pages or opened locally (double-click). They use relative, case-sensitive paths, so keep the folder structure and file names intact.

### Voice switcher keys
- `Space` play/pause
- `↑` `↓` or `1`–`9`, `q`–`t` switch voice (keeps the position)
- `←` `→` previous/next line loop · `0` whole video
- `C` move to the next voice each time the loop restarts

## Layout

```
cluepuff-lingotion/
├── README.md
├── index.html                          # analysis page (start here)
├── .gitignore                          # ignores _fullres/ and .DS_Store
├── .nojekyll                           # tells GitHub Pages to serve folders starting with _ (output/_player_audio)
├── cluepuff_adventures_invite_v1.mp4   # reference video (cloned Cluepuff voice), web version, 720×1280, 24 fps, 37.5 s
├── cluepuff_casting_round_2/           # raw audition audio as received
│   ├── Brianna kelley Cluepuff timesync.mp3
│   ├── Denel/
│   │   ├── Straight Read/              # Denel_Cluepuff 1, Denel_CluePuff_2, Denel_CluePuff_3
│   │   └── Pitched up with echo/       # Denel_1 … Denel_4
│   ├── JAMIE-LYN MARKOS_ CLUEPUFF CALLBACK.mp3   # contains two full reads
│   └── Sasha_Tenyakova/                # Sasha 2-1, Sasha 2-2
└── output/
    ├── voice_switcher.html             # A/B player
    ├── _player_audio/                  # full mixes used by the player (00 Original, 01 Music + SFX only, 02–13 actor takes)
    └── Cluepuff_Casting_round_2/       # one synced MP4 per take, same layout as the raw audio

_fullres/                               # local only, git-ignored: 1080×1920 originals (~65 MB each)
```

Jamie-Lyn's file holds two complete reads, so it's split into `take 1` and `take 2` in `output/`.

## How the synced videos were made

1. **Voice removal.** The reference soundtrack was split into a voice track and a music/SFX track with an AI source-separation model (Demucs `htdemucs`). Only Cluepuff's lines were removed. The director lines ("Cluepuff's Adventures", "Take one!", "Want to go again?") and the slide-whistle SFX stay in. Separation left the original "Sure thing" in the music track, so that spot was covered with the background ambience recorded just before it.
2. **Line alignment.** Every line was located in the reference and in each take with Whisper word timestamps, refined against the audio energy. Each actor line starts where Cluepuff's line starts in the video.
3. **Fitting.** If a line ran past the next one, its pauses were shortened first. Then the speech was sped up by at most 15%, with pitch preserved. A few lines still land up to about 0.5 s late: Jamie-Lyn's "Coming soon" (take 1) and the line after "Hello" in her take 2. Sasha 2-2's long pauses were tightened.
4. **Mix.** Actor voices were matched to the original voice's loudness and limited.
5. **Web encode.** The picture was encoded once for streaming (H.264 High, 720×1280, CRF 23, ≤2.5 Mb/s, SSIM 0.98 against the full-res frame) and every take shares that same video stream with its own audio (AAC). All MP4s are fast-start, so they begin playing before they finish downloading. Same 900 frames, 37.5 s as the original.

## How the voices were compared

Measured on Cluepuff's lines only (12 lines; "Sure thing" excluded because it's stuck in the music track):

- **Pitch:** median fundamental frequency, compared in semitones (st). Original: 320 Hz.
- **Mouth-shape gap:** average offset of the first three formants (vocal resonances), in semitones.
- **Tone gap:** RMS difference of the long-term average spectrum in 1/3-octave bands (dB).
- **Intonation match:** correlation of each line's average pitch, relative to the speaker's own median, with the original.
- **Pace:** median ratio of each line's duration to the original's.

| Take | Pitch (vs original) | Mouth-shape gap | Tone gap (dB) | Intonation match (r) | Pace |
|---|---|---|---|---|---|
| **Brianna (timesync)** | **326 Hz (+0.4 st)** | 2.4 st | **7.8** | **0.72** | **1.04** |
| Jamie-Lyn take 1 | 294 Hz (−1.5) | 2.9 | 10.8 | 0.56 | 0.89 |
| Jamie-Lyn take 2 | 284 Hz (−2.0) | 2.2 | 9.2 | −0.12 | 1.02 |
| Sasha 2-1 | 372 Hz (+2.6) | 2.2 | 10.4 | 0.61 | 0.80 |
| Sasha 2-2 | 444 Hz (+5.7) | 2.1 | 11.4 | 0.47 | 1.07 |
| Denel straight 1–3 | 429–469 Hz (+5 to +6.6) | 3.2–4.0 | ~15.5 | 0.55–0.74 | 0.93 |
| Denel pitched 1–4 | 467–514 Hz (+6.6 to +8.2) | 4.4–5.4 | ~17 | 0.30–0.64 | 0.93–0.99 |

Tools: Praat (via parselmouth) for pitch and formants, librosa for spectra, Whisper for line timing.

### Caveats
- The reference is an AI-cloned voice separated back out of a finished mix, so separation artifacts weaken the absolute tone numbers.
- An AI speaker-similarity score (Resemblyzer) put every take in a narrow 0.70–0.76 band, so the ranking doesn't use it.
- Pitch tracking on the reference has some octave glitches. Treat the direction notes as which way to go, not exact sizes.
- Brianna recorded her take to picture, which helps her pacing score.

## Direction for Brianna (summary)

1. **"Hello!"**: pop it way up. It's the original's highest moment, about 10 st above his normal speaking pitch.
2. **"No?"**: low, deadpan and longer (about 1.2 s), curling up at the end.
3. **"Me neither!"**: end going up.
4. **"In my game… flip the world"**: keep the line endings level or rising, not falling.
5. **"…which is wonderful… for you."**: slow down. Long slide on "wonderful", then a low, drowsy "for you".
6. **"Coming soon!"**: flat and matter-of-fact.
7. **Tone**: more forward, smiling placement with less jaw drop. Keep the pitch where it is; don't chase "cartoon" by going higher.

Full notes with measurements are in `index.html`.

## Notes
- **Sizes:** each video is about 5 MB and everything that gets pushed totals about 93 MB, well under GitHub's 100 MB per-file limit and GitHub Pages' 1 GB site limit. No Git LFS needed (GitHub Pages doesn't serve LFS files anyway).
- **Full-resolution copies** (the 1080×1920 originals, ~65 MB each) are in `_fullres/`, which `.gitignore` keeps out of the repo. Keep them locally if you need masters.
- All audition audio belongs to the respective actors and was used only for this internal comparison.
