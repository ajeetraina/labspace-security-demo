# Demo #10 — Customize a Docker Hardened Image

> **Hardened, but yours.** DHI images are intentionally minimal — sometimes _too_
> minimal for a real workload. Customization lets you add exactly the packages,
> certificates, or tools you need **without giving up** the near-zero-CVE posture,
> the signed attestations, or the automatic rebuild-on-patch guarantee.

## Why customize?

The DHI runtime we migrated to in **Demo #8** is distroless — no shell, no `git`,
no `curl`. That is great for the attack surface, but sometimes a workload genuinely
needs one or two extra packages (a CA bundle, `git` for a clone step, a language
runtime). Rather than hand-rolling an unhardened layer on top, you customize the
image itself. There are three governed ways to do it:

| Method | Best for | Notes |
|--------|----------|-------|
| Docker Hub UI | Quick, point-and-click changes | Repositories → **Customizations** tab |
| `docker dhi` CLI | Scriptable / repeatable changes | Spec file in version control |
| Terraform provider | Infrastructure-as-code | Declarative, reviewable in PRs |

> **Subscription note:** Customizing a _mirrored_ DHI through the Hub, the CLI, or
> Terraform requires a **DHI Select or Enterprise** plan. **Demo #11** covers the
> **Community**-tier path — pulling hardened packages into your _own_ Dockerfile.

> **The guarantee that matters:** when the base Docker Hardened Image receives a
> security patch — or one of your OCI artifacts changes — Docker **rebuilds your
> customization automatically** in the background. Continuous compliance by
> default, with no manual work.

## Method 1 — The `docker dhi` CLI

You already authenticated in **Setup**. Scaffold a customization for the Node.js
image — `prepare` prints a starting spec you then edit:

```bash
docker dhi customization prepare node 24-debian13 --org $$org$$ --destination $$org$$/dhi-node --name node-with-git
```

Edit the spec to add the packages, artifacts, and platforms you need, then **Save**
it as `my-customization.yaml`:

```yaml save-as=my-customization.yaml
name: node-with-git

targets:
  - destination: $$org$$/dhi-node
    tag_definition_id: node/debian13/24

contents:
  packages:
    - git
    - curl
  # Layer OCI artifacts you have pushed to the same namespace —
  # e.g. a custom root-CA bundle or an extra tool.
  artifacts:
    - name: $$org$$/my-certs:latest
      includes:
        - etc/ssl/certs

platforms:
  - linux/amd64
  - linux/arm64

compression: ZSTD
```

Create the customization:

```bash
docker dhi customization create my-customization.yaml --org $$org$$
```

List what you have:

```bash
docker dhi customization list --org $$org$$
```

Docker kicks off a build immediately — watch it:

```bash
docker dhi customization build list cst_7f3a9c --org $$org$$
```

## Method 2 — The Docker Hub UI

Prefer clicking? The same result, no CLI:

1. **Repositories** → your mirrored DHI → the **Customizations** tab → **Create customization**.
2. **Add packages** — search and select OS packages from the distribution's hardened repository.
3. **Add OCI artifacts** — first pick the repository, then the tag, then the paths to include (certs, agents, extra tools you pushed to the _same namespace_).
4. Set platforms, compression, and any labels / entrypoint overrides → **Save**.

## Pull and verify

Pull your customized image:

```bash
docker pull $$org$$/dhi-node:24-debian13
```

`git` is now on the image — **without** adding a shell or a package manager:

```bash
docker run --rm $$org$$/dhi-node:24-debian13 git --version
```

Confirm it still passes every policy and keeps its signed attestations:

```bash
docker scout quickview $$org$$/dhi-node:24-debian13 --org $$org$$
```

## What you kept

| Property | Stock DHI runtime | Your customized DHI |
|----------|-------------------|---------------------|
| Added packages | — | `git`, `curl` (hardened) |
| CVEs (critical/high) | 0C 0H | 0C 0H |
| Signed SBOM / VEX / SLSA | ✓ | ✓ |
| Distroless runtime (no shell) | ✓ | ✓ |
| Auto-rebuild on base patch | ✓ | ✓ (rebuilds _your_ layer too) |

> Customization is **additive and governed**: you get the packages a workload
> needs while Docker keeps the supply-chain guarantees intact — and re-applies
> them on every upstream patch.
