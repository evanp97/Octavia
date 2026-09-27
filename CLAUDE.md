# Delphine — AI character studio

This repo holds AI influencer characters: their fixed identity, prompts, scripts and products. Images, voices and video are generated in Higgsfield; Claude writes the prompts.

## Layout

- `characters/<name>/profile.md` — the character bible. **Read it before any work on that character.**
- `characters/<name>/prompts/` — image and video prompts, numbered in order
- `characters/<name>/locations/` — location still prompts
- `characters/<name>/scripts/` — video scripts from content-engine
- `characters/<name>/products/` — digital products
- `.claude/skills/` — charsheet-soul, content-engine, ugc-influencer-video, digital-product, plus Higgsfield's own skills

## Rules

- Copy a character's anchors, makeup and face lines from `profile.md` **word for word** into every prompt. Never paraphrase them.
- Generation prompts are always in English.
- Save every finished prompt, script or product into that character's folder, numbered, rather than leaving it only in chat.
- Every character is disclosed as AI (bio + platform AI creator setting). Keep content within the skills' safety rules: no medical, financial or guaranteed-outcome claims.
- This repo is public. Don't commit anything private (account logins, sales data, personal info).

## Characters

- **Octavia Gilt** (`characters/octavia-gilt/`) — 58, daily tarot and horoscopes, blunt ex-appraiser oracle.
