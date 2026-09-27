# Octavia Gilt — voice

One seed recording becomes `@audio1` for every video. Only the recording-space note changes per format.

## Voice description (tool-neutral)

Use this wherever a generator takes a written voice description, and as the brief when choosing a preset voice.

```
[voice: woman in her late fifties, low-middle register; educated London English, crisp consonants, with a faint warm Italian undertone on vowels and the odd rolled r — NOT a thick accent, NOT posh-theatrical, NOT an old-lady voice, NOT frail; dry, smoky, unhurried timbre with a little gravel at the bottom; measured pacing with deliberate pauses before the verdict, then a quick, flat delivery of the punchline; "darling" is drawled and slightly clipped at the end, never sweet; amused and unimpressed, never mystical-breathy, never shouting; energy calm and controlled, like an appraiser naming a price]
```

Recording space: close-mic in a small, furnished room (soft, a touch of room tone, no echo, no music).

## Seed line (about 15 seconds)

Contains her signature pauses, the drawled "darling" and the sign-off. The ellipses are real pauses.

```
Ah. The Tower. ... Don't look at me like that, darling. You've spent three months redecorating a house with no foundations. ... Something falls this week. Let it. ... The cards don't lie, darling. You do.
```

## Higgsfield

Seed Audio 1.0 (`seed_audio`) speaks with a preset voice; it can't design a voice from the description above, so the description is the brief for picking a preset. About 0.3 credits per line. Once a take is picked, it can also be registered as a custom voice (`create_voice`) so every later line uses exactly that voice.

## Takes (run 1)

Preset **Vera** (`0c51919f-0756-5f8d-8169-026a339d8fd7`), speech_rate −10, mp3 44.1 kHz, 0.3 credits each.

- A: pitch −2, job `d6193bf9-5ce1-4e28-8101-a66bc7c79157` → `voice/03-vera-take-a-pitch-2.mp3` (~26 s)
- B: pitch −4, job `e0a998af-478c-4cf2-8d14-561cf3fd9dbc` → `voice/03-vera-take-b-pitch-4.mp3` (~22 s)

Both run longer than the ~15 s estimate: the "..." pauses come out long. For video lines (30 s cap), use fewer ellipses or speech_rate 0.

## Locked

**Take A.** Recipe for every future line: Seed Audio 1.0, preset **Vera** (`0c51919f-0756-5f8d-8169-026a339d8fd7`), **pitch_rate −2, speech_rate −10**, mp3, 44.1 kHz. Reference take: `voice/voice-LOCKED-vera-pitch-2.mp3` (job `d6193bf9-5ce1-4e28-8101-a66bc7c79157`).
