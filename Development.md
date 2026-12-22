You need Go 1.27+ and Node.js with npm.

## Running with live reload

```sh
make run                # backend, from the repository root
make frontend-install   # once
make frontend-dev       # in a second terminal
```

Vite proxies `/api` and `/health` to `http://127.0.0.1:3000`; set `VITE_API_PROXY_TARGET` to change that. Gin runs in release mode unless `GIN_MODE` is set.

## Commands

| Command | Purpose |
|---|---|
| `make build` | frontend, then `bin/retroxide` |
| `make backend-build` | the binary without rebuilding the frontend |
| `make release` | binaries for Linux, macOS and Windows |
| `make test`, `make race`, `make vet` | Go tests, the race detector (needs a C compiler), and vet with a `gofmt` check |
| `make check` | all three |
| `make check-all` | the same, plus frontend tests, type check and build |
| `make integration-mysql` | database tests against `RETROXIDE_TEST_MYSQL_URL`; set `RETROXIDE_TEST_MYSQL_UPGRADE_URL` to an empty database to test upgrading too |
| `make types` | regenerate `frontend/src/lib/api/generated.ts` from the Go types |
| `make bench` | benchmarks |
| `make docker-build` | the Docker image |

## Layout

| Folder | Contents |
|---|---|
| `domain/` | entities, value objects and rules |
| `application/` | use cases, and the interfaces they need |
| `infrastructure/` | database, storage, hashing, discs, scraping, configuration |
| `interface/http/` | routes, middleware and translations |
| `interface/web/` | the embedded frontend build |
| `factory/` | puts the application together |
| `bootstrap/` | startup, signals and shutdown |
| `frontend/` | SvelteKit app: Svelte 5, TypeScript, Vite, Vitest |

## Architecture

- `domain` depends only on itself and the standard library.
- `application` uses domain types and defines interfaces; `infrastructure` implements them.
- `interface/http` turns requests into use cases.
- Dependencies are built only in `factory/`, with plain constructors: no DI framework and no globals. Its tests enforce these rules.

`bootstrap.Build` calls `factory.NewApplication`, which opens one database, shares the repositories between the HTTP services and the workers, creates the configured administrator and builds the router. `bootstrap` then owns startup and shutdown.

## Discs

[chdman-go](https://github.com/lcmps/chdman-go) compresses and decompresses CHDs. `infrastructure/chd` adds the track layout, including GD-ROM, and an ordered parallel copy. The fixtures in its `testdata` come from MAME's chdman, so the tests compare against the reference implementation.

## Frontend text

Text uses `t('key', 'English')`. Add each key to both `interface/http/i18n/en.json` and `pt-BR.json`. The Go tests fail if a key is missing from either catalog, if its English differs from the frontend's, or if a catalog keeps a key the frontend no longer uses.

## API types

The frontend's API types are generated from the Go types by `scripts/tsgen`. After changing a type the frontend uses, run `make types`; `scripts/tsgen/roots.go` lists the types and constants it starts from.
