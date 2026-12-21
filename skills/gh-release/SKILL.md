---
name: gh-release
description: Create or update a GitHub release for a semver tag, using the matching CHANGELOG.md section as release notes. Use when the user types /gh-release.
allowed-tools: Bash(git tag *) Bash(git ls-remote *) Bash(git status) Bash(git log *) Bash(gh release view *) Bash(gh release list *) Bash(gh run list *) Bash(gh auth status) Bash(ls CHANGELOG.md)
---

# /gh-release

Publish the GitHub release of a tag with notes taken from `CHANGELOG.md`. Works alongside CI that already creates a draft release on tag push (e.g. tauri-action `releaseDraft: true`): the existing release is updated, not duplicated.

## Arguments

- Optional tag `x.y.z` / `vx.y.z`. Default: latest semver tag (`git tag -l 'v*.*.*' --sort=-v:refname | head -n1`).
- Optional flags: `--draft` (keep/create as draft), `--prerelease`.

If the argument is malformed, ask once.

## Steps

1. Normalize the tag to `vX.Y.Z`. Run in parallel:
   - `gh auth status` (stop and tell the user to run `! gh auth login` if not logged in)
   - `git tag -l vX.Y.Z` (stop if the tag does not exist locally; suggest `/tag`)
   - `git ls-remote --tags origin vX.Y.Z` (tag pushed?)
   - `gh release view vX.Y.Z --json name,isDraft,isPrerelease,body,assets,url` (existing release?)
   - `ls CHANGELOG.md`
2. If the tag is not on `origin`, stop and tell the user to push it: `git push origin <branch> vX.Y.Z`. Never push it yourself.
3. Build the notes:
   - If `CHANGELOG.md` exists, extract the body of `## [X.Y.Z] ...` up to the next `## [` heading (exclude the heading itself and trailing link references). Example:
     ```
     awk -v v="X.Y.Z" '$0 ~ "^## \\[" v "\\]" {f=1; next} f && /^## \[/ {exit} f' CHANGELOG.md
     ```
   - If the section is missing or empty, stop and report it (suggest `/tag`). Without a changelog, fall back to `gh release ... --generate-notes`.
   - Append a compare link: `**Full changelog**: https://github.com/<owner>/<repo>/compare/vPREV...vX.Y.Z` (`vPREV` = previous semver tag; `gh repo view --json nameWithOwner -q .nameWithOwner`). Skip it for the first release.
   - Write the notes to a file in the session scratchpad directory, not `/tmp`.
4. Title: keep the existing release's title if there is one, otherwise `<Repo name> vX.Y.Z` if prior releases use that pattern (`gh release list -L 3`), else `vX.Y.Z`.
5. Show the user: tag, title, draft/prerelease state, the notes, and (if a release exists) its current asset list. If a CI run for the tag is still in progress (`gh run list --branch vX.Y.Z -L 3`), say so — assets may still be uploading.
6. Ask for confirmation before writing anything to GitHub (it is public and outward-facing).
7. Apply:
   - Release exists: `gh release edit vX.Y.Z --title "<title>" --notes-file <file>` plus `--draft=false` unless `--draft` was given, and `--prerelease` if asked.
   - No release: `gh release create vX.Y.Z --verify-tag --title "<title>" --notes-file <file>` plus `--draft` / `--prerelease` if asked.
8. Verify with `gh release view vX.Y.Z --json url,isDraft,assets` and report the URL, state and asset names.

## Rules

- Never create, move or push tags; never use `--force` / delete releases.
- Never publish (un-draft) while a CI run for the tag is still in progress unless the user confirms explicitly.
- Never overwrite a non-empty release body that does not come from the changelog without showing the diff and asking.
- Notes come from the changelog verbatim: do not rewrite, summarize or translate them.
- No AI attribution in release notes.
