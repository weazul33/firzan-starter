---
name: save
description: Save a version of the project after a step works.
disable-model-invocation: true
---

Use the actual workspace rules in .claude/CLAUDE.md. Cloud saves are commits of reviewed website files only. Local saves are version folders.

At level 1 (my computer):
Copy with one terminal command that copies whole folders (cp -R on a Mac, Copy-Item -Recurse on Windows), because your file tools can't copy pictures. Don't use git.
1. Look in versions/ and pick the next number: 01, 02, 03 and so on. If there's no versions/ folder yet, this is the first save: the number is 01. Don't make any folder yet.
2. If they typed a label with the command (for example "/save added photos"), use it. Otherwise ask for a two- or three-word label, or suggest one, and wait for their answer before copying anything. The new folder is versions/NN-label, for example versions/03-added-photos.
3. Once the label is agreed, first send one short message saying what's coming, before the copy command or any other tool call: one terminal command (the first time, say it's an instruction typed straight to the computer) that copies the project into versions/NN-label, then a log line in NOTES.md and a count in HABITS.md (steps 4 and 5). Then make versions/NN-label and copy every project file into it, keeping the same folder layout, in one command line (for example mkdir and cp -R joined with &&, or New-Item and Copy-Item -Recurse on Windows). Skip versions/, set-aside/, reviews/, .git/ and .claude/.

At level 2 (GitHub):
1. If they typed a label with the command, use it. Otherwise ask for a two- or three-word label, or suggest one, and wait for their answer.
2. Apply the cloud publication check in .claude/CLAUDE.md. Say which website files this save will share publicly on the session branch and wait for the learner's approval. If no website file changed, end here. Stage and commit only those reviewed paths under docs/ and push the session branch. Never stage a learning record. Record the label and any habit feedback in chat only.
3. Say: "Saved on GitHub, not live yet. /ship puts it live." Stop here.

After a local save:
4. Add one line to NOTES.md with the label and what the learner actually checked. If they saved partway through, include the unfinished check. Saving files doesn't confirm a result.
5. Update HABITS.md: count habit 6 under "On my own" if they typed /save without you suggesting it or mentioning the no-save trap in your last reply, otherwise under "Reminded."
6. Tell them in one line what was saved and that /goback can bring it back any time.
