# DELIVERY: Theogony: Clash of the Titans

## Decisions taken (no questions asked beyond the style card)
- **Style:** lemo-opuscar / Impasto (palette-knife oil paint), chosen by CJ. Palette: indigo #1E243B and void #0D0F17 for shadow, marble #F7F1E3 and parchment #E6D8BE for stone, Aegean teal #2A7B9B for sea and sky, **hero gold #E5A93C** (Zeus's lightning and the final light), **accent terracotta #B85D3B** (Cronus and the Titans). CJ's storyboard set the colour and mood.
- **No screen text at all.** CJ asked for this, so it replaces the project's title card and text end card. The narrator says the title in the second line. The film ends on a held painting of Olympus with the theme resolving. There is no black frame.
- **Transitions:** every scene change is a 0.8 s eased dissolve, as the project requires, even though Impasto normally uses paint-over sweeps.
- **Length:** 4 min 13 s (3–5 min default; no length was given).
- **Facts:** Hesiod's order of events. Later additions (Amalthea, Metis's drink, the Giants, Heracles, the division by lot) are flagged as "later tellers", "in one telling" or "later poets". The wine-and-mustard emetic was dropped because no ancient source was found. Cronus is "the youngest Titan" (Hesiod), not "the strongest". See FACTS.md.
- **Script:** run through the humanizer pass before voicing (it removed staged contrasts, stacked fragments and a triad closer). Numbers are spelled out in the voice and written as digits in the captions.

## Voice
Kokoro British voices, same script for each, scored with the same speech-recognition check. PocketSphinx was used because Whisper models can't be downloaded here (Hugging Face is blocked). Scores are word accuracy with names excluded. PocketSphinx is a weak recogniser, so the absolute numbers are low, but they are still useful for comparing the voices.

| Voice | Word accuracy |
|---|---|
| **bm_george (chosen)** | 60.7 %, then 59.0 % after re-pacing and the BATH-vowel fixes |
| bm_fable | 59.4 % |
| bf_emma | 48.8 % |
| bf_isabella | 45.1 % |

George had the clearest score. His deep, unhurried voice suits a storyteller.

## Audio review
- Names are voiced from hand-set IPA, never respellings: Theogony /θiˈɒɡəni/, Hesiod /hˈiːsiəd/, Uranus /jˈʊəɹənəs/, Cronus /kɹˈəʊnəs/, Rhea /ɹˈiːə/, Hestia /hˈɛstiə/, Demeter /dɪmˈiːtə/, Hera /hˈɪəɹə/, Hades /hˈeɪdiːz/, Poseidon /pəsˈaɪdən/, Zeus /zjˈuːs/, Lyctus /lˈɪktəs/, Amalthea /ˌaməlθˈiːə/, Metis /mˈiːtɪs/, Tartarus /tˈɑːtəɹəs/, Heracles /hˈɛɹəkliːz/, Cyclopes /saɪklˈəʊpiːz/, Othrys /ˈɒθɹɪs/, Delphi /dˈɛlfaɪ/.
- Every line's phonemes were reviewed. BATH vowels are set to /ɑː/ (asked, last, cast). "a" stays /ɐ/. Linking r appears only where the spelling has an r (her on, war in, before it), with no intrusive r.
- **Pace:** every line is 141–154 wpm. Speeds were tuned per line over two passes, and 11 lines were re-generated.
- **Turning point:** 3.4 s of near-silence between "…the whole earth shook" and "And the Titans fell" (RMS −41.5 dBFS: the earthquake rumble dies away into a faint low wind), across the dissolve into Tartarus.
- **Sync:** lines sit on the scene timeline. The captions come from the same timings: 50 cues, no overlaps, none crossing a dissolve, 2 lines at most. Two short cues ("Sky was a cruel father." and "Zeus grew up strong,") last 1.65–1.78 s, which is fine for 4–5 words.
- **Voice over music and effects** (RMS while speaking): 12.5 dB on every line, set by a smoothed per-line bed trim with ducking under speech.
- **Low end:** music high-passed at 75 Hz, plus a low shelf on the music-and-effects bed. The bed's 20–120 Hz band sits 8.9 dB under its mids. In the full mix the band is −2.3 dB, which is the narrator's natural low fundamental, not boom.

## Release check (final MP4, after AAC)
- Integrated loudness: **−14.0 LUFS**
- True peak: **−1.2 dBFS** (limit −1.0), with no clipping (sample peak −1.16 dB)
- Black-frame scan: **0** blank frames. Contact sheet every 5 s checked by eye, plus full-size frames at 0:47, 1:55, 3:17 and 4:00 (full bleed, focus area, travel direction, no burned-in captions).
- Format: 1920×1080, 30 fps, H.264 + AAC 192 kb/s, 48 kHz stereo, 7,590 frames, 4:13.

## Quality fixes from the motion critique
- Zeus's lightning bolt was visible in his lowered hand before the Cyclopes gave it to him. The bolt is now a separate layer that appears with a glow at "gave him thunder".
- The Giants faded to see-through when they fell (opacity-only exit). They now topple and sink fully opaque.
- Bolts in the close Titan-war shot crossed in front of the Hundred-Hander. They now strike behind the figures, towards the Titans' side.

## File size
- Before: 298.6 MB (CRF 18). After: **93.6 MB** (two-pass H.264, 2.76 Mb/s video, audio unchanged). Loudness and peak were re-checked on the reduced file (figures above).

## Worth a listen
The speech check can't confirm names, so please give these a quick listen:
- 0:08 Theogony /θiˈɒɡəni/
- 0:11 Hesiod /hˈiːsiəd/
- 0:22 Uranus /jˈʊəɹənəs/
- 1:07 Hestia, Demeter, Hera
- 1:21 Lyctus /lˈɪktəs/
- 1:35 Amalthea /ˌaməlθˈiːə/
- 1:57 Metis /mˈiːtɪs/
- 2:30 Othrys /ˈɒθɹɪs/
- 2:41 Cyclopes /saɪklˈəʊpiːz/
- 3:38 Heracles /hˈɛɹəkliːz/
