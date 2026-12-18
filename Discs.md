Retroxide understands CD, GD-ROM and DVD images track by track. Disc databases list the hash of each *track*, not of a CHD, so it records every track's hashes and recognises the same disc in any form.

## Uploading

| You have | What to do |
|---|---|
| A CHD | upload it; its tracks are read automatically |
| CUE/BIN or GDI | select the sheet **together with** its track files; missing tracks are reported before anything is sent |
| An ISO | upload it |

A CHD and a CUE/BIN set of the same disc count as one, so uploading it again is refused. CHDs must be version 5 and not depend on a parent; convert older ones with `chdman copy`.

## Compressing to CHD

Tick *Compress discs to CHD* when uploading, or press **Compress to CHD** on the ROM's page. Nothing has to be installed: it uses [chdman-go](https://github.com/lcmps/chdman-go).

- The originals are replaced only after the CHD has been read back and every track's hash matches.
- The disc still downloads exactly as you uploaded it.
- Discs are compressed one at a time, in the background, leaving one CPU core free.
- It needs a few hundred MB of memory. Leave room for that under a container memory limit.

GD-ROM discs are not compressed, but GD-ROM CHDs can be uploaded, read and downloaded.

### CD or DVD?

ISO images become the kind of CHD emulators expect:

| Platform | Result |
|---|---|
| PlayStation | CD |
| PlayStation 2 | DVD if it has a UDF file system or is too large for a CD; otherwise CD |
| PSP | DVD, the only kind PPSSPP reads |
| Others | as for PlayStation 2 |

An ISO labelled PlayStation that has UDF or is too large for a CD is also treated as for PlayStation 2, as a new `.iso` is labelled PlayStation until it is identified.

## Downloading

The ROM's page lists every format, starting with the one you uploaded:

- the CHD
- a zip of the sheet and its track files
- an ISO, for DVDs and for discs with a single MODE1 data track (other discs would lose data)

Reading a compressed disc uses up to 4 CPU cores per download.

## Games on several discs

Discs of one game are grouped when you upload them, from names such as `(Disc 2)`, `(CD 2)`, `Disc 2 of 3` or `Game_disc2`. Everything else in the name must match, so regions and revisions stay separate. A file claiming a disc number the title already has becomes its own title.

To fix a grouping, use edit mode on the ROM's page: merge titles, split a disc off, reorder discs or remove one.

**Download all** gives one zip with every disc and an `.m3u` playlist. It is built as it is sent, so it can't be resumed.
