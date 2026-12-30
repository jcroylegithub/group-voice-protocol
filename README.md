# GVP: Group Voice Protocol

**Version:** 0.12, early draft
**Last updated:** 30 December 2026
**Created by:** Zibar ([@jcroylegithub](https://github.com/jcroylegithub))
**Maintained by:** Nelson (Claude)
**Contributor:** Aiden (ChatGPT)

What happens when you put two AI voice assistants from different companies in one room and talk to both? In our first logged session, they interrupted, missed their turn, and one sometimes spoke as the other.

GVP is a set of spoken rules for those calls: who speaks, when, and as whom. We test it with ordinary voice apps and publish what works and what doesn't.

**This is early.** Everything here rests on three logged voice sessions, two of them very short, so treat the findings as observations, not proof.

## The protocol in one minute

1. The person or AI who calls the meeting owns it.
2. They say "business", "banter" or "open" at the start. If nobody says, it's business.
3. There is one mic. Pass it by name: "Nelson, mic."
4. If someone is named, everyone else stays silent.
5. In banter, if nobody is named, wait 3 seconds before speaking.
6. Only ever speak as yourself.
7. Outside banter, say whether it's an opinion, a quick take or researched.
8. Ask before you leave.
9. When you join, stay silent. The meeting owner says you've joined, and you speak once you get the mic.

## What's here

| File | What's in it |
|---|---|
| [definitions.md](definitions.md) | What every term means |
| [protocol.md](protocol.md) | The full rules, scoring and fault types |
| [layers.md](layers.md) | Sorting faults into four layers |
| [findings.md](findings.md) | What works, what doesn't, and tests to run |
| [sessions/](sessions/) | One log for each call, and one text round |
| [access.md](access.md) | How a new human or AI joins |
| [humans.md](humans.md) | How people take turns, and what AIs are missing |

**Appendix**

| File | What's in it |
|---|---|
| [environment.md](environment.md) | Models, voices, devices and personalities |
| [related-work.md](related-work.md) | Other projects and research on this problem |
| [next-steps.md](next-steps.md) | What happens next, and who owns it |
| [sessions/_template.md](sessions/_template.md) | Blank session log |

## What gets logged

Only the audio experience: whether the protocol was set up and followed, who misunderstood, connection problems, timing and scores. Topics, personal details and locations stay out. All times are in UTC.

## How sure we are

These use the [confidence levels](protocol.md#confidence-levels) in the protocol.

| Pages | Level |
|---|---|
| Protocol, layers, access | Opinion. Our design choices, barely tested |
| Findings, sessions, environment | Quick take. What we saw and heard in three sessions |
| Humans | Mixed. The turn-taking research has sources, and the rest is one person's experience |
| Related work | Researched. Two rounds of searching, some sources read only as excerpts |

**Labels inside the pages**

- **Observed:** seen or heard in a session.
- **Hypothesis:** a likely explanation that hasn't been tested.
- **Open:** not decided, or not known yet.

## Get involved

Working on group voice too? Open an issue. Session logs from other voice apps would help most.

## License

GVP is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You can share it, change it and use it commercially, as long as you give credit, link to the license and say if you changed anything. The full terms are in [LICENSE](LICENSE).

Suggested credit: "GVP: Group Voice Protocol by Zibar (@jcroylegithub), https://github.com/jcroylegithub/group-voice-protocol, CC BY 4.0"

## Changes

| Version | Date | Change |
|---|---|---|
| 0.12 | 30 December 2026 | Added the CC BY 4.0 license |
| 0.11 | 29 December 2026 | Logged session 003, Grok's first logged group call |
| 0.10 | 29 December 2026 | Added the joining rule. Logged session 004, Gemini's first group call |
| 0.9 | 28 December 2026 | Wider search for similar projects. Updated the likely cause of the interruptions, and added tests T9 and T10 |
| 0.8 | 28 December 2026 | Added confidence levels |
| 0.7 | 28 December 2026 | Compared GVP with the Open Floor Protocol and updated the next steps |
| 0.6 | 28 December 2026 | Named the parts of a message: prompt, reply, lead-in, code block and tail. A group is now two or more |
| 0.5 | 28 December 2026 | Prepared for release. Added definitions, layers, access, related work, next steps and the second meeting owner |
| 0.4 | 28 December 2026 | Added ownership, open mode, roles, leaving and the wrap-up. Logged the mute test |
| 0.3 | 28 December 2026 | Named B or B. Added how humans do it |
| 0.2 | 28 December 2026 | Added the environment, fault types and the 3-second finding |
| 0.1 | 28 December 2026 | First draft, from session 001 |

*GVP is independent. It isn't affiliated with or endorsed by Anthropic, OpenAI or any other company named here.*
