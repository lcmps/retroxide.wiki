Retroxide understands CD, GD-ROM and DVD images track by track. Disc databases list the hash of each *track*, not of a CHD, so it records every track's hashes and recognises the same disc in any form.

## Uploading

| You have | What to do |
|---|---|
| A CHD | upload it; its tracks are read automatically |
| CUE/BIN or GDI | select the sheet **together with** its track files; missing tracks are reported before anything is sent |
| An ISO | upload it |

A CHD, a CUE/BIN set and an ISO of the same disc count as one, so uploading it again is refused. The one exception saves space: a CHD of a disc kept as CUE/BIN or ISO takes their place, if it passes its own check and is smaller. The disc keeps its ROMs and still downloads in every format, byte for byte. CHDs must be version 5 and not depend on a parent; convert older ones with `chdman copy`.

## Compressing to CHD

Tick *Compress discs to CHD* when uploading, or press **Compress to CHD** on the ROM's page. Nothing has to be installed: it uses [chdman-go](https://github.com/lcmps/chdman-go).

- The originals are replaced only after the CHD has been read back and every track's hash matches, and their space is freed straight away.
- The disc still downloads exactly as you uploaded it.
- Discs are compressed one at a time, in the background, leaving one CPU core free.
- It needs a few hundred MB of memory. Leave room for that under a container memory limit.

GD-ROM discs are not compressed, but GD-ROM CHDs can be uploaded, read and downloaded.

### Recompressing a CHD

Some CHDs are made with faster but weaker compression (zstd, deflate, or none). Their ROM's page offers **Recompress CHD**, which makes them smaller without changing the game. The new file replaces the old one only if it is smaller and every track still matches.

It is never done on its own or by the bulk action, because slow devices may take longer to read the smaller file. GD-ROM CHDs can't be recompressed.

### Correcting a CHD's hash

A CHD stores the hash of its own content. When the two differ, the ROM's page says so and offers **Correct the hash**. This writes the right hash into the file; the disc itself is not changed. It is safe when the disc is verified against its DAT. Otherwise the disc may have been altered before it was compressed, which correcting the hash can't undo.

A CHD reported as damaged can't be read whole and can't be corrected. Replace it with a good copy.

### CD or DVD?

ISO images become the kind of CHD emulators expect:

| Platform | Result |
|---|---|
| PlayStation | CD |
| PlayStation 2 | DVD if it has a UDF file system or is too large for a CD; otherwise CD |
| PSP | DVD, the only kind PPSSPP reads |
| Others | as for PlayStation 2 |

An ISO labelled PlayStation that has UDF or is too large for a CD is also treated as for PlayStation 2, as a new `.iso` is labelled PlayStation until it is identified.

## Damaged CHDs

A CHD stores a hash of its own content. Retroxide checks it when you upload the file, and the ROM's page warns you if the CHD is damaged or doesn't match. The upload is kept either way.

CHDs stored before this check existed are checked in the background when you fetch their metadata. The whole file is read, so a large library takes a while.

## Serials

Retroxide reads the product code, such as `SLUS-20312`, from PlayStation, PlayStation 2, PSP, Saturn and Mega-CD discs. It is shown on the ROM's page and helps to [[identify the disc|Verification-and-Collection]].

Xbox and Xbox 360 discs carry it as the title ID of the program they start (`default.xbe` or `default.xex`). Retroxide writes it the way the DATs do, so title ID `4D530046` becomes `MS-070`. It finds the program in full dumps and in XISOs, the smaller images tools such as extract-xiso rebuild from a disc's game files, whether kept as an ISO or as a CHD.

## Downloading

The ROM's page lists every format, starting with the one you uploaded:

- the CHD
- a zip of the sheet and its track files
- an ISO, for DVDs and for discs with a single MODE1 data track (other discs would lose data)

Reading a compressed disc uses up to 4 CPU cores per download.

## Games on several discs

Discs of one game are grouped when you upload them, from names such as `(Disc 2)`, `(CD 2)`, `(Disc 2 of 3)`, `Game - Disc 2` or `Game_disc2`. Everything else in the name must match, so regions and revisions stay separate. A file claiming a disc number the title already has becomes its own title.

To fix a grouping, use edit mode on the ROM's page: merge titles, split a disc off, reorder discs or remove one.

**Download all** gives one zip with every disc and an `.m3u` playlist. It is built as it is sent, so it can't be resumed.
