# Demo #10 — Sandbox the AI Agent: Grok CLI + sbx Kits

> **The newest attack surface is the agent itself.** An autonomous coding CLI
> reads files, runs shell commands, and reaches the network on your behalf. Run
> it on the host and it inherits **your** filesystem, secrets, and network — a
> single prompt injection is enough to exfiltrate. The fix is the same idea as
> the rest of this lab: **least privilege**, applied to the agent.

## Step 1 — See the problem: the agent on the host

[Grok CLI](https://github.com/superagent-ai/grok-cli) is xAI's terminal coding
agent (`grok`). Point it at a task and it plans, edits, and runs commands:

```bash
grok --prompt "read the repo and fix the failing test"
```

Nothing above is sandboxed. `cat ~/.aws/credentials`, `env | grep KEY`, an
outbound `curl` — all of it runs as you. The agent's usefulness (real filesystem
+ shell + network access) is exactly what makes an un-sandboxed agent dangerous.

## Step 2 — The fix: Docker Sandboxes (`sbx`)

[Docker Sandboxes](https://docs.docker.com/ai/sandboxes/) run a coding agent in
an **isolated microVM** — its own kernel, its own Docker daemon, its own
filesystem, and a **deny-all** network policy. The agent can churn on your code
without ever touching your host.

```bash
sbx version
```

## Step 3 — Author a Kit for Grok

A **kit** is a declarative artifact (`spec.yaml` + optional `files/`) that pins
*everything* the sandboxed agent gets: its image, entrypoint, the exact domains
it may reach, and how its credentials are wired. It turns "works on my machine"
setup into a reviewable, shareable file.

Save this as :filelink[grok/spec.yaml]{path="grok/spec.yaml"} — a `kind: agent`
kit that builds the Grok agent from scratch:

```yaml save-as=grok/spec.yaml
schemaVersion: "1"
kind: agent
name: grok
displayName: Grok CLI
description: xAI's Grok coding agent, sandboxed — deny-all egress, no host access.

agent:
  image: "docker/sandbox-templates:shell-docker"
  aiFilename: AGENTS.md
  entrypoint:
    run: [grok]

# Default-deny egress. The agent can reach ONLY these hosts; everything else
# (pastebin, cloud metadata, your internal network) is blocked at the proxy.
network:
  serviceDomains:
    api.x.ai: xai
  serviceAuth:
    xai:
      headerName: Authorization
      valueFormat: "Bearer %s"
  allowedDomains:
    - "api.x.ai:443"                  # xAI Grok API
    - "raw.githubusercontent.com:443" # the install script
    - "github.com:443"

# The key is injected by the proxy per request — never placed in the agent's
# environment, so a compromised agent cannot read the raw key.
credentials:
  sources:
    xai:
      env:
        - GROK_API_KEY

environment:
  proxyManaged:
    - GROK_API_KEY

commands:
  install:
    - command: "curl -fsSL https://raw.githubusercontent.com/superagent-ai/grok-cli/main/install.sh | bash"
      user: "1000"
      description: Install the Grok CLI inside the sandbox

memory: |
  ## Sandbox environment
  You are Grok running inside a Docker sandbox. The workspace at
  /home/agent/workspace is the only place you can write. Network egress is
  deny-all except the domains declared in this kit. `sudo` is passwordless.
```

Set your key once in the shell — the kit tells `sbx` to pull it in and hand it
to the proxy, not to the agent:

```bash
export GROK_API_KEY=xai-your-key-here
```

## Step 4 — Run Grok in the sandbox

Point `sbx run` at the kit directory. It validates the spec, boots the microVM,
applies the network policy, installs Grok, and launches it:

```bash
sbx run --kit ./grok grok
```

```bash
sbx ls
```

The `NETWORK` column reads `deny-all`: the agent starts from *zero* reachable
hosts and is granted back only the three domains the kit declared.

## Step 5 — Prove the isolation

Two things the sandbox guarantees. First, egress is default-deny — inspect what
the policy actually blocked:

```bash
sbx policy log grok-amber-fox
```

```none no-run-button
12:04:01  ALLOW   api.x.ai:443                    allowedDomains
12:04:44  BLOCK   pastebin.com:443                deny-all (not in allowlist)
12:04:44  BLOCK   169.254.169.254:80              deny-all (cloud metadata)
```

A prompt-injected or simply buggy agent **cannot reach a host you didn't
declare** — not a paste site, not the cloud metadata endpoint, not your LAN.

Second, the API key is never in the agent's environment:

```bash
sbx exec grok-amber-fox env
```

`GROK_API_KEY` is absent — the proxy adds the `Authorization` header per request,
so the raw secret never sits in the container env or a leaked process dump.

## Step 6 — Share the kit

Because a kit is just files, it lives in git and is consumed by URL — pin it to a
tag for reproducible, reviewable agent setups across your team:

```bash no-run-button
sbx run --kit "git+https://github.com/your-org/sbx-kits.git#ref=v1.0.0&dir=grok" grok
```

## Key takeaway

> The container was step one. The supply chain was the rest. **The agent is the
> frontier.**
>
> 1. **Isolate** it — microVM sandbox, not your host shell
> 2. **Default-deny egress** — an allowlist of domains, nothing else
> 3. **Keep secrets out of reach** — proxy-injected credentials, not env vars
> 4. **Make it a reviewable artifact** — a kit in git, pinned to a tag

[Get started with Docker Sandboxes →](https://docs.docker.com/ai/sandboxes/)
