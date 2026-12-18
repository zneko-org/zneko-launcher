TL;DR: Upload square art to SteamGridDB for at least 5 supported platforms (either as Icons or as Grids). ZNeko will automatically group them under your name as an installable pack!

# Making Folder Icon Packs for ZNeko

ZNeko's **Assets Catalog** lets you restyle the icons of your platform folders using [NeoAssets](https://neoassets.dev/), [SteamGridDB](https://www.steamgriddb.com), and [iiDB](https://iidb.iisu.network/). ZNeko does not host those community packs itself.

## Available sources

- **NeoAssets:** Community folder icon packs.
- **SteamGridDB:** Packs assembled from an uploader's square icons or grids, using your personal API key. The upload guide below describes this source.
- **iiDB:** Curated iiDB Light and iiDB Dark packs, including All Games and Favorites, resolved through your personal iiDB API key.

Choose **Download & install** to apply a pack to light, dark, or both icon themes, or **Download** to save it for later. Downloaded packs and their previews remain usable offline. Game scraping does not replace folder icon packs.

---

## How ZNeko builds a SteamGridDB pack

ZNeko asks SteamGridDB for the icons and grids of every platform in the [list below](#supported-platforms) and groups them by uploader. A pack is one person's artwork for many platforms.

| Rule | Details |
| --- | --- |
| Square, static images | **Icons** can be any square size. **Grids** must be exactly **512 × 512** or **1024 × 1024**. Animated uploads are not used. |
| At least 5 platforms | An uploader needs square art for **5 or more** of the supported platforms to become a pack. |
| Icons and grids are separate packs | Your icons form one pack and your grids form another. Each one needs its own 5 platforms. |
| Newest upload wins | If you uploaded more than one icon for the same platform, ZNeko uses the most recent one. |
| Grids are not mostly transparent | For grid packs, ZNeko checks the first grid, following the order of the list below. If more than half of it is transparent, the pack is treated as a set of borders or overlays and left out. Icons are not checked, since icons are expected to have transparent backgrounds. |

The catalog on each device refreshes once a week, or right away when the user presses **Refresh** on the Assets Catalog home screen.

Search in the Assets Catalog looks for the **uploader's name** among the packs that follow these rules.

## It takes some patience

SteamGridDB stores artwork per game, and it lists each platform as a game of its own. On the website, that means opening each platform's page and uploading its icon one by one. A whole set can also be uploaded through SteamGridDB's API, but that takes some technical setup.

It's worth it, though: packs with more folder icon coverage appear first in ZNeko.

## Supported platforms

These are the SteamGridDB pages ZNeko reads. Open **Icons** or **Grids** to see what already exists and to upload your own.

| Platform | Icons | Grids |
| --- | --- | --- |
| Nintendo Entertainment System (also Family Computer) | [Icons](https://www.steamgriddb.com/game/5321195/icons) | [Grids](https://www.steamgriddb.com/game/5321195/grids) |
| Super Nintendo Entertainment System (also Super Family Computer) | [Icons](https://www.steamgriddb.com/game/5321369/icons) | [Grids](https://www.steamgriddb.com/game/5321369/grids) |
| Nintendo 64 | [Icons](https://www.steamgriddb.com/game/5321187/icons) | [Grids](https://www.steamgriddb.com/game/5321187/grids) |
| Nintendo GameCube | [Icons](https://www.steamgriddb.com/game/5327259/icons) | [Grids](https://www.steamgriddb.com/game/5327259/grids) |
| Nintendo Wii | [Icons](https://www.steamgriddb.com/game/5299128/icons) | [Grids](https://www.steamgriddb.com/game/5299128/grids) |
| Nintendo Wii U | [Icons](https://www.steamgriddb.com/game/5283561/icons) | [Grids](https://www.steamgriddb.com/game/5283561/grids) |
| Nintendo Switch | [Icons](https://www.steamgriddb.com/game/5271314/icons) | [Grids](https://www.steamgriddb.com/game/5271314/grids) |
| Nintendo Switch 2 | [Icons](https://www.steamgriddb.com/game/5476349/icons) | [Grids](https://www.steamgriddb.com/game/5476349/grids) |
| Nintendo Game Boy | [Icons](https://www.steamgriddb.com/game/5330114/icons) | [Grids](https://www.steamgriddb.com/game/5330114/grids) |
| Nintendo Game Boy Color | [Icons](https://www.steamgriddb.com/game/5331036/icons) | [Grids](https://www.steamgriddb.com/game/5331036/grids) |
| Nintendo Game Boy Advance | [Icons](https://www.steamgriddb.com/game/5321240/icons) | [Grids](https://www.steamgriddb.com/game/5321240/grids) |
| Nintendo DS | [Icons](https://www.steamgriddb.com/game/5327260/icons) | [Grids](https://www.steamgriddb.com/game/5327260/grids) |
| Nintendo 3DS | [Icons](https://www.steamgriddb.com/game/5283557/icons) | [Grids](https://www.steamgriddb.com/game/5283557/grids) |
| Virtual Boy | [Icons](https://www.steamgriddb.com/game/5498433/icons) | [Grids](https://www.steamgriddb.com/game/5498433/grids) |
| Nintendo Satellaview | [Icons](https://www.steamgriddb.com/game/5461962/icons) | [Grids](https://www.steamgriddb.com/game/5461962/grids) |
| Pokémon Mini | [Icons](https://www.steamgriddb.com/game/5498434/icons) | [Grids](https://www.steamgriddb.com/game/5498434/grids) |
| Sony PlayStation | [Icons](https://www.steamgriddb.com/game/5327251/icons) | [Grids](https://www.steamgriddb.com/game/5327251/grids) |
| Sony PlayStation 2 | [Icons](https://www.steamgriddb.com/game/5327252/icons) | [Grids](https://www.steamgriddb.com/game/5327252/grids) |
| Sony PlayStation 3 | [Icons](https://www.steamgriddb.com/game/5327253/icons) | [Grids](https://www.steamgriddb.com/game/5327253/grids) |
| Sony PlayStation Portable (also PlayStation Portable Minis) | [Icons](https://www.steamgriddb.com/game/5327257/icons) | [Grids](https://www.steamgriddb.com/game/5327257/grids) |
| Sony PS Vita | [Icons](https://www.steamgriddb.com/game/5327258/icons) | [Grids](https://www.steamgriddb.com/game/5327258/grids) |
| Sega Master System (also Sega Mark III) | [Icons](https://www.steamgriddb.com/game/5450226/icons) | [Grids](https://www.steamgriddb.com/game/5450226/grids) |
| Sega Genesis (also Sega Mega Drive) | [Icons](https://www.steamgriddb.com/game/5355019/icons) | [Grids](https://www.steamgriddb.com/game/5355019/grids) |
| Sega SG-1000 | [Icons](https://www.steamgriddb.com/game/5459754/icons) | [Grids](https://www.steamgriddb.com/game/5459754/grids) |
| Sega 32X | [Icons](https://www.steamgriddb.com/game/5495151/icons) | [Grids](https://www.steamgriddb.com/game/5495151/grids) |
| Sega CD (also Sega Mega-CD) | [Icons](https://www.steamgriddb.com/game/5461937/icons) | [Grids](https://www.steamgriddb.com/game/5461937/grids) |
| Sega Saturn | [Icons](https://www.steamgriddb.com/game/5414839/icons) | [Grids](https://www.steamgriddb.com/game/5414839/grids) |
| Sega Dreamcast | [Icons](https://www.steamgriddb.com/game/5327256/icons) | [Grids](https://www.steamgriddb.com/game/5327256/grids) |
| Sega Game Gear | [Icons](https://www.steamgriddb.com/game/5432252/icons) | [Grids](https://www.steamgriddb.com/game/5432252/grids) |
| Sega Pico | [Icons](https://www.steamgriddb.com/game/5461939/icons) | [Grids](https://www.steamgriddb.com/game/5461939/grids) |
| Xbox | [Icons](https://www.steamgriddb.com/game/5255377/icons) | [Grids](https://www.steamgriddb.com/game/5255377/grids) |
| Microsoft - XBox 360 | [Icons](https://www.steamgriddb.com/game/5338852/icons) | [Grids](https://www.steamgriddb.com/game/5338852/grids) |
| Windows | [Icons](https://www.steamgriddb.com/game/5269176/icons) | [Grids](https://www.steamgriddb.com/game/5269176/grids) |
| MS-DOS | [Icons](https://www.steamgriddb.com/game/5268705/icons) | [Grids](https://www.steamgriddb.com/game/5268705/grids) |
| Neo Geo | [Icons](https://www.steamgriddb.com/game/5459988/icons) | [Grids](https://www.steamgriddb.com/game/5459988/grids) |
| NeoGeo Pocket Color | [Icons](https://www.steamgriddb.com/game/5432303/icons) | [Grids](https://www.steamgriddb.com/game/5432303/grids) |
| TurboGrafx-16 | [Icons](https://www.steamgriddb.com/game/5459986/icons) | [Grids](https://www.steamgriddb.com/game/5459986/grids) |
| TurboGrafx-CD | [Icons](https://www.steamgriddb.com/game/5454241/icons) | [Grids](https://www.steamgriddb.com/game/5454241/grids) |
| PC Engine | [Icons](https://www.steamgriddb.com/game/5454240/icons) | [Grids](https://www.steamgriddb.com/game/5454240/grids) |
| PC Engine-CD | [Icons](https://www.steamgriddb.com/game/5454242/icons) | [Grids](https://www.steamgriddb.com/game/5454242/grids) |
| NEC PC-FX | [Icons](https://www.steamgriddb.com/game/5452359/icons) | [Grids](https://www.steamgriddb.com/game/5452359/grids) |
| NEC PC-9801 | [Icons](https://www.steamgriddb.com/game/5452369/icons) | [Grids](https://www.steamgriddb.com/game/5452369/grids) |
| Atari 2600 | [Icons](https://www.steamgriddb.com/game/5459692/icons) | [Grids](https://www.steamgriddb.com/game/5459692/grids) |
| Atari 5200 | [Icons](https://www.steamgriddb.com/game/5459724/icons) | [Grids](https://www.steamgriddb.com/game/5459724/grids) |
| Atari 7800 | [Icons](https://www.steamgriddb.com/game/5459760/icons) | [Grids](https://www.steamgriddb.com/game/5459760/grids) |
| Atari ST | [Icons](https://www.steamgriddb.com/game/5511426/icons) | [Grids](https://www.steamgriddb.com/game/5511426/grids) |
| Atari Lynx | [Icons](https://www.steamgriddb.com/game/5501402/icons) | [Grids](https://www.steamgriddb.com/game/5501402/grids) |
| Atari Jaguar | [Icons](https://www.steamgriddb.com/game/5501337/icons) | [Grids](https://www.steamgriddb.com/game/5501337/grids) |
| Atari Jaguar CD | [Icons](https://www.steamgriddb.com/game/5501401/icons) | [Grids](https://www.steamgriddb.com/game/5501401/grids) |
| Commodore 64 | [Icons](https://www.steamgriddb.com/game/5500690/icons) | [Grids](https://www.steamgriddb.com/game/5500690/grids) |
| VIC-20 | [Icons](https://www.steamgriddb.com/game/5511444/icons) | [Grids](https://www.steamgriddb.com/game/5511444/grids) |
| Commodore - PET | [Icons](https://www.steamgriddb.com/game/5511430/icons) | [Grids](https://www.steamgriddb.com/game/5511430/grids) |
| Commodore Amiga | [Icons](https://www.steamgriddb.com/game/5249407/icons) | [Grids](https://www.steamgriddb.com/game/5249407/grids) |
| MSX | [Icons](https://www.steamgriddb.com/game/5511445/icons) | [Grids](https://www.steamgriddb.com/game/5511445/grids) |
| ZX Spectrum | [Icons](https://www.steamgriddb.com/game/5511447/icons) | [Grids](https://www.steamgriddb.com/game/5511447/grids) |
| Sharp X68000 | [Icons](https://www.steamgriddb.com/game/5511446/icons) | [Grids](https://www.steamgriddb.com/game/5511446/grids) |
| Apple II | [Icons](https://www.steamgriddb.com/game/5269194/icons) | [Grids](https://www.steamgriddb.com/game/5269194/grids) |
| Philips CD-i | [Icons](https://www.steamgriddb.com/game/5460044/icons) | [Grids](https://www.steamgriddb.com/game/5460044/grids) |
| Magnavox Odyssey 2 | [Icons](https://www.steamgriddb.com/game/5459701/icons) | [Grids](https://www.steamgriddb.com/game/5459701/grids) |
| Intellivision | [Icons](https://www.steamgriddb.com/game/5459714/icons) | [Grids](https://www.steamgriddb.com/game/5459714/grids) |
| ColecoVision | [Icons](https://www.steamgriddb.com/game/5459722/icons) | [Grids](https://www.steamgriddb.com/game/5459722/grids) |
| Vectrex | [Icons](https://www.steamgriddb.com/game/5459723/icons) | [Grids](https://www.steamgriddb.com/game/5459723/grids) |
| Fairchild Channel F | [Icons](https://www.steamgriddb.com/game/5459690/icons) | [Grids](https://www.steamgriddb.com/game/5459690/grids) |
| Panasonic 3DO | [Icons](https://www.steamgriddb.com/game/5496257/icons) | [Grids](https://www.steamgriddb.com/game/5496257/grids) |
| Emerson Arcadia 2001 | [Icons](https://www.steamgriddb.com/game/5459719/icons) | [Grids](https://www.steamgriddb.com/game/5459719/grids) |
| Interton VC 4000 | [Icons](https://www.steamgriddb.com/game/5459695/icons) | [Grids](https://www.steamgriddb.com/game/5459695/grids) |
| Amstrad CPC | [Icons](https://www.steamgriddb.com/game/5459989/icons) | [Grids](https://www.steamgriddb.com/game/5459989/grids) |
| WonderSwan | [Icons](https://www.steamgriddb.com/game/5452543/icons) | [Grids](https://www.steamgriddb.com/game/5452543/grids) |
| Watara Supervision | [Icons](https://www.steamgriddb.com/game/5498974/icons) | [Grids](https://www.steamgriddb.com/game/5498974/grids) |
| M.A.M.E. | [Icons](https://www.steamgriddb.com/game/5250066/icons) | [Grids](https://www.steamgriddb.com/game/5250066/grids) |
| FinalBurn Neo | [Icons](https://www.steamgriddb.com/game/5351300/icons) | [Grids](https://www.steamgriddb.com/game/5351300/grids) |
| ScummVM | [Icons](https://www.steamgriddb.com/game/5248828/icons) | [Grids](https://www.steamgriddb.com/game/5248828/grids) |
| PICO-8 | [Icons](https://www.steamgriddb.com/game/36618/icons) | [Grids](https://www.steamgriddb.com/game/36618/grids) |
| TIC-80 | [Icons](https://www.steamgriddb.com/game/5352181/icons) | [Grids](https://www.steamgriddb.com/game/5352181/grids) |
| RPG Maker | [Icons](https://www.steamgriddb.com/game/5336221/icons) | [Grids](https://www.steamgriddb.com/game/5336221/grids) |
