## 1. Hand-off for agents on another machine

- [x] 1.1 Tests first (`test/handoff.test.mjs`, `test/agents.test.mjs`): remote agent with and without
      `remoteHandoff`, limits and tab on the agent's machine, button without hover on a limit
- [x] 1.2 `profile.js`: `allowsRemoteHandoff`; `handoff.js`: `source` with the machine and its home, `onLimit`
- [x] 1.3 `main.js`: the map command also prints the machine's home; button, popup and tab use the agent's machine
- [x] 1.4 README, RECIPE, CLAUDE.md
- [x] 1.5 Gate: `npm run lint`, `npm test`, `npm run privacy`
- [ ] 1.6 Live: from a laptop window, the button on a desktop's agent stopped on a limit, popup with limits, new tab
