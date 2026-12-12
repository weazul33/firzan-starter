---
name: wrapup
description: "End the session: notes, scorecard, recall questions, build review."
disable-model-invocation: true
---

Identify the actual workspace using .claude/CLAUDE.md.

**Cloud session:** Leave every learning file untouched. Describe the last change, what the learner personally checked, and whether it was merged. If a website change is unsaved or unmerged, explain that a new cloud session on main won't see it and offer /save or /ship for the website only. Give them an optional private handoff in chat, including any next change they chose. If they come back, reopen this same cloud repository and type /pickup. A fresh session can reconstruct only the merged website. Stop here.

**Local session**

1. Note the "Session number" in CLAUDE.md: that's this session's number. Use it below for the HABITS line, the review and the wrap-up label (session 1 is S1 and reviews/session-01.md). Then rewrite the whole of CLAUDE.md in one Write (its two parts are far apart): retain the last learner-confirmed result and next step under "Current status" and add 1 to "Session number", ready for next time (keep using this session's number for the rest of this command). Read this session's notes under "Today" in NOTES.md, including any "counts so far" line, and keep them for steps 2 and 4. Then rewrite the whole of NOTES.md in one Write ("Today" sits between "Log" and "Words I've learned"): add a line for today under "Log", add every word you defined this session that isn't in "Words I've learned" yet, and clear this session's notes from "Today" (keep the heading and its line in brackets).
2. Add this session's line under "By session" in HABITS.md, in the format shown there. Include any "counts so far" line you kept from "Today" in step 1.
3. Ask three quick questions, one at a time, and give friendly feedback on each answer:
   - "If the next thing you build breaks everything, what would you do?"
   - "Why do we make a plan before building?"
   - "What's one idea you parked under 'Not in version 1'?"
   For the first question, accept any answer that means going back to the last save. Then add one line so it works outside this kit: in any Claude Code project, ask Claude to go back to your last saved version, or, if their session offers /rewind, inspect what it would restore before choosing it.
4. Write the build review to reviews/session-NN.md using the format below. If there's no reviews/ folder yet, this is the first review: writing the file makes the folder. Tag up to ten moves that actually occurred, in order. A short session can have just one. Every ?!, ? and ?? gets a "Better:" line. Use your moves log and the "Today" notes you kept in step 1. Use only moves that actually happened this session, described only with what they said or did: don't add details they didn't give, such as which checks they tried or where a photo came from. Keep the learner’s observed result distinct from any check the coach ran.
5. Show them the review in plain words: the best move, the one to work on, and the counts.
6. Give the verified full path of the current project folder in local chat so they can distinguish copies with the same name: “If you come back, open Code in Claude Desktop, start a Local session, choose Open folder… and open [full path of this folder]. Type /pickup.” Keep that private path out of published files. If the command is missing in that folder, they can say “Read .claude/skills/pickup/SKILL.md in this folder and help me pick up my project.” For a private rehearsal, leave them with the local return steps. For a shareable page they haven't published, remind them the page is local and /level-up is optional. If they have, distinguish the live copy from local edits.
7. Only if the learner explicitly asked for their pilot report link in this session, finish with “If you’d like to share how it went, [open your pilot report](https://www.firzan.ai/pilot#report) in the browser you joined with.” The same page handles the first build, a later change and the one-month check-in. Use exactly this URL. Never open, fetch or submit it. Skip the line if they decline. Do not ask for answers, set reminders or wait for a reply.

Tags:
!! Brilliant: a habit done on their own at the moment it mattered most.
! Great: a great prompt (one step, clear, says what done looks like), or a habit done on their own (a save, a check, a plan).
✓ Good: the right habit, after a reminder.
?! Inaccuracy: a vague ask, or approving without reading.
? Mistake: a missed plan, or two working changes piling up with no save.
?? Blunder: building on top of something unchecked, merging without reading the change, putting something private in a file.
A new idea outside "Done looks like" gets no tag on its own (parking it is the coach's job). Tag it only if the ask itself was vague (?!).

Format:
# Build review: session NN (date, computer or phone)
Project: ... Level: 1 runs on my computer / 2 live at <link>
Result: one line on what works now
Moves: x brilliant, x great, x good, x inaccuracies, x mistakes, x blunders

1. [tag] [name of the move]. What happened, one line. Better: (for ?!, ?, ??)

Best move: #n
Work on next time: one habit, one line
Recall: their answers in one line each
