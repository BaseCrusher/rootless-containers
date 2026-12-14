# rootless-containers

A collection of Docker images I use myself. They are secure and rootless — each
runs as an unprivileged user, not root.

> [!WARNING]
> These images have moved. Each one now lives in its own repository under
> [M-S-Software-Engineering-AG](https://github.com/orgs/M-S-Software-Engineering-AG/repositories),
> named `rootless-containers-<name>` — for example `coredns` is now
> `rootless-containers-coredns`.

## Images

- [coredns](coredns/) — CoreDNS with the acmednschallenge, traefik, and records
  plugins, cloned from git at pinned refs listed in `coredns/plugins.json`.
  No Corefile to mount — it is generated at startup from `COREDNS_*` env vars.
  `coredns/modules.json` sets version floors for Go dependencies with an
  advisory but no CoreDNS release to bump to. An optional, off-by-default helper
  expands a whole `A`-record pool from one `COREDNSARECORDS_<GROUP>` variable.
- [crowdsec](crowdsec/) — CrowdSec on distroless: the release binaries lifted out
  of the official image, its preloaded hub and GeoLite2 databases, and no
  `docker_start.sh`. The env vars that script reads do not work here; mount your
  own `config.yaml` (a ConfigMap) to change settings, baked `cscli` slots in
  `container-supervisor` register the agent with the local and central APIs,
  install collections and register bouncers (`for_each`, one per bouncer) before
  the agent starts, and `docker exec cscli …` does the rest. Bouncers are
  registered through a small `register-bouncer` helper that takes the key from a
  flag, an env var (`--key-env`) or a mounted file (`--key-file`); a
  `register-capi` helper registers with the CrowdSec Central API once and skips
  on later starts. Notification plugins are not included.
- [crowdsec-web-ui](crowdsec-web-ui/) — the
  [CrowdSec Web UI](https://github.com/TheDuffman85/crowdsec-web-ui) dashboard on
  distroless Node.js: a React/Vite front end, a Hono/Node back end and a
  `better-sqlite3` database, built from source at a pinned git ref and dropped
  onto `nodejs24-debian13`. Runs as `nonroot` from the start, so upstream's
  `gosu` + root `docker-entrypoint.sh` — whose job is to `chown /app/data` and
  drop from root — is gone; `/app/data` must be writable by uid 65532 (use a
  named volume). Point it at your CrowdSec LAPI with `CONFIG_INSTANCE_LAPI_*`
  env vars or the generated `config.yaml`.
- [valkey](valkey/) — Valkey on distroless: the upstream `valkey-server` and
  `valkey-cli` binaries copied out of `valkey/valkey` (the Debian, glibc image),
  with only the four libraries the base lacks (`libsystemd`, `libcap`, `libz`,
  `libzstd`) `ldd`-resolved alongside them. Runs as `nonroot` from the start, so
  the official `docker-entrypoint.sh` — whose job is to drop from root — is
  dropped with it. No baked config; pass flags as container arguments or mount a
  `valkey.conf`.
- [traefik](traefik/) — Traefik on `scratch`: the upstream release binary, a CA
  bundle and nothing else. Binds ports 80/443 without root via
  `cap_net_bind_service`; the Docker provider goes through
  [docker-socket-proxy-go](https://github.com/M-S-Software-Engineering-AG/docker-socket-proxy-go),
  the image never touches `docker.sock` itself. Ships an optional `certwatcher`
  that turns a directory of certificates — the ones `coredns` issues, say — into
  a dynamic configuration Traefik reloads on its own, and an optional
  `access-log-exporter` that pushes the access log to CrowdSec over HTTP,
  identically on Swarm and Kubernetes. The
  [crowdsec-bouncer-traefik-plugin](https://github.com/maxlerebourg/crowdsec-bouncer-traefik-plugin)
  source is baked in (pinned by `CROWDSEC_PLUGIN_VERSION`) and loaded offline as
  a local plugin. Configured through
  `TRAEFIK_*` env vars only; flags passed as container arguments do not reach
  Traefik. An optional `envelope` step renders dynamic configuration from
  `TRAEFIKCONFIG_`-prefixed env vars when mounting a file is awkward.
- [kubectl](kubectl/) — `kubectl` on distroless: the upstream static binary
  copied out of `registry.k8s.io/kubectl` and nothing else — no shell, no
  package manager. Runs as `nonroot`; mount your kubeconfig at
  `/home/nonroot/.kube/config`.

### Health checks

The HTTP services (`coredns`, `crowdsec`, `crowdsec-web-ui`, `traefik`) bundle a tiny static
`healthcheck` binary — built once from `_shared/healthcheck`, a stdlib Go GET
that exits non-zero on any non-`200` — so a shell-less image can still run a
binary-form `HEALTHCHECK`. It is shipped, not baked in, because each service's
health endpoint is opt-in; the per-image README gives the line. `valkey` bakes a
`valkey-cli ping` check instead, and `kubectl` is a one-shot CLI with nothing to
probe.

## Usage

```sh
docker run --rm ghcr.io/basecrusher/rootless-containers/coredns:v1.14.7-6.2
```

Or build it yourself:

```sh
cd <image> && docker buildx bake
```

## Published images

Pushes to `main` that touch an image's folder build and publish it to this
repo's GitHub Container Registry:

| Tag | Base |
| --- | --- |
| `<version>-<image-rev>`, `<version>-Y`, `latest` | the image's own base — no shell, no package manager |
| `<version>-<image-rev>-debug`, `<version>-Y-debug`, `latest-debug` | same base plus a busybox shell for `docker exec` |

Every image ships a `-debug` flavour. The distroless images get it from the
`:debug-nonroot` base; `traefik` is built `FROM scratch`, so its debug variant
copies in Debian's static busybox with the applets symlinked into `/bin`.

### Tag format

Every non-floating tag is `<version>-Y.Z` or the rolling `<version>-Y`, and the
workflow **aborts before building** any image whose tags don't match — see the
`Enforce image tag format` step in `.github/common/build`. Only `latest` and
`dev` (each optionally `-debug`) are exempt.

- `<version>` — the packaged upstream software (for coredns, its
  `COREDNS_VERSION`), so the tag says exactly what is inside. Usually
  `vX.X.X`, but the format follows however that upstream versions itself.
- `Y` — the image revision's **major**: bump it when the same upstream version
  is repackaged with breaking changes to the image (extra software, a moved
  path, a changed default).
- `Z` — the image revision's **minor**: bump it for fixes that keep the current
  featureset (a base-layer CVE rebuild, a config tweak).

`Y.Z` is the `IMAGE_REVISION` bake variable (default `1.2`); `<version>` is the
per-image version variable. `<version>-Y` is a rolling tag that always points at
the newest `Z` of that revision. `latest` follows `main`. Pin to a full
`<version>-Y.Z` when a deployment must keep running a known build.

Before anything is built the workflow lints the Dockerfile with
[droast](https://github.com/immanuwell/dockerfile-roast); after the push it
scans the published image with
[Trivy](https://github.com/aquasecurity/trivy-action) and fails on any fixable
`HIGH` or `CRITICAL` vulnerability.

Each image also rebuilds nightly, so a vulnerability published against a base
layer after the fact still turns into a failing Trivy scan. Pull requests run
the same lint and build without publishing, which is what validates a
dependency bump before it reaches `main`.

Each image also gets its own nightly `<image>-scan` workflow that scans its
published tags — including `latest-debug` — without rebuilding, so the registry
still gets a verdict on a night the build itself breaks, and a failure names the
image directly. Those are thin callers of the `scan-published` composite
action, which takes the container folder name and scans both its published tags.

The shared steps live in `.github/common` as composite actions: `build` lints
and bakes a container folder, `scan` applies the vulnerability policy to one
image, and `scan-published` logs in and runs `scan` against both published tags.
Each workflow in `.github/workflows` is then just its triggers plus a call to
those.

## Dependency updates

[Renovate](https://docs.renovatebot.com) opens a pull request per update. It
tracks the version variables in each `docker-bake.hcl` and `Dockerfile` (via
the `# renovate:` annotation above each one), the plugin pins in
`coredns/plugins.json`, base images, and GitHub Actions. Configuration lives in
`renovate.json`.

## Cross-platform builds

Each folder carries a `docker-bake.hcl` listing the platforms that image is
built for, so one command produces every architecture:

```sh
cd <image> && docker buildx bake
```

Run it from the image's folder: each bake file declares `context = "."`, which
buildx resolves against the working directory, not against the bake file. That
is how CI builds them too — the workflow passes the folder as the build source.

Built with [Buildx](https://docs.docker.com/build/) for multi-platform images.
