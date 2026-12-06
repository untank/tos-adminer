# Adminer for TOS 7 · Docker application

TOS 7 Docker application package for [Adminer](https://www.adminer.org/)
6.3.1 (package version `6.3.1-2`). App Center installs it through DockerEngine
and runs the upstream `adminer:6.3.1` image.

## What it does

Adminer is a single-file web database manager. It connects to PostgreSQL,
MySQL/MariaDB, SQLite, SQL Server, Oracle and other databases from the
browser; it does not bundle a database and does not store credentials.

## Package

The submission archive contains exactly four files:

```text
adminer_<arch>.tar.gz
├── config.ini
├── adminer.lang
├── adminer.svg
└── docker-compose.yml
```

- `application_type`: `docker`
- `compose_project`: `adminer`
- `depend`: `["DockerEngine"]`
- Web UI: `x-app-meta.web` port `8080`, protocol `http`
- Web: host `8080` → container `8080`
- Container user: `100:101` (image user `adminer`)

## Requirements

- TOS 7.1, x86_64 (`amd64`) or aarch64 (`arm64`)
- DockerEngine installed and enabled in App Center
- Host port `8080` free
- A reachable database to manage

## Build

```bash
./build.sh x86_64
# -> dist/adminer_x86_64.tar.gz

./build.sh aarch64
# -> dist/adminer_aarch64.tar.gz
```

`build.sh` validates the four-file archive, `config.ini`, 26-locale lang, SVG
icon, and compose rules (fixed image tag, non-root user, healthcheck,
`x-app-meta`, no privileged/host network).

## Install

Docker applications are installed by App Center from the online package; the
local `/app/install/manual` path does not support Docker applications. For
local functional validation:

```bash
cd <package-dir>
docker compose up -d
```

Then open `http://<NAS-IP>:8080`.

## Lifecycle

- App Center manages compose pull/create/start and uninstall.
- Docker applications do **not** support in-place upgrade; uninstall and
  reinstall.
- Adminer has no persistent data of its own; database credentials are entered
  per session.

## Validation

- x86_64: direct Docker Compose deployment on TOS `7.1.0498-beta`
  (Docker `29.4.0`, Compose `5.1.2`); container healthy, web UI reachable,
  non-root user.
- aarch64: built and statically validated; no ARM hardware install was
  performed.

## Notes

- Adminer 6.3.1 requires PHP 8.4+; the upstream `adminer:6.3.1` image includes
  it. For older databases/PHP compatibility, pin a different upstream tag.
- Upstream license: **Apache-2.0 or GPL-2.0**. Keep `LICENSE` and publish any
  packaging changes.

## License

Apache-2.0 or GPL-2.0. Upstream: <https://github.com/vrana/adminer>.
