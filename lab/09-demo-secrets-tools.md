# Demo #7 — BP#6, #7, #8: Secrets, Dev Tools, OS Tools

`Demo 7 of 9` &nbsp; `▓▓▓▓▓▓▓░░`

> **Best Practices #6, #7, #8:** Secrets must never be baked in.
> Production images must exclude dev and OS tools.

## BP#6 — Secrets and containers

Containers often need credentials: DB passwords, TLS certs, API keys, SSH keys.

The **wrong** approaches — all visible to attackers:

| Location | Risk |
|----------|------|
| In source code | Visible to anyone with repo access |
| Built into the image | Visible via `docker history` |
| In execution scripts committed to SCM | Same as source code |
| In an environment variable | Shows in log dumps, visible to all processes |
| In a file on disk | Available to any process on the machine |
| **In a secrets vault** | **Only available to the process asking for it ✓** |

### Inspect image layers — confirm no secrets leaked

```bash
docker history catalog-service:slim
```

Look through every layer — no credentials, tokens, or keys should be visible.

### BuildKit build-time secrets (never written to any layer)

```dockerfile no-run-button
# WRONG — SSH key baked into layer forever
RUN cp /root/.ssh/id_rsa /app/key

# RIGHT — BuildKit secret, never written to any layer
RUN --mount=type=secret,id=mysecret cat /run/secrets/mysecret
```

```bash
docker build --secret id=mysecret,src=./mysecret.txt -t myapp .
```

## BP#7 — Which dev tools survive in the slim image?

Probe the production image for dev tooling. Each command runs `which <tool>` and
falls back to an `echo` only when the tool is **absent** — so a printed path means
the tool is still there.

`node:25-slim` still bundles the Node toolchain — `npm` and `yarn` are present:

```bash
docker run --rm catalog-service:slim which npm || echo "npm not found — good"
```

```bash
docker run --rm catalog-service:slim which yarn || echo "yarn not found — good"
```

But `git` was never installed in the slim variant:

```bash
docker run --rm catalog-service:slim which git || echo "git not found — good"
```

## BP#8 — Which OS tools survive?

The slim image already dropped the classic download tools — `curl`, `wget`, and
`sudo` are all gone:

```bash
docker run --rm catalog-service:slim which curl || echo "curl not found — good"
```

```bash
docker run --rm catalog-service:slim which wget || echo "wget not found — good"
```

```bash
docker run --rm catalog-service:slim which sudo || echo "sudo not found — good"
```

…but because it is Debian-based, the **package manager is still there** — `apt-get`
prints a path:

```bash
docker run --rm catalog-service:slim which apt-get || echo "apt-get not found — good"
```

> **Why does this matter?** `node:25-slim` is a big improvement over `node:18`, but it
> still ships `npm`, `yarn`, and `apt-get` — tools an attacker with code execution can
> use to fetch payloads or install software. That remaining surface is exactly what a
> **distroless** DHI runtime removes in Demo #8.

## Attack surface count so far

```bash
docker scout cves catalog-service:slim --format only-packages --org $$org$$
```

Started at **693 packages** (`node:18` base). Now at **272** (`node:25-slim`).
Demo #8 takes the DHI runtime base to **~12**.
