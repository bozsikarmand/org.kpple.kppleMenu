[English](README.md) · **Magyar**

# Kpple Menu

KDE Plasma 5 kisalkalmazás, amely macOS-stílusú legördülő rendszermenüt ad, jellemzően egy felső panel bal szélén. A Kpple OS-hez készült, de sima KDE Plasmán is működik.

**Ez egy fork.** A Kpple Menut **Rudy Borgniet** készítette a [kppleos](https://github.com/kppleos) projekt számára; az eredeti tároló: [kppleos/org.kpple.kppleMenu](https://github.com/kppleos/org.kpple.kppleMenu). Az 1.3-as verzióig tartó előzmény (2020. május–június) az ő munkája, rbn42 (egyszerűsített kínai) és thonkdifferent fordítási javításaival. Az én hozzájárulásom ebben a forkban a magyar fordítás (`package/translate/hu.po`, 2020. június).

<p align="center">
    <img src="screenshots/light_kppleMenu.png" alt="Világos előnézet"> <img src="screenshots/dark_kppleMenu.png" alt="Sötét előnézet">
</p>

## Funkciók

- Menüpontok: About This Computer, System Preferences, App Store, Force Quit, Sleep, Restart, Shut Down, Lock Screen és Log Out (magyarul: A rendszer névjegye stb.).
- A beállítások haladó módjában megadható, melyik menüpont milyen parancsot futtasson.
- A szöveg színe a Plasma-témát követi, így a menü világos és sötét témával is működik.
- Lefordított (.mo) fordítások 16 nyelvre, valamint a magyar forrásfájl.

A verziónkénti változások a [CHANGELOG.md](CHANGELOG.md) fájlban vannak.

## Könyvtárszerkezet

```
package/metadata.desktop        a kisalkalmazás metaadatai (Plasma 5, 1.3-as verzió)
package/contents/ui/            QML-felület és beállítóoldalak
package/contents/config/        beállítási séma
package/contents/locale/        lefordított fordítások (.mo)
package/translate/              fordítási források (.po) és építőszkriptek
screenshots/                    előnézeti képek
```

## Telepítés

Az eredeti projekt a KDE Store-ból való telepítést javasolja. Telepítés ebből a tárolóból:

```sh
git clone https://github.com/bozsikarmand/org.kpple.kppleMenu.git
mkdir -p ~/.local/share/plasma/plasmoids
cp -r org.kpple.kppleMenu/package ~/.local/share/plasma/plasmoids/org.kpple.kppleMenu
```

Ezután a *Kpple Menu* a *Widgetek hozzáadása* menüből tehető panelre.

A magyar `.po` fájl nincs lefordítva a `package/contents/locale/` mappába. Az összes fordítás elkészítéséhez futtassa a szkriptet a saját mappájából; ehhez `msgfmt` (gettext) és `kreadconfig5` kell:

```sh
cd package/translate && bash build.sh
```

## Állapot

Az eredeti projekt forkjaként megőrizve, aktívan nem karbantartott.

## Licenc

GNU General Public License v2.0, lásd: [LICENSE.txt](LICENSE.txt), az eredeti tárolóval azonosan. A `metadata.desktop` ugyanakkor `LGPL-2.0` licencet ad meg.

## Szerzők

- Rudy Borgniet (kppleos) – eredeti szerző
- rbn42, thonkdifferent – fordítási javítások az eredeti projektben
- Bozsik Armand Viktor – magyar fordítás
