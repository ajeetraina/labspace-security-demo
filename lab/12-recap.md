# 🎉 Recap & Next Steps

`Lab complete` &nbsp; `▓▓▓▓▓▓▓▓▓▓`

🏆 Nice work — you finished all **9 demos** and walked the full journey from a
vulnerable `node:18` image to a signed, hardened, near-zero-CVE Docker Hardened
Image.

> 🏁 **You made it to the end** — people who have reached this page:
>
> ![workshop finishers](https://visitor-badge.laobi.icu/badge?page_id=ajeetraina.labspace-security-demo.finish&label=have%20finished&color=success)

---

## The numbers you reproduced

| Image | CVEs | Packages |
|-------|------|----------|
| `node:18` (where you started) | **242** | 693 |
| `node:25-slim` (minimal base) | **30** | 272 |
| DHI runtime (where you finished) | **0 critical/high** | ~12 |

That's a **~95% smaller attack surface** and **zero critical/high CVEs** — the
whole point of the exercise.

---

## The 8 best practices you applied

- ✅ **BP#1** — Start with minimal base images
- ✅ **BP#2** — Use multi-stage builds to keep prod images clean
- ✅ **BP#3** — Run as a non-root user
- ✅ **BP#4** — Read-only filesystem + drop Linux capabilities
- ✅ **BP#5** — Scan continuously across the whole SDLC, not just at build
- ✅ **BP#6** — Keep secrets out of images (BuildKit secrets, not `COPY`)
- ✅ **BP#7** — Exclude dev tools from production images
- ✅ **BP#8** — Exclude OS tools / package managers from production images

Plus a full **Docker Hardened Images** migration with signed **SBOM**, **VEX**,
**FIPS**, and **SLSA** provenance attestations.

---

## Where to go next

- 📘 [Get started with Docker Hardened Images](https://docs.docker.com/dhi/get-started/)
- 🔍 [Docker Scout documentation](https://docs.docker.com/scout/)
- 🛡️ [Docker's container security best practices](https://docs.docker.com/build/building/best-practices/)

> **Thanks for joining!** Take these eight practices back to your own Dockerfiles
> — most of the CVE reduction above comes from the first three.
