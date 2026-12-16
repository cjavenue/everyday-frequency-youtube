# DELIVERY: The Anuradhapura Kingdom, Dunhuang mural version (anuradhapura-kingdom-dunhuang)

## What changed from the watercolour version (CJ's request, 16 Dec 2026)
- Picture repainted in the Mogao cave-mural style (huashu-art-motion "20_dunhuang", High Tang), direction A "mural panorama", picked by CJ from three compositions.
- Palette: plaster #E6D6B4 and earth red #A5452F grounds; malachite #3F8F6E / #6AB08E and azurite #2F5F8F / #5A86B0 panels; iron-wire line #5A2414; text #2A1A14. Hero = gold #D8B05A (spires, railings); accent = vermilion seal #B8402E. Aged wall overlay (peeling to plaster, cracks, mineral fade).
- Text: CJ asked for no text panels in the picture. Labels use the earlier style (Caveat handwritten notes and IBM Plex Mono lines) at 70% of the old size, stacked in clear space in the lower half, left or right per shot, with hairline connectors to the subject. Max three labels at once. The end card stays centred (title and key message).
- Unchanged and approved: script, narration (bf_isabella), music, sound, captions, timings, facts. The opening title shows from frame 0 (small, lower left).
- Transitions: 0.9 s eased dissolves only; incoming shots start painting 1.3 s early so no dissolve lands on a bare wall.
- The watercolour version stays scheduled for Thu 24 Dec; this one is a separate video.

## Update, 16 Dec 2026 (CJ's review)
- Removed elements that did not explain themselves: the J–D month boxes and two walking figures in the rain shot (1:50), the dotted 377 BC–1017 AD bar on the map (0:37; replaced by a small note "capital until 1017 AD"), and the box-shaped fields beside the Yoda Ela canal (2:22).
- Rice fields everywhere are now plain mural green with rows of rice shoots, with no box outlines.
- Everything else unchanged. Re-rendered and re-checked: −14.0 LUFS, −1.4 dBFS true peak, 0 black frames, 94.4 MB.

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
- Speech recognition on the final audio: 99.2% of common words (same audio master as the watercolour version).

## Audio release check (final MP4)
- Integrated loudness: −14.0 LUFS (target −14 ± 0.5) ✓
- True peak after AAC: −1.4 dBFS (limit −1.0) ✓
- Clipping: 0 samples. Clicks: none (largest sample steps are sibilants inside speech).
- Music never louder than voice: speech RMS median −16.8 dB; music-only stretches 95th percentile −21.2 dB, loudest −19.1 dB ✓
- Low end: 20–120 Hz sits 22.9 dB under the 120–4,000 Hz band, so no boomy bass ✓

## Picture checks
- 1920×1080, 30 fps, H.264 High, yuv420p; AAC 192 kbps 48 kHz. Duration 247.7 s.
- Contact sheet every 5 s and every dissolve midpoint checked; label close-ups checked for size and halo contrast.
- Black-frame scan: 0 black frames.
- Full-bleed art on every frame; sets drawn wider than the frame for camera moves; readable labels inside the focus area.
- Boats sail bow-first; fleet in the Chola shot heads south-east toward Mantai.

## File size
- Master picture 640.1 MB (plaster texture and grain). Final MP4 encoded two-pass at 2,850 kbps: 94.4 MB, under the 100 MB GitHub limit. Loudness and peak re-checked after the encode.

## Worth a listen
- 0:42 "Devanampiya Tissa ... Mihintale": names are hand-phonemed; recogniser heard "Mahindalei" for Mihintale.
- 1:00 "Sanghamitta": recogniser heard "Sangamita" (close).
- 1:33 "Jetavanaramaya": a long name; the recogniser splits it oddly.
- 1:48 "were higher": clear in the isolated voice, misheard by the recogniser once mixed with the music.
- 2:42 "Mantai", 2:50 "Faxian" (fah-shee-EN), "Abhayagiri".
