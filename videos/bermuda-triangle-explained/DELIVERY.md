# DELIVERY — bermuda-triangle-explained

## Decisions and assumptions
- Style: Radar Sweep Documentary (chosen on the style card). Skill set: Lemo-Opuscar + CJ TTS (chosen on the card).
- Project rules override the style where they differ: 30 fps (style default 24), every scene change a 0.8 s eased dissolve (the style's scan wipes and hard cuts not used), captions centred in the y 880–960 band.
- Drawn in 2D canvas rather than the style's three.js engine: the render machine has no GPU. Scan reveals, echo decay, a single warm accent, scan-bar text and the native moves (scan reveal, scan rewrites time day→night, motion echo, radial ping) are kept.
- Story: What → Why → turning point → How. Hook = Flight 19 vanishing from a radar scope; title on screen from 0.1 s.
- Length 4:05.6 (inside 3–5 min).
- Map coastlines are Natural Earth; triangle, routes, storm tracks, Gulf Stream path and depth section are labelled "Schematic". The legend's ghost blips are labelled "Illustrative".
- The "same rate as other busy waters" bars carry no numbers and are marked "Schematic · not to scale" (sources say "no unusual number", not a figure).

## Voice
Kokoro v1.0, British voices, same script, same check (Whisper base.en, word-by-word, offline):

| Voice | Raw word match | Pace at the same setting |
|---|---|---|
| bm_george | 97.6 % | ~150 wpm |
| bm_fable | 97.8 % | ~180 wpm |
| bf_emma | 97.4 % | ~180 wpm |
| bf_isabella | 97.8 % | ~178 wpm |

All misses were spelling variants (recognise/recognize, metres/meters, here/hear, Lt) or the name Kusche, plus Whisper dropping the opening words of line 1 for every voice. **Chosen: bm_george** — deepest, calmest documentary tone for a mystery, and the clearest pacing; the scores are within 0.2 %.
Final narration after line split and tuning: **99.8 %** word match (454/455; the only miss is a leading "The" Whisper drops). Final mix check: 99.1 % (misses are "5th"/"a hundred" number forms).

IPA set by hand: Bermuda /bɜːmjˈuːdə/ (no intrusive r before "and"), Gaddis /ɡˈadɪs/, Kusche /kˈuːʃi/, USS /jˌuː ˌɛs ˈɛs/, Florida /flˈɒɹɪdə/, Barbados /bɑːbˈeɪdɒs/, Puerto Rico /pwˈeətəʊ ɹˈiːkəʊ/, methane /mˈiːθeɪn/.

## Audio review
- Pace: every line 141–153 wpm (per-line speed tuned).
- Sync: each line placed from the timeline that drives the picture and captions; captions split into one-line cues timed by character share; no overlaps; none crosses a dissolve.
- Voice over music + effects (RMS while speaking): 12.6 dB overall, every line 12.5–12.6 dB.
- Near-silences: before the turning point (~2.2 s before "Then a librarian…") and under the board-of-inquiry verdict.
- Music high-passed at 75 Hz; low band 20–120 Hz sits 9.9 dB under 120 Hz–4 kHz (no boom).
- Engine sounds stop when the planes fade, the Cyclops thrum stops when she vanishes; no whooshes on dissolves.

## Release check (final MP4)
- 1920×1080, 30 fps, H.264 + AAC 192 kb/s 48 kHz, 4:05.63.
- Integrated loudness −14.0 LUFS; true peak −1.6 dBTP after AAC; no clipped samples.
- Black-frame scan: strict scan (pix_th 0.02, 99.9 % of picture) finds 0 blank frames. A loose scan flags 169.9–171.5 s and 203.9–204.1 s only because this style is mostly black: those frames show the "What the records say" title and the depth-section axes (checked by eye).
- Contact sheet every 5 s and full-size frames checked for focus area, full bleed, direction of travel (planes, ships bow-first), caption placement.

## File size
- Lossless render: 160.7 MB → two-pass H.264 at 2,850 kb/s: **93.3 MB** (audio unchanged, loudness and peak re-checked after encode).

## Worth a listen
- 2:33.8 — "Larry Kusche": voiced KOO-shee; some sources say KOOSH.
- 2:11.6 — "Vincent Gaddis": GAD-iss.
- 0:01.0 — "The fifth of December": speech recognition drops "The"; not verified by ear, so worth a listen.
