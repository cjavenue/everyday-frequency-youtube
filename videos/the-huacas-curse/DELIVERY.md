# DELIVERY — The Huaca's Curse

**File:** the-huacas-curse.mp4 · 1920×1080 · 30 fps · H.264 + AAC 192 kb/s, 48 kHz stereo · 3:58.7 · 88.8 MB (under 100 MB, no re-encode needed)

## Assumptions and decisions
- **Style:** Urban Sketch · Pen & Wash (chosen on the style card), modelled on the user's storyboard: ink line with muted watercolour; the night is indigo, and the **golden figure is the only warm colour** until dawn arrives.
- **Channel rules override the style where they conflict:** smooth 0.8 s eased dissolves between scenes (the style's page-turns are not used), full-bleed paper, captions in the band below the focus area.
- **Title:** on-screen "The Huaca's Curse — an Andean legend"; YouTube: "Never Take Gold From an Inca Shrine: The Huaca's Curse".
- **Story:** What (huacas, ceque lines, three worlds) → legend of Kusi (a retold folk-tale type, labelled as such) → 2 s near-silence → Why (colonial campaigns against "idolatry", Taki Onqoy) → How (the old courtesies). The reference storyboard's "Tupac" became **Kusi** ("joy" in Quechua) to avoid echoing the name of a real Inca ruler.
- **Script review (marketing:brand-review skill):** five fixes applied: "what they called idolatry" (the colonisers' term marked as theirs), "the curse stories became guardians" (framed as interpretation), a humanised three-floors image, "a Jesuit chronicler" for Cobo, and the how-to written as courtesies people keep rather than orders.
- **Nothing violent shown:** the history scene shows broken shrines and smoke only.

## Voice
Kokoro British voices, same script and same speech-recognition check for each. PocketSphinx was used for the check because Whisper models could not be downloaded in this environment (Hugging Face is blocked). PocketSphinx is a weaker recogniser, so the absolute scores are low; they are still useful for comparing the voices.

| Voice | Word accuracy (names excluded) |
|---|---|
| **bm_george (chosen)** | 78.4 % → **80.1 %** after re-pacing |
| bm_fable | 77.5 % |
| bf_emma | 67.3 % |
| bf_isabella | 60.9 % |

George: the clearest score, and a deep, calm storyteller's voice that suits folk horror.

## Audio review
- Names voiced from hand-set IPA (no respellings): huaca /wˈɑːkə/, wak'a /wˈɑːkɑ/, Quechua /kˈɛtʃwə/, Cusco /kˈʊskəʊ/, Hanan / Kay / Uku Pacha, Supay /sˈuːpaɪ/, Kusi /kˈuːsi/, ñawpa machu /ɲˈaʊpə mˈatʃuː/, apacheta /ˌapətʃˈɛtə/, Taki Onqoy /tˈaki ˈɒŋkɔɪ/, k'intu /kˈɪntuː/, Pachamama /pˌatʃəmˈɑːmə/, Apus /ˈɑːpuːz/, Andean /andˈiːən/. "a" kept as /ɐ/ (never "ay"); BATH vowels set to /ɑː/ (pass, ask, past, after, answer).
- Pace: every line 140–156 wpm (17 lines re-generated once, 7 twice). Longest pause before the turning point: 2.6 s of bed at −30 dB under the last ring of the harp.
- Sync: each line is placed on the scene timeline; captions split from the same timings (59 cues, no overlaps, none shorter than 1.8 s, none crossing a dissolve).
- Voice over music + effects (RMS while speaking): 12.5 dB on 28 lines, 13.2 dB and 16.0 dB on two quiet lines. Music high-passed at 75 Hz; low band (20–120 Hz) sits 9.9 dB under the mids, so nothing is boomy.

## Release check (final MP4, after AAC)
- Integrated loudness: **−14.0 LUFS**
- True peak: **−1.5 dBFS** (limit −1.0)
- Clipping: none · black-frame scan: 0 blank frames · contact sheet every 5 s checked by eye.

## Worth a listen
PocketSphinx cannot confirm Quechua names, so please listen to these:
- 0:13 "huaca, or wak'a"
- 0:43 "Hanan Pacha … Kay Pacha" · 0:49 "Uku Pacha" · 0:56 "Supay"
- 1:08 "Kusi" · 1:28 "ñawpa machu"
- 1:47 "apacheta"
- 3:18 "Taki Onqoy"
- 3:37 "k'intu … Pachamama … the Apus"
