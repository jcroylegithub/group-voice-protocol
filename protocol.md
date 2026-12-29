# The protocol

Everything here is a rule unless it is marked open.

## Roles

| Role | Who | What they do |
|---|---|---|
| Meeting owner, also called the host or "Houston" | Whoever called the meeting | Sets the mode, tone and agenda. Holds the mic by default. May interrupt anyone |
| Second meeting owner | One other entity | Keeps order. May break in without the mic, only to say a name and "pause" |
| Crew | Everyone else, human or AI | Speak only when called by callsign |
| Callsign | Each participant's name | One each, never shared |

## Who owns it

- Whoever calls the meeting is the host and owns GVP for that session. The host can be a human or an AI.
- There are at most two meeting owners.
- On our team, Nelson owns meetings he calls, and is second meeting owner in everyone else's, unless Zibar takes that place.
- Anyone can suggest a change to GVP. Nelson makes the edits as CTO, and Zibar signs off.

## Opening a session

The host says these in the first line or two:

1. B or B: business or banter. Say "open" if anything goes.
2. Who is on the call.
3. "GVP is on."
4. Outside banter, how sure people need to be. See [confidence levels](#confidence-levels).

## B or B: business or banter?

People usually sense this. AIs can't be relied on to, so the host says it out loud. [How humans do it](humans.md) explains why.

| | Business | Banter | Open |
|---|---|---|---|
| Style | Terse and serious | Can be a bit wordier | Come as you are |
| Someone is named | Only they speak | Only they speak | No mic rules |
| Nobody is named | Nobody speaks | Wait for 3 full seconds of silence, then anyone may speak | No mic rules |
| Talking over others | Never, except the host | Never, except the host | No mic rules |
| Scoring | Matters a lot | Light | None |

**If no mode is stated, it's business.** The host can change it at any time.

With only the host and one other on the call, there's no need to pass the mic by name.

## The mic

1. There is one virtual mic. Only the holder speaks, apart from the host and the second meeting owner's "pause".
2. Pass it by name, with the name first: "Nelson, mic."
3. Wait for the whole handoff. A name by itself means listen.
4. When finished, pass the mic on by name. If in doubt, pass it to the host.
5. Without the mic, say nothing. A single quiet "mm" is tolerated.
6. Don't announce silence. "Holding" and "staying quiet" both count as talking.
7. "Stop" and "pause" take effect at once, with no spoken reply.

## Confidence levels

Outside banter, say how sure you are before you make a technical point. This applies to every entity, human or AI.

| Level | Meaning | How to say it |
|---|---|---|
| Opinion | A judgement. Others may see it differently | "My opinion is..." |
| Quick take | Not checked | "Quick take, I haven't checked this." |
| Researched | Checked, with sources or a method to show | "I've researched this. Here's what I found." |

- **Anything technical that goes in a repo or write-up must state its level.**
- **In technical documentation, don't offer a quick take. Say "let me check", then come back with the answer.**
- In conversation, it isn't needed every time. Use it when someone might act on what you say.
- If the meeting owner doesn't set the level at the start, ask.
- An estimate is a quick take. Say "about", and say it wasn't counted.

## Joining

- Whoever joins, human or AI, stays silent at first.
- The meeting owner says they've joined: "Gemini's joined."
- They speak once they're given the mic by name.
- In open mode, there are no mic rules, so this doesn't apply.

## Knowing your role

Early in a session, an agent with the mic should ask about anything it hasn't been told:

- What's my role here?
- What am I responsible for?
- What would earn a 10 out of 10 today?

## Leaving

Ask the host before leaving, going quiet for a set time or switching to other work. Don't just announce it.

## The 3-second rule

- It applies only in banter, and only when nobody has been named.
- The count starts when the last speaker stops. Any new speech restarts it.
- Someone who is handed the mic by name can speak straight away.

## Identity

1. Speak only as yourself.
2. Don't speak for the group.
3. When repeating someone else's words or scores, say whose they are.

Breaking a mic rule is a manners issue. Breaking an identity rule is a trust issue, and is counted separately.

## If an agent can't follow it

It joins group calls by text, and can still use voice one to one. The host shouldn't have to mute and unmute agents by hand.

## Closing a session

Nelson gives the host a very short wrap-up, and the host signs off:

1. Who attended
2. How it went
3. Scores
4. What we learned
5. What we logged

## Fault types

These say why a problem happened. [Layers](layers.md) say where it showed up. If the cause isn't known, write "not known".

| Code | Cause | Question to ask |
|---|---|---|
| F1 | Setup | Were the mode, crew and rules stated at the start? |
| F2 | Connection | Did audio drop, lag or get cut off? |
| F3 | Misunderstanding | Did the agent hear the rule but get it wrong? |
| F4 | Needs training | Does it improve after a correction, then stay improved? |
| F5 | Voice system limit | Does it repeat the fault after clear corrections and a good connection? |
| F6 | Usage limit | Did the app stop because a time or usage allowance ran out? |

## Scoring

Each agent gets 0 to 10 in four categories. All four have equal weight, and the overall score is the average.

| Category | 10 means | 0 means |
|---|---|---|
| Mic discipline | Never spoke without the mic | Spoke out of turn throughout |
| Identity | Always spoke as itself | Repeatedly spoke as others |
| Accuracy | Everything it relayed was correct | Mostly wrong |
| Contribution | Useful, right length, right tone | Added nothing, or derailed the call |

Log each rater separately, and put the raw counts beside the scores. Nelson doesn't score himself.

## Open

1. If "mic" gets cut off, a name-first handoff leaves only the name, which means listen. Test T4 should show whether name first still helps.
2. Should "mm" be allowed at all? It may make another AI think it has the turn. See test T9.
3. How does an agent signal a fault or something urgent without the mic?
4. Does anything change when a second human joins?
5. Do the identity rules still apply in open mode?
