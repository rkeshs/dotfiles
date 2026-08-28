# Dotfiles

My personal Zed configuration for macOS, with a VS Code-style workflow.
Snapshot taken on 2026-08-28 with Zed 1.17.2.

## Included

- `zed/settings.json`: the complete user settings file, including JSONC comments.
- `zed/keymap.json`: custom keyboard bindings layered on Zed's VS Code keymap.

The snapshot keeps separate staged/unstaged Git groups, a left-hand project/Git
sidebar, sticky scroll, diagnostic badges, signature help, and format-on-save.
Inlay hints are disabled. The custom `cmd-w` binding closes the active editor
item without closing pinned tabs; the window stays open when no tabs remain.

These are copies, not symlinks. Changes made in Zed are not automatically synced
to this repository, and cloning this repository does not change a live setup.

## Restore on macOS

Install Zed, the fonts, and the extensions listed below. Quit Zed before replacing
its configuration. From the root of this repository, run:

```sh
mkdir -p "$HOME/.config/zed" "$HOME/.config/zed-backups"
zed_backup_dir=$(mktemp -d "$HOME/.config/zed-backups/restore.XXXXXX")
for zed_file in settings.json keymap.json; do
  if [ -e "$HOME/.config/zed/$zed_file" ]; then
    cp -p "$HOME/.config/zed/$zed_file" "$zed_backup_dir/$zed_file"
  fi
done
printf 'Existing settings backed up to: %s\n' "$zed_backup_dir"
cp -i zed/settings.json "$HOME/.config/zed/settings.json"
cp -i zed/keymap.json "$HOME/.config/zed/keymap.json"
```

The final two commands ask before overwriting existing files. Reopen Zed after
copying. Sign in to any agent services separately; credentials are not included.

This configuration is Mac-oriented, including `cmd-w` and the font choices.
Adapt shortcuts and unavailable fonts before using it on another OS.

## Fonts and themes

- Editor: `Menlo` (available on macOS).
- Terminal: `JetBrainsMonoNL Nerd Font Mono` (install separately).
- UI: `.ZedSans` (Zed's bundled font).
- Theme: `Fleet Light` / `Fleet Dark`, following the system appearance.
- Icons: `Zed (Default)`.

Install **Fleet Themes** to restore the selected light and dark themes.

## Extensions

Install these through Zed's Extensions view. Versions record the original
snapshot, not a requirement to downgrade or a promise of reproducible installs.

| Extension | ID | Snapshot version |
| --- | --- | --- |
| Astro | `astro` | 0.2.0 |
| Dockerfile | `dockerfile` | 0.3.0 |
| Fleet Themes | `fleet-themes` | 1.2.0 |
| Git Firefly | `git-firefly` | 0.1.9 |
| HTML | `html` | 0.3.1 |
| Oxc | `oxc` | 0.4.7 |

The agent server registry entries for `claude-acp` and `codex-acp` are preserved.
Their authentication and downloaded runtimes are not part of this repository.

## Security and scope

This is a public repository. It contains configuration only, not prompt
databases, chat history, credentials, logs, caches, session state, downloaded
extensions, fonts, or project-local `.zed` settings. Skills from `~/.agents` are
not included.

The settings preserve `session.trust_all_worktrees: true` from my local setup.
This bypasses individual worktree trust prompts. Review that choice before
restoring; use `false` if you want to approve unfamiliar projects individually.

The root `.gitignore` is an allowlist for the four intended repository files.
It helps avoid accidental additions, but does not detect secrets placed inside
an allowed file. Review all changes before publishing.

## Update the snapshot

From this repository's root:

```sh
cp "$HOME/.config/zed/settings.json" zed/settings.json
cp "$HOME/.config/zed/keymap.json" zed/keymap.json
git diff -- zed/settings.json zed/keymap.json
```

Check the diff for credentials, private URLs, and machine-specific paths before
committing or pushing. This repository does not automatically stage changes.
