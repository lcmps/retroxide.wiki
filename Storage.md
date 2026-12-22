## Layout

ROMs and images are stored under `RETROXIDE_STORAGE_ROOT` by their SHA-256, in 256 subfolders (`4d/4d8e…`). The database keeps these keys, not absolute paths, so you can move the folder and point the setting at its new place.

Uploads are flushed to disk before they count as stored, so a power cut can't leave a truncated ROM. An upload that would leave less than 256 MB free is refused before anything is written.

## Adding a disk or network share

1. Mount it on the server. NFS, SMB and sshfs all work; Retroxide only sees a folder.
2. On **Profile & settings → Storage**, choose **Add storage** and give the folder's full path.

The folder must be empty, writable, and on a different disk from the other storage. Retroxide puts a small `.retroxide-volume` file in it. If the share isn't mounted that file is missing, so the storage shows as **offline** instead of the mount point filling your system disk.

While a storage is offline, its files can't be downloaded and new files go elsewhere. Everything else keeps working.

Every storage is checked once a minute, all at the same time. A share whose server is down can stop answering instead of failing; if its check takes longer than 15 seconds, it shows as offline because it **stopped answering**, and the other storage is checked as usual.

## How space is used

- New files go to the first storage in the list with room. Reorder them with the arrows.
- Each storage keeps 10 GB free unless you change it. The main one also keeps 256 MB for the system.
- The page shows what fills each storage, the 90-day trend, and the ten largest platforms.

## Discs stored twice

A disc may be stored in two files: an ISO next to its CHD, or two copies uploaded before discs were recognised by their tracks. When there are any, the page lists them with the space they take. **Merge** keeps the CHD that passed its check, or else the smaller file, and deletes the other. Every ROM keeps its own title, owner and libraries, and still downloads in every format. Nothing is merged until you press the button, and a ROM that uses both copies as two of its discs is left alone.

## Removing a storage

**Empty** moves every file to the other storage, checking each copy before deleting the original. It waits if the others run out of room. Once empty, the storage can be removed; its folder is left in place, and adding it again brings it back.

The main storage can be emptied but not removed.

## Maintenance

A minute after it starts, and then every six hours, the server:

- reads the tracks of discs stored before discs were recognised
- ends uploads left idle for 24 hours, freeing the space kept for them
- removes stored files nothing refers to any more
- makes missing cover thumbnails
- records the day's storage use, for the 90-day trend
- looks for newer DATs and checks files never checked before
- moves ROMs stored under another name for a known platform onto it
- refreshes the list of known BIOS files, at most once a day
- removes expired audit events and delivery history
- refreshes SQLite's query statistics
