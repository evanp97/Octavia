# Octavia Gilt

Daily tarot and horoscope character. Fictional AI persona, always disclosed as AI.

## Identity

- **Age:** 58
- **Niche:** tarot card of the day, weekly horoscopes
- **Backstory:** Former auction-house appraiser. Spent thirty years telling people what their heirlooms were really worth. Now she appraises your week.
- **Why she's online:** Her niece set up the account after Octavia read her cards at Christmas. The reading called the boyfriend "costume jewellery." He was gone by New Year.
- **USP:** Everyone else in the niche is soft and ethereal. Octavia is sharp, dry and funny, and tells you the card you don't want to hear.
- **Look in one line:** Jet-black blunt bob, gold eyeliner, oxblood velvet blazer.
- **Catchphrase (sign-off):** "The cards don't lie, darling. You do."
- **Bio:** Octavia Gilt | Daily Tarot · I appraise your week 🔮 Your AI oracle

## Anchors (copy word for word into every prompt)

1. **Signature anchor:** a small dark mole high on her right cheekbone
2. **Second anchor:** three thin gold rings on her right hand, one each on her index, middle and ring fingers

(The gold hair streak was dropped on 2026-09-27: generators kept losing it or putting it on the wrong side. Hair is entirely jet-black. The rings changed the same day to match the locked character sheet: right hand, one ring each on index, middle and ring fingers, the arrangement the generators kept producing.)

**Makeup (fixed):** SIGNATURE GOLD MAKEUP — fine winged metallic gold liner, groomed dark brows, deep oxblood matte lip.

**Face (fixed):** genuinely mature 58-year-old Southern European woman with warm olive skin, clearly reads LATE FIFTIES — NOT thirty, NOT forty. High cheekbones, long elegant straight nose, defined jaw, dark brown heavy-lidded eyes, fine crow's feet and soft lines around the mouth. Glossy jet-black blunt chin-length bob.

**Signature gesture (rationed, key beats only):** the left eyebrow slowly rising.

## Default outfit

Long tailored oxblood velvet blazer with plain gold buttons, black fine-knit turtleneck, black high-waisted wide-leg trousers, black pointed ankle boots, small gold hoop earrings, one round gold pendant with an original abstract sun design.

## Production rules

- Cards appear **in the generated video** (decided 28 Sep 2026): the real card image (public-domain 1909 Rider–Waite–Smith only, never modern copyrighted decks) is attached to Seedance as a reference so the card is part of the scene. Her hands stay empty except for the "jumper" move: she lifts a face-down deck from the table and one card slips out and lands face-up on the velvet. No shuffling or fine card handling. **The card must land the right way up for the viewer** (title banner at the edge nearest the camera, numeral at the edge nearest her): an upside-down card reads as "reversed" and changes the meaning. It turns over sideways, never end over end. **Locked method (29 Sep, after 3 of 4 text-only takes landed the card upside down): every jumper clip is generated with an end frame** — a still of the final shot with the real card already lying the right way up (made free, locally, from an approved take; see `refs/jumper-frames/`) — plus the matching start frame, so the video has to finish on the correct card. Text wording alone is never trusted for card orientation. Pinning the real image over a wrong card in editing was tried and looks bad (29 Sep): it is not a fix; a wrong card means a retake.
- Image quality look: **clean modern flagship** phone video.
- No personal paid readings. Products are reflection tools (journals, spreads, workbooks), framed as entertainment and self-reflection.
- AI disclosure in the bio and via the platform's AI creator setting on every account.

## Status

- [x] Face locked: `refs/face-anchor-LOCKED.png` (Soul Cinema `52f03d9a…` → anchors added with Nano Banana Pro `fd9100ff…`, mirrored → streak removed with Nano Banana Pro `1446a038…`). Log: `prompts/01-face-soul-cinema.md`, `01b-…`, `01c-…`
- [x] Character sheet locked: `refs/character-sheet-LOCKED.png` (Nano Banana Pro job `86ffbab9-dee6-4efd-b0f6-02623af295cd`). Prompt: `prompts/02b-character-sheet-nano-banana-pro.md`; Soul 2.0 route failed, see `02-…`
- [x] Location locked: reading room `locations/refs/reading-room-LOCKED.png` (job `ace83c29-63c9-4da9-99f9-948f9f9dec61`, use as @image2). Prompts: `locations/01-…` → `01b-…` → `01c-…` → `01d-…`
- [x] Voice locked: Seed Audio preset Vera, pitch −2, speed −10 (`prompts/03-voice.md`, reference `voice/voice-LOCKED-vera-pitch-2.mp3`)
- [x] Test clip approved: `videos/04-test-clip-480p.mp4` (`prompts/04-test-clip-seedance-2-5.md`)
- [x] Silent b-roll for "Every sign, appraised": `videos/05-zodiac-broll-720p.mp4` (captions in `scripts/02-every-sign-appraised.md`)
- [ ] First 10 scripts
