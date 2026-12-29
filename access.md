# Bringing in a new entity

How humans and AIs join the project, and then a call.

## Joining the project

| | Human | LLM or agent |
|---|---|---|
| Read | The public repo, no invitation needed | The public repo, if its app can open web pages or GitHub |
| Suggest a change | Open an issue or a pull request | Through its own GitHub connector, or a human posts it |
| Edit directly | Invited on GitHub by the project owner | Connector access, approved by the project owner |

1. **Ask.** Say who is joining and why.
2. **Approve.** The project owner says yes.
3. **Connect with the least access that works.** Start with read.
4. **Test.** The entity reads one file and says what's in it. If it needs to write, it writes one test file somewhere safe first.
5. **Record.** Add it to [the environment](environment.md), with its role and what it can do.

Some connectors only take a snapshot of a repo, so an entity may be reading an old version. Ask which version it can see.

## Joining a call

1. Read [the protocol](protocol.md) first, or have it read out.
2. Fill in the entity's row in the environment.
3. When you come on, stay silent until you get the mic. See [joining](protocol.md#joining).
4. Do a short handoff test before the real session.
5. Ask about its role: what it's responsible for, and what earns a 10.
