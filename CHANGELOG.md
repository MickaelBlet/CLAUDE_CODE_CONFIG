# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.18] - 2026-12-21

### Added
- `skills/tag/SKILL.md`: new step 4 detecting and bumping the project version in tracked version files (`package.json`, `pyproject.toml`, `Cargo.toml`, `.claude-plugin/plugin.json`, `pom.xml`, `CMakeLists.txt`, `VERSION`, etc.) before tagging, without touching dependency versions.
- `skills/tag/SKILL.md`: allow `git ls-files` and `git grep`; ask before overwriting a version that disagrees with the latest tag.
- `skills/commit-gpg/SKILL.md`: "Release commits" exception committing version files and `CHANGELOG.md` together in one `release vX.Y.Z` commit, skipping the separate changelog commit (step 8).
- `skills/gh-release/SKILL.md`: new `/gh-release` skill creating or updating the GitHub release of a semver tag with the matching `CHANGELOG.md` section as notes and a compare link to the previous tag; updates existing CI draft releases instead of duplicating them and asks for confirmation before writing to GitHub.
- `settings.json`: `PreToolUse` and `PostToolUse` hooks on `AskUserQuestion` clearing the progress indicator (OSC `9;4;0`) and emitting an `AskUserQuestion` notification to the parent process TTY.
- `.gitignore`: ignore runtime state directories `cc-plugin-buddy/`, `rm-guard/` and `state/`.

### Changed
- `skills/tag/SKILL.md`: commit bumped version files and `CHANGELOG.md` together in a single `release vX.Y.Z` commit.
- `settings.json`: `Notification` and `PermissionRequest` hooks clear the progress indicator (OSC `9;4;0`) before emitting the notification.

### Fixed
- `skills/tag/SKILL.md`: invoke `/commit-gpg` instead of the nonexistent `/commit` skill.

## [0.1.17] - 2026-11-28

### Changed
- `skills/commit-gpg/SKILL.md`: commit `CHANGELOG.md` in a separate commit after the code commit (new step 8), unstage it from the code commit, and skip it if the code commit fails.

## [0.1.16] - 2026-11-28

### Added
- `statusline-command.sh`: detect terminal width (`$COLUMNS`, then `/dev/tty`, then `tput cols`, fallback `80`, minus a `_margin` of `2`).
- `statusline-command.sh`: `vis_width`, `render`, `flush` and `emit` helpers implementing a flow layout that wraps segments onto a new line when they do not fit.
- `statusline-command.sh`: `_compact` mode used when a single segment exceeds the width — `model` shows only the effort icon, `context` drops token counts, `session_usage` drops absolute reset times.
- `CLAUDE.md`: `Code Language` section requiring code, identifiers, comments and commit messages in English.
- `settings.json`: `modelSettings` entries setting `effortLevel: "medium"` for `claude-opus-5-5` and `effortLevel: "xhigh"` for `claude-fable-5-2`.
- `.gitignore`: ignore `skills/synced/` (skills cache synced by Claude).
- `settings.json`: `UserPromptSubmit` hook writing OSC `9;4;3` (indeterminate progress indicator) to the parent process TTY.
- `skills/commit-gpg/SKILL.md`: rule requiring the co-author name to be exactly `Claude` (no model name/version).

### Changed
- `statusline-command.sh`: `current_dir` and `git_info` left-truncate their text with `…` to fit the terminal width.
- `statusline-command.sh`: force a UTF-8 locale when none is set so character widths are counted correctly.
- `settings.json`: `Notification`, `PermissionRequest` and `Stop` hooks write the OSC 9 sequence to the parent process TTY (`ps -o tty= -p $PPID`) instead of `/dev/tty`, and use `\033` instead of `\e`.
- `settings.json`: `Stop` hook clears the progress indicator (OSC `9;4;0`) before emitting the `Stop` notification.
- `skills/commit-gpg/SKILL.md`: remove `disable-model-invocation: true` so the skill can be invoked by the model.

### Removed
- `skills/commit/SKILL.md`: drop the `/commit` skill (superseded by `/commit-gpg`).

## [0.1.15] - 2026-09-02

### Added
- `statusline-command.sh`: `clock` function rendering a `🕑 HH:MM` powerline segment, appended at the end of the second line (after `git_info`).
- `statusline-command.sh`: `Fable*` cases in `model` (background color `54`, label `Fable`).
- `settings.json`: `tui: "fullscreen"`, `skipDangerousModePermissionPrompt`, `agentPushNotifEnabled`, `defaultMode: "acceptEdits"`.

### Changed
- `settings.json`: change `model` from `"sonnet"` to `"opus"` and `effortLevel` from `"medium"` to `"high"`.
- `settings.json`: `Notification`, `PermissionRequest` and `Stop` hooks now emit an OSC 9 desktop notification (`\e]9;<name>\a`) instead of a plain bell.
- `settings.json`: rename `shell.disable_aliases` to `shell.disableAliases`.

## [0.1.14] - 2026-05-25

### Changed
- `statusline-command.sh`: replace ~10 individual `jq` subprocess calls with a single `mapfile + jq` parse into global variables at startup; parallelize Round 1 `git rev-parse` calls in `git_info` (previously serial subshell calls); replace all `bc` arithmetic in `session_usage` with bash `$(())`.
- `statusline-command.sh`: fix time-display threshold from `100` to `60` for seconds/minutes/hours boundaries in `session_usage`.
- `settings.json`: change `model` from `"opus"` to `"sonnet"` and `effortLevel` from `"low"` to `"medium"`.
- `settings.json`: change `statusLine.refreshInterval` from `1` to `30`.
- `settings.json`: swap hook order — `PreToolUse` (Bash → `rtk hook claude`) now before `Stop` (bell notification).

## [0.1.13] - 2026-05-20

### Added
- `statusline-command.sh`: `fmt_tokens` helper and new `context` function that appends formatted input/output token counts (`fmt_tokens`) next to the context-window percentage segment.
- `settings.json`: `model: "opus"` key.

### Changed
- `README.md`: add `Environment` and `Model` sections (documenting `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE=60` and `model: opus`); correct `statusLine.refreshInterval` from `30` to `1`; expand status-line description (short model labels, token counts, 5h/7d windows, git state); document new `/commit-gpg` skill; drop "signed-style" wording from `/commit` description.
- `CLAUDE.md`: tighten "Response Style" and "Task Delegation" wording; drop the leading `@RTK.md` include; compress the model-selection table.
- `settings.json`: reorder keys so `env` and `permissions` come first and `model` sits before `hooks`; set `statusLine.refreshInterval` back to `1`.
- `statusline-command.sh`: shorten model labels via case (`Opus`, `Sonnet`, `Sonnet(1M)`, `Haiku`); replace `context_length` with `context` (adds token in/out segment); switch separator glyphs from `│`/`` to powerline ``/``; recolor week-usage segment (`bg_week=81`, `fg_week=232`); update `# echo "$input"` debug path to `~/.claude/.test-statusline.json`.
- `README.md.d/images/generate_images/my-config.html`: widen welcome/statusline frame to 80 columns; replace `body` `linear-gradient` background with solid `#181818`; refresh statusline preview to match new `statusline-command.sh` glyphs and the `Opus` short label with the token-count segment.
- `README.md.d/images/my-config.png`: regenerate to match the updated HTML.

### Removed
- `statusline-command.sh`: drop the `session_usage` fallback that toggled `statusLine.refreshInterval` between 1 and 30 via `jq` to force a refresh when rate-limit info was missing.

### Fixed
- `.gitignore`: ignore `jobs/` and `daemon*` local artifacts.

## [0.1.12] - 2026-05-19

### Changed
- `README.md.d/images/generate_images/html_to_png.py`: pass `--default-background-color=00000000` to render with a transparent background; drop the commented-out `--disable-gpu` / `--no-sandbox` flags.
- `README.md.d/images/generate_images/my-config.html`: remove the `background-color: #000000` on `body` so the preview renders transparent.
- `README.md.d/images/my-config.png`: regenerate with the transparent background.

## [0.1.11] - 2026-05-19

### Added
- `CLAUDE.md`: new "Task Delegation" section describing when to spawn subagents, model tiering (Haiku/Sonnet/Opus), tier-escalation rule, and parent ownership of final output.
- `settings.json`: add `env` block setting `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE=60`.

### Changed
- `skills/commit-gpg/SKILL.md`: add `disable-model-invocation: true` and `allowed-tools` frontmatter restricting auto-invocation and tool scope.
- `skills/commit/SKILL.md`: add `user-invocable: false` frontmatter to hide it from user-invocable skills.
- `CLAUDE.md`: reformat "Task Delegation" — convert don't-spawn clauses to a bulleted list, promote model tiering to a `## Model Selection` subsection with a Markdown table; title-case the "Response Style" heading.
- `skills/tag/SKILL.md`: add `allowed-tools` frontmatter restricting tool scope to the git/ls/date commands the skill actually uses.

## [0.1.10] - 2026-05-18

### Changed
- `skills/commit-gpg/SKILL.md`: drop the `echo; echo '[press enter to close]'; read` tail from the `xterm -e` example so the terminal closes immediately after the commit completes.

## [0.1.9] - 2026-05-16

### Added
- `skills/commit-gpg/SKILL.md`: new `/commit-gpg` skill that mirrors `/commit` but wraps the signed commit in `xterm -e bash -c` with `GPG_TTY=$(tty)` and `gpg.pinentry-mode=loopback` so `pinentry-tty` can prompt for the GPG passphrase.

### Changed
- `skills/commit/SKILL.md`, `skills/commit-gpg/SKILL.md`: require explicit verification of `CHANGELOG.md` `[Unreleased]` against the diff before staging, with an explicit bypass clause for purely non-functional changes.

## [0.1.8] - 2026-05-14

### Added
- `README.md`: full configuration reference covering `settings.json` (permissions, hooks, statusline, behavior flags) and per-skill usage for `/code`, `/commit`, `/tag`, `/review`, and `/security-review`.

### Changed
- `README.md.d/images/generate_images/html_to_png.py`: render at `SCALE = 3` with `--force-device-scale-factor=3` and `--hide-scrollbars`; save the cropped output with `optimize=True`.
- `README.md.d/images/generate_images/my-config.html`: drop preview font-size from 19px to 17px, widen the welcome frame, and add a `📊 10%` context segment with `│`-separated session/week timestamps.
- `README.md.d/images/my-config.png`: regenerate the preview at the new resolution and HTML layout.
- `settings.json`: reorder keys so `permissions` comes first and behavior flags are grouped together.
- `statusline-command.sh`: in `session_usage`, append an absolute `│<HHhMM>` / `│<weekday HHhMM>` suffix to the session-window timestamp on all three branches; fix the hour-branch minutes calculation by capturing `timestamp_m` before dividing.

### Fixed
- `settings.json`: guard `Notification`, `PermissionRequest`, and `Stop` bell hooks with `[ -w /dev/tty ] && printf '\a' > /dev/tty || true` so they no-op when `/dev/tty` is not writable.
- `skills/tag/SKILL.md`: drop the `v` prefix from the release heading example (`## [X.Y.Z] - YYYY-MM-DD` instead of `## [vX.Y.Z] - YYYY-MM-DD`).

## [0.1.7] - 2026-05-12

### Added
- `THIRD.md`: document third-party runtime and installer dependencies.

### Changed
- Move `README.md.d/generate_images/` assets under `README.md.d/images/generate_images/` (fonts, `html_to_png.py`, `my-config.html`).
- `README.md.d/images/generate_images/html_to_png.py`: write PNGs to parent `images/` directory via `output_path`.
- `settings.json`: add `"awaySummaryEnabled": false`.

## [0.1.6] - 2026-05-10

### Fixed
- `settings.json`: replace `tput bel &` with `printf '\a' > /dev/tty` in `Notification`, `PermissionRequest`, and `Stop` hooks so the bell rings reliably regardless of stdout redirection.

## [0.1.5] - 2026-05-10

### Changed
- `skills/tag/SKILL.md`: accept `patch` (default), `minor`, `major`, or explicit `x.y.z`; auto-detect latest `vX.Y.Z` tag and bump accordingly.
- `skills/tag/SKILL.md`: forbid Conventional Commits prefixes in the changelog release commit subject (use plain `release vX.Y.Z`).

## [0.1.4] - 2026-05-10

### Changed
- `install.sh`: pipe `N\ny\n` into `rtk init -g` with explicit `PATH="$HOME/.local/bin:$PATH"` to avoid interactive prompts.
- `.gitignore`: ignore `RTK.md` and split the previously merged `todos/RTK.md` line.

### Removed
- `RTK.md`: untrack from the repo (file kept locally).

## [0.1.3] - 2026-05-10

### Fixed
- `README.md.d/generate_images/my-config.html`: extend gray border styling to include `yolo` text after the `/` slash indicator.
- `README.md.d/images/my-config.png`: regenerate to reflect the HTML fix.

## [0.1.2] - 2026-05-10

### Added
- `.gitignore`: ignore local Claude state, caches, sessions, plugins, and `hooks/rtk-rewrite.sh` / `hooks/.rtk-hook.sha256`.
- `install.sh`: run `rtk init -g` after installing RTK to provision the global hook.

### Changed
- `install.sh`: pipe the Claude installer to `bash` instead of `sh`.
- `settings.json`: replace the local `rtk-rewrite.sh` PreToolUse hook with `rtk hook claude`; switch the Stop hook to `tput bel &`.

### Removed
- `hooks/rtk-rewrite.sh`: delete the in-repo hook (now provided by `rtk hook claude`).
- `config/notification_states.json`: drop tracked notification state file (now gitignored).
- `settings.json`: remove the `Bash(xterm -T commit *)` permission entry.

## [0.1.1] - 2026-05-10

### Changed
- `skills/tag/SKILL.md`: stop inserting an empty `## [Unreleased]` section after promoting it to a release; leave the file without an `[Unreleased]` heading until new entries land.
- `skills/commit/SKILL.md`: recreate a `## [Unreleased]` section at the top of `CHANGELOG.md` when missing (e.g. right after a release).

## [0.1.0] - 2026-05-10

### Added
- `CHANGELOG.md` following Keep a Changelog format.
- `skills/tag/SKILL.md`: new `/tag` skill creating annotated `vX.Y.Z` git tags and promoting `[Unreleased]` to a dated release section in `CHANGELOG.md`.
- `CLAUDE.md`, `RTK.md`: global instructions for terse responses and RTK proxy usage.
- `LICENSE`, `README.md`: project license and overview.
- `README.md.d/`: image-generation assets (DejaVuSansMono Nerd Font files, `html_to_png.py`, `my-config.html`, `my-config.png`).
- `config/notification_states.json`: notification state configuration.
- `hooks/rtk-rewrite.sh`: hook rewriting commands through the `rtk` proxy.
- `install.sh`: installer script.
- `settings.json`: Claude Code settings (permissions, hooks, statusline).
- `skills/code/SKILL.md`: `/code` skill launching VS Code in the current folder.
- `skills/commit/SKILL.md`: `/commit` skill creating commits with Co-Authored-By trailer.
- `skills/review/SKILL.md`: `/review` skill for code review.
- `statusline-command.sh`: custom statusline script.

### Changed
- `skills/commit/SKILL.md`: rewrite `/commit` to stage explicit files and run `git commit` with Co-Authored-By trailer (HEREDOC), including `CHANGELOG.md` updates.
- `skills/commit/SKILL.md`: forbid Conventional Commits prefixes (`feat:`, `fix:`, `chore:`, etc.) in commit subjects.
- `settings.json`: bump `statusLine.refreshInterval` from 1 to 30.

### Removed
- `statusline-command.sh`: drop redundant `rm -rf "$tmp"` calls in `session_usage`.

[Unreleased]: https://github.com/MickaelBlet/CLAUDE_CODE_CONFIG/compare/v0.1.18...HEAD
[0.1.18]: https://github.com/MickaelBlet/CLAUDE_CODE_CONFIG/compare/v0.1.17...v0.1.18
[0.1.17]: https://github.com/MickaelBlet/CLAUDE_CODE_CONFIG/compare/v0.1.16...v0.1.17
[0.1.16]: https://github.com/MickaelBlet/CLAUDE_CODE_CONFIG/compare/v0.1.15...v0.1.16
[0.1.15]: https://github.com/MickaelBlet/CLAUDE_CODE_CONFIG/compare/v0.1.14...v0.1.15
[0.1.14]: https://github.com/MickaelBlet/CLAUDE_CODE_CONFIG/compare/v0.1.13...v0.1.14
[0.1.13]: https://github.com/MickaelBlet/CLAUDE_CODE_CONFIG/compare/v0.1.12...v0.1.13
[0.1.12]: https://github.com/MickaelBlet/CLAUDE_CODE_CONFIG/compare/v0.1.11...v0.1.12
[0.1.11]: https://github.com/MickaelBlet/CLAUDE_CODE_CONFIG/compare/v0.1.10...v0.1.11
[0.1.10]: https://github.com/MickaelBlet/CLAUDE_CODE_CONFIG/compare/v0.1.9...v0.1.10
[0.1.9]: https://github.com/MickaelBlet/CLAUDE_CODE_CONFIG/compare/v0.1.8...v0.1.9
[0.1.8]: https://github.com/MickaelBlet/CLAUDE_CODE_CONFIG/compare/v0.1.7...v0.1.8
[0.1.7]: https://github.com/MickaelBlet/CLAUDE_CODE_CONFIG/compare/v0.1.6...v0.1.7
[0.1.6]: https://github.com/MickaelBlet/CLAUDE_CODE_CONFIG/compare/v0.1.5...v0.1.6
[0.1.5]: https://github.com/MickaelBlet/CLAUDE_CODE_CONFIG/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/MickaelBlet/CLAUDE_CODE_CONFIG/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/MickaelBlet/CLAUDE_CODE_CONFIG/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/MickaelBlet/CLAUDE_CODE_CONFIG/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/MickaelBlet/CLAUDE_CODE_CONFIG/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/MickaelBlet/CLAUDE_CODE_CONFIG/releases/tag/v0.1.0
