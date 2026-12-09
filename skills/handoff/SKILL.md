---
name: handoff
description: Write a handoff file before ending or clearing a long coding session, so a fresh session can pick up without inheriting the old one's wrong assumptions. Records the goal, where things stand, the files involved, what changed, what failed and why (marked do-not-repeat), and the next step. Also resumes from such a file. Use when the user says "handoff", "write a handoff", "wrap up this session", "context is getting long", "before I /clear", or "resume from the handoff" / "/handoff resume".
---

# Handoff

Long sessions drift. `/compact` helps, but its summary is written by the same context that holds the wrong
assumptions, so they survive the summary and the same dead ends come back. A handoff file is a deliberate
reset: you write down what is true, what was ruled out and what comes next, then start clean.

This skill has two modes. With no argument (or "write"), write the file. With "resume", pick up from one.

## Write mode

1. **Check the facts before writing them.** Don't write from memory of the conversation alone. Run
   `git status` and `git diff --stat` (if it's a git repo), and look at the files you're about to list, so
   "what changed" matches the disk. If tests or a build were part of the work, note their last real result.

2. **Write `HANDOFF.md` in the project root** (overwrite an older one; if the user names another path, use
   that). Use exactly these sections:

   ```markdown
   # Handoff — <short task name>
   <date and time> · branch `<branch>` · last commit `<short sha> <subject>`

   ## 1. Goal
   What we are trying to achieve and how we'll know it's done. One short paragraph.

   ## 2. Where things stand
   What works now, what doesn't, and what's half-finished. Be concrete: "login works, logout returns 500".

   ## 3. Files involved
   - `path/to/file` — why it matters (one line each). Only files the next session needs to read.

   ## 4. What changed
   What this session changed, committed or not. Note anything uncommitted.

   ## 5. What failed — DO NOT REPEAT
   - **Tried:** <the approach>. **Result:** <exact error or behaviour>. **Why it failed:** <the cause, or
     "unknown" if we never found it>.
   Include wrong assumptions too ("assumed the cache was per-user; it is global").
   If nothing failed, write "Nothing ruled out yet."

   ## 6. Next step
   The single next action, specific enough to start without asking. Then, optionally, the two or three
   steps after it.

   ## Open questions
   Anything only the user can answer. Leave the section out if there are none.
   ```

3. **Be honest in section 5.** This is the section that matters most and the one summaries quietly soften.
   An approach that "mostly worked" but was abandoned belongs here, with why. Don't mark something fixed
   that wasn't verified; say "untested" instead.

4. **Show the user the file** (or its sections 5 and 6 if it's long) and ask them to check that the failed
   approaches are right before they reset.

5. **End with a message they can paste into the new session, as is.** Put it last, in its own code block,
   so it's easy to copy on a phone. Use the file's absolute path, because the new session may start in
   another folder, and name the next step in a few words so the new agent knows where to start:

   ````
   ```
   /handoff resume <absolute path to HANDOFF.md>
   ```
   ````

   Under it, give the fallback for a session without this skill, in its own code block:

   ````
   ```
   Read <absolute path to HANDOFF.md>, check it against the current files, and continue from section 6
   (<the next step in a few words>). Treat section 5 as off-limits.
   ```
   ````

   Tell them to run `/clear` or open a new session first, ideally in the project folder.

6. Don't commit `HANDOFF.md` unless the user asks; it's working state, not project history. If the repo has
   a `.gitignore` and the file isn't in it, mention that once.

## Resume mode

1. Read `HANDOFF.md`, or the path given after "resume". If there isn't one, say so and stop.
2. **Check it against reality** before trusting it: `git status`, `git log -1`, and the files in section 3.
   If the branch, last commit or file contents don't match what the handoff says, tell the user what
   differs before doing anything.
3. Treat section 5 as hard constraints. If the obvious next move is something listed there, don't do it;
   say so and pick another route, or ask.
4. Say in two or three sentences what you understood (goal, state, next step), then start on the next step.
