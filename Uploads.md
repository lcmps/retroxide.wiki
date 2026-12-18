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

## Covers

Covers are kept at full size, with a small copy for the library grid.
