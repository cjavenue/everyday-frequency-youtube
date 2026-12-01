# DELIVERY — Himalaya: Abode of Snow

## Decisions taken (no questions asked)
- Skill: Lemo-Opuscar (your pick); style: Watercolour (your pick). Project rules override the style: every scene change is a 0.9 s eased dissolve with both scenes drawn; no brush wipes or page turns.
- Angle: What → Why → turning point → How. Seabed on the summit (hook) → the range → how India met Asia → measuring Peak XV and the older names → turning point (near-silence, Kailash: mountains as homes of gods) → Miyolangsangma and the yeti → how people honour sacred peaks by holding back → water for nearly two billion people.
- Length 4:15 (inside the 3–5 minute default).
- Palette: warm cotton paper (background), snow blue-greys and slate (panels), warm ink (text), prayer-flag vermilion as the single accent. Type: Cormorant Garamond, Caveat, IBM Plex Mono (OFL).
- Maps and cross-sections are schematic, marked "Schematic · not to scale", with no national borders.
- Title "HIMALAYA · Abode of Snow" is on screen from 0.1 s over the hook shot. End card: title and key message only.

## Voice
Four British Kokoro voices read the full script and went through the same Whisper-small check (word accuracy after normalising numbers and units; names fuzzy-matched):

| Voice | Score | Lines perfect |
|---|---|---|
| bf_isabella | 1.000 | 31/31 |
| bf_emma | 1.000 | 31/31 |
| bm_fable | 0.998 | 30/31 ("Bon" heard as "Bern") |
| bm_george | 0.996 | 29/31 ("Bon" → "Burm", "Fishtail" → "Fishdale") |

Chosen: **bf_isabella**. Tied best on accuracy, clean on every name in the first pass, and a warm, unhurried read that suits a calm explainer about sacred places.

## Audio review
- Final voice track re-checked line by line: 31/31 lines match the script. The only difference was US spelling ("colors").
- Names checked against intended IPA (heard as): Chomolungma /tʃˌəʊməlˈʊŋmə/ ("Cho Malungma"), Sagarmatha /sˌʌɡəmˈɑːtə/ ("Sagamata"), Kailash /kaɪlˈɑːʃ/ ("Kailash"), Miyolangsangma /mˌiːjəʊlˌɑːŋsˈɑːŋmə/ ("Mio Langsangma"), Kangchenjunga /kˌaŋtʃəndʒˈʊŋɡə/ ("Kangchenjunga"), Machapuchare /mˌɑːtʃəpˈʊtʃəɹeɪ/ ("Marchaputure"), Radhanath Sikdar /ɹˈɑːdənˌɑːt ʃˈɪkdɑː/ ("Radhanath Shikda"), Tethys /tˈiːθɪs/ ("Tethys"), Peak Fifteen with stress on fif-TEEN.
- Pace: every line 141–155 wpm (mean 149), set line by line. 0.55 s between lines, 1.6 s at scene changes, about 2.5 s of near-silence before the turning point; a singing bowl is the first sound after it.
- Sync: captions come from the same timeline as the voice, with split points taken from Whisper word timestamps. 52 one-line cues, none overlapping, all ≥ 1.8 s.
- Mix: voice 12.5 dB above music + effects (RMS while speaking). Music high-passed at 75 Hz. 20–120 Hz sits 22 dB under 120–4000 Hz (no boom). No whoosh on dissolves.

## Release check (final MP4)
- Integrated loudness: **−14.0 LUFS**. LRA 2.5 LU.
- True peak after AAC: **−1.4 dBFS**. Sample peak −1.47 dB, no clipping.
- Black-frame scan (blackdetect): no black or blank frames.
- 1920×1080, 30 fps, 7,664 frames, H.264 + AAC 192 kb/s.
- Checked by eye: contact sheet every 5 s, full-size frames at the dissolves and at both edit points of the re-rendered flags scene.

## File size
- Picture render: 195.0 MB (CRF 14). Final after two-pass H.264 at 2.75 Mb/s, audio unchanged: **94.1 MB**. Loudness and peak were checked again on the final file (values above).

## Worth a listen
- 1:29 — "Radhanath Sikdar" (Bengali name: intended RAA-dha-naath SHIK-dar)
- 2:07 — "Bon" (said like "bon"; Tibetan Bön is closer to "pön")
- 3:18 — "Machapuchare" (intended maa-chaa-PUCH-uh-ray)
- 2:27 — "Miyolangsangma"

## Known limits
- The watercolour look is simplified for render speed: washes are layered polygons with pooled edges and a paper grain overlay, not full brush simulation.
- Whisper-small came from an npm mirror (checksum verified), because Hugging Face was blocked from this workspace.
