# On-screen text: TikTok safe zone (default for every vertical video)

TikTok covers parts of the frame with its own interface. Text we burn in must avoid:

| Area | Covered by | Share of the frame |
|---|---|---|
| Top | "Following / For You" tabs, LIVE, search | top ~9% |
| Right edge | profile, like, comment, save, share, sound disc | right ~14%, from ~40% to ~90% down |
| Bottom | username, post caption, sound line, nav bar | bottom ~20% |

**Rule:** burned-in text goes in the lower-middle band, **about 55–72% down, between 5% from the left and 15% from the right**, over something dark (her blazer) for contrast. It also works on Instagram Reels and YouTube Shorts, whose overlays sit in roughly the same places.

For the reading-room shot (480×854 ASS canvas): Hook style alignment 2, MarginL 24, MarginR 72, MarginV 262, DejaVu Serif Bold 24 px, max ~27 characters per line with an explicit `\N` break; gold card line alignment 2, MarginV 330, DejaVu Sans Bold 14 px. Template: `09-clip1-mars-leo-captions.ass`.

Keep the posted caption to one or two lines so it doesn't cover the landed card. Check a still before rendering: extract the frame with `-ss` **after** `-i`, or timed captions won't show.

History: 29 Sep, hooks at the top clashed with TikTok's tabs (user screenshot); moved to the lower-middle band.

**Framing note for future jumper shoots (29 Sep, TikTok Studio preview):** the landed card sits in the bottom ~15% of the frame, so TikTok's username, caption and AI label cover part of it. For the next set of start/end frames, frame slightly lower and wider (camera a touch lower, deck and card further from the table edge) so the landed card sits between 65% and 78% down, above the caption area. Until then, keep the posted caption to one short line.
