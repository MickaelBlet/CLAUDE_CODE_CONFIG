---
name: tag
description: Bump project version files, update CHANGELOG.md if it exists, and create an annotated git tag with a semantic version (x.y.z). Use when the user types /tag.
allowed-tools: Bash(git add *) Bash(git commit *) Bash(git tag *) Bash(git status) Bash(git tag -l) Bash(git ls-files *) Bash(git grep *) Bash(ls CHANGELOG.md) Bash(date)
---

# /tag

Create a semver git tag. Before tagging, bump the version in the project's version files and, if `CHANGELOG.md` exists, promote `[Unreleased]` to the new version with today's date. If any file was modified, commit them together via the `/commit-gpg` skill (release commit exception) before tagging.

## Arguments

The user supplies either:
- An explicit version `x.y.z` (optionally `vx.y.z`), or
- A bump level: `patch` (default if no argument), `minor`, or `major`.

If the argument is missing, default to `patch`. If malformed (neither a semver nor a known bump level), ask once.

## Steps

1. Resolve the target version:
   - Detect the latest semver tag with `git tag -l 'v*.*.*' --sort=-v:refname | head -n1` (fallback to `v0.0.0` if none). Call it `vPREV`.
   - If the argument matches `^v?\d+\.\d+\.\d+$`, normalize to `vX.Y.Z`.
   - Otherwise, treat it as a bump level (`patch` | `minor` | `major`; default `patch`). Increment the appropriate component of `vPREV`, resetting lower components to `0`, and normalize to `vX.Y.Z`.
2. Run in parallel:
   - `git status`
   - `git tag -l` to confirm the tag does not already exist
   - `ls CHANGELOG.md` (at repo root) to detect a changelog
   - `git ls-files` to list tracked files for version-file detection
3. If the tag already exists, stop and report it.
4. Bump version files:
   - Detect tracked version files among (any depth, skip vendored dirs like `node_modules/`, `vendor/`, `third_party/`):
     - `package.json` (`"version"`), `package-lock.json` (root `"version"` and `packages[""].version` only)
     - `pyproject.toml` (`[project]` or `[tool.poetry]` `version`), `setup.py` / `setup.cfg` (`version=`), `__init__.py` / `_version.py` (`__version__`)
     - `Cargo.toml` (`[package]` `version`; also `Cargo.lock` entry for the crate itself)
     - `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `manifest.json` (`"version"`)
     - `Chart.yaml` (`version`/`appVersion` only if it equals the previous version), `pom.xml` (project `<version>`), `build.gradle(.kts)` / `gradle.properties` (`version`)
     - `CMakeLists.txt` (`project(... VERSION x.y.z)`), `meson.build` (`version:`)
     - `VERSION`, `version.txt`, `version.h` / `*_VERSION` macros
   - Also run `git grep -nF "<PREV>"` (without `v`) to spot other files holding the project version; only bump ones that clearly represent this project's own version.
   - Replace the project's version with `X.Y.Z` (keep each file's existing format, e.g. no `v` prefix if absent). Update split macros (`MAJOR`/`MINOR`/`PATCH`) consistently.
   - Never touch dependency versions, lockfile entries of other packages, or unrelated occurrences of the same string.
   - If no version file is found, skip this step silently.
   - List the bumped files (path + old → new) in the final report.
5. If `CHANGELOG.md` exists at repo root:
   - Get today's date with `date +%Y-%m-%d`.
   - Replace the `## [Unreleased]` heading with `## [X.Y.Z] - YYYY-MM-DD`. Do NOT add a fresh empty `## [Unreleased]` section above it — leave the file without an `[Unreleased]` heading until new entries are actually added.
   - Match the existing changelog format (Keep a Changelog conventions if used: `Added` / `Changed` / `Fixed` / `Removed`).
   - Always add/update the link references at the bottom of the file: rename the existing `[Unreleased]` link to `[X.Y.Z]` (pointing to `vPREV...vX.Y.Z`) and insert a new `[Unreleased]: .../compare/vX.Y.Z...HEAD` line above it. If no link section exists yet, append both links.
6. If any file was modified in steps 4–5, invoke the `/commit-gpg` skill (release commit exception) to stage exactly those files and commit them in a single commit with a message like `release vX.Y.Z` (no Conventional Commits prefix such as `chore:` / `feat:` / `fix:`).
7. Create the annotated tag on HEAD:
   ```
   git tag -a vX.Y.Z -m "Release vX.Y.Z"
   ```
8. Report the created tag and bumped files, and remind the user it is local — push with `git push origin vX.Y.Z` when ready (do not push automatically).

## Rules

- Never push the tag automatically.
- Never overwrite an existing tag (no `-f`).
- Only update CHANGELOG.md if it exists at the repo root; do not create one.
- Never create version files; only bump existing ones.
- Only invoke `/commit-gpg` when files were actually modified; stage only the release files (version files + CHANGELOG.md).
- Tag must be annotated (`-a`), not lightweight.
- Commit subject for the release must be a plain imperative sentence — no Conventional Commits prefixes (`feat:`, `fix:`, `chore:`, `docs:`, `refactor:`, etc.).
- If the working tree has unrelated uncommitted changes, ask before proceeding.
- If a version file's current version disagrees with `vPREV`, report the mismatch and ask before overwriting.
