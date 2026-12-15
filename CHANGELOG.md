# Changelog

This file covers the version in progress. When a release is cut, the highlights go into the GitHub release notes and
this file is cleared for the next version. Older versions live in their GitHub releases.

The settings and each flavour are documented in [docs/](https://github.com/snkiz/FoxMica/tree/main/docs) on GitHub. The folder is left out of the release zip.

## 1.1.4, built on FoxOne 4.1.4

FoxMica's version now follows FoxOne's: FoxOne 4.1.4 gives FoxMica 1.1.4.

### Upgrading (breaking)

Copy all six files again. If you keep your own `foxmica-config.css`, remove `--uc-urlbar-icons-reveal`,
`--uc-container-line-top` and `--uc-hide-nav-buttons`: FoxOne 4.1 removed them and they do nothing now. Your
`--ut-hover-delay` and `--ut-hide-delay` still work.

### Changed

- **Built on FoxOne 4.1.4** (#47). FoxOne regrouped its settings block, so the two patches that trim it were rebuilt.
  `patches/userChrome/10-strip-config.patch`, `patches/userContent/10-shared-config.patch`.
- **Settings FoxOne 4.1 removed are gone** (#48). The bookmarks bar and nav buttons read FoxOne's new
  `--uc-hover-reveal-delay`; FoxMica's `--ut-hover-delay` drives it. The nav buttons keep their hide delay, which FoxOne
  has no setting for. Patches 28, 32 and 42.
- **Patch cleanup** (#49, #50). Patch 37's ESR 153 sidebar margin was already FoxOne's. Patch 27 drops two widths
  FoxOne no longer reads; the rest stays, because FoxMica sizes its buttons from the bar height, not Firefox's density.
- **New light palette** (#51): steel blue on neutral greys, borrowed from Magrathea, instead of Gruvbox Light.
  `foxmica-config.css`.
- **The sidebar, Library and edit-bookmark trees follow the palette.** FoxOne writes its Gruvbox amber into those rules
  as fixed colours; they now read the palette variables (tested: tree rows can read them). This is the orange ring on
  the selected bookmark. `patches/userChrome/60-palette-literals.patch`.
- **about:blank** matches FoxMica's base colour in both schemes. `patches/userContent/10-shared-config.patch`.
- **Audio badge** (#53): on pinned tabs and the collapsed vertical strip it uses the puzzle colour, which is readable
  on the bar; on normal tabs the hover plate is the puzzle colour and hugs the glyph.
  `patches/userChrome/54-audio-badge.css`.
- **Light mode: toolbar icons at full strength** (may be revisited). Firefox draws them 31% see-through in light mode, which let Mica
  tint them pale purple. They now use the palette text colour. `patches/userChrome/56-light-icons.css`.
- **Light mode: the puzzle button (and everything that follows its colour) uses the accent.** The lighter hover
  colour is only needed for contrast on the dark bar. `foxmica-config.css`.

### Docs

- README: optional `widget.windows.mica.toplevel-backdrop` = 2 (acrylic). Worth it in dark mode, where Windows draws
  Mica nearly opaque. Window-effect tools such as Windhawk's Translucent Windows override it.
