# DELIVERY — Pyramids and Their Folklores

## Decisions and assumptions
- Toolkit: Lemo-Opuscar film pipeline (your pick); style: Paper-cut Lightbox (your pick).
- Angle: What → Why → turning point → How. Legends from Egypt (Herodotus, Joseph's granaries, Surid) and Mesoamerica (Cholula, Uxmal, Teotihuacan), then the evidence (builders' tombs, Diary of Merer, Ahramat Nile branch, wet sand, ScanPyramids Big Void).
- Length 3:53 (233.1 s), inside the 3–5 min default.
- Palette: one colour ladder per place (night blue for Giza, dusk ochre, sage-gold for Joseph, violet for Surid, green for Cholula, indigo for Uxmal, ember for Teotihuacan); warm backlight; one accent per scene (fire orange, void blue).
- Type: Cormorant Garamond (OFL) for paper strips and captions.
- Rendered in Canvas 2D (no GPU in the build machine); depth, rim light, cast shadows and backlight are simulated per paper sheet.
- Whisper models could not be downloaded (Hugging Face is blocked from the build machine), so the speech-recognition check used NVIDIA Parakeet TDT 0.6B v2 via sherpa-onnx.
- Herodotus is shown only as a caption strip, not as a figure (no real people drawn).

## Voice
Candidates (Kokoro, British): word accuracy by speech recognition, with names counted as misses even when heard as the intended sounds:
| Voice | Accuracy | Notes |
|---|---|---|
| bm_george | 98.9% | only misses are foreign names heard phonetically (Shelwa, Ushmal, Nanawatsin, al-Jaf, Mera) |
| bm_fable | 98.7% | ran "At Uxmal" together ("Atu Shmal") |
| bf_emma | 98.7% | same name-only misses |
| bf_isabella | 98.7% | broke L16 into two sentences |
**Chosen: bm_george**, re-generated at an even speed (0.81–0.95) for a calm, storyteller pace. Final check 98.7% — every ordinary English word matched; remaining differences are the names, heard as their intended IPA.
Names set with IPA: Teotihuacan tˌeɪəʊtˌiːwəkˈɑːn, Nanahuatzin nˌɑːnəwˈɑːtsɪn, Xelhua ʃˈɛlwə, Cholula tʃəlˈuːlə, Uxmal uːʃmˈɑːl, Surid suːɹˈiːd, Merer mˈɛɹə, Tura tˈʊəɹə, Wadi al-Jarf wˈɑːdi ˌal dʒˈɑːf, papyri pəpˈaɪɹaɪ, Khufu kˈuːfuː, Giza ɡˈiːzə, Herodotus hɪɹˈɒdətəs, muons mjˈuːɒnz, BC/AD as letters.

## Audio review
- Pace by line: 117–157 wpm (word-count based). Lowest: L21 and L26 — long words and dates ("twenty thirteen", "archaeologists", "papyri"), not dragged; the rest sit 136–157.
- Sync: each line is placed from its measured length; captions are timed from recognised word timestamps; every caption ≥ 1.8 s, one line, no overlaps (51 cues).
- ~2.6 s near-silence (room tone only) before "Then the ground itself began to answer."
- Voice 12.78 dB above music + effects (RMS while speaking); music high-passed at 75 Hz; 20–120 Hz band -8.16 dB vs full band (no boom).

## Release check (final MP4)
- Integrated loudness: −14.0 LUFS · True peak: −1.6 dBFS (after AAC) · no clipping.
- Black-frame scan: 0 blank frames. Contact sheet every 5 s and full-size frames checked for focus area, full bleed, direction of travel (boat bow-first, haulers and rider facing their way), caption band.
- File size: 299.5 MB before → **93.5 MB after** two-pass H.264 at 3 Mb/s (1920×1080, 30 fps, audio unchanged). Loudness and peak re-checked after.

## Worth a listen
- 2:12 "Nanahuatzin" — recogniser heard "Nanawatsan"; intended nˌɑːnəwˈɑːtsɪn.
- 2:54 "Merer" — said non-rhotic (MEH-ruh), as British English does.
- 2:44 "Wadi al-Jarf" — the r is silent in British delivery.
- 1:44 "Xelhua" — said SHEL-wuh.

## Known compromises
- At 1:42–1:46 the giant Xelhua's raised arms leave the top of the frame (he is "reaching towards heaven").
