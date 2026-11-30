---
name: ship
description: Review a saved website change and put it on the live page.
disable-model-invocation: true
---

Identify the actual workspace using .claude/CLAUDE.md.

- **Local:** If the page hasn't been published, /level-up guides the learner through publishing a checked, saved page. If they already published a copy, open that copy and compare it with the local page before proposing any upload. Ask which copy holds the latest change. Only upload specifically reviewed website files as in /level-up. If they don't want to publish, their local save is enough.
- **Cloud:** Apply the cloud publication check in .claude/CLAUDE.md. Fetch the current base and inspect the actual pull request changes. If the branch has no website changes, there is nothing to ship. If a change still needs saving, suggest /save. Don't make a notes-only pull request.

Once there is a reviewed website change:

1. Explain that merging makes the change live and ask whether they're ready. If they aren't, say that a fresh cloud session on main won't contain their branch's work.
2. Guide them through Create PR → open it on GitHub → Files changed. Ask them to read the diff and describe what will change before merging. If they see anything unexpected, stop there.
3. After they confirm, guide them through Merge pull request → Confirm merge. Wait for them to open the live page and describe the result. Pages can take up to ten minutes to update. Keep any learning feedback in chat.
