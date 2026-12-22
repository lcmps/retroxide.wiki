Files are limited to 64 MB until you raise `RETROXIDE_MAX_UPLOAD_SIZE`, for example to `8GB` for DVD images.

## Large files

Files of 16 MB or more are sent in parts and survive a dropped connection. The page retries by itself. Choosing the same file again continues where it stopped, even after reloading the page or restarting the server. A partial upload left alone for 24 hours is abandoned.

The browser hashes the file as it uploads, so a ROM the library already has is refused early instead of after the whole file.

Discs made of several files have their own steps; see [[Discs]].

## What happens next

1. **Identify**: the file is recognised from its name and contents.
2. **Verify**: it is checked against its platform's DAT, which can also name it. See [[Verification and Collection]].
3. **Fetch metadata**: title, details and artwork come from online databases. Only missing details are filled in, so your edits are kept.

Administrators can follow this on the **Jobs** page. To fetch again, press **Scrape** on the ROM's page or use the bulk action.

Names and genres come from libretro's databases, kept in `.cache/libretro` in the storage folder and refreshed weekly. They keep working offline.

## Where metadata comes from

None of these sources need an account or a key:

| Source | Gives |
|---|---|
| [Hasheous](https://hasheous.org) | finds the game by the file's hash: title, description, publisher, year, a cover, and the game's entries in the databases below |
| libretro | names, regions and genres, box art of each release, title screens and screenshots |
| TheGamesDB | front box art, through Hasheous |
| ScreenScraper | box art for each region (World, USA, Europe, Japan, Brazil), through Hasheous |
| Wikipedia | the cover on the game's article, and its opening as the description when Hasheous has none |

A cover is taken from the first source that has one, in that order. The other databases are only reached when Hasheous recognises the game, so a file no one has the hash of gets none of them.

Hasheous also gives the languages the game can be played in and links to its pages elsewhere: IGDB, MobyGames, Wikipedia, RetroAchievements, TheGamesDB, ScreenScraper, LaunchBox and Giant Bomb, plus its manual on Vimm's Lair when there is one. The ROM's page shows the languages with the other details, and the links under **More about this game**.

## The ROM's page

Besides what the databases give, the page shows:

- **Identified by**: what named the game (Hasheous, the libretro database, a DAT file, the file name, or *Edited by hand* once someone saved changes);
- **Added**: when the ROM was added. For ROMs added before Retroxide recorded this, it is the date of the earliest audit event about them, and it is left out when the audit log no longer has one;
- **Added by**: who uploaded it, shown only when someone else is looking, such as an administrator;
- **On your shelves**: the shelves of yours it is on, each linking to the shelf.

## Covers

Covers are kept at full size, with a small copy for the library grid.

After **Scrape**, if the databases have more than one cover, a window shows them all with their source, region and size. **Use this cover** swaps it; **Close** keeps the one in use. To see them again later, press **Edit** on the ROM's page, then **Choose from databases**. You can still upload your own while editing.
