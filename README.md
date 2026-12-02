# Platinum Global Menu

This is a global menu widget for KDE Plasma 6. It puts the current app's menus in your panel. If the app doesn't have any, or you're on the desktop, you get a basic desktop menu instead of an empty bar.

It's the menu bar from my [Mac OS 9 theme](https://github.com/orlfman/macos9-theme), but you don't need the theme to use it. It should pick up whatever Plasma style you have.

## Why this exists

This started with [KDE Global Menu](https://github.com/ChathurangaBW/global-menu-KDE) by ChathurangaBW, which is KDE's own Global Menu plus that desktop menu. I really liked the idea and used version 1.1.3 for my theme.

Then I kept running into a really annoying bug. I'd open a menu, close it, and the next time I clicked it, it would light up but nothing would open. It happened all the time.

The short version is that when a menu closed, its heading could get left pointing at an empty popup. Fixing that turned up a bunch of other bugs, so now the menu has its own repo. Some came from the fork, some were already in KDE's code, and a few came from my own changes.

## What's different

- You can open the same app menu more than once. Yeah, that was the big one.
- The bar shouldn't get stuck when a menu is empty.
- Opening or closing another window won't close the menu you're using.
- Slow menus say "Loading…" until they're ready.
- Search finds things like "Paste" even when there's a keyboard shortcut letter in the middle of the word. It shows up to 50 results, so type a bit more if you don't see what you want. Search only shows up on Wayland.
- Search and moving between long menus are a lot faster.
- Menu items don't hang on to old icons, shortcuts or settings after an app changes them.

There's a longer list in the [changelog](CHANGELOG.md).

## Known issues

**Firefox's Bookmarks and History submenus close when you open them.** You hover over a folder, see "Loading…" for a split second, and the whole menu closes. Items that aren't folders work fine. It can get bad enough that the bar switches to the desktop menu.

It looks like opening some of those folders makes Firefox rebuild its whole menu bar from scratch, with new item numbers. This widget sees a brand new menu, rebuilds the bar and closes what you had open. I'm working on a fix. Until then, you can get to those folders in Firefox with the bookmarks sidebar (Ctrl+B), the history sidebar (Ctrl+H) or the Library window (Ctrl+Shift+O).

KDE's own Global Menu has the same problem, so switching to it won't help. It actually got a lot more errors from Firefox in my test. That makes it mostly a Firefox thing, but I still want this widget to handle it better.

You might also see the desktop menu for a moment when you switch apps. I'm fine with that for now.

## Before you install it

I use CachyOS with Plasma 6.8.3 on Wayland, so that's what this was built for. You need at least Plasma 6.5, but I haven't tried older versions or other distros.

Most of the testing for the latest fixes was automated, so there could still be bugs. I used AI coding tools to track down and fix a lot of this, and to check the fixes.

**Already using my Mac OS 9 theme? You don't need this.** The theme comes with the same widget, and they both use the same ID, so don't install both.

## Install

On Arch or CachyOS, install what you need to build it:

```bash
sudo pacman -S --needed base-devel git cmake ninja extra-cmake-modules gettext qt6-base qt6-declarative kconfig ki18n kwindowsystem libplasma plasma-workspace
```

On other distros, you'll need the same things, including the development packages.

Then download, build and install it:

```bash
git clone https://github.com/orlfman/platinum-global-menu.git
cd platinum-global-menu
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr -DBUILD_TESTING=OFF
cmake --build build
sudo cmake --install build
```

Log out and back in. Right click your panel, go into edit mode, and add **Platinum Global Menu**. If you already have another global menu on the panel, remove it first.

Keep the `build` folder. You'll need it if you want to uninstall this later. After a big Plasma update, you may need to build and install it again.

## Uninstall

Remove the widget from your panel, then run this from the `platinum-global-menu` folder:

```bash
sudo xargs -d '\n' rm -v < build/install_manifest.txt
```

Log out and back in, and you're done.

## Found a bug?

Please [open an issue here](https://github.com/orlfman/platinum-global-menu/issues) and tell me which app you were using, your Plasma version and how to make it happen. A screen recording helps a lot. That's how the first bug got figured out.

The links in the desktop menu's Help menu still go to the original project. Please don't report bugs in my version there.

## Thanks

Thanks to ChathurangaBW for the original project and the desktop menu, and to the KDE developers for the global menu it's built on. The code that reads app menus came from Canonical's dbusmenu-qt.

This isn't an official KDE project.

## License

Different files use different licenses: GPL 2.0 or later, KDE's GPL 2.0 or 3.0 terms, and LGPL 2.0 or later. The license is listed at the top of most source files. See [LICENSE](LICENSE) for more, and the [LICENSES](LICENSES) folder for the full texts.
