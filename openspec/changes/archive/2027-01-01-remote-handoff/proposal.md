# Proposal: remote-handoff

## Why

The hand-off button showed only for agents on the computer whose Herdr window is open. With the agents on a desktop
and the window on a laptop, an agent stuck on its account's limit had no button at all. Where there is one, it
showed only on hover, so it was easy to miss at the moment it is needed.

## What Changes

- An agent on another machine gets the button when that machine's own `profiles.json` has `"remoteHandoff": true`.
  Off by default: a machine whose conversations must not move to another account (a work laptop) needs no setting.
- The popup offers that machine's profiles with that machine's limits; the tab opens there and the files stay there.
- An agent that stopped on a limit shows the button without hover, in the brighter text color.

Not in scope: moving a conversation from one machine to another; cancelling Claude's own "continue automatically"
in the old tab (the README says to press Esc there).

## Capabilities

### New Capabilities

(none)

### Modified Capabilities

- `account-handoff`: remote agents, and the button without hover on a limit.

## Impact

`mods/latveria-agents/` (`profile.js`, `handoff.js`, `main.js`), their tests, `README.md`, `RECIPE.md`. The shell
command that reads a remote map now also prints that machine's home.
