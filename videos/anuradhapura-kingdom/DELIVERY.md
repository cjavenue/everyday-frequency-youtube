# DELIVERY: The Anuradhapura Kingdom (anuradhapura-kingdom)

## Decisions and assumptions
- Style: lemo-opuscar / watercolor (Watercolor Brush), chosen by CJ. Palette: paper #F3EBDA background; tank blue #3F7F9A, jungle green #5F7A3A, Sigiriya ochre #C98A3C panels; ink #2A1E16 text; hero = dagoba white (bare paper); accent = vermilion #C8321F (Anuradhapura stamp, key labels).
- Angle: What (where and when) → Why (faith, builders) → How it worked (water, trade) → turning point (Chola invasions, after about 2 s of near-silence) → today.
- Length 4:08 (default 3–5 min). British English throughout. Title on screen from frame 0 over the hook shot.
- The style's own wipes, mist erases and page turns were not used: every scene change is a 0.9 s eased cross-dissolve with both scenes drawn under it. Incoming shots start painting 1.3 s early so no dissolve lands on bare paper.
- Captions are a separate .srt only (no burn-in).
- Dates follow the island's chronicles; where scholarly chronologies differ (the Bodhi planting), the film gives an age range instead of a year. See FACTS.md for what was left out.
- The height comparison draws heights to scale (Great Pyramid 146.6 m, Khafre 143.5 m, Jetavanaramaya about 122 m). The brick count is labelled an estimate. All maps are marked "Schematic · not to scale".
- Altered-content answer "Yes", matching earlier videos in this channel.

## Voice
Same script, same speech-recognition check (Whisper base.en) on all four British voices, speed matched to about 135–145 wpm:

| Voice | Common-word accuracy | All-word accuracy (names included) | Median wpm |
|---|---|---|---|
| bm_george | 98.5% | 92.6% | 142 |
| bm_fable | 99.0% | 93.2% | 133 |
| bf_emma | 98.8% | 93.2% | 135 |
| **bf_isabella (chosen)** | **99.3%** | **93.4%** | 132 |

Chosen: bf_isabella, the clearest score and a calm, warm read for a heritage story. After pronunciation fixes (comma after "The nun", "stupa" and "wewa" phonemes, per-line pace evening) her final score was 99.8% common words, median 146 wpm.

## Audio review
- Every line transcribed and compared word by word with the script; names checked against the hand-written IPA in build/lines.py (e.g. Anuradhapura ˌanʊɹˈɑːdəpʊɹə, Sri Lanka ʃɹiː lˈaŋkə, Dutugemunu dˌʊtʊɡˈɛmʊnʊ, wewa wˈæwə).
- Pace: 31 lines, 128–156 wpm except L03 "The city was Anuradhapura." (103 wpm, a deliberate slow title line).
- Sync: each line starts with its scene; captions are cut from the same timeline (42 cues, no overlaps, max 2 lines of 50 characters).
- Music: original, synthesised; light D-major setup, fuller water/trade section, near-silence before the turning point, dark B-minor section with low drums for the fall, theme back for the ending. High-passed at 75 Hz. Foley: water bed, rain, waves, birds, soft brush rustles; no whoosh on dissolves.
- Voice 12.5 dB above music and effects (RMS while speaking), plus 4 dB smoothed ducking.
- Speech recognition on the final MP4's audio: 99.2% of common words.

## Audio release check (final MP4)
- Integrated loudness: −14.0 LUFS (target −14 ± 0.5) ✓
- True peak after AAC: −1.4 dBFS (limit −1.0) ✓
- Clipping: 0 samples. Clicks: none (largest sample steps are sibilants inside speech).
- Music never louder than voice: speech RMS median −16.8 dB; music-only stretches 95th percentile −21.2 dB, loudest −19.1 dB ✓
- Low end: 20–120 Hz sits 22.9 dB under the 120–4,000 Hz band, so no boomy bass ✓

## Picture checks
- 1920×1080, 30 fps, H.264 High, yuv420p; AAC 192 kbps 48 kHz. Duration 247.7 s.
- Contact sheet every 5 s, plus a frame at the midpoint and end of all 17 dissolves.
- Motion-design critique: (1) incoming shots were near-bare paper during dissolves, fixed with a 1.3 s pre-roll; (2) handwritten labels "un-wrote" right to left on exit, fixed to fade out instead.
- Black-frame scan (blackdetect): 0 black frames.
- Full-bleed art on every frame; sets built about 10% larger than the frame so camera moves never show an edge; readable text kept in the focus area.
- Boats sail bow-first along their routes.

## File size
- Final MP4: 94.0 MB (single encode, CRF 20, under the 100 MB GitHub limit; no re-encode needed). Master picture before the final encode: 314.5 MB.

## Worth a listen
- 0:42 "Devanampiya Tissa ... Mihintale": names are hand-phonemed; recogniser heard "Mahindalei" for Mihintale.
- 1:00 "Sanghamitta": recogniser heard "Sangamita" (close).
- 1:33 "Jetavanaramaya": a long name; the recogniser splits it oddly.
- 1:48 "were higher": clear in the isolated voice, misheard by the recogniser once mixed with the music.
- 2:42 "Mantai", 2:50 "Faxian" (fah-shee-EN), "Abhayagiri".
