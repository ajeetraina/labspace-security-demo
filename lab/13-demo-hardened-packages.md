# Demo #11 — Hardened System Packages in Your Own Dockerfile

> **Community-tier hardening.** Even without mirroring a DHI, you can pull Docker's
> **hardened system packages** — built from source, patched, and cryptographically
> signed by Docker — straight into any Alpine or Debian image through `apk` / `apt`.

## The idea

Docker publishes **8,000+ hardened packages** at the public `dhi.io` repository.
Point your package manager at it and install Docker's signing key; from then on
every package you install is signature-verified with SLSA provenance — no
subscription required. This is the same package supply chain the DHI base images
are built from, made available to your _own_ builds.

## Alpine

Create a `Dockerfile` and **Save** this Alpine variant:

```dockerfile save-as=Dockerfile
FROM alpine:3.23

# Install Docker's package signing key
RUN cd /etc/apk/keys && \
    wget https://dhi.io/keyring/dhi-apk@docker-0F81AD7700D99184.rsa.pub

# Replace the default repositories with the hardened package repository
RUN echo "https://dhi.io/apk/alpine/v3.23/main" > /etc/apk/repositories

# Now every package resolves to a Docker-hardened, signed build
RUN apk update && \
    apk add libpng
```

Build it:

```bash
docker build -t myapp:alpine-hardened .
```

Your image now resolves packages from the hardened repository:

```bash
docker run --rm myapp:alpine-hardened cat /etc/apk/repositories
```

Inspect the installed package — signed and provenance-backed:

```bash
docker run --rm myapp:alpine-hardened apk info -a libpng
```

## Debian

The same pattern works for Debian with `apt`. **Save** this variant:

```dockerfile save-as=Dockerfile
FROM debian:trixie-slim

# Install the signing key
RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates curl gnupg \
    && rm -rf /var/lib/apt/lists/*
RUN curl -fsSL https://dhi.io/keyring/dhi-deb-gpg.D46852F6925E9F71.key \
    | gpg --dearmor -o /usr/share/keyrings/dhi-deb.gpg

# Add the hardened package repository
RUN echo "deb [signed-by=/usr/share/keyrings/dhi-deb.gpg] https://dhi.io/deb/debian/main trixie main" \
    > /etc/apt/sources.list.d/dhi.list

# Install hardened packages
RUN apt-get update && apt-get install -y jq \
    && rm -rf /var/lib/apt/lists/*
```

Build it:

```bash
docker build -t myapp:debian-hardened .
```

## How the verification works

The package manager verifies each package's signature **during installation** and
refuses anything that fails — you do not have to run a separate check. Every
hardened package also carries per-package attestations, so provenance is traceable
right down to the individual `.apk` / `.deb`.

| | Standard distro package | Docker hardened package |
|---|---|---|
| Built from source by Docker | No | Yes |
| Signature | Distro-signed | Docker-signed, auto-verified on install |
| SLSA provenance per package | No | Yes (Level 3) |
| CVE remediation SLA | Best effort | Docker-backed |

Browse what's available or request a package:

- Alpine index — `https://dhi.io/apk/alpine/v3.24/main/index.html`
- Debian index — `https://dhi.io/deb/debian/main/index.html`
- Requests — open an issue in the [DHI catalog repo](https://github.com/docker-hardened-images/catalog/issues)

> **Two paths, one goal.** **Demo #10** hardens a _mirrored image_ you pull;
> **Demo #11** hardens the _packages_ inside an image you build. Combine them for
> defense in depth — a hardened base **and** a hardened package supply chain.

[Get started with DHI →](https://docs.docker.com/dhi/get-started/)
