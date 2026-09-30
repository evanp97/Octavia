# Delphine — AI character studio

This repo holds AI influencer characters: their fixed identity, prompts, scripts and products. Claude writes the prompts, scripts and products; a separate generation tool makes the images, voices and video.

## Generation tool

- **Currently on trial: Higgsfield** (Soul 2.0 / Soul Cinema for images, Seedance for video, its audio tab for voice). We may switch if something better turns up.
- Keep each `profile.md` **tool-neutral**: plain-language identity, anchors and style that work with any image/video model.
- Tool-specific prompts go in `prompts/` with the tool and model in the filename or heading (e.g. `01-face-soul-cinema.md`), so they can be rewritten for another tool without touching the character bible.
- When switching tools, the character's locked face image (once generated) is the reference to carry over, together with the anchors.

## Layout

- `characters/<name>/profile.md` — the character bible. **Read it before any work on that character.**
- `characters/<name>/prompts/` — image and video prompts, numbered in order
- `characters/<name>/locations/` — location still prompts
- `characters/<name>/scripts/` — video scripts from content-engine
- `characters/<name>/products/` — digital products
- `.claude/skills/`:
  - content-engine (ideas and scripts) and digital-product (sellable products) — tool-neutral
  - charsheet-soul (character sheets) and ugc-influencer-video (video prompts) — written for Higgsfield's models; the techniques mostly carry over to other generators
  - higgsfield-soul-id and higgsfield-generate — Higgsfield's official skills for training a character face and generating directly from Claude Code; remove if we leave Higgsfield

## Rules

- Copy a character's anchors, makeup and face lines from `profile.md` **word for word** into every prompt. Never paraphrase them.
- Generation prompts are always in English.
- Save every finished prompt, script or product into that character's folder, numbered, rather than leaving it only in chat.
- Before generating anything that spends credits, show the prompt and the cost estimate and wait for a go-ahead.
- Every character is disclosed as AI (bio + platform AI creator setting). Keep content within the skills' safety rules: no medical, financial or guaranteed-outcome claims.
- Don't commit account logins, API keys, sales data or personal info.

## Characters

- **Octavia Gilt** (`characters/octavia-gilt/`) — 58, daily tarot and horoscopes, blunt ex-appraiser oracle.
- **Wren Calloway** (`characters/wren-calloway/`) — early 30s, portfolio lead for Evan's AI video services. Plays a different role in each concept ad (fictional brands only); not an influencer account.
