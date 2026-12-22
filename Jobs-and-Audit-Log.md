Both pages are in the user menu, for administrators.

## Jobs

Background work, split into **Queued**, **Running** and **Failed**:

- **Identify**: turning uploads into ROMs
- **Metadata**: fetching titles and artwork
- **Compression**: compressing discs to CHD
- **Other**: queued work of a kind this version doesn't name, such as work left by another version

You can:

- **Retry** or **Dismiss** a failure, or all failures of one kind. Failures stay until you do, and a red badge counts them.
- **Cancel** a queued metadata fetch, or a disc that is waiting or being compressed. A cancelled disc keeps its original files.

Identifying can't be cancelled, as it is part of the upload.

A failed compression keeps its reason, also shown on the ROM's page.

The page updates as the work moves along, without reloading: the server tells it what changed (see [API](API#live-updates)).

## Audit log

Who did what, from which address, and when:

- sign-ins, including failed ones, and sign-outs
- changes to accounts, settings and API clients
- uploads, including refused duplicates
- changes to ROMs, discs, BIOS files, share links and webhooks
- what the server does by itself, shown as **Retroxide**: identifying, compressing, importing DATs, moving ROMs, failures and low space

Downloads are not recorded. Passwords, tokens and setting values never are; a failed sign-in keeps only the name that was tried.

Filter by action, account or dates, and export the result as CSV (up to 50,000 events). Dates are days in your browser's time zone. Events keep the names they had at the time, so they still read correctly after an account or ROM is deleted.

Events are kept for `RETROXIDE_AUDIT_RETENTION_DAYS` days (90 by default). Behind a reverse proxy, set `RETROXIDE_TRUSTED_PROXIES` so the recorded address is the visitor's.
