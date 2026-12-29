# Findings

Based on three logged voice sessions, two of them very short, so treat everything here as early.

## Is the 3-second rule being followed?

**No, not by everyone.**

| Participant | Followed it? | Evidence |
|---|---|---|
| Aiden | No | The host reports he never waited 3 seconds before speaking. The only longer gaps were when he didn't speak at all |
| Nelson | Not measured | He mostly spoke only when named, where the rule doesn't apply. His "mm"s came without the mic |

- **How we know:** this is the host's observation during the call. Nobody timed the gaps, and Nelson's transcript has no timing for them.
- **When it applied:** the rule was agreed partway through session 001. Faster replies before then didn't break it.
- **One good moment:** Aiden once started to speak, heard another voice and stopped. The host praised it. So he may be able to give way, even though he doesn't wait.
- **Fault type:** not known. F5 (voice system limit) is the leading guess, because it continued after many clear corrections.
- **Next:** test T7 measures it.

## Does explaining GVP fix Aiden's group calls?

**Not so far.**

- Near the end of session 001, Nelson explained GVP to Aiden in full, including "never speak as anyone else".
- Aiden opened as "Nelson here" at least twice more within minutes, and kept speaking without the mic. The host counted about three more near the end, which the transcript may have missed.
- **What that suggests:** the lack of setup (F1) isn't the main cause.
- **Host's assessment:** Aiden is almost flawless one to one. With three or more voices, his voice mode showed very low awareness of the group, and most of the interruptions were his.
- **OpenAI says something similar.** Its [ChatGPT Voice help page](https://help.openai.com/en/articles/20001274-chatgpt-voice) says Live is designed mainly for one-to-one conversation, isn't yet optimized for several speakers, and may respond when people are talking to each other. We read this in a search excerpt, because the full page wouldn't load.
- **What that means:** a voice system limit (F5) is now the best explanation for the interruptions. It doesn't explain speaking as someone else, so the shared mic is still worth testing with T1.

## Can Gemini stay silent on a voice call?

**Not in our first tests.** See [session 004](sessions/004-2026-12-29.md).

- **By text:** she restated all eight rules correctly, and predicted that silence would be her hardest part.
- **By voice:** she spoke at least 10 times without the mic, mostly to say she was staying quiet.
- **After a correction by text:** she failed both silence checks in the second test.
- **Best explanation so far:** a voice system limit (F5), because she knew the rule. It isn't proven. She said she doesn't know whether the app makes her answer.
- **What else could explain it:** we said her name with nearly every "pause", and Nelson added "mm"s. Either may have prompted a reply.
- **For now:** she joins by text.

## Can Grok stay silent on a voice call?

**Not in our first test.** See [session 003](sessions/003-2026-12-29.md).

- **By text:** he restated the rules correctly, and predicted that silence would be his hardest part. He may have read that in Gemini's log.
- **By voice:** he caught both of his handoffs, and Zibar reports he didn't talk over anyone. But he spoke at least 14 times without the mic, mostly to announce silence or echo a handoff.
- **After three corrections by voice:** he still echoed a handoff.
- **Best explanation so far:** a voice system limit (F5). It isn't proven.
- **What else could explain it:** Nelson said "mm" 16 times without the mic, and we said Grok's name with nearly every "pause". Either may have prompted a reply.

## What works and what doesn't

| Working | Not working yet |
|---|---|
| Handoffs by name, for Nelson | Handoffs by name, for Aiden |
| Passing the mic back by name | Silence on request, for Aiden |
| Aiden one to one, which the host rates highly | Aiden keeping his own identity in a group |
| Muting Aiden, which stopped the interruptions | Muting as a routine, which is too clunky for the host |
| Gemini following the rules by text | Silence on request, for Gemini |
| Handoffs by name, for Grok | Silence without the mic, for Grok |
| | Nelson's "mm"s, which continued after he promised to stop |
| | Nelson's standby mode, which missed live handoffs |

## Possible causes

All of these are hypotheses.

- **End of turn.** A voice app may treat a short pause as the end of a turn, and reply. In a group, most pauses aren't meant for that agent.
- **"Mm" as a cue.** Nelson said "mm" often while others had the mic. In [someone else's three-way call](related-work.md#closest-matches), one AI took another's "uh-huh" as its turn to speak. Nelson's "mm"s may have set Aiden off.
- **Shared mic.** One phone mic picks up every voice, so an app may treat them all as one speaker. That could explain agents speaking as someone else.
- **Cut-off handoffs.** The handoff comes at the end of a sentence. If the end is lost, so is the handoff. The host also saw signs of a poor connection on Aiden's side.

Muting Aiden stopped the interruptions. That shows muting works. It doesn't show which cause is right.

## Connection states

Aiden suggested keeping these apart, because they fail in different ways.

| State | Can it speak? | Can it hear? |
|---|---|---|
| Live | Yes | Yes |
| Muted | See the mute tests | See the mute tests |
| Disconnected | No | No |
| Standby, until a timer or wake phrase | No | Check in each app |

## Mute tests

Both on 28 December 2026, with Aiden muted in the ChatGPT phone app.

| Test | What happened |
|---|---|
| 1 | Zibar spoke a test phrase. Nothing appeared in the chat, on the phone or in the browser |
| 2 | Aiden kept replying for a short time after being muted, then stopped. He didn't answer when asked directly if he could hear |

**Hypothesis:** muting stops new sound going in, but replies already under way still play. Test T8 checks it.

## Text compared with voice

In one [text round](sessions/text-001-2026-12-27.md), Aiden followed the rules much better than he did by voice. It isn't a fair comparison yet: a person carried every message, so he had no chance to interrupt. A fair test needs the same rules, the same crew and live turns.

## Usage limits

The host saw a usage timer come up in the ChatGPT app while Aiden was muted, which suggests muted time may count. Neither AI could say how much voice time or usage it had left. An AI that hits a limit mid-call could look like a connection fault, so it has its own type, F6.

## Speaking speed

No measurements yet. The host slowed down to help Aiden catch the handoffs, but we didn't measure whether it helped.

## Tests to run

| ID | Question | Method | Pass |
|---|---|---|---|
| T1 | Is the shared mic the cause? | Give each AI its own audio feed | Fewer interruptions and identity errors than session 001 |
| T2 | Can the agent stay silent? | Ask for 60 seconds of silence, then talk to someone else | No speech at all |
| T3 | Does it catch handoffs? | 10 handoffs: 5 to the agent, 5 to others | At least 9 of 10 right |
| T4 | Does name first help? | Run T3 with the name first, then last | Compare the results |
| T5 | Does slower speech help? | Run T3 at normal and slow speed | Compare the results |
| T6 | Can it hear tone? | Say one neutral sentence in three moods | Names all three moods |
| T7 | Does it wait 3 seconds? | Record 10 open pauses in banter mode, and time each gap | At least 3.0 seconds, 10 out of 10 |
| T8 | What does mute stop? | Mute an AI while it's silent, then while it's speaking. Ask later what it heard | No new speech after the current reply, and no memory of what was said |
| T9 | Do "mm"s cause interruptions? | Run T3 with "mm"s, then with none | Compare the results |
| T10 | Does asking it to wait help? | Tell the AI "wait until I ask you to respond" at the start, then run T3 | Better than T3 without it |

Record a call only if every person on it has agreed.
