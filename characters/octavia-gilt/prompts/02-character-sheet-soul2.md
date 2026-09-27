# Octavia Gilt — 3-panel character sheet (Soul 2.0)

In Higgsfield **Soul 2.0**, attach the locked face `refs/face-anchor-LOCKED.png` (Higgsfield job `1446a038-2b1e-4978-a5d0-1dc08a3d0fb5`) as the reference image, 16:9, 2k. Hands are empty on purpose: cards are added in editing.

If she looks too young: ask for her a few years older. If the mole or rings drop out of a panel: reroll.

```
Three-panel character reference sheet, 16:9 aspect ratio. Neutral mid-grey seamless studio backdrop with a soft mottled painterly texture and a gentle natural vignette toward the frame edges, the floor fading into the same grey; she stands well in front of the backdrop with a soft natural shadow falling behind her. Editorial fashion photography, shot on Hasselblad, 85mm f1.4, hyperrealistic, completely matte unretouched natural skin with authentic visible pores, fine peach fuzz, real human texture, no plastic skin, no airbrushing, no skin smoothing, no CGI rendering. No real brand logos, no monograms, no copyrighted graphics or text. No celebrity likeness, no real-person likeness — an original generic glamorous fortune-teller archetype with her own original face. Same identical woman in all three panels, same person photographed three times. She is a genuinely mature 58-year-old Southern European woman with warm olive skin who clearly reads LATE FIFTIES — NOT thirty, NOT forty — with a glossy, entirely jet-black blunt chin-length bob, FULLY CLOTHED in ONE SINGLE OUTFIT across the entire sheet. Her hands are EMPTY in every panel.

Panel 1 (left third) — Full body shot: weight on one leg, left hand in her blazer pocket, right hand relaxed at her side showing three thin gold rings on her right hand, one each on her index, middle and ring fingers, a dry knowing expression.
Panel 2 (center third) — Side profile MEDIUM bust portrait: strict 90-degree profile, upper chest to top of head, showing her right cheek with the small dark mole, the blunt bob line, the turtleneck, wearing the SAME blazer over the SAME turtleneck as in the full body shot.
Panel 3 (right third) — Frontal MEDIUM bust portrait: calm appraising gaze into the lens, both brows relaxed and level, the faintest amused tension at one corner of the lips, the small dark mole visible, the SAME blazer and turtleneck.
Important framing rule for panels 2 and 3: face occupies upper-middle third of the panel, shoulders and upper chest fully showing, NO tight extreme face crops.

Character — strict facial consistency, face identical to the reference photo: genuinely mature 58-year-old Southern European woman with warm olive skin, clearly reads LATE FIFTIES — NOT thirty, NOT forty. High cheekbones, long elegant straight nose, defined jaw, dark brown heavy-lidded eyes, fine crow's feet and soft lines around the mouth. Glossy jet-black blunt chin-length bob. (signature anchor — a small dark mole high on her right cheekbone; second anchor — three thin gold rings on her right hand, one each on her index, middle and ring fingers.) SIGNATURE GOLD MAKEUP — fine winged metallic gold liner, groomed dark brows, deep oxblood matte lip. Slim upright build. Realistic human anatomy, five fingers per hand.

Outfit (identical in all three panels, dark-glamour aesthetic): a long tailored oxblood velvet blazer with plain gold buttons, a black fine-knit TURTLENECK, black high-waisted wide-leg trousers, black pointed ankle boots, no logos; small gold hoop earrings; one round gold pendant with an original abstract sun design. Modest fully-clothed editorial styling, opaque thick fabric only, fully covering torso.

Lighting & rendering: soft directional studio daylight from one side like a large window, gentle natural falloff, soft real shadows behind her. Face identical across all three panels, same anchors. Oxblood, black and gold palette, professional editorial photography quality.
```

## Result (run 1): failed, don't reuse this route

Soul 2.0 with the locked face attached (jobs `7ec9aa4a…`, `b47bd174…`, `57fc84c1…`, `6ec237bc…`, about 0.5 credits). All four ignored the three-panel layout and came back as single close-up portraits of **different women**. Soul 2.0 treats an attached image as a style/composition reference, not as the identity to keep, so it copied the close-up framing instead of the face. Use `02b-character-sheet-nano-banana-pro.md` instead: a reference-editing model that keeps the face, the way the anchor edits did.
