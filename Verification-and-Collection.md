## DATs

A DAT is a list of known good dumps for a platform. Every file is checked against its platform's DAT when it is uploaded, and again when the DAT changes or the disc is compressed.

Retroxide downloads libretro's DATs for the platforms you have (No-Intro for cartridges, Redump for discs) and keeps them up to date. Administrators can upload their own No-Intro or Redump DAT (`.dat`, `.xml`, or a `.zip` holding one, up to 128 MB) under **DAT files** on the Collection page. It replaces libretro's for that platform until you delete it. Set `RETROXIDE_DAT_DOWNLOAD=false` to use only your own.

## Statuses

| Status | Meaning |
|---|---|
| `verified` | matches a known dump |
| `mismatch` | some of a disc's tracks match and others don't |
| `unknown` | not in the DAT: a hack, translation, bad dump, or a game the DAT lacks |
| `no_dat` | the platform has no DAT yet |
| `unsupported` | stored compressed (CSO, RVZ, PBP, WBFS, zip or 7z), so it can't be compared |

Files match by SHA-1, then by CRC32 and size. For NES, Famicom Disk System, SNES, Atari 7800 and Atari Lynx, dumps match with or without their header.

libretro's disc DATs list only each game's first track, so the page says **Data track verified**. With an uploaded Redump DAT, every track must match.

The DAT's tags are kept as flags: `bad`, `unlicensed`, `aftermarket`, `pirate`, `prototype`, `beta`, `demo`, `sample` and `hack`. A known bad dump or a mismatch is recorded in the audit log and can send a notification.

## Naming from the DAT

A ROM still named after its file takes the name of the DAT game it matches. If its own platform's DAT doesn't know the file but exactly one other platform's does, the ROM moves there. That is how an `.iso` finds its way to the right console. ROMs you edited, or that were named by a metadata fetch, are left alone.

If no DAT knows a disc's hashes, its serial is used instead, for PlayStation, PlayStation 2, PSP, Saturn, Mega-CD, Xbox and Xbox 360. The ROM moves to the serial's platform and takes the name libretro's DAT lists for it. Its status stays `unknown`, because the dump itself is still not a known one. With an uploaded DAT that lists no serials, only the platform is set.

An Xbox XISO never matches the DAT, which lists whole discs, so the serial is the only way to name one. Its badge reads **XISO, not verifiable** rather than *Unknown dump*.

To rename one yourself, press **Use the DAT name** on its page, or use **Use DAT names** in a [[bulk action|Library]].

## Checking again

- Files never checked are picked up by maintenance, shortly after the server starts and every six hours.
- Fetching a ROM's metadata also checks it again, unless it is already verified.

ROMs stored under another name for a known platform, such as "Xbox 360", are moved onto that platform by maintenance.

## Collection

The **Collection** page shows how many of each platform's titles you own and lists the missing ones. Administrators see the whole library; everyone else sees their own uploads.

- You own a title when every one of its discs has a verified file that isn't a bad dump.
- Unlicensed, pirate, prototype, beta, demo, sample, hacked and bad games are left out unless ticked under **Also count**.
- **Export CSV** saves the missing list as filtered, up to 50,000 titles.
