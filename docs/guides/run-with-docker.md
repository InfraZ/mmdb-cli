---
sidebar_position: 4
sidebar_label: Run with Docker
description: Step-by-step guide to running MMDB CLI from the official container image, with samples for every command
tags:
  - cli
  - mmdb
  - mmdb-cli
  - geoip
  - guides
  - docker
  - container
---

# Run with Docker

This guide shows how to use MMDB CLI without installing a binary, by running the
official container image. It covers the container contract (entrypoint, working
directory, user), mounting your files, and a worked sample for every command.

If you just want the short version, see
[Installation → Docker](../installation#installation-docker).

## Prerequisites

- Docker Engine or Docker Desktop
- A directory on your machine that holds the `.mmdb` / `.json` files you want to
  work with

Images are published to the GitHub Container Registry for `linux/amd64` and
`linux/arm64`. Public images need no login to pull.

```bash
docker pull ghcr.io/infraz/mmdb-cli:latest
```

| Tag | Points to |
| :-- | :-- |
| `latest` | Latest commit on `main` |
| `X.Y.Z` (e.g. `0.5.0`) | The matching `vX.Y.Z` release (immutable) |

:::tip[Pin a version]

For anything scripted, pin a release tag or a digest instead of `latest`:

```bash
docker pull ghcr.io/infraz/mmdb-cli:0.5.0
# or fully reproducible:
docker pull ghcr.io/infraz/mmdb-cli@sha256:<digest>
```

:::

---

## The container contract

| Property | Value | Why it matters |
| :-- | :-- | :-- |
| `ENTRYPOINT` | `mmdb-cli` | Pass the subcommand and flags directly: `docker run ... <image> inspect ...` |
| `WORKDIR` | `/data` | Relative paths resolve here — mount your files at `/data` |
| User | non-root, UID `1000` | Add `--user` when a command must write files back to the host |

The general shape of every command is:

```bash
docker run --rm -v "$PWD:/data" ghcr.io/infraz/mmdb-cli:latest <command> [flags]
```

- `--rm` removes the container when it exits.
- `-v "$PWD:/data"` mounts your current directory into the container's working
  directory, so `-i GeoLite2-City.mmdb` refers to `./GeoLite2-City.mmdb`.

:::caution[SELinux hosts]

On Fedora, RHEL, and derivatives, add `:z` to the mount so it is relabelled:
`-v "$PWD:/data:z"`.

:::

---

## Step 1 — Check the version

No file access is needed, so no mount is required:

```bash
docker run --rm ghcr.io/infraz/mmdb-cli:latest version
```

To lock your workflow to an exact build, run a specific tag:

```bash
docker run --rm ghcr.io/infraz/mmdb-cli:0.5.0 version
```

---

## Step 2 — Read database metadata

```bash
docker run --rm -v "$PWD:/data" ghcr.io/infraz/mmdb-cli:latest \
  metadata -i GeoLite2-City.mmdb
```

Ask for JSON instead of YAML:

```bash
docker run --rm -v "$PWD:/data" ghcr.io/infraz/mmdb-cli:latest \
  metadata -i GeoLite2-City.mmdb -f json
```

---

## Step 3 — Inspect IPs and networks

Single IP:

```bash
docker run --rm -v "$PWD:/data" ghcr.io/infraz/mmdb-cli:latest \
  inspect -i GeoLite2-City.mmdb 8.8.8.8
```

Multiple IPs and a CIDR in one call:

```bash
docker run --rm -v "$PWD:/data" ghcr.io/infraz/mmdb-cli:latest \
  inspect -i GeoLite2-City.mmdb 8.8.8.8 1.1.1.1 203.0.113.0/24
```

JSON output for scripting:

```bash
docker run --rm -v "$PWD:/data" ghcr.io/infraz/mmdb-cli:latest \
  inspect -i GeoLite2-City.mmdb -f json 8.8.8.8
```

Pipe straight into `jq` on the host (the container writes to stdout):

```bash
docker run --rm -v "$PWD:/data" ghcr.io/infraz/mmdb-cli:latest \
  inspect -i GeoLite2-City.mmdb -f json 8.8.8.8 | jq '.[0].records'
```

---

## Step 4 — Dump a database to a dataset

Dumping writes a new file, so run as your own user with `--user` to keep the
output owned by you:

```bash
docker run --rm -v "$PWD:/data" --user "$(id -u):$(id -g)" \
  ghcr.io/infraz/mmdb-cli:latest \
  dump -i GeoLite2-ASN.mmdb -o geolite2-asn.json -f json
```

Without `--user`, `geolite2-asn.json` would be created as UID `1000`.

---

## Step 5 — Generate an MMDB from a JSON dataset

```bash
docker run --rm -v "$PWD:/data" --user "$(id -u):$(id -g)" \
  ghcr.io/infraz/mmdb-cli:latest \
  generate -i dataset.json -o custom.mmdb
```

Both `dataset.json` (input) and `custom.mmdb` (output) live in the mounted
directory. See [Dataset Schema](../dataset-schema) for the input format.

---

## Step 6 — Update an existing database

```bash
docker run --rm -v "$PWD:/data" --user "$(id -u):$(id -g)" \
  ghcr.io/infraz/mmdb-cli:latest \
  update -i GeoLite2-Country.mmdb -o GeoLite2-Country-Updated.mmdb -d updates.json
```

---

## Step 7 — Verify a database

```bash
docker run --rm -v "$PWD:/data" ghcr.io/infraz/mmdb-cli:latest \
  verify -i GeoLite2-Country-Updated.mmdb
```

The exit code is non-zero on failure, so this works directly in a CI gate.

---

## Step 8 — Diff two databases

The `diff` command takes both files as positional arguments, so mount the
directory that contains them:

```bash
docker run --rm -v "$PWD:/data" ghcr.io/infraz/mmdb-cli:latest \
  diff GeoLite2-City-old.mmdb GeoLite2-City-new.mmdb
```

Scope the diff to specific IPs or CIDRs by appending them:

```bash
docker run --rm -v "$PWD:/data" ghcr.io/infraz/mmdb-cli:latest \
  diff GeoLite2-City-old.mmdb GeoLite2-City-new.mmdb 1.0.0.0/8
```

If the two databases live in different directories, mount each one and pass full
container paths:

```bash
docker run --rm \
  -v "/srv/releases/2024-01:/in/a:ro" \
  -v "/srv/releases/2024-02:/in/b:ro" \
  ghcr.io/infraz/mmdb-cli:latest \
  diff /in/a/GeoLite2-City.mmdb /in/b/GeoLite2-City.mmdb
```

`diff` exits `0` when the files are identical and `1` when they differ.

---

## Make it feel like a local binary

### Shell alias

```bash
alias mmdb-cli='docker run --rm -v "$PWD:/data" --user "$(id -u):$(id -g)" ghcr.io/infraz/mmdb-cli:latest'
```

Then use it exactly like the installed CLI:

```bash
mmdb-cli version
mmdb-cli inspect -i GeoLite2-City.mmdb 8.8.8.8
mmdb-cli generate -i dataset.json -o custom.mmdb
```

Add the line to `~/.bashrc` or `~/.zshrc` to make it permanent.

### Shell function (pins a version)

```bash
mmdb-cli() {
  docker run --rm \
    -v "$PWD:/data" \
    --user "$(id -u):$(id -g)" \
    ghcr.io/infraz/mmdb-cli:0.5.0 "$@"
}
```

---

## Use it in CI

### GitHub Actions

```yaml
jobs:
  validate-mmdb:
    runs-on: ubuntu-latest
    container: ghcr.io/infraz/mmdb-cli:0.5.0
    steps:
      - uses: actions/checkout@v6
      - name: Verify database
        run: mmdb-cli verify -i data/GeoLite2-City.mmdb
```

When a job runs `container:`, the checkout is already at the working directory,
so no volume flags are needed.

### One-off in any pipeline

```bash
docker run --rm -v "$PWD:/data" ghcr.io/infraz/mmdb-cli:0.5.0 \
  verify -i data/GeoLite2-City.mmdb
```

---

## Docker Compose

Handy when you always work against the same directory:

```yaml
services:
  mmdb-cli:
    image: ghcr.io/infraz/mmdb-cli:latest
    user: "1000:1000"
    volumes:
      - ./data:/data
```

```bash
docker compose run --rm mmdb-cli metadata -i GeoLite2-City.mmdb
docker compose run --rm mmdb-cli inspect -i GeoLite2-City.mmdb 8.8.8.8
```

Set `user:` to your own `id -u:id -g` if commands need to write files back.

---

## Verify image provenance

Every image ships with SLSA build provenance and an SBOM attestation. Inspect
them with Buildx:

```bash
docker buildx imagetools inspect ghcr.io/infraz/mmdb-cli:latest
```

---

## Troubleshooting

| Symptom | Cause | Fix |
| :-- | :-- | :-- |
| `no such file or directory` for a file you can see | The file is not under the mounted path | Run from the directory that holds it, or adjust `-v` |
| Output files owned by `1000` / `nobody` | Container runs as non-root | Add `--user "$(id -u):$(id -g)"` |
| `permission denied` writing to `/data` | Host directory not writable by your UID, or SELinux | Fix host permissions; add `:z` to the volume on SELinux hosts |
| `permission denied` on the socket / registry | Trying to pull a private image | Make the package public, or `docker login ghcr.io` |
| Wrong CPU architecture | Host is not amd64/arm64 | Build from source, or use `--platform` with emulation |
| `exec format error` after `docker run` | Passed a shell command instead of CLI args | The entrypoint is `mmdb-cli`; pass only the subcommand and flags |

---

## See also

- [Installation → Docker](../installation#installation-docker) — quick reference
- [Capabilities](../capabilities) — full command overview
- [Create a Custom MMDB from Scratch](./create-custom-mmdb)
- [Modify a GeoIP Database](./modify-geoip-database)
