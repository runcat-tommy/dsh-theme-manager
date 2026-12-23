# Changelog

## 2.0.0 (2026-12-23)

### Release

- npm: `dsh-theme-manager@2.0.0`
- GitHub: https://github.com/runcat-tommy/dsh-theme-manager

### Changed

- **DeepSeek Harness 0.3 support**: added `engines.dsh: ^0.3.0-rc.4` and moved all five client host peers to the same line; 2.0.0 drops the 0.1.x / 0.2.x claims.
- **Theme token audit**: replaced the removed `--dsw-alias-font-family` with `--dsw-font-family`; dropped the obsolete `--dsw-specific-sidebar-nav-item-hover` override, letting the host's current `--dsw-alias-interactive-bg-hover` handle the sidebar hover. The remaining tokens registered by 2.0.0 are still assigned by the 0.3.0-rc.4 theme package.
- Verified theme registration, Settings-page reads, update endpoints and the revised tokens on a real 0.3.0-rc.4 host. Plugin version is now `2.0.0`.

## 1.3.1 (2026-10-16)

### Fixed

- **The package declared no host requirement at all, so the marketplace could only read it as `unknown`**: there were no `peerDependencies`, and the market's verdict only considers three kinds of declaration — `engines.dsh`, plus any `peerDependencies` entry that is both in the **host package inventory** and matches `@deepseek-ai/dsh*` (`deriveHostCompatibility` in `dshmarket/lib/discovery-compatibility.js`). With none of them, the plugin cannot say "I support 0.2.x".
  - Added 5 host peers — exactly the packages `dsh.client.inject` already lists: `@deepseek-ai/dsh-client-runtime` / `dsh-client-locale` / `dsh-client-ui-slots` / `dsh-client-ui-settings` / `dsh-client-ui-theme`, all ranged **`^0.1.0-rc.6 || ^0.2.0-rc.1`**.
  - Why two segments instead of `^0.2.0-rc.1` alone: declaring only 0.2.x would mark users still on a 0.1.x host as `incompatible`. The two-segment range covers `0.1.0-rc.6` / `0.1.0-rc.8` / `0.1.1-rc.2` / `0.2.0-rc.2` / `0.2.1-alpha.4`. **If the two lines ever cannot coexist, 0.2.x wins and 0.1.x is dropped.**

### Changed

- Version 1.3.0 → 1.3.1 (metadata fix, patch)
- `PLUGIN_VERSION` in `lib/client.js` now reads `1.3.1` (no other logic change)
- Both READMEs now state the requirement as "**0.1.0-rc.6+ or 0.2.x**" instead of "`dsh web 0.1.0-rc.6` or newer"

### Release

- npm: `dsh-theme-manager@1.3.1`
- GitHub: https://github.com/runcat-tommy/dsh-theme-manager

## 1.3.0 (2026-09-03)

### Added

- **7 high-contrast themes**: new layer-1 category "High Contrast" — bold complementary / high-saturation pairings (a near-black or near-white neutral base carries the UI while loud accents hit buttons and highlights): Black & Gold, Red & Black, Yellow & Black, Pink & Black, Acid Green, Teal & Orange (6 dark-base) + Mondrian (light-base, primary red-yellow-blue blocks)
- Built-in styles: 51 → 58 (light-base 36 → 37, dark-base 15 → 21)

### Fixed

- The "High Contrast" category was missing from the layer-1 navigation (styles registered but the CATEGORIES list had no entry) — added the `contrast` row
- `test/integrity-check.mjs` now asserts every style category exists in CATEGORIES (prevents registered-but-unreachable themes)

### Changed

- Version 1.2.0 → 1.3.0 (feature, minor)
- package.json description and both README style tables / roadmap updated

### Release

- Source: https://github.com/runcat-tommy/dsh-theme-manager
- npm: https://www.npmjs.com/package/dsh-theme-manager

## 1.2.0 (2026-09-01)

### Added

- **8 developer themes**: new layer-1 category "Developer" — faithful dark themes from official palettes: Catppuccin Mocha, Dracula, Tokyo Night, Nord, Gruvbox, One Dark, Solarized Dark, Ayu Mirage
- **2 Chinese classics**: Blue-and-white Porcelain (white glaze · cobalt blue · gilded accents) and Dunhuang Flying Apsaras (mural ochre-red · malachite green · lapis · earth yellow)
- **DeepSeek Deep Blue**: custom palette built on the DeepSeek brand color #4D6BFE, under General
- Built-in styles: 40 → 51 (light-base 33 → 36, dark-base 7 → 15)

### Changed

- Version 1.1.0 → 1.2.0 (feature, minor)
- package.json description and both README style tables updated

### Release

- Source: https://github.com/runcat-tommy/dsh-theme-manager
- npm: https://www.npmjs.com/package/dsh-theme-manager

## 1.1.0 (2026-09-01)

### Added

- **Update reminders**: checks npm for a newer version on boot and every 6 hours; a one-time toast and a persistent pill appear bottom-right
- **One-click update**: the dialog shows the version diff and changelog; npm installs pin `dsh-theme-manager@<version>`, GitHub installs resolve the latest commit and pin its SHA; progress and the install log stream live
- **Ignore / remind later**: ignore this version (no more reminders, restorable from settings) or snooze for 24 hours
- **Restart & verification**: one-click restart where auto-restart is allowed (port-ready helper + detached relaunch); on boot the pending target version is verified — success is announced, failure surfaces retry / rollback
- **Rollback**: the previous install source is recorded automatically; go back to the previous version in one click
- **Host half** (`lib/index.js`): updater routes `info / update / rollback / restart` (loopback + Origin checked; spec whitelist allows only dsh-theme-manager itself)
- Settings page footer: plugin version row with check / update / ignore / ignored-version management / failed-update warnings
- Added `test/` (host route-guard tests + client smoke test)

### Changed

- Version 0.2.0 → 1.1.0 (major version line: Theme Manager enters the 1.x stable line; feature bump)
- Built-in styles remain at 40

### Release

- Source: https://github.com/runcat-tommy/dsh-theme-manager
- npm: https://www.npmjs.com/package/dsh-theme-manager

## 0.2.0 (2026-08-28)

### Added

- **Flag series: 20 national flags** — new layer-1 category "Flags" covering USA, China, Germany, Japan, India, UK, France, Italy, Canada, Brazil, Russia, South Korea, Mexico, Australia, Spain, Indonesia, Turkey, Netherlands, Saudi Arabia and Switzerland
- Two-color flags (Japan, Indonesia, Saudi Arabia, Switzerland, …) are handled by the `flagSpec()` generator: every surface layer / label / border / state color is derived from the flag's signature colors by tinting and shading
- Bilingual copy and both README style tables updated

### Changed

- Built-in styles: 20 → 40 (20 culture / scene + 20 flags)

## 0.1.0 (2026-08-28)

### Added

- Two-level theme manager: pick a culture / scene first, then a concrete style
- Initial 20 culture / scene styles (China 5 · Japan 5 · Festivals 3 · General 7, incl. 7 dark-base)
- Real themes registered through the `theme` service (`--dsw-alias-*` tokens); live switching, localStorage persistence, zh / en locale
- `palette()` compact-spec builder: ~30 core colors expand into the full token map

### Release

- Source: https://github.com/runcat-tommy/dsh-theme-manager
- npm: https://www.npmjs.com/package/dsh-theme-manager
