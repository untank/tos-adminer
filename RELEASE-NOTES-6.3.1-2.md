# Adminer 6.3.1-2 for TOS 7

TOS 7 Docker application package (four files) for [Adminer](https://www.adminer.org/).

Documentation revision: expanded the app-center descriptions with supported
databases and web management features, rewrote the important notes, and updated
the publisher to `Lesmor`. The upstream image and features are unchanged.

## Assets

| Architecture | File | SHA-256 |
|---|---|---|
| x86_64 | `adminer_x86_64.tar.gz` | `007b114699afaf1260a160dfa2e1022aca782ed8b6dd05f5dbeb6d2481f12b40` |
| aarch64 | `adminer_aarch64.tar.gz` | `e17b57e89ec3a09a96e2ba1f1977b4848e1a6bcfc1ae6ba3ce5fc6ce0c8387bb` |

## Details

- Upstream image: `adminer:6.3.1` (`linux/amd64`, `linux/arm64`)
- `application_type`: `docker`; `compose_project`: `adminer`; `depend`: `["DockerEngine"]`
- Web UI: host `8080` → container `8080`
- Container user: `100:101` (non-root)
- No built-in database and no persistent data.

## Validation

- x86_64: TOS 7.1.0498-beta, App Center 1.1.0012. Direct `docker compose`
  validation with the package above: cold start and restart both healthy, web
  UI HTTP 200, process running as UID 100.
- aarch64: build and static validation only; no ARM hardware was available.

## License

Upstream Adminer is available under **Apache-2.0 or GPL-2.0**. Source:
<https://github.com/vrana/adminer>. This package distributes only the TOS
integration files and does not modify the upstream application.
