# Octavia Gilt — head-to-head test: Kling vs HeyGen (vs the Seedance baseline)

Same line, same face, same room in every tool, so the only variable is the tool. Baseline to beat: `videos/04-test-clip-480p.mp4` (Seedance 2.5 via Higgsfield, approved).

## What you need (kit)

| # | File | Used for |
|---|---|---|
| 1 | `voice/04-test-line.mp3` (9.1 s, Vera, pitch −2, speed −10) | The audio to upload in both tools. Upload it; don't use their text-to-speech, or you're testing a different voice. |
| 2 | `refs/start-frame-9x16.png` (saved, Run 2 output) | The one photo both tools animate |
| 3 | `refs/character-sheet-LOCKED.png` + `locations/refs/reading-room-LOCKED.png` | Inputs to make #2 |
| 4 | The two motion prompts below | Pasted into each tool's prompt field |
| 5 | The scorecard at the bottom | Filled in after watching all three |

Why a start frame: Seedance composed her into the room from two references. Kling Avatar and HeyGen Avatar IV both animate **one photo**, so they need her already seated in the reading room, mouth closed, facing the lens.

## Step 0 — start frame (Nano Banana Pro on Higgsfield, 2 credits)

Attach `@image1` = character sheet (job `86ffbab9-dee6-4efd-b0f6-02623af295cd`), `@image2` = reading room (job `ace83c29-63c9-4da9-99f9-948f9f9dec61`). 9:16, highest resolution offered.

```
Place the woman from @image1 into the room in @image2. Same identical woman as @image1: keep her face, age and features exactly. Output a single vertical 9:16 photograph.

She sits in the green velvet wingback chair behind the oxblood velvet table in @image2, facing the camera straight on. Camera: a phone propped on the near edge of the table at her seated eye level; medium close-up from mid-chest up with a little headroom; her face large and sharp in the upper-middle third of the frame. Both forearms rest on the velvet, hands relaxed and EMPTY, no cards, no props.

Expression: mouth CLOSED, lips relaxed and together; calm, dry, appraising gaze straight into the lens; neutral brows. Eyes open.

CHARACTER (verbatim): genuinely mature 58-year-old Southern European woman with warm olive skin, clearly reads LATE FIFTIES — NOT thirty, NOT forty. High cheekbones, long elegant straight nose, defined jaw, dark brown heavy-lidded eyes, fine crow's feet and soft lines around the mouth. Glossy jet-black blunt chin-length bob. (signature anchor — a small dark mole high on her right cheekbone; second anchor — three thin gold rings on her right hand, one each on her index, middle and ring fingers.) SIGNATURE GOLD MAKEUP — fine winged metallic gold liner, groomed dark brows, deep oxblood matte lip.
OUTFIT: long tailored oxblood velvet blazer with plain gold buttons, black fine-knit turtleneck, small gold hoop earrings, one round gold pendant with an original abstract sun design.

RELIGHT: ignore @image1's studio lighting. Key light: the brass lamp with the amber pleated shade at frame-left, warm, on the left side of her face, catching the gold liner and pendant. Fill: dim cool daylight from the curtained window at frame-right. The oxblood velvet throws a warm red-brown glow under her chin. Real contact shadows where her forearms rest and behind her shoulders on the chair. She must look physically present in the room, never pasted in, never brighter than the room.

Keep the room from @image2 unchanged: bookcase at left, lamp at left, gilt oval mirror above her head, dark still-life painting behind her, curtained window at right.

IMAGE QUALITY: clean modern flagship phone photo, sharp, no film grain, no cinematic grade; real skin with pores and fine lines, no smoothing, no plastic, no AI-smooth face. Realistic hands, five fingers each. No text, no logos. No celebrity or real-person likeness.
```

Check before using: mouth closed, mole on her right cheekbone (image-left), three rings on her right hand, hair all black, face sharp. If the mole comes out on the wrong side, mirror the image (it worked for the face anchor). Save as `refs/start-frame-9x16.png`.

**Run 1:** job `429746c3-e81d-4fb7-9db8-2f52c2a9376c`, Nano Banana Pro, 2k, 1536×2752, 2 credits. Checked: mouth closed ✓, mole high on her right cheekbone (image-left) ✓, hair all black ✓, hands empty ✓, lamp left / window right ✓. **Failed framing:** a wide shot (she's small, the table fills the bottom 60%) despite the medium close-up prompt. **Rings wrong:** one on her right hand, three on her left.

Framing fixed for free by cropping to mid-chest-up 9:16 (788×1401 from the original, scaled to 1080×1920; lamp itself cropped out).

**Run 2 (ring fix on the crop):** Nano Banana Pro edit, media `8ba3b664-7cdd-4294-9df0-9da7f05ea003` (the crop) → job `a50ba704-5176-43ac-bb1e-62e81f1ea850`, 1536×2752, 2 credits. Ring edit **failed**: rings unchanged (one on the right hand, three on the left). Everything else unchanged; native 2k, so sharper than the scaled crop. Both carry a faint dot texture from the original render (invisible at phone size).

**Saved:** the Run 2 output is `refs/start-frame-9x16.png` (1536×2752, job `a50ba704-5176-43ac-bb1e-62e81f1ea850`). Accepted with the rings as they are (they don't affect identity or lip-sync, which this test measures).

## Step 1 — Kling: AI Avatar 2.0 (kling.ai)

Why this mode: Avatar 2.0 lip-syncs a photo to **your uploaded audio file**. Kling 3.0 Omni can also take audio, but it uses the clip as a voice reference and speaks new lines itself; that tests something different.

1. kling.ai → **AI Avatar** (Avatar 2.0).
2. Image: `refs/start-frame-9x16.png`.
3. Audio: **upload** `voice/04-test-line.mp3`. On a tight budget (Evan has 66 bonus credits), upload `voice/07-test-line-kling-8s.mp3` instead: the same take with the lead-in silence and 0.25 s of the "week. … Let it" pause trimmed, 8.23 s → billed as 8 s → **64 credits** in Professional.
4. Mode: **Professional** (8 credits/s → ~72–80 credits for 9–10 s). Standard (4/s, ~36–40) only if credits are tight, and note it on the scorecard.
5. Prompt (performance field):

```
A dry, unimpressed woman in her late fifties speaking to a phone camera propped on the table in front of her. Unhurried, deadpan, amused. She glances down at the table at the start, then lifts her eyes to the lens and holds it. A small shrug of one shoulder midway. On the final words she leans back a fraction and her LEFT eyebrow slowly rises, with the faintest amused tension at one corner of her lips. Hands stay still and empty on the velvet table. Natural blinking. Camera locked, no zoom, no cuts. Face and features stay identical to the photo throughout.
```

6. If it offers its own recommended "performance options", run the prompt above first; try one of theirs only as a second take.
7. Download → save as `videos/07-test-kling-avatar2.mp4`. Note mode, credits and resolution.


**Kling MCP check (2026-09-28):** connector `https://kling.ai/mcp` connected and authorised (MCP 1.3.3, account on the free NORMAL tier, 0 credits). It exposes text/image-to-image, text/image-to-video (Kling 2.5, 2.6, o1, 3.0, 3.0 Omni, 3.0 Turbo), motion control and Elements, all at 720p on this tier. **No AI Avatar / lip-sync tool and no audio input**: the video models only generate their own audio. So this Step 1 test (Avatar 2.0 with our uploaded mp3) has to be run on the kling.ai website, not through the connector.

### Kling result (run 1, 2026-09-28)

Kling AI Avatar on kling.ai, free account: **720p only** (1080p is VIP), 32 credits, start frame + `voice/07-test-line-kling-8s.mp3` + the prompt above. Output 720×1280, 30 fps, 8.27 s, "KlingAI" watermark bottom-right (free tier) → `videos/07-test-kling-avatar2-720p.mp4`. 34 bonus credits left.

- **Voice untouched:** soundtrack envelope matches the uploaded mp3 at 0.98 correlation, same loudness (Seedance was 0.30). Kling uses the file as-is.
- **Identity:** holds for the whole take; bob, oxblood lip, gold liner, blazer, sun pendant; mole on her right cheekbone visible; reads late fifties.
- **Lip-sync:** needs a watch with sound. A rough mouth-motion vs audio measure peaks at about 2 frames' delay, which is plausible but not proof.
- **Problem 1, our prompt's fault:** "speaking to a phone camera propped on the table" made Kling draw a **phone lying on the table** from about 3 s, screen glowing. Retake prompt must not mention a phone.
- **Problem 2:** eyes closed or half-closed in a lot of frames (the "glances down" beat read as closing her eyes). Reads sleepy rather than appraising.
- Hands: empty, but her left hand makes a small gesture over the right in the first second.

Retake prompt (if spending the remaining 32 credits):

```
A dry, unimpressed woman in her late fifties talking straight to camera. Unhurried, deadpan, amused. Eyes open and fixed on the lens almost the whole time, heavy-lidded but alert; natural blinks only. A small shrug of one shoulder midway. On the final words her LEFT eyebrow slowly rises, with the faintest amused tension at one corner of her lips. Both hands stay still, resting flat on the velvet table. Nothing else on the table. Camera locked, no zoom, no cuts. Face and features stay identical to the photo throughout.
```

## Decision (2026-09-28): stay on Higgsfield

Evan's call after watching the Kling take next to the Seedance baseline. Reasons: Seedance builds each scene from the character sheet + location references (no posed start frame needed per scene), it acted the beats (eyes up, shrug, eyebrow), and face, room, voice and video all live in one connected tool. Kling's one clear win: it kept the uploaded voice untouched (0.98 vs 0.30), so keep listening to each Seedance clip. HeyGen test skipped; the Kling retake prompt above was not run.

## Step 2 — HeyGen: Avatar IV / Photo to Video (heygen.com) — not run

Needs a paid plan: Avatar IV isn't on the free plan (Creator is about $29/month). A 9-second clip uses only a small share of the monthly credits.

1. HeyGen → **Photo to Video** (Avatar IV).
2. Upload `refs/start-frame-9x16.png`. Portrait / 9:16 if asked.
3. Audio: choose **upload audio** → `voice/04-test-line.mp3` (not a script + HeyGen voice).
4. Custom motion prompt:

```
Dry, deadpan, unhurried delivery to a phone camera. Glances down briefly at the start, then looks straight into the lens and holds it. Small one-shoulder shrug midway. On the last words, leans back slightly and slowly raises her left eyebrow with a faint amused half-smile. Hands still on the table. Natural blinks, no exaggerated head bobbing, no hand gestures.
```

5. Export at the highest resolution the plan gives (1080p on Creator), 9:16.
6. Save as `videos/08-test-heygen-avatar4.mp4`. Note credits and resolution.

## Scorecard

Watch all three back to back on a phone, sound on. Score 1–5 each.

| Test | What to check | Seedance 2.5 (baseline) | Kling Avatar 2.0 | HeyGen Avatar IV |
|---|---|---|---|---|
| Identity | Same woman as the character sheet the whole take; reads late fifties; mole right cheekbone | | | |
| Lip-sync | Mouth matches every word; still in the pauses; "darling" and "You do." land | | | |
| Performance | Dry and deadpan, not bobbing or over-animated; eyebrow on "You do." | | | |
| Realism | Skin, eyes, teeth; not waxy; hands normal and still | | | |
| Room | Background stable, no warping; she looks lit by the lamp | | | |
| Voice untouched | Sounds exactly like `04-test-line.mp3` (no re-voicing, no added audio) | | | |
| Cost per 10 s | | ~32.5 credits (480p) | | |
| Time to result | Upload to download | | | |

Fairness notes: the Seedance baseline is 480p, so judge sharpness only between Kling and HeyGen. Seedance generated her from references, while the other two start from a photo, so a good start frame helps them; that's the real workflow they'd use, so it counts.

Decision rule: identity and lip-sync decide it; a tool that loses either is out, however cheap. Close call → pick the cheapest per 10 s, because Card of the Day (#1) is a daily talking clip.
