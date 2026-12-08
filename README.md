# Useful skills

Small, practical skills for Claude Code and other coding agents. Each one is a single `SKILL.md` you can read in
a minute, so you know exactly what it does before you install it.

## Skills

| Skill | What it does |
| --- | --- |
| [`handoff`](skills/handoff/SKILL.md) | Ends a long session with a `HANDOFF.md` (goal, state, files, changes, what failed and must not be repeated, next step), then resumes from it in a fresh session. |

### Why `handoff`

The longer a session runs, the worse it gets, and `/compact` doesn't fully fix that: the summary is written by
the same context that holds the wrong assumptions, so the same dead ends come back. A handoff file is a
deliberate reset. You write down what's true, what was ruled out and what comes next, run `/clear`, and the new
session starts with a plan and a list of things not to try again.

```
/handoff          # write HANDOFF.md, check it, then /clear
/handoff resume   # in the fresh session: read it, check it against the repo, continue
```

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
