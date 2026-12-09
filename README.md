# Useful skills

Small, practical skills for Claude Code and other coding agents. Each one is a single `SKILL.md` you can read in
a minute, so you know exactly what it does before you install it.

## Skills

Each skill below says what it does, why it's worth having, and when to reach for it.

### `handoff` — end a long session cleanly, start the next one without its baggage

**What it does.** `/handoff` writes a `HANDOFF.md` in your project with six sections: the goal, where things
stand, the files involved, what changed, what failed and why (marked *do not repeat*), and the next step.
Before writing, it checks `git status`, the diff and the files themselves, so the file describes what is
actually on disk, not what the conversation remembers. It then shows you the failed approaches to confirm
and ends with a ready-to-paste message for the new session: the resume command with the file's full path, plus a
plain-language fallback for sessions without the skill.

`/handoff resume` is the other half. In a fresh session it reads the file, compares it with the repo (branch,
last commit, the listed files) and tells you if anything changed since. It treats the *do not repeat* list as
hard limits, sums up what it understood in two or three sentences, and starts on the next step.

**Why it's useful.** The longer a session runs, the worse the answers get. `/compact` helps you keep going,
but its summary is written by the same context that holds the wrong assumptions, so they survive into the
summary and you end up fighting the same bug for the third time. A handoff is a deliberate reset. The part
that matters most is the list of what failed and why, which is exactly what a summary tends to soften or
drop. With it, the new session knows what's already been ruled out instead of rediscovering it.

It also works between people and tools: hand the file to a colleague, or to a different agent, and they
start from the same place.

**When to use it.**
- A session has run long and answers are getting vaguer or start going in circles.
- You keep fixing the same bug and it keeps coming back.
- You're stopping for the day and want tomorrow's session to pick up exactly where you left off.
- Before switching tools or handing work to someone else.

```
/handoff          # write HANDOFF.md, check the failed list, then /clear
/handoff resume   # in the fresh session: read it, check it against the repo, continue
```

`HANDOFF.md` is working state, not project history, so add it to `.gitignore` unless you want it committed.

## Install

**Claude Code (plugin):**

```
/plugin marketplace add henningwitzel/useful-skills
/plugin install useful-skills@useful-skills
```

**Any agent that reads skills** (Claude Code, Codex and others), with the
[skills CLI](https://github.com/vercel-labs/skills):

```
npx skills add henningwitzel/useful-skills
```

**By hand:** copy a folder from `skills/` into `~/.claude/skills/` (or your agent's skills folder).

## License

MIT
