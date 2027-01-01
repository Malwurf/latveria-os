# Tasks: fix-handoff-from-worktree

- [x] 1. Red test: a session labelled with a worktree, a subfolder or a trailing `/` under the start folder gets the
  start folder; an unrelated folder, a parent of it and `/` get no button (`test/handoff.test.mjs`).
- [x] 2. `source` walks up from `latveria.cwd` to the nearest folder that names the transcript's folder.
- [x] 3. README and RECIPE: where the tab opens, what `latveria.cwd` holds.
- [x] 4. Gate: `npm run lint`, `npm test`, `npm run privacy`; `herdr-app check latveria-agents` after install.
