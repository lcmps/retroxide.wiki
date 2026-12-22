Everything is under `/api/v1`. Send `Authorization: Bearer <token>` with a token from `POST /session`.

A few endpoints need no token:

| Endpoint | Purpose |
|---|---|
| `GET /health` | `ok` while the server is up; at the root, not under `/api/v1` |
| `GET /setup` | whether the first-run setup still has to be done |
| `GET /appearance` | the default font and theme, for the sign-in page |
| `GET /i18n/{locale}` | the web app's text, such as `en` or `pt-BR` |
| `GET /download?token=` | a download through a signed link, from `POST /rom/{id}/download-link` or `POST /bios/{id}/download-link` |

Lists are paged: pass `limit`, then the `next_cursor` you get back as `cursor`. Errors carry a `code` and a message.

## Session and account

| Endpoint | Purpose |
|---|---|
| `POST /session` | sign in |
| `POST /session/refresh` | renew the access token |
| `DELETE /session` | sign out everywhere |
| `GET`, `PATCH /me` | your profile, and the server's release as `server_version` |
| `GET /bootstrap` | setup state, appearance and profile in one request |
| `GET`, `POST /client`, `DELETE /client/{id}` | API clients |

API client tokens are refused by the bulk and DAT endpoints.

## ROMs

| Endpoint | Purpose |
|---|---|
| `GET /rom` | list; see below |
| `GET`, `PATCH`, `DELETE /rom/{id}` | one ROM |
| `POST /rom/{id}/scrape` | check against the DAT and fetch metadata |
| `GET /rom/{id}/download` | download; `format=chd\|tracks\|iso\|file\|all`, `disc=N` |
| `POST /rom/{id}/download-link` | a signed link to download with, valid for a minute: `url`, `filename`, `expires_in` |
| `GET`, `POST /rom/{id}/cover`, `GET /rom/{id}/cover/thumb` | cover |
| `GET /rom/{id}/cover/option` | the covers the metadata sources have, each with an `id`, its `source`, `region` and an image `url` |
| `PUT /rom/{id}/cover/option` | make one the cover, named by `option_id` |
| `GET /rom/{id}/media/{kind}` | `title_screen` or `screenshot` |
| `POST /rom/{id}/share` | create a share link |
| `GET`, `POST /share/{token}`, `GET /share/{token}/cover` | preview or redeem one, and its cover |
| `GET /platforms`, `GET /platforms/catalog` | platforms in use, and all known ones |

`GET /rom` takes these query parameters:

| Parameter | Values |
|---|---|
| `q` | search text |
| `platform`, `library` | a platform key, a shelf ID |
| `verification` | a status, `pending` or `flagged` |
| `sort` | `title`, `release`, `publisher`, `genre` |
| `order` | `asc`, `desc` |

The first page also carries `total`. Details list the download formats under `downloads`, and the DAT check under `verification`.

Image URLs carry a signed `token`, so they work in plain `<img>` tags until the end of the next day.

## Discs

| Endpoint | Purpose |
|---|---|
| `POST /rom/{id}/compress` | compress to CHD, or recompress a CHD whose `can_recompress` is true; `disc=N` picks one |
| `POST /rom/{id}/repair` | correct the hashes stored in a CHD whose `chd_check` is `mismatch`; `disc=N` is required for a title of several discs |
| `POST /rom/{id}/merge` | merge another title into this one |
| `POST /rom/{id}/discs/{n}/split` | make a disc its own title |
| `PUT /rom/{id}/discs/order` | reorder |
| `DELETE /rom/{id}/discs/{n}?rom_file_id=` | remove a disc |

While a disc compresses, its ROM's details carry `disc.compression_percent`. Each entry of `discs` may carry a `serial`, and for a CHD a `chd_check`: `ok`, `mismatch`, `repairing`, `damaged` or `unavailable`.

## Uploads

| Endpoint | Purpose |
|---|---|
| `POST /upload` | upload a small file in one request |
| `GET /upload/{id}` | how identifying it is going |
| `GET /upload/options` | what the server accepts and can do |
| `POST /upload/session` | start a resumable upload: `filename`, `size`, optional `mime_type` |
| `PATCH /upload/session/{id}` | send raw bytes, with `Upload-Offset` saying where they start; at most 64 MB |
| `GET`, `DELETE /upload/session/{id}` | how much has arrived, or abandon it |
| `POST /upload/session/{id}/check` | check its SHA-256 for a duplicate early |
| `POST /upload/disc` | assemble a disc from parts |

The last part's response carries the `upload_id`.

For a disc of several files, start a session with `"part": true` for each track; each ends with a `part_id`. Then call `POST /upload/disc` with `sheet_name`, the `sheet` text, the `parts`, and optionally `"compress": true`.

## Bulk actions

| Endpoint | Purpose |
|---|---|
| `POST /rom/bulk` | run an action |
| `POST /rom/bulk/preview` | what a selection covers |
| `POST /rom/bulk/download-token` | a token for a zip, valid for 10 minutes |
| `POST /rom/bulk/download` | a form with `token` and `selection` (as JSON) |

`action` is `delete`, `compress`, `rescrape`, `dat_name`, `library_add` or `library_remove`; the last two put ROMs on or take them off a shelf, named by `library_id`. `selection` is one of:

```json
{"rom_ids": ["…"]}
{"filter": {"search": "…", "platform": "…", "library": "…"}, "exclude": ["…"]}
```

## Shelves

The API calls shelves libraries.

| Endpoint | Purpose |
|---|---|
| `GET`, `POST /library` | list, or create with `name` |
| `GET`, `PATCH`, `DELETE /library/{id}` | one shelf |
| `POST /library/{id}/item` | add a `rom_id` |
| `DELETE /library/{id}/item/{rom_id}` | remove a ROM |

## Verification

| Endpoint | Purpose |
|---|---|
| `GET /dat/completeness` | titles owned per platform |
| `GET /dat/missing?platform=` | missing titles |
| `GET /dat/missing.csv?platform=` | the same as CSV |
| `GET`, `POST /dat` | list or upload DATs (administrators) |
| `POST /dat/refresh`, `DELETE /dat/{id}` | look for newer ones, or delete (administrators) |

The first three take `region` and `include`, a comma-separated list of flags; the missing lists also take `q`. Uploading is multipart, with an optional `platform` before the `file`; `422 platform_required` means the platform couldn't be told from the DAT.

## BIOS files

`GET /bios`, and `GET`, `PATCH`, `DELETE /bios/{id}`, `GET /bios/{id}/download`, `POST /bios/{id}/download-link`.

## Live updates

`GET /events?topics=` is a [Server-Sent Events](https://developer.mozilla.org/docs/Web/API/Server-sent_events) stream that says when something changed, so a client reads it again instead of polling. `topics` is a comma-separated list:

| Topic | Changes when |
|---|---|
| `jobs` | background work is queued, starts, finishes, is retried or fails, and as a compression moves along (administrators) |
| `storage` | a volume being drained moves along (administrators) |
| `dats` | a DAT starts or finishes importing (administrators) |
| `roms` | background work on ROMs finishes: one is added from an upload, gets its metadata, is checked or compressed |
| `rom:{rom_id}` | background work on that ROM, such as fetching its metadata, starts or finishes |
| `file:{rom_file_id}` | a ROM file's compression, CHD correction or check moves along |
| `upload:{upload_id}` | an upload is processed |

The stream sends `event: ready` first, then `event: change` with `data: {"topics": [...]}` naming what changed since the last one, at most four times a second. A notice carries no data: read it through the endpoints above. A comment every 25 seconds keeps the stream open; it ends when the token expires or the session is signed out, so reconnect with a fresh token and read again what you show.

## Administration

| Endpoint | Purpose |
|---|---|
| `/users`, `/users/{id}`, `/users/{id}/sessions` | accounts |
| `GET`, `PATCH /settings` | server settings |
| `GET /jobs?kind=&state=` | background work; both are required. `kind` is `identify`, `scrape`, `compress` or `other`; `state` is `queued`, `running` or `failed` |
| `GET /jobs/summary` | how many jobs of each kind and state |
| `POST /jobs/{id}/retry`, `POST /jobs/{id}/cancel`, `DELETE /jobs/{id}` | one job |
| `POST /jobs/failed/retry`, `DELETE /jobs/failed` | every failure of a kind |
| `GET /audit`, `GET /audit/export.csv` | audit log; filter by `action` (or a group, such as `rom.`), `actor`, `target_type`, `target_id`, `from`, `to`; plain days are read, and the export named, in the IANA time zone given as `tz` (UTC without one) |
| `GET /storage`, `GET /storage/history` | storage use |
| `POST /storage/volumes`, `PATCH`, `DELETE /storage/volumes/{id}` | add, change or remove a storage |
| `POST /storage/volumes/{id}/drain`, `/undrain` | empty one, or stop |
| `GET /storage/duplicates`, `POST /storage/duplicates/merge` | discs stored twice, and keeping one copy of each |

Files on an offline storage answer `503 storage_offline`.

### Webhooks

| Endpoint | Purpose |
|---|---|
| `GET`, `POST /webhooks` | list or add; the list also gives `events`, what a webhook can be sent and which a new one gets |
| `PATCH`, `DELETE /webhooks/{id}` | change or remove |
| `POST /webhooks/{id}/rotate-secret`, `/test` | new signing secret, or a test |
| `GET /webhooks/{id}/deliveries` | recent deliveries |
| `POST /webhooks/deliveries/{id}/retry` | send a failed one again |

A webhook has `name`, `format` (`generic`, `discord`, `ntfy`, `gotify`), `url`, and optional `token`, `events` and `enabled`. Adding a `generic` one returns its `signing_secret` once. In a `PATCH`, a missing `url` or `token` keeps the stored one, and `"token": ""` removes it.
