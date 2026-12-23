# DELIVERY: Somawathiya (somawathiya-chaitya)

## Decisions made (no questions asked)
- Style: Limewash automata (CJ's choice via /limewash-automata). Colour palette chosen by Claude, called "Floodplain dawn": limewash-milk stupa as the hero (#FBF4E6), saffron-gold accent (#E39A2B and the kit's gold), sage villu grass (#8FAE5C), mirror-teal water, and indigo night skies. Day → golden hour → dusk → night across the film.
- Angle: What → Why → turning point → How. A white stupa in elephant country; the chronicle's story; the river moves; the site is lost; 1947 rediscovery (turning point after about 2 s of near-silence); restoration and the inner stupa; park and floods; the open identity debate.
- Length: 3:24 (203.9 s). Format 1920×1080, 30 fps, H.264 with AAC 192k stereo at 48 kHz.
- Renderer adapted to 30 fps. Dissolves of 0.8 s are rendered in-engine, with both shots drawn and blended under an eased curve. No wipes and no black frames.
- Sacred site kept static and dignified. No monks or religious figures are animated (the 1947 discovery is shown with the mound and a soft column of light, not people). Lay pilgrims in white walk clockwise around the terrace. No boats.
- On-screen text: title in the first 2 s (with a short ease-out settle), "Not to scale" on the river-course scene, "Schematic cut-away" on the cut-away, and an end card with the title and key message. Captions are only in the .srt.
- The 1987 attack and the Giragama Nilame legend are left out (see FACTS.md).

## Voice
Kokoro-82M, all four British candidates generated at the same settings and checked with Whisper small.en (sherpa-onnx). Mean word error on non-name words after normalising homophones (stupa/stupor, Kandy/candy, numerals): bm_george 0.072, bm_fable 0.079, bf_emma 0.062, bf_isabella 0.072.
Chosen: **bm_george**. Its clarity is close to the best (bf_emma). It has the calm, low documentary register that suits a heritage subject, and the female voices read 170–220 wpm at the same speed. George was then re-timed line by line to about 148 wpm.

## Audio review (final voice track, bm_george)
| Line | Seconds | wpm | WER* | Heard by Whisper |
|---|---|---|---|---|
| l01 | 6.61 | 136 | 0.154 | Deep in the Maho'eli floodplain, where wild elephants graze, stands a white stupor called Somawatia. |
| l02 | 3.54 | 152 | 0.0 | Pilgrims believe it holds a tooth of the Buddha. |
| l03 | 6.81 | 123 | 0.182 | Somawatia Chaitia lies about 40 kilometers northeast of Polonnaruwa, inside a national park. |
| l04 | 8.09 | 148 | 0.0 | Tradition says it enshrines the Buddha's right tooth relic. The left tooth, the sacred tooth relic, is kept in candy. |
| l05 | 6.89 | 148 | 0.067 | The stupor is named after Princess Somawaty and its story goes back more than 2,000 years. |
| l06 | 7.7 | 132 | 0.25 | A later chronicle, the Dattuvangsa, says a regional ruler, Giri Abhaya, married Somauti, sister of King Kavantisa. |
| l07 | 8.43 | 150 | 0.053 | She asked for a shrine and he built this stupor near their river town, Somapura, in the second century BC. |
| l08 | 8.58 | 147 | 0.0 | In the Chronicle, the relic is given by the monk Mahinda, who fetched it from the realm of a Naga king. |
| l09 | 9.71 | 148 | 0.278 | King Kannat Tathissa in the second century AD is credited with enlarging it. An inscription of his calls it the money Agaechetia. |
| l10 | 4.82 | 149 | 0.091 | Old records put the stupor on the eastern bank of the Mahoeli. |
| l11 | 7.62 | 150 | 0.0 | Today it stands about half a kilometer from the western bank. Over the centuries, the river changed its course. |
| l12 | 7.55 | 143 | 0.0 | In time, the site was left to the jungle and the stupor became a mound under the trees. |
| l13 | 6.57 | 137 | 0.182 | In 1947, the monk Sirimulwatte Piyaratna and his companions walked into this forest. |
| l14 | 7.3 | 148 | 0.0 | They later said a beam of light rose from the trees. Beneath it, they found the overgrown stupor. |
| l15 | 11.11 | 140 | 0.0 | Restoration began in 1948. When archaeologists dug in 1964, they found a smaller stupor inside, about 1.65 meters down. |
| l16 | 10.01 | 138 | 0.0 | It is thought to be the original. A cut in the outer wall still shows three stages of building, one inside the next. |
| l17 | 8.21 | 146 | 0.0 | The land around it became a wildlife sanctuary in 1966 and a national park in 1986. |
| l18 | 4.65 | 142 | 0.0 | Its flood lakes, called villus, feed an estimated 400 elephants. |
| l19 | 8.68 | 145 | 0.056 | When the Maho'eweli overflows, the road to the stupor goes underwater. Police closed it again in December 2026. |
| l20 | 9.75 | 129 | 0.235 | Its identity is debated too. Since 2020, some archeologists have suggested the chronicle Stupa may be Wilgum Veyhara near Sarawilla. |
| l21 | 9.22 | 150 | 0.1 | For the pilgrims who come here, the white dome by the river is still so moatier, as it has been since 1947. |

*WER excludes the Sri Lankan names, which were checked against their IPA instead.
- Lines l01, l03, l06, l13 and l20 measure 123–137 wpm because they carry long names (more syllables per word); the syllable rate is in line with the rest.
- Sync: each line starts at its planned timeline mark. Dissolves sit in the gaps between lines; captions follow the same marks.
- IPA used: Mahaweli mˈɑːhəwˌɛli; Somawathiya sˈəʊmɑːwətˌɪjə; Somawathi sˈəʊmɑːwəti; Chaitya tʃˈaɪtjə; Polonnaruwa pˌɒlənˈɑːɹuwə; Dhatuvamsa dˈɑːtuvˌʌŋsə; Giri Abhaya ɡˈɪɹi ˈʌbəjə; Kavantissa kˌʌvəntˈɪsə; Somapura sˈəʊməpˌʊɹə; Mahinda məhˈɪndə; Naga nˈɑːɡə; Kanittha Tissa kˈʌnɪttə tˈɪsə; Mani-agaya-cetiya mˈʌni ˈʌɡəjə tʃˈeɪtijə; Sirimalwatte sˈɪɹiməlwˌʌtte; Piyaratana pˈɪjəɹˌʌtənə; villus vˈɪlʊz; Wilgam Vehera wˈɪlɡəm vˈeɪhəɹə; Seruwila sˈeɪɹuwˌɪlə.

## Mix and loudness (final MP4)
- Voice is 12.5 dB above music + effects (RMS while speaking). Music and effects are high-passed at 75 Hz; the bed rises gently between lines and drops to near-silence for about 2 s before the 1947 line.
- Integrated loudness: -14.0 LUFS. True peak: -1.7 dBTP (after AAC). LRA 3.7 LU.
- Black-frame scan: 0 black segments.

## File size
- Before: 441.2 MB (CRF 18). After: 94.3 MB, two-pass H.264 at 3.5 Mb/s, 1920×1080, 30 fps, audio unchanged. A light hqdn3d pass softens the film grain so the bitrate goes to the picture. Loudness, peak and the contact sheet were re-checked after the re-encode.

## Quality checks
- Contact sheet every 5 s and full-size frames were checked for focus area, full bleed, direction of travel (elephants and walkers face the way they move) and dissolve frames.
- Fixed after the first proof: scaled elephant calves rendered lying down (removed); a gate lintel crossed the dome in shots 2 and 4 (camera paths moved); a shrine roof floated off its walls (rebuilt); the cut-away bands faced the wrong way (flipped); and in shot 4 the camera started beside a gate post (moved and re-rendered).
- Motion critique: title and end card had opacity-only entrances. A 16 px upward ease-out settle was added.
- Known minor: in shot 3 (0:41–1:00) the near riverbank has a faint darker edge along the bottom of the frame.

## Worth a listen
- 0:01 and 3:08: "Somawathiya". Whisper hears "Somawatia" at 0:01 and "so moatier" at the end of the sentence at 3:12.
- 1:11: "Kanittha Tissa" and 1:16 "Mani-agaya-cetiya" (heard as "Kannat Tathissa", "money Agaechetia").
- 1:49: "Sirimalwatte Piyaratana" (heard as "Sirimulwatte Piyaratna").
- 3:01: "Wilgam Vehera, near Seruwila" (heard as "Wilgum Veyhara near Sarawilla").
- 0:01 and 2:45: "Mahaweli" (heard as "Maho'eli").

## Update, 23 Dec 2026: flicker-free re-render
CJ reported flickering at 0:16, 0:41, 1:08, 1:22, 1:39, 2:20, 2:49 and 3:01. Frame-by-frame checks (three consecutive grain-free frames, second difference) found five causes, now fixed in the Limewash kit:
- Huge ground faces lost depth precision after near-plane clipping, which made false shadow and a moving diagonal edge (1:22) and stripes on banks (1:39, 2:49). Faces are now split at 30 m.
- Low-sun shadow acne on ground and bank tops (dusk and golden hour): a slope-scaled shadow bias was added.
- Plaster pores, water wavelets and glints sparkled once they were finer than a pixel (1:08 dome, 0:41 and 2:49 water): they are now band-limited to pixel size.
- Contact shading switched off near the frame edge, leaving a lighter inset rectangle: samples are now clamped.
- Thin reed rods at the banks (1:39, 3:01) were replaced by reed clumps.
- Encode: the moving grain was lowered (0.023/0.006 → 0.014/0.0035) and the hqdn3d filter dropped, so the 3.55 Mb/s two-pass encode no longer makes textures swim.

Measured flicker (share of pixels, encoded files, old → new): 0:16 0.52→0.44%, 0:50 1.14→1.07%, 1:08 6.30→3.87%, 1:39 1.10→0.05%, 2:20 1.58→1.57%, 2:49 1.15→0.97%, 3:01 0.08→0.04%.
Re-checked on the new MP4: −14.0 LUFS integrated, −1.7 dBTP true peak, LRA 3.7 LU, no black frames, no decode errors, 1920×1080 at 30 fps, 203.9 s. File size: 291.8 MB at CRF 18 → 95.7 MB two-pass. Script, voice, music, captions and timings are unchanged.

## Blocked steps
- None.
