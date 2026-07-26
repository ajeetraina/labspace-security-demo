# Setup

## 1. Docker org setup

Set the **organization** you'll use throughout. Every `$$org$$` reference in later
sections substitutes whatever you set here.

::variableDefinition[org]{prompt="What is your Docker Organization?"}

## 2. DHI tier selection

DHI offers both a **free tier** and a **paid tier**.

- **Free tier** — images at the `dhi.io` registry, no Docker Hub subscription needed
- **Paid tier** — images mirrored into your org on Docker Hub

> **How to choose?** Use the free tier unless you have a paid plan and have the
> `dhi.io/node` image mirrored in your organization.

::variableSetButton[Use the free tier]{variables="tier=free,dhiPrefix=dhi.io/"}

::variableSetButton[Use the paid tier ($$org$$)]{variables="tier=paid,dhiPrefix=$$org$$/dhi-"}

## 3. Docker login

```bash
docker login
```

:::conditionalDisplay{variable="tier" requiredValue="free"}
Also log in to the `dhi.io` registry:

```bash
docker login dhi.io
```
:::

## 4. Configure Docker Scout organization

```bash
docker scout config organization $$org$$
```

## 5. Clone and bootstrap the project

The setup script applies a patch that deliberately introduces a vulnerable state —
old base image and downgraded dependencies — so we can demonstrate the full security
journey from the bottom up.

```bash
git clone https://github.com/dockersamples/catalog-service-node
```

```bash
cd catalog-service-node
```

```bash
./demo/sdlc-e2e/setup.sh
```

Clean up any leftover containers and install dependencies:

```bash
docker rm $(docker ps -a -q) -f
```

```bash
npm install
```

Pre-build the initial image so Scout has something to analyse:

```bash
docker build -t catalog-service --sbom=true --provenance=mode=max .
```

You're ready. Head to **Demo #1** to measure what this `node:18` image costs you.
