Settings come from environment variables or from the file named by `RETROXIDE_CONFIG_FILE`. Environment variables win.

Administrators can edit many of them under **Profile & settings → Settings**. Edits are saved to the file and apply after a restart, except the font and theme, which apply at once. Settings that come from the environment are read-only there.

## Server

| Setting | Default | Meaning |
|---|---|---|
| `RETROXIDE_CONFIG_FILE` | `./.env` | where settings are saved |
| `RETROXIDE_ENV` | `dev` | `dev` or `prod` |
| `RETROXIDE_HOST`, `RETROXIDE_PORT` | `0.0.0.0`, `3000` | address to listen on |
| `RETROXIDE_PUBLIC_URL` | none | address people open; used in notification links |
| `RETROXIDE_TRUSTED_PROXIES` | none | IPs or CIDR ranges whose forwarded client address is believed |
| `RETROXIDE_CORS_ALLOWED_ORIGINS` | none | other origins allowed to call the API |
| `RETROXIDE_METRICS_TOKEN` | none | turns on [[Monitoring]]; at least 16 characters |

## Database and storage

| Setting | Default | Meaning |
|---|---|---|
| `RETROXIDE_DB_DRIVER` | `sqlite` | `sqlite` or `mysql` |
| `RETROXIDE_SQLITE_PATH` | `./retroxide.sqlite3` | SQLite file |
| `RETROXIDE_MYSQL_URL` | `mysql://root:root@127.0.0.1:3306/retroxide` | such as `mysql://user:password@host:3306/retroxide` |
| `RETROXIDE_STORAGE_ROOT` | `./storage` | main ROM storage; see [[Storage]] |
| `RETROXIDE_LOW_SPACE_WARNING` | `10GB` | warn when less is free; `0` turns it off |

MySQL queries are sent in one round trip by filling in parameters on the client. Add `interpolateParams=false` to the URL to turn that off.

## Uploads and discs

| Setting | Default | Meaning |
|---|---|---|
| `RETROXIDE_MAX_UPLOAD_SIZE` | `64MB` | largest file; a bare number means MB, and `GB` works |
| `RETROXIDE_ALLOWED_UPLOAD_EXTENSIONS` | known ROM types | comma-separated list |
| `RETROXIDE_ALLOWED_UPLOAD_MIME_TYPES` | `application/octet-stream` | comma-separated list |
| `RETROXIDE_COMPRESS_DISCS` | `false` | ticks *Compress discs to CHD* by default |
| `RETROXIDE_DAT_DOWNLOAD` | `true` | download DATs from libretro |

`RETROXIDE_MAX_UPLOAD_BYTES` is an older setting, read only when `RETROXIDE_MAX_UPLOAD_SIZE` is absent.

## Workers and retention

| Setting | Default | Meaning |
|---|---|---|
| `RETROXIDE_WORKER_COUNT` | `1` | workers identifying uploads (1 to 64) |
| `RETROXIDE_SCRAPE_WORKER_COUNT` | `2` | workers fetching metadata (1 to 64) |
| `RETROXIDE_AUDIT_RETENTION_DAYS` | `90` | days audit events are kept; `0` keeps them forever |

## Sign-in

| Setting | Default | Meaning |
|---|---|---|
| `RETROXIDE_JWT_SECRET` | set by the wizard | at least 32 characters |
| `RETROXIDE_JWT_ACCESS_EXPIRY_SECS` | `3600` | access token lifetime |
| `RETROXIDE_JWT_REFRESH_EXPIRY_SECS` | `604800` | refresh token lifetime |
| `RETROXIDE_ADMIN_EMAIL`, `RETROXIDE_ADMIN_PASSWORD` | none | administrator to create; set both or neither |

Changing `RETROXIDE_JWT_SECRET` also makes stored webhook addresses unreadable; see [[Notifications]].

## Appearance

| Setting | Default | Values |
|---|---|---|
| `RETROXIDE_UI_FONT` | `pixel` | `pixel`, `ubuntu`, `system` |
| `RETROXIDE_UI_THEME` | `classic` | `classic`, `light`, `phosphor`, `amber`, `ff7-classic`, `ff7-mako`, `ff7-crimson`, `ff7-amethyst`, `ff7-midnight`, `ff7-gold` |

These are the defaults for everyone, including the sign-in page. Each user can choose their own.
