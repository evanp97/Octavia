# Octavia Gilt — face anchor fix (Nano Banana Pro edit)

The picked Soul Cinema face (`refs/01-face-raw-soul-cinema.png`, Higgsfield job `52f03d9a-d30c-4379-9e74-940c86a814ac`, seed 198278) has the right face, age, lip, brows and expression, but came back without three locked details:

- no gold streak in the hair (signature anchor)
- no clear mole high on her right cheekbone (second anchor); the only visible dark mark is on her LEFT cheek
- liner is black, with only a fleck of gold on one lid; the makeup line asks for fine winged metallic gold liner

Rather than rerolling and losing the face, add those three surgically. Model: **Nano Banana Pro**, 3:4, 2k, the raw image attached as the only reference.

```
Edit the attached photograph. Keep the woman's face, bone structure, skin texture, wrinkles, age, expression, eyes, brows, lips, lip colour, earring, black tee, background, framing, lighting and colours EXACTLY as they are. Same person, same photo; change only the three details below and nothing else.

1. HAIR: add a single metallic gold streak at her left temple (her left = the right side of the image): one clean ribbon of metallic gold hair, about two fingers wide, starting at the hairline at her left temple and running down through the length of the glossy jet-black blunt chin-length bob to the ends. Real hair strands with natural sheen, not paint, not a highlight across the whole head. The rest of the bob stays jet-black.

2. MOLE: add a small dark mole high on her right cheekbone (her right = the left side of the image), just below the outer corner of the eye, on the cheekbone. Small, round, natural, matte, sitting in the real skin texture. Remove nothing else from the skin.

3. EYELINER: fine winged metallic gold liner on both upper lids: a thin line of metallic gold along the upper lash line on both eyes, ending in a short sharp wing at the outer corners, symmetrical on both eyes. Replace the black liner and the stray gold fleck with this; mascara and lower lashes stay natural.

Photorealistic result, completely matte unretouched natural skin with visible pores, no smoothing, no beautifying, no de-ageing, preserve the original lighting, grain and colours.

## Result (run 1)

Jobs `f15c0cfc-aafb-4468-9b8c-aec1ff79b737` (A) and `fd9100ff-890e-42ad-a164-7161b811de44` (B), 4 credits in total (2 per image). Both kept the face and added the gold winged liner, but put the streak and the mole on the **wrong sides** (streak at her right temple, mole on her left cheek), despite the "her left = right side of image" wording. Fix: **mirror the image horizontally**, which puts both anchors on the correct side at no cost. The mirrored versions are `refs/01b-face-anchor-candidate-a.png` and `-b.png`.

Known flaw in both: blotchy, patchy discolouration on the neck (already faint in the raw). Doesn't affect the face; the default turtleneck covers it.

## Locked

**B** was chosen and locked as `refs/face-anchor-LOCKED.png` (B mirrored). Note: B shows the mole as one main dark mole plus a smaller mark just beside it; the anchor wording stays "a small dark mole high on her right cheekbone".
