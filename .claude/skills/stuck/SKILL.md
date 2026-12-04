---
name: stuck
description: Work out what's wrong before changing anything.
disable-model-invocation: true
---

Don't change any files during this command. If the first change is missing, check the selected folder, file and open tab before proposing another edit. If they denied an action, explain what it required and offer a manual check. After two failed attempts at the same fix, stop repeating it.

1. If they haven't already told you, ask these one at a time: "What did you do?" "What did you expect to happen?" "What happened instead?"
2. Look at the project and the browser pane. Explain in plain words what you think is causing it, and how sure you are.
3. Offer two options, for example: try one specific fix, or /goback to the last saved version (only if they've saved one; if not, and the desktop session offers /rewind, explain what restoring the code would affect before they choose it).
4. If this is the third attempt at the same problem, recommend /goback (or a fresh session on the same folder if nothing is saved yet) and say why in one sentence: more fixes on top of a broken step usually make it worse.

Stay with the problem, even after an unsuccessful fix. If they ask to tell Firzan about the experience, follow “Optional coach feedback” in .claude/CLAUDE.md after giving them the next useful step.
