---
name: verify
description: Install latveria-theme-herdr into a throwaway folder, load its mods in Herdr's own checker, run the Claude Code hooks against a fake `hc`, and try to break the change. Use before committing anything that changes the installer, a mod, the theme, the layout or a hook, and when asked "does it work", "did you check it".
---

# Verify latveria-theme-herdr

Nothing here changes the Herdr window you work in, `~/.config/latveria` or a real Claude profile: everything is written
to a temp folder; only `upstream-diff` reads the installed Herdr. Run all blocks in one shell, from the repository root. Needs Herdr app, Node 24+ and `jq`.

## 0. Is there anything to see

Only docs, specs or tests changed: say "nothing to run", run the gate, stop. A task of several
commits: the full pass on the commit that completes the behavior, and before the PR.

## 1. Start: install into a throwaway Herdr home

```bash
D=$(mktemp -d); mkdir -p "$D/herdr" "$D/home/.config/latveria" "$D/home/.claude" "$D/home/.claude-work" "$D/bin"
inst() { HERDR_APP_HOME="$D/herdr" LATVERIA_STATE="$D/home/.config/latveria" node install.mjs "$@"; }
sum() { awk '{print $1}' | sort | uniq -c; }
inst --dry-run | sum; find "$D" -type f | wc -l    # all "create", and 0 files written
inst | sum; inst | sum                             # all "create", then all "same"
for m in agents files status toast; do HOME="$D/home" herdr-app check "$D/herdr/mods/latveria-$m" 2>&1 | grep -E "^check|rror"; done   # 4x "check passed"
```

## 2. Use it like a person: a session starts, the statusline reports limits

```bash
cp profiles.example.json "$D/home/.config/latveria/profiles.json"
printf '#!/bin/sh\nprintf "%%s\\n" "hc $*" >> "%s/hc.log"\n' "$D" > "$D/bin/hc"; chmod +x "$D/bin/hc"
H="$D/home/.config/latveria/hooks"; Q="$D/home/.cache/latveria"; U=0a1b2c3d-0000-4000-8000-0a1b2c3d4e5f
hook() { env -i HOME="$D/home" PATH="$D/bin:/usr/bin:/bin" HC_TERMINAL_ID=t1 CLAUDE_CONFIG_DIR="$D/home/$1" sh "$H/$2"; echo "exit $?"; }
echo "{\"transcript_path\":\"$D/home/.claude-work/projects/demo/$U.jsonl\",\"cwd\":\"/tmp/demo\"}" | hook .claude-work latveria-label.sh
cat "$D/hc.log"                                    # label t1 latveria.profile=Work, with .transcript and .cwd
limits() { echo "{\"rate_limits\":{\"five_hour\":{\"used_percentage\":$1,\"resets_at\":4102444800},\"seven_day\":{\"used_percentage\":41,\"resets_at\":4102444800}}}"; }
limits 23 | hook .claude latveria-quota.sh; cat "$Q/quota-Personal.json"; echo    # 23 and 41, label and color from the map
```

To see a mod on screen (a layout, color or text change), install for real only with the owner's agreement: `node
install.mjs`, `herdr-app status` (empty `errors`), `herdr-app shot "$D/shot.png"`, and look at the picture.

## 3. Try to break the change (at least three, closest to the diff)

```bash
echo "my edit" >> "$D/herdr/themes/latveria.json"; inst | grep -v ^same; ls "$D/herdr/themes"   # "backup", and a .bak- file with the edit
echo "{" > "$D/home/.config/latveria/installed.json"; inst 2>&1 | grep "not valid JSON"         # refuses, overwrites nothing
: > "$D/hc.log"; echo '{"transcript_path":"/etc/passwd","cwd":"/"}' | hook .claude-work latveria-label.sh; cat "$D/hc.log"   # profile only, no transcript
: > "$D/hc.log"; hook .claude-unknown latveria-label.sh </dev/null; cat "$D/hc.log"             # exit 0, no label: the list shows "?"
limits 5 | hook .claude latveria-quota.sh; echo "not json" | hook .claude latveria-quota.sh; cat "$Q/quota-Personal.json"; echo   # still 23
node scripts/upstream-diff.mjs | grep -E "^(changed|missing|invalid)"                           # any line: Herdr changed an original we cloned
```

For a mod, also cover the cases in its test: no data (`?`), a remote machine that stops answering, a name with spaces
or quotes, a narrow rail. Fakes live in `test/fake/`.

## 4. Stop and report

```bash
rm -rf "${D:?}"
```

Report what you started and saw, the exit code of each gate command, and what this does not cover: the live window,
hover and clicks, macOS banners and their permission, a real remote machine, a real hand-off between two profiles.
