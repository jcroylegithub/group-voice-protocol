# Layers

Zibar's idea: sort voice problems into layers, the way the OSI model does for networks. We borrow the idea, not the seven layers, because several of them don't fit a voice call.

| Layer | Question | Covers | Example fault |
|---|---|---|---|
| 4. Content | Is what was said right and useful? | Accuracy, relevance, length | Repeating someone's score wrongly |
| 3. Identity | Who is speaking, and who do they say they are? | Callsigns, attribution | An AI opening with another AI's name |
| 2. Floor | Whose turn is it? | Mic, handoffs, silence, mode | Speaking without the mic |
| 1. Audio | Can everyone hear and be heard? | Mics, connection, mute, speech recognition | A handoff cut off by a weak connection |

A fault on a lower layer can cause one above it. If the end of a handoff is lost (layer 1), the wrong entity may speak (layer 2). So check from the bottom up.

## How to log a fault

Give each fault two labels:

1. **Layer:** where it showed up.
2. **Fault type:** why it happened, or "not known". See [fault types](protocol.md#fault-types).
