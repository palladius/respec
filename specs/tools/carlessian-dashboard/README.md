# 🔮 Carlessian Palantir (`carlessian-dashboard`)

> **Target Implementation Repository:** [`github.com/palladius/carlessian-palantir`](https://github.com/palladius/carlessian-palantir) (`~/git/carlessian-palantir`, symlink `~/git/palantir`, private-first) — see [`docs/START_HERE.md`](https://github.com/palladius/carlessian-palantir/blob/main/docs/START_HERE.md) and [`blueprint.yaml`](blueprint.yaml).  
> Per `respec` rules, this directory hosts **specifications and metadata only** (zero application code).

## Overview

**Carlessian Palantir** is Riccardo's unified operational & observability **Single Pane (Pain) of Glass** combining:
1. **Read-Only Issues & Broken Pushes**: GitHub Issues (*assigned to me* vs *others*) + GitHub Actions/Pages (`GHP`), GitLab Issues + CI/CD pipelines, Cloudflare Workers/Pages, and Netlify (`ricc.rocks`).
2. **Local Conductor / Condutree Scanner**: scans `~/git/*/conductor/` to surface active, blocked, and stale tracks across all repos.
3. **Gmail RO Alert Ingestor**: reads deploy/failure notifications and future GCP broken SLOs via email *(note: overlaps with the planned `sre-email-watchdog` vertical in [`specs/meta/doug`](../../meta/doug/README.md) — decide in `START_HERE.md` whether to share or federate)*.
4. **Prometheus + Grafana & Deploy Freshness**: host/service uptime, synthetic playability checks, and `/.well-known/version.json` vs `main` SHA assertions.

## Contents

- **[`SPEC.md`](SPEC.md)** — Authoritative v0.2 specification (Operational Control Plane + Observability Pillar).
- **[`blueprint.yaml`](blueprint.yaml)** — Machine-readable backlink to `palladius/carlessian-palantir`.
- **[`input_prompt.md`](input_prompt.md)** — Original v0.1 voice note prompt (Codemotion, 2026-10-28).
