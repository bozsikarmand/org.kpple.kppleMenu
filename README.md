**English** · [Magyar](README.hu.md)

# Kpple Menu

A KDE Plasma 5 applet that adds a macOS-style drop-down system menu, usually placed at the left end of a top panel. It was made for Kpple OS but also works on plain KDE Plasma.

**This is a fork.** Kpple Menu was created by **Rudy Borgniet** for the [kppleos](https://github.com/kppleos) project; the original repository is [kppleos/org.kpple.kppleMenu](https://github.com/kppleos/org.kpple.kppleMenu). The history up to version 1.3 (May–June 2020) is his work, with translation fixes from rbn42 (Simplified Chinese) and thonkdifferent. My contribution in this fork is the Hungarian translation (`package/translate/hu.po`, June 2020).

<p align="center">
    <img src="screenshots/light_kppleMenu.png" alt="Light preview"> <img src="screenshots/dark_kppleMenu.png" alt="Dark preview">
</p>

## Features

- Menu entries: About This Computer, System Preferences, App Store, Force Quit, Sleep, Restart, Shut Down, Lock Screen and Log Out.
- An advanced mode in the settings sets the command run by each entry.
- Text colour follows the Plasma theme, so the menu works with light and dark themes.
- Compiled translations for 16 languages, plus the Hungarian source file.

The changes per version are in [CHANGELOG.md](CHANGELOG.md).

## Layout

```
package/metadata.desktop        applet metadata (Plasma 5, version 1.3)
package/contents/ui/            QML user interface and settings pages
package/contents/config/        configuration schema
package/contents/locale/        compiled translations (.mo)
package/translate/              translation sources (.po) and build scripts
screenshots/                    preview images
```

## Installation

The upstream project recommends installing it from the KDE Store. To install from this repository:

```sh
git clone https://github.com/bozsikarmand/org.kpple.kppleMenu.git
mkdir -p ~/.local/share/plasma/plasmoids
cp -r org.kpple.kppleMenu/package ~/.local/share/plasma/plasmoids/org.kpple.kppleMenu
```

Then add *Kpple Menu* to a panel through *Add Widgets*.

The Hungarian `.po` file has not been compiled into `package/contents/locale/`. To build all translations, run the script from its folder; it needs `msgfmt` (gettext) and `kreadconfig5`:

```sh
cd package/translate && bash build.sh
```

## Status

Kept as a fork of the upstream project and not actively maintained.

## Licence

GNU General Public License v2.0, see [LICENSE.txt](LICENSE.txt), as in the upstream repository. Note that `metadata.desktop` declares `LGPL-2.0`.

## Authors

- Rudy Borgniet (kppleos) – original author
- rbn42, thonkdifferent – translation fixes upstream
- Armand Viktor Bozsik – Hungarian translation
