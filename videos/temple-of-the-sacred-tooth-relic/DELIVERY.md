# DELIVERY — temple-of-the-sacred-tooth-relic

**Film:** The Temple of the Sacred Tooth Relic, Kandy — folklore, importance and heritage
**Style:** huashu-art-motion / dunhuang (picked by CJ from four options)
**Length:** 4:03 (243.0 s) · 1920×1080 · 30 fps · H.264 + AAC 192 kHz-48k · British English

## Decisions and assumptions
- Palette roles: background earth red #92342d / cream wall #e6d9bf (night scenes deep brown #2a1712); panels malachite #3e919c and teal #1f5f6a; text cream #f3e6c8 on dark plates #241512; accent gold #d8b05a (relic, crowns, highlights). Type: Marcellus for titles, EB Garamond for labels.
- Topic read as "Temple of the Sacred Tooth Relic" (the brief said "scared"). Angle: legend → why it mattered (relic = right to rule) → danger and survival (turning point) → how it is honoured today.
- Style is Dunhuang mural grammar (flat mineral pigments, red-brown iron-wire line, sawtooth mountains, aged mud wall with cracks), reinterpreted for Sri Lankan subjects: the Kandy temple, Kandyan roofs and Octagon, a dagoba, the Perahera tusker. No real people; all figures are simple, mixed skin tones, side or small views.
- The skill's "three directions" gate was not run as a question (project rule: no waiting after the style card). The one direction was tested on stills first and refined twice.
- Every scene change is an eased 0.8 s dissolve with both scenes drawn under it. No other transitions. Sets are painted ~10% larger than the frame and the camera is clamped inside them.
- Exact arrival year of the relic (sources give 312 or 371 CE) not stated; "the fourth century" used. The 1998 attackers are not named (see FACTS.md).
- Maps of India and Sri Lanka are hand-drawn and labelled "Schematic · not to scale".
- Cover: frame at 0:02 (title over the temple by the lake), no captions burned in.

## Voice
Four British voices generated with the same script and IPA, then checked with Whisper (base.en). Score = word errors on ordinary words (names and numbers excluded, as recognisers can't spell Sinhala names) and pace.

| Voice | Common-word error | Mean pace (wpm) | Lines outside 140–155 wpm |
|---|---|---|---|
| **bm_george (chosen)** | **0.6%** | 153 → re-paced to **147** | 15 → **1** |
| bm_fable | 1.4% | 168 | 22 |
| bf_emma | 0.6% | 185 | 26 |
| bf_isabella | 1.0% | 181 | 25 |

George tied for clearest, has the calmest, lowest register for a reverent heritage film, and was already closest to the target pace. Each line was then re-generated at its own speed; final range 139–153 wpm (line 9 at 139 wpm, a calm closing clause; kept).

## Audio review
- Speech recognition on all 27 lines, word by word against the script: only remaining mismatch is line 14, where "the First" is transcribed "I" (same words).
- Every name given exact IPA (no respellings): Sri Lanka ʃɹiː lˈaŋkə, Dalada Maligawa dˈʌlədɑː mˈɑːlɪɡɑːwə, Kandy kˈandi, Kalinga kəlˈɪŋɡə, Guhasiva ɡˈuːhəsɪvə, Hemamali hˈeɪmɑːmɑːli, Dantha dˈʌntə, Anuradhapura ʌnʊɹˈɑːdəpʊɹə, Abhayagiri ˌʌbəjəɡˈɪɹi, Faxian fˈɑːʃjɛn, Polonnaruwa pˌɒlənˈʌɹʊwə, Dambadeniya dˌʌmbədˈɛnɪjə, Yapahuwa jˈɑːpəhʊwə, Kurunegala kˌʊɹʊnˈeɪɡələ, Gampola ɡˈʌmpələ, Vimaladharmasuriya wˌɪmələdˌɑːməsˈuːɹɪjə, hewisi hˈeɪwɪsi, Esala Perahera ˈeɪsələ pˈɛɹəhɛɹə, UNESCO juːnˈɛskəʊ. Checked "a" is read ɐ (not "ay"), no intrusive r.
- Sync: lines, scenes and captions are placed from one timeline; each line starts inside its scene; ~2 s of near-silence (bed dipped ~20 dB) before the turning point at 2:01.
- Music: original, code-made; light pentatonic over a tanpura-style drone → darker lower drone with slow drum (Danger to 1998) → hewisi drum pattern (daily rituals) → faster Perahera drums and bells → theme back for the ending. High-passed at 75 Hz. No whooshes on dissolves.
- Voice over music and effects (RMS while speaking): 13.2 dB overall, every line between 12.4 and 15.8 dB (Perahera drum lines ducked to hold 12+ dB).

## Audio release check (decoded from the final MP4)
- Integrated loudness: **−14.02 LUFS**
- True peak: **−1.93 dBTP**
- Clipped samples: 0. Clicks: none outside speech (sharp jumps found only on spoken consonants).
- Music never louder than the voice; bass below 120 Hz is 7% of energy (no boom).

## Picture checks
- Contact sheet every 5 s, plus full-size frames at 0:01, 0:57 and 3:07 checked against the focus area (288–1632 × 162–864): titles, numbers and labels inside it; text plates clamped so they never rise above y 162.
- Fixes made after review: title moved clear of the temple roof and moon; map ship upright, bow-first with its wake behind; map labels de-cluttered; pilgrims moved from the lake onto a shore path; figures enlarged so they read on phones; s06 lions replaced with lamp pillars.
- Moving things face their direction of travel (ships, elephants, walkers). Black-frame scan: 0 blank frames.
- Motion critique (motion-design-critique): no linear easing (all camera moves and text use ease-in-out / ease-out with a 10 px rise); camera moves vary by scene (pull-out, push-in, pan, hold) rather than one repeated push.

## File size
- Before: 258.7 MB (CRF 17). After two-pass H.264 at 2.95 Mb/s: **95.8 MB**, 1920×1080, 30 fps, audio unchanged. Loudness, peak and contact sheet re-checked after re-encode.

## Worth a listen
- 1:41 (line starts 1:40) — "Dambadeniya, Yapahuwa, Kurunegala and Gampola" (dense run of place names; recogniser heard "Dumberdenia … Coronagula … Gumpala")
- 1:50 — "King Vimaladharmasuriya the First" (long name; heard as "Wimbledon Musuria")
- 0:39–0:49 — "King Guhasiva … Princess Hemamali … Prince Dantha"
- 3:04 — "the Esala Perahera" (heard as "Asalapara")

## Posting
Scheduled on YouTube via Upload-Post (profile "default"): **Sun 20 Dec 2026, 14:00 UTC (19:30 Sri Lanka)**, job 2f2a9b98fc564848b7deaece5ca9012d. Public, Education, en-GB, not made for kids, synthetic media flagged, cover as thumbnail, English (UK) subtitles. Uploads used this cycle: 6 of 10.
