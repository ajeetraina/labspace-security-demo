# Demo #1 — Surface the Problem

`Demo 1 of 9` &nbsp; `▓░░░░░░░░`

> **The four attack vectors that keep production teams up at night:**
> Image Vulnerabilities · Supply Chain Integrity · Runtime Attack Surface · Compliance

## What are we starting with?

Open the :filelink[Dockerfile]{path="catalog-service-node/Dockerfile"}.

After the setup patch, the base image is `node:18` — a full, unoptimised image.
Let's measure the cost.

## Quick vulnerability overview

```bash
docker scout quickview catalog-service --org $$org$$
```

Scout is already pointing at the answer: one `FROM` line change eliminates
**2 critical and 25 high** CVEs immediately.

```none no-run-button
  Target             │  catalog-service:latest  │    2C    26H    25M   122L     4?
    digest           │  360db4f00cbd            │
  Base image         │  node:18                 │    2C    26H    25M   122L     4?
  Updated base image │  node:25-slim            │    0C     1H     2M    24L
                     │                          │    -2    -25    -23    -98     -4
```

## Policy evaluation

```bash
docker scout policy catalog-service --org $$org$$
```

**4/7 policies failing.** This is the **reactive "scan and fix"** cycle — developers spend
3 days researching fixes, rebuild, still hundreds of vulnerabilities remain, the cycle
repeats, and security blocks deployment.

**Let's fix this proactively, one best practice at a time.**
