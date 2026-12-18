## Finding ROMs

- **Search** and the **platform** filter in the header work from any page.
- **Sort** by title, release date, publisher or genre. Each click goes from ascending to descending to the default, the order ROMs were added. ROMs without a value come last.
- **Verification** filters by the result of the [[DAT check|Verification and Collection]].

Search, filters and order are kept in the page address, so you can bookmark them.

On SQLite, search matches any part of a title or platform. On MySQL it matches the beginning of words: `mario k` finds "Super Mario Kart", but a fragment from inside a word doesn't.

## Cover marks

| Mark | Meaning |
|---|---|
| ✓ | verified |
| ! | some of a disc's tracks don't match |
| ? | not in the DAT |

Turn them off with **Verification badges on covers** on the Profile & settings page.

## Bulk actions

Press **Select**, then click covers. Shift-click picks a range, and **Select all matching** takes everything the search and filter match. **Escape** or **Done** leaves. One action covers up to 5,000 ROMs.

| Action | What it does |
|---|---|
| **Download zip** | one zip with a folder per platform, sent as it is built |
| **Add to library…** | adds the ROMs to a library you pick |
| **Remove from this library** | in a library's view; the ROMs stay in the catalog |
| **Fetch metadata** | fills in missing details and artwork, in the background |
| **Use DAT names** | renames verified ROMs after the game they matched, keeping any region or version you set |
| **Compress** | compresses every disc that can be; see [[Discs]] |
| **Delete** | deletes the ROMs; more than 20 asks you to type how many |

Each action first shows what it covers, then how many ROMs it was done for and why any were skipped. You can act only on your own ROMs; administrators can act on anyone's.

In a zip, entries with the same name are numbered, and ROMs that disappeared are listed in `SKIPPED.txt`.

## Your libraries

A library is your own set of ROMs, such as favourites or what to play next. A ROM can be in several. Create, rename and delete them on the **Libraries** page; deleting one keeps its ROMs. Only you and administrators can see your libraries.
