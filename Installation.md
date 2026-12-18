Retroxide is a single binary that serves the web app and the API on one port. It needs no other files or programs.

## Docker

```sh
docker run -d --name retroxide -p 3000:3000 \
  -v retroxide-data:/app/data \
  -v retroxide-storage:/app/storage \
  ghcr.io/lcmps/retroxide:latest
```

Then open http://localhost:3000. The database and configuration live in `retroxide-data`, the ROMs in `retroxide-storage`.

From a copy of the repository, `docker compose up -d` builds the image and does the same.

## Binary

Download the one for your system from [Releases](https://github.com/lcmps/retroxide/releases), make it executable and run it. `SHA256SUMS` lists the checksums.

```sh
chmod +x retroxide-linux-amd64
./retroxide-linux-amd64
```

It writes its configuration, database and ROMs to the current folder unless you choose otherwise during setup.

## From source

You need Go 1.27+ and Node.js with npm. No C compiler is needed.

```sh
make build
./bin/retroxide
```

## First run

Without a `RETROXIDE_JWT_SECRET`, the server starts in setup mode and opens a wizard. It asks for:

1. the database: SQLite, or MySQL with a connection test
2. the ROM storage folder
3. the administrator account

It then generates a secret, checks the database, saves the settings to `RETROXIDE_CONFIG_FILE` (`./.env` by default, readable only by you) and starts the app without a restart. The administrator's password is used once to create the account and is not written to the file. Fields already set by environment variables are read-only.

> **Finish setup before exposing the server to an untrusted network.** The setup pages need no sign-in until the configuration is saved.

To supply your own secret, use at least 32 characters:

```sh
export RETROXIDE_JWT_SECRET="$(openssl rand -base64 48)"
```

## Behind a reverse proxy

The server speaks plain HTTP. Beyond a trusted network, put it behind a proxy that handles TLS, such as Caddy or nginx, and set:

- `RETROXIDE_TRUSTED_PROXIES` to the proxy's addresses, such as `127.0.0.1,10.0.0.0/8`. Without it, sign-in throttling and the audit log see the proxy's address instead of the visitor's.
- `RETROXIDE_PUBLIC_URL` to the address people open, so notifications can link to ROM pages.

## Upgrading

Database migrations run at startup. Files stored by older versions move into the current folder layout on first start; the log says how many moved and whether any are missing.
