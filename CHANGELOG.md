# Changelog

## Platinum Global Menu

Changes since KDE Global Menu 1.1.3, up to 2026-12-01:

- Gave the widget its own ID and name, so it can be installed next to KDE's widget or the original project.
- Reopening an app's menu works again, and an empty menu can't leave the bar stuck.
- Submenu updates no longer rebuild the whole menu bar.
- Menus that load late show "Loading…" until they're ready.
- Windows opening or closing in the background no longer close an open menu.
- Old replies from an app can't replace newer menu contents.
- Menu items that reuse an ID don't keep the old item's settings or icon.
- Search ignores the hidden shortcut markers in names, shows up to 50 results and no longer freezes with lots of matches.
- Moving between long menus is much faster.
- Go opens folders in a new Dolphin window when Dolphin is the default file manager.
- The systemd check has a time limit and no longer fills the journal.
- Firefox's Bookmarks and History folders no longer close the menu. Firefox renumbers its whole menu when it fills a folder, and the widget now keeps the items it already has instead of rebuilding the bar.
- Empty folders stay folders and show a greyed out "(Empty)" ("(Vide)" in French) instead of closing right after "Loading…".
- After Firefox renumbers its menu, only the menus you can see are reloaded. Other folders update when you open or search them, so it doesn't slow down the more folders you open.
- Fixed a bunch of edge cases found in more audits: menus that could get stuck on old items when Firefox renumbers while they load, Search retrying a broken folder forever, and big menus freezing for seconds when their order changes (now well under a tenth of a second).

### Known issues

- The desktop menu can show for a moment when you switch apps.

The original project's installer, packages, workflows, docs and screenshots aren't included, because they weren't made for this version.

## KDE Global Menu (original changelog)

### [1.1.3]

#### Fixed

- Prevent stale Wayland search results after applications dynamically remove submenu actions.
- Preserve submenu contents when switching between full and compact representations.
- Prevent hover navigation from executing direct application commands.
- Wrap and mirror keyboard navigation correctly for right-to-left layouts.
- Require Plasma 6.5, the first supported applet-build API baseline.
- Complete French translations for fallback actions, dialogs, and configuration labels.

#### Testing

- Add controller lifecycle, disabled-action, RTL, installer preflight, and process-locale tests.
- Add independent Debian, Fedora, Enterprise Linux, Arch, and openSUSE compatibility jobs.
- Validate the public package install, dependency closure, native discovery, translation catalog, and uninstall paths.

### [1.1.2]

#### Fixed

- Install KDE translation catalogs for the desktop fallback and Wayland menu search.
- Follow the user's existing locale automatically without a separate language setting.
- Add initial French translations for the fallback menus and search labels.

#### Testing

- Add translation catalog syntax and installation regression coverage.

### [1.1.1]

#### Fixed

- Restart Plasma Shell through the managed user service when available, avoiding a kill-first shell restart that can leave an empty desktop.
- Added Close Window for unsupported applications through LibTaskManager's supported active-task API.
- Added confirmed Force Quit Window using KWin's interactive kill-window action.
- Disable window actions when no active window or supported operation is available.

#### Testing

- Added restart-action and active-window action regression coverage.
- Added live X11+D-Bus Plasma loader validation for the updated plugin.

### [1.1.0]

#### Added

- Reworked the desktop fallback around the requested File, Edit, View, Go, Tools, Settings, and Help actions from issue #14.
- Added a native-style Create New submenu for folders, text files, HTML files, URL links, file or directory links, and application launchers.
- Added Plasma session actions for shell restart, screen locking, logout prompting, desktop peeking, Overview, and Activities.
- Added direct launchers for desktop settings, display settings, common Plasma tools, system settings pages, project help, and the KDE community.

#### Changed

- Made Go the single owner of common locations, including Home, Documents, Downloads, Trash, Root Filesystem, Network, and Recent Locations.
- Disable optional program actions when their executable is not installed.
- Require confirmation before restarting Plasma Shell.

#### Security

- Reject path separators and traversal names when creating desktop items.
- Refuse to overwrite an existing desktop item.

#### Testing

- Added regression coverage for the complete menu hierarchy, duplicate prevention, availability handling, action dispatch, restart confirmation, and safe desktop item creation.
- Isolated the D-Bus integration test from host desktop service activation for deterministic headless execution.

### [1.0.2]

#### Fixed

- Removed duplicate Documents, Downloads, and Trash entries from the fallback Go menu.
- Kept common user folders under File and made Go contain distinct navigation targets: Root Filesystem, Network, and Recent Locations.
- Added regression coverage proving File and Go do not share location entries.

### [1.0.1]

#### Added

- Debian packages for amd64 and arm64.
- Fedora RPM packages for x86_64 and aarch64.
- Arch Linux package and PKGBUILD.
- Reproducible source archive and SHA256 checksums.

### [1.0.0]

#### Added

- Native KDE Plasma 6 Global Menu applet with desktop fallback.
- Portable source installer with dependency mapping for apt, dnf, pacman, and zypper.
- Native system plugin installation under `/usr` without a persistent `QT_PLUGIN_PATH` workaround.
- Desktop fallback and application-menu transition tests.
