# Release checklist

For the maintainer. Left out of the release zip (`export-ignore`). Tags have no "v". A release is pinned to its tag:
push first, then publish.

## 1. Upstream

- [ ] Latest FoxOne release pulled: `node scripts/pull-foxone.mjs <tag>` (`vendor/VERSION` is the tag).
- [ ] Every patch still applies (the assemble step says which hunk and line if not).
- [ ] Anything we fixed that FoxOne has taken is out of `patches/` and the changelog says so.

## 2. Build

- [ ] `VERSION` bumped and built files rebuilt in one step: `node scripts/assemble.mjs --version <x.y.z>`. The built files' header shows the same number.
- [ ] `node scripts/assemble.mjs`, then `node scripts/check.mjs` (online: also checks `vendor/` against the real release).
      Braces match, built files up to date.
- [ ] Rebuilt `foxone-mica.css` and `userContent.css` committed with the patches.

## 3. Test (Nightly and ESR 153 are the two that are tested properly)

- [ ] Clean profile, full quit, "Clear startup cache" (about:support) before looking.
- [ ] Each mode: FoxOne-Mica, StockMica+, OEM drop-in tabs, a PWAsForFirefox window.
- [ ] Nova on and off where it can be switched.
- [ ] Bookmarks bar floating (`--ut-bookmarks-inflow: 0`) and in flow (`1`).
- [ ] Vertical tabs, extended and collapsed, sidebar on the left and the right.
- [ ] Anything the release touches, on the channel it was reported on (Beta, Release, Developer Edition: only then).
- [ ] Screenshots retaken if a look changed (`assets/`).
- [ ] Split view on Nightly and ESR 153: panes square with no active-pane ring, footer styled. Firefox renames
      things here (162 renamed `split-view-footer` to `address-footer` and moved the ring to a rounded `::after`;
      FoxOne 4.1.3 commits 7ec3fcc, fe39958), so recheck each release.
- [ ] Firn's FoxOne test list, every few releases: https://gist.github.com/Firnschnee/5e6a3742a5b12c3aa8ca246c7c2bf6e4
      (vertical tabs, sidebar and launcher: left, right, left + expand-on-hover, on Nightly and ESR 153/Beta; panel,
      bookmarks bar, find bar, F11; its "intended, not a bug" list and token-rename notes).

## 4. Docs

- [ ] `CHANGELOG.md` has the version in progress; older text cleared (it lives in the GitHub releases).
- [ ] Any new setting is in the table in `docs/foxone-mica.md` (or `docs/stockmica-plus.md`) and in its config file.
- [ ] README: "New in x", the tested-on note, Requirements, known issues.
- [ ] `CLAUDE.md` "Where things stand" and `TODO.md` brought up to date.

## 5. Release notes

- [ ] Draft in the private notes repo (Notes-n-Tools), one line per paragraph, no hard wrapping.
- [ ] Upgrading section: which files to copy, and what to add to a customised config.
- [ ] Tested line: the versions and modes actually checked, and what was not.
- [ ] Credits: plain @mention for code or a direct bug report (re-made in GitHub's editor so the avatar shows),
      markdown link for everyone else.
- [ ] Issues the release closes are linked.

## 6. Publish

- [ ] Push in pieces, in this order, each one checkable on its own (the why is in WORKFLOW.md, "Pushing a release in pieces"):
  - [ ] Tools and Claude's memory (scripts, CLAUDE.md, TODO.md)
  - [ ] `vendor/`
  - [ ] Patches
  - [ ] Configs and docs
  - [ ] Built files (`foxone-mica.css`, `userContent.css`)
  - [ ] `CHANGELOG.md` and `VERSION`, together, last
- [ ] Tag the version (no "v"); publish the release from the tag.
- [ ] Close the issues it fixes. Post upstream issues or PRs for anything FoxOne should take, one idea each.
