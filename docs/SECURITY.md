# Security of latveria-theme-herdr

One page: who can hurt whom, and with what. The rules behind it, each with its test, are in `CLAUDE.md`.

## Who uses it, where it runs

One person on their own computer, inside Herdr: a theme, a layout and four mods, plus two shell hooks that Claude
Code runs and their helper. No server, no account, no network calls of our own. Herdr can also read other machines the person has
connected; the mods read there through Herdr. The repository is public.

## What would hurt most

1. **A command run on the person's computer** because of text someone else wrote: a file name, a branch, an agent's
   title, a note.
2. **A conversation in the wrong account**: a work transcript copied into a private Claude profile, or the reverse.
3. **Lost files**: an installer that overwrites the person's own Herdr files.
4. **Private names, paths or addresses** published in this repository.

## Who could attack, and how

| Who | Way in | What stops it |
|---|---|---|
| Author of a repository opened in Herdr | file names, branch names, folder names | programs get arguments as a list, never a shell string built from text; only `git` (read only), `sh`, `hc`, `powershell` (listing) and `terminal-notifier` are allowed (`test/rules.test.mjs`) |
| Text from an agent or a web page that ends up in a note | the macOS banner and its click | control characters removed, length limited; a click runs only `herdr-app do <action>` with a validated name and arguments, never the note's text (`test/notifier.test.mjs`) |
| Another connected machine | its profile map and limit snapshots | a bad map or snapshot is skipped; a hand-off on that machine needs `remoteHandoff` in its own file, off by default; files stay on that machine |
| Input to the hooks | the JSON on stdin | size limits; the transcript must be `<profile>/projects/<folder>/<uuid>.jsonl` of this session's profile, and the terminal id may not look like a flag (`test/hook.test.mjs`) |
| A pull request or a dependency | code that reaches `main` | CI with read-only permissions and actions pinned to a commit; the mods have no runtime packages, ESLint is the only development one |

Credentials are not read at all: no Keychain, no tokens, no Anthropic or OpenAI calls (rule 1).

## What we accept

Nobody has recorded an accepted risk. These are known effects of how it is built:

- **Whoever can write to your home folder can change the mods and hooks.** They are plain files there, like Herdr's
  own. Source: `README.md`, Install.
- **A hand-off copies the whole conversation into the other profile, and it stays there.** It happens only on a click,
  on this computer without an extra setting. Source: `openspec/specs/account-handoff/spec.md`.
- **The installer deletes nothing**, so files from an older version stay. Source: `README.md`, Install.

## Open

- There is no private way to report a vulnerability yet (GitHub's private reporting is off). Until then open an issue
  that says only that you found one, without details.
