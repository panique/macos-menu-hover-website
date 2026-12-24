# MenuHover: texts for the press

You may use, shorten and edit all of these texts freely.

## One sentence

MenuHover is a tiny Mac app that hides the menus of the current app until you move the pointer to the menu bar.

## Short description

MenuHover keeps the Mac menu bar quiet. File, Edit, View and the other menus of the current app stay hidden until you move the pointer to the top of the screen. Only the Apple menu and the app's name stay visible. It takes one switch, and it needs macOS 27 (Golden Gate).

## Long description

macOS 27 (Golden Gate) can hide the menus of the current app until you point at the menu bar. But Apple doesn't offer a switch for it: the setting is hidden and can only be reached with a Terminal command.

MenuHover turns it into a simple switch. The app sits in the menu bar, with no window and no Dock icon. Turn on "Show menus only on hover", and File, Edit, View and the rest disappear. Only the Apple menu and the name of the current app stay. Move the pointer to the menu bar, and every menu is back in its usual place.

Nothing is changed for good: when you quit MenuHover, the normal menu bar comes back. The app can start when you log in, supports light and dark mode, and collects no data.

MenuHover is free on GitHub, where the source code is available too. A version for the Mac App Store costs $1.99 and is coming soon. Both are technically the same app. Buying it on the App Store supports the developer.

## Quote

"macOS 27 can already do this, but the setting is hidden and only reachable via a Terminal command. I wanted a simple switch, so I built one."
Chris, developer of MenuHover

## How it works

MenuHover doesn't hide or cover the menu bar itself. It switches a hidden macOS setting on and off, and macOS does the rest. The same works in Terminal, without the app:

    defaults write -g MenuBarShowMenuItemsOnHover -bool true

And back to normal:

    defaults delete -g MenuBarShowMenuItemsOnHover

Apps that are already open may need to be reopened first. Because the setting is hidden, Apple could change or remove it in an update.

## Facts

- Name: MenuHover (one word, capital M and H)
- Category: Mac utility
- Requires: macOS 27 (Golden Gate) or later
- Price: Free on GitHub, $1.99 on the Mac App Store (coming soon)
- First release: December 24, 2026
- Current version: 1.0.3
- Privacy: Collects no data
- Developer: Chris
- Download: https://github.com/panique/macos-menu-hover/releases/latest
- Source code: https://github.com/panique/macos-menu-hover
- Support: https://panique.github.io/menuhover-support/
- X: https://x.com/happyblackout
