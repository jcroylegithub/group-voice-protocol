# Definitions

New terms are added here as they are agreed.

| Term | Meaning |
|---|---|
| **Entity** | Any human, LLM, agent, machine or system that takes part. The catch-all term |
| **GVP** | Group Voice Protocol: rules for who speaks, when, and as whom, on a voice call. A group is two or more entities |
| **Meeting owner** | The entity that called the meeting. Also called the host, Mission Control or Houston. Can be a human or an AI |
| **Second meeting owner** | The one other entity allowed to pause a speaker. Supports the meeting owner |
| **Crew** | Every other entity on the call |
| **Callsign** | An entity's name on the call. One each, never shared |
| **Mic** | The right to speak. Virtual: there is one, and it is passed by name |
| **Floor** | Everything about whose turn it is |
| **Handoff** | Passing the mic, such as "Nelson, mic" |
| **B or B** | "Business or banter?" The question the meeting owner answers at the start |
| **Open mode** | A session with no mic rules and no scoring |
| **Interruption** | Speaking without the mic |
| **Identity error** | Speaking as another entity |
| **Missed handoff** | Not noticing who was given the mic |
| **Standby** | Staying connected but silent until a timer ends or a wake phrase is heard |
| **Confidence level** | How sure a speaker is: opinion, quick take or researched. See [the protocol](protocol.md#confidence-levels) |
| **Layer** | Where a fault shows up. See [layers](layers.md) |
| **Fault type** | Why a fault happened. See [the protocol](protocol.md#fault-types) |
| **Session log** | The record of one call |
| **Wrap-up** | The short summary that closes a session |

## Messages in the chat

A call often has a text chat beside it. These are the names for its parts.

| Term | Meaning |
|---|---|
| **Prompt** | What a person sends to an AI |
| **Reply** | What the AI sends back. Never called a prompt |
| **Lead-in** | The part of a reply before the code block. It sets it up |
| **Code block** | The part to copy. It holds only the text to copy |
| **Tail** | The part after the code block. It says what to do next |

**Example**

- **Lead-in:** Try this one:
- **Code block:** `Nelson, the towels have landed and the door has lost.`
- **Tail:** Say it, and if it shows on your phone, we're in the same conversation.

A reply doesn't need all three. Many have no code block, and so no lead-in or tail.
