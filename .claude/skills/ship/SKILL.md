---
name: ship
description: Review a saved website change and put it on the live page.
disable-model-invocation: true
---

Identify the actual workspace using .claude/CLAUDE.md.

- **Local:** If the page hasn't been published, /level-up guides the learner through publishing a checked, saved page. If they already published a copy, open that copy and compare it with the local page before proposing any upload. Ask which copy holds the latest change. Only upload specifically reviewed website files as in /level-up. If they don't want to publish, their local save is enough.
- **Cloud:** Apply the cloud publication check in .claude/CLAUDE.md. Fetch the current base and inspect the actual pull request changes. If the branch has no website changes, there is nothing to ship. If a change still needs saving, suggest /save. Don't make a notes-only pull request.

For a saved cloud change, guide them one step at a time:

1. Explain that a pull request lets them check a saved change before it goes live. Open their existing request or guide them through Create PR → open it on GitHub → Files changed. Ask them what changed. Stop if they see anything unexpected.
2. If the only edit is to plain, visible wording, such as a typo in a heading, ask them to read the old and new words. Once they confirm that exact replacement, they can choose to merge on their phone. The page's appearance is still unchecked. For any other edit, or if they want to check appearance, try the proposed page before merging:
   - Use an available interactive preview only when it runs this pull request's current saved version. A file view and the existing live page can't demonstrate the proposed behavior.
   - Without that preview, offer to leave the pull request open until they're at a computer. For this static starter, confirm the learner's own GitHub repository and the full commit ID of the request's latest saved change. Give them its download link: `https://github.com/OWNER/REPO/archive/FULL_COMMIT_ID.zip`, filled in with those verified values. If you can't identify that version, pause. Have them extract the ZIP into a new folder and open its `docs/index.html` in their normal browser. Their original project stays separate.
   - Ask them to try the agreed action and one that should still work, then describe what each did. Use observations they already reported for this version. If an agreed result fails or can't be tried there, leave the pull request open.
3. Before they merge, confirm the request still points to the commit they checked. If it changed, repeat the review and checks on the new version. If you find newer edits to the live site missing from the proposal, pause, ask before bringing them in, and test the updated proposal. When they're satisfied and choose to publish, guide them through Merge pull request → Confirm merge. Pages can take up to ten minutes to update. Ask them to refresh the live page on their phone. For a wording-only edit, ask how the new words look. Otherwise have them repeat the changed action and the one that should still work, and report both results. Keep learning feedback in chat.
