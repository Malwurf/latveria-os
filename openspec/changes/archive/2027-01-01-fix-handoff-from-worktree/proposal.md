# Proposal: fix-handoff-from-worktree

## Why

The hand-off button disappears from an agent whose Claude session moved into a git worktree or a subfolder of the
folder it started in. Seen live on 7.12.2026: an agent stuck on its 5h limit had `latveria.cwd` =
`<repo>/.worktrees/<branch>` while its transcript sat in `projects/-<repo>/`. Claude keeps a conversation under the
folder the session started in, but the `SessionStart` hook fires again after a compaction or `/resume` and labels the
folder the session is in at that moment. The check "the start folder names the transcript's folder" then fails and
the row gets no button, exactly when the agent needs it.

## What Changes

- The hand-off takes as its folder the `latveria.cwd` label or the nearest folder above it whose name (every
  character but a letter or digit as `-`) is the transcript's folder. Folders over 200 characters are not compared
  (Claude shortens their names). No such folder: no button, as before, except that a label over 200 characters is
  still taken as it is.
- The new tab opens in that folder, so `claude --resume` finds the copied transcript. The resumed session starts in
  that folder, not in the worktree; the conversation itself still knows the worktree's path.

## Capabilities

### Modified Capabilities

- `account-handoff`: which folder the button requires and where the hand-off tab opens.

## Impact

`mods/latveria-agents/handoff.js` (`source`), `test/handoff.test.mjs`, the hand-off passages in `README.md` and
`RECIPE.md`. The hook and the copy script stay as they are.
