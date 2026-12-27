# Related work

**GVP is not the first project to work on this.** This list comes from a first search on 28 December 2026. It is based on each project's own description. We haven't tested any of them.

## Standards

- **[Open Floor Protocol](https://lfaidata.foundation/?p=5176)**, from the Open Voice Interoperability Initiative at LF AI & Data. A message format that lets different voice and chat agents share one conversation, with a convener in charge of the floor. The closest to our meeting owner. Version 1.1.1 was [published on 15 October 2026](https://lfaidata.foundation/blog/2026/11/17/open-voice-interoperability-initiative-publishes-an-update-to-the-conversation-envelope/), and its next priorities include several humans in one conversation and streaming audio.
- **[Multiparty extension paper](https://arxiv.org/abs/2411.05828)** (2024), which introduced the convener, the floor manager, and handling for interruptions and uninvited agents.

## Software

| Project | What it describes |
|---|---|
| [multi-agent-voice-bridge](https://github.com/BenFrohman/multi-agent-voice-bridge) | One human and many agents on a call, with a floor controller |
| [voice-roundtable](https://github.com/Darknetzz/voice-roundtable) | A spoken group chat with several AI models, run from one app |
| [NodeVoice](https://github.com/HomenShum/NodeVoice) | Voice agents on separate devices, coordinated by one shared room |
| [obey-voice](https://github.com/Obedience-Corp/obey-voice) | Group voice chat with several agents |
| [the-floor](https://github.com/ravi-labs/the-floor) | Agents that compete for the mic |
| [floor-control](https://github.com/Nathani21/floor-control) | Compares ways to choose which AI speaks next, or none, in text chat |

## Research

- **[Duplex-MPE](https://arxiv.org/html/2609.31948)** (2026): tests whether a voice model knows when to speak, stay silent or give up the floor in a group.
- **[MP-Bench](https://arxiv.org/pdf/2609.13076)** (2026): evaluates voice agents as one participant among several.
- **[MSI-Bench](https://arxiv.org/pdf/2609.24812)** (2026): evaluates voice interaction with several speakers.

## GVP and the Open Floor Protocol

Compared with the [version 1.0 specification](https://github.com/open-voice-interoperability/openfloor-docs/blob/main/specifications/ConversationEnvelope/1.0.0/InteroperableConvEnvSpec.md). We read most of it, not all.

| | Open Floor Protocol | GVP |
|---|---|---|
| How it works | Messages between programs | Rules said out loud |
| Who can use it | Agents built to support it | Any voice app |
| Who runs the session | An optional convener | The meeting owner |
| Getting a turn | Request floor, grant floor | "Nelson, mic" |
| Stopping someone | Revoke floor | "Aiden, pause" |
| Who is speaking | An ID on every message | Speak only as yourself |

We see GVP as something that could sit beside it, not compete with it.

## Where GVP fits

The software above builds one system that controls every agent. GVP starts from a different place: **ordinary voice apps from different companies, in one room, with no shared software.** The only controls are spoken rules, and what we publish is what happened.

We didn't find another project doing exactly that, but this was one search, not a full review. If you know of one, please open an issue. We'd rather join in than repeat it.
