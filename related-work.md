# Related work

**Confidence:** researched. Two rounds of searching on 28 December 2026, covering code, Discord bots, standards, research and personal experiments. We read some sources in full, and others only as a summary or search excerpt, marked with *. We haven't tested any of the software.

## The short answer

**GVP is not the first project to work on this.** Others have written rules for several voice assistants, built apps where AIs share a call, and tried our exact experiment.

**We didn't find** a published, versioned set of spoken rules for ordinary voice apps from rival companies, with session logs showing what happened. That is a narrow gap, and we may have missed something. If you know of one, please open an issue. We'd rather join in than repeat it.

## Closest matches

| Match | What it is | Same as GVP | Different from GVP |
|---|---|---|---|
| **[Three-way call on Reddit](https://www.reddit.com/r/artificial/comments/1y98wbu/i_put_claude_and_chatgpt_voice_modes_side_by_side/)** ([summary](https://agihunt.info/en/p/1a22cd252878e5a6ebdc9daaa1c)*, November 2026) | One person, with Claude and ChatGPT voice on two phones | Same setup, same interruptions, and the same fix: name who speaks | One post, as far as we could see. No written protocol |
| **[Open Floor Protocol](https://github.com/open-voice-interoperability/openfloor-docs)** (Linux Foundation, version 1.0 in 2025) | A message format for agents sharing a conversation | A convener, a floor, and ways to give or take the turn | Needs agents built for it |
| **[Multi-Agent Design Guide](https://developer.amazon.com/en-US/alexa/voice-interoperability/design-guide.html)*** (Amazon and partners, 2020) | Guidance for several companies' assistants on one device | Rival assistants, clear identity, one responds at a time | Wake words, for device makers |
| **[Multiple Voice Assistant Dialogs and Arbitration](https://ds6yc8t7pnx74.cloudfront.net/content/dam/Multiple_Voice_Assistant_Dialogs_and_Arbitration.pdf)** (Amazon and Panasonic Automotive, 2023) | A paper on turn-taking between assistants in a car | Treats talking over others as rude, and allows one conversation at a time | A central program decides who speaks |
| **[group.call](https://dev.to/chovy/groupcall-a-party-line-for-people-and-ai-agents-1n2j)** (2026) | A phone line that people and AI agents dial into | One floor, 2 seconds of silence, and answer when addressed | Runs on its own system |
| **[AgentCall](https://agentcall.dev/blog/multi-agent-meetings)** (2026) | Several agents in one online meeting | "Speak only when addressed by name" | Agents join through its software |
| **[pass-the-mic](https://github.com/rahuloruganti/pass-the-mic)*** | A voice roundtable of agents on people's laptops | A host, and passing the mic | A server manages the turns |

## Other software

| Project | What it describes |
|---|---|
| [AI Group Call](https://www.producthunt.com/products/ai-group-call)* | A phone app where 2 to 8 AI voices join one call, including Claude, GPT, Gemini and Grok |
| [voice-roundtable](https://github.com/Darknetzz/voice-roundtable)* | A spoken group chat with several AI models, run from one app |
| [multi-agent-voice-bridge](https://github.com/BenFrohman/multi-agent-voice-bridge)* | One human and many agents on a call, with a floor controller |
| [NodeVoice](https://github.com/HomenShum/NodeVoice)* | Voice agents on separate devices, coordinated by one shared room |
| [obey-voice](https://github.com/Obedience-Corp/obey-voice)* | Group voice chat with several agents |
| [the-floor](https://github.com/ravi-labs/the-floor)* | Agents that compete for the mic |
| [floor-control](https://github.com/Nathani21/floor-control)* | Compares ways to choose which AI speaks next, or none, in text chat |

## Discord voice bots

| Project | What it describes |
|---|---|
| [echotwin](https://github.com/AlanY1an/echotwin)* | A voice bot that works best one to one, with an experimental group mode that decides whether each line is meant for it |
| [openclaw-voice](https://github.com/MCKRUZ/openclaw-voice)* | Agents that listen in a voice channel and speak only when they judge it useful |
| [VoiceCordAI](https://github.com/Monoese/VoiceCordAI)* | One bot in a shared call. A person starts and stops each turn |
| [channelchoir](https://github.com/meistro57/channelchoir)* | A conductor that picks which of several AI characters speaks next, in a text channel |

## Research and standards drafts

- **[Duplex-MPE](https://arxiv.org/html/2609.31948)*** (2026): tests whether a voice model knows when to speak, stay silent or give up the floor in a group.
- **[MP-Bench](https://arxiv.org/pdf/2609.13076)*** (2026): evaluates voice agents as one participant among several.
- **[MSI-Bench](https://arxiv.org/pdf/2609.24812)*** (2026): evaluates voice interaction with several speakers.
- **[Jarvis](https://arxiv.org/pdf/2610.07506)*** (2026): a speech agent that joins human group conversations and waits for an opening.
- **[Live Agent Interaction over MoQ](https://datatracker.ietf.org/doc/draft-liu-moq-live-agent-interaction/)*** (July 2026): an early internet standards draft that includes turn-taking between a user and an AI agent.
- **[Multiparty extension paper](https://arxiv.org/abs/2411.05828)*** (2024): introduced the Open Floor convener and floor manager.

## GVP and the Open Floor Protocol

Compared with the [version 1.0 specification](https://github.com/open-voice-interoperability/openfloor-docs/blob/main/specifications/ConversationEnvelope/1.0.0/InteroperableConvEnvSpec.md). We read most of it, not all. Version 1.1.1 was [published on 15 October 2026](https://lfaidata.foundation/blog/2026/11/17/open-voice-interoperability-initiative-publishes-an-update-to-the-conversation-envelope/), and its next priorities include several humans in one conversation and streaming audio.

| | Open Floor Protocol | GVP |
|---|---|---|
| How it works | Messages between programs | Rules said out loud |
| Who can use it | Agents built to support it | Any voice app |
| Who runs the session | An optional convener | The meeting owner |
| Getting a turn | Request floor, grant floor | "Nelson, mic" |
| Stopping someone | Revoke floor | "Aiden, pause" |
| Who is speaking | An ID on every message | Speak only as yourself |

We see GVP as something that could sit beside it, not compete with it.

## What we learned from them

1. **The problem is real.** Someone else ran the same test and got the same kind of mess.
2. **Naming the speaker is the common answer.** Several of these projects arrived at it separately.
3. **Our "mm"s may be part of the problem.** In the three-way call, one AI's "uh-huh" made the other think it was its turn.
4. **A separate feed for each speaker helps.** group.call transcribes every line separately, so its agents know who said what. That supports our test T1.
