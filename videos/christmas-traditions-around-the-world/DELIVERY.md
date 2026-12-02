# DELIVERY — Christmas Traditions Around the World

## Update (2 Dec 2026, on request)
- Scenes now fill the whole frame like a Christmas card (no desk, book edges or centre fold); backdrops extended with mirrored edges so nothing is cropped.
- All place labels drop into one fixed top-left spot so they never cover the main picture; opening title smaller and higher; end-scene lanterns lowered.
- One label design throughout: cream card, red frame, gold rule, holly corners; Cinzel Decorative headings, Playfair Display italic subtitles.
- Story, voice, timing, music and captions unchanged.

## Decisions and assumptions
- **Skill / style:** Lemo-Opuscar · Paper Pop-up Book (chosen on the style card). Rendered in Canvas2D with faked macro depth (pre-blurred room, cut-out shadows) because the build machine has no GPU.
- **Transitions:** every scene change is a 0.8 s eased cross-dissolve with both scenes drawn (project rule overrides the style's page turns).
- **Length:** 3:52 (231.8 s), inside the 3–5 minute default.
- **Story:** What (Lucia, parol, Las Posadas) → Why (gift-bringers: Nicholas → Sinterklaas → Santa; night visitors: Krampus, Yule Lads, Yule Cat, Befana) → turning point (1848 printed tree, Lauscha baubles) → How traditions travel (Ukraine's spider, Japan's Christmas chicken, the Gävle goat) → ending.
- **Real people:** Queen Victoria's family is named but not drawn; the 1848 newspaper card shows only a tree and is labelled "Schematic". No brand logo for the Japan scene.
- **Palette:** walnut desk and warm fairy-light bokeh (background); cream paper and off-white card borders (panels); cream captions with dark-brown halo (text); Christmas red and gold (accents), one hue family per spread.
- **Type:** Lilita One (titles, labels), Fredoka (captions), IM Fell English (taglines). All OFL.

## Voice
| Voice | Word recall (PocketSphinx, same check, all 29 lines) |
|---|---|
| bm_fable | **0.805** (chosen) |
| bm_george | 0.798 |
| bf_emma | 0.698 |
| bf_isabella | 0.675 |

Fable chosen: clearest on the check and a warm storyteller tone that suits a picture-book film. Final re-paced track: recall 0.803. (The recogniser is an offline general model, so absolute scores are low for every voice; foreign names are not in its dictionary. Whisper could not be downloaded here.)

## Audio review
- Phonemes: espeak-ng British English for ordinary words; exact IPA set by hand for Lucia /luːsˈiːə/, parol /pɐɹˈɒl/, San Fernando /sˌan fəˈnandəʊ/, Pampanga /pampˈaŋɡə/, Las Posadas /las pəsˈɑːdəs/, Myra /mˈaɪɹə/, Sinterklaas /sˌɪntəklˈɑːs/, Krampus /kɹˈampʊs/, La Befana /la bɛfˈɑːnə/, Lauscha /lˈaʊʃə/, Gävle /jˈɛːvlə/; Ukraine /juːkɹˈeɪn/. Every line's phonemes reviewed; run-together words split ("fried chicken", "eighteen forties").
- Pace: lines re-generated to 137–150 wpm. Two short lines run slower by design because of their pauses: L11 "re-enacting Mary and Joseph's search for shelter" (131 wpm) and L28 "Stars, saints, trolls and lanterns. Different stories, one idea:" (128 wpm).
- Near-silence of about 2.2 s before the turning point (2:32.9–2:35.1).
- Sync: captions timed from each line's audio (split at pauses); 57 cues, no overlaps, none crosses a dissolve.
- Voice over music and effects while speaking: **12.4 dB** (RMS). Music high-passed at 75 Hz; light major theme → darker minor for Krampus/Iceland/Befana → sparse bells at the turning point → theme back for the ending. Paper pops at each set-up; no whoosh on dissolves.

## Release check (final MP4)
- Integrated loudness **−14.3 LUFS**, LRA 6.0 LU; true peak **−1.8 dBTP** after AAC. No clipping.
- Black-frame scan: 0 black frames.
- Contact sheet every 5 s and 4 full-size frames checked: focus area, full bleed, captions in the band, the boat sails bow-first with its wake behind, walkers and Befana face the way they travel.
- 1920×1080, 30 fps, H.264 + AAC 192k.

## File size
93.2 MB (CRF 19 single pass) — under GitHub's 100 MB limit, so no re-encode was needed. (First version was 98.6 MB.)

## Worth a listen
Names the offline recogniser cannot confirm (check by ear):
- 0:33 Lucia · 0:51 parol · 0:56 San Fernando, Pampanga · 1:07 Las Posadas · 1:21 Myra · 1:27 Sinterklaas · 1:50 Krampus · 2:25 La Befana · 2:51 Lauscha · 3:24 Gävle
