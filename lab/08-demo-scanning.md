# Demo #6 — BP#5: Scan Continuously, Not Just at Build

> **Best Practice #5:** New CVEs are disclosed every day against images you built
> months ago. Scanning must happen throughout the entire SDLC — at code, build,
> registry push, and in production.

## The three Scout commands

**Quickview — fast summary:**

```bash
docker scout quickview catalog-service:slim --org $$org$$
```

**CVE drill-down — critical and high only:**

```bash
docker scout cves catalog-service:slim --only-severity critical,high --org $$org$$
```

**Compare — see exactly what changed between two images:**

```bash
docker scout compare catalog-service:slim --to catalog-service --ignore-unchanged --org $$org$$
```

The `compare` output shows exactly which packages were added/removed/changed and
which CVEs were introduced or eliminated — actionable signal, not just noise.

## Recommendations — base image upgrade path

```bash
docker scout recommendations catalog-service:slim --org $$org$$
```

Scout shows the exact upgrade tag that resolves remaining CVEs, along with how many
vulnerabilities each candidate eliminates.

## Integrate Scout into CI

Open :filelink[pipeline-docker-cloud.yaml]{path="catalog-service-node/.github/workflows/pipeline-docker-cloud.yaml"}.

The workflow is three steps: **build the image locally**, then **scan it with
Scout**, and **fail the run** if it finds fixable critical/high CVEs — so a
vulnerable image never reaches production.

```yaml no-run-button
      - name: Build image
        id: build
        uses: docker/build-push-action@v6
        with:
          context: .
          load: true                       # load into the local engine, don't push
          tags: catalog-service:${{ github.sha }}

      - name: Docker Scout CVEs
        uses: docker/scout-action@v1
        with:
          command: cves
          image: catalog-service:${{ github.sha }}
          only-severities: critical,high
          exit-code: true
```

**Why scan a locally-loaded image?** `load: true` builds into the engine so Scout
can inspect it *before* anything is pushed — the gate runs first, the push never
happens if it fails.

**Reference the image by its tag.** Scout takes the same tag you built
(`catalog-service:${{ github.sha }}`). Reusing the tag keeps the build and scan
steps obviously in sync — clearer than passing an opaque image ID.

**`exit-code: true` is the gate.** With the `cves` command it returns a non-zero
exit code (`2`) when critical/high CVEs are present, which fails the workflow run
and blocks the vulnerable image from going further.

> **Note — attestations belong on the push path.** SBOM and provenance
> attestations (`sbom: true`, `provenance: mode=max`) can't ride along with
> `load: true`: the docker exporter that `load` uses has nowhere to store them.
> They're generated when you **push** to a registry — you'll add them in the
> Docker Hardened Images attestations demo.

## Background SBOM indexing in Docker Desktop

Enable via **Settings → General → Enable background Scout SBOM indexing**.

Scout continuously analyses every image you pull or build — you get alerts before
you even think to scan.
