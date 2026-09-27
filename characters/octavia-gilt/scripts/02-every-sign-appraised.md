# Every sign, appraised like an heirloom (series, idea #2)

Silent text-over format. One 8-second b-roll clip (`prompts/05-zodiac-broll-seedance-2-5.md`) carries every post: one sign per post, captions added in editing. Post all twelve over a fortnight, then rotate new lines.

- **On-screen hook (top, whole clip):** "Your sign, valued by an auctioneer"
- **Setting:** Octavia seated in the green velvet wingback behind the bare oxblood velvet table in her reading room, lamp glowing at left; she looks up from the table and slowly raises one eyebrow.
- **Caption layout:** hook in the upper third; the lot line and verdict appear at about 3 s, timed to her eyes reaching the lens; hold to the end.
- **Post caption:** add "Entertainment only. AI creator." to every post.

## The twelve lots

| Lot | Sign | Verdict (on screen) |
|---|---|---|
| 1 | Aries | First to bid. First to regret it. |
| 2 | Taurus | Solid oak. Will not be moved, even when it should be. |
| 3 | Gemini | A matching pair that doesn't match. |
| 4 | Cancer | Keeps every receipt. Emotionally, too. |
| 5 | Leo | Gilded frame. Check what's inside it. |
| 6 | Virgo | Flawless. Will tell you so. Twice. |
| 7 | Libra | Lovely piece. Can't decide which wall. |
| 8 | Scorpio | Locked cabinet. Lost the key on purpose. |
| 9 | Sagittarius | Shipped abroad. Never arrived. Postcard says hi. |
| 10 | Capricorn | Appreciates with age. Knows it. |
| 11 | Aquarius | Modern art. Nobody's sure it's finished. |
| 12 | Pisces | Watercolour. Beautiful. Slightly damp. |

On-screen format per post:

```
Your sign, valued by an auctioneer

LOT 3 · GEMINI
A matching pair that doesn't match.
```

## Caption template

`edit/zodiac-caption-template.ass` (ASS subtitles, 720×1280): hook in white serif at the top for the whole clip; the gold lot line fades in at 2.6 s and the italic verdict at 3.0 s, as her eyes reach the lens. Change the two lines per sign and burn in with ffmpeg:

    ffmpeg -i videos/05-zodiac-broll-720p.mp4 -vf "ass=edit/zodiac-caption-template.ass" -c:a copy out.mp4

Sample: `videos/05-zodiac-gemini-captioned-720p.mp4`.
