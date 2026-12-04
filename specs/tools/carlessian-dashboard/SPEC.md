---
speck_version: "0.2"
mode: iterative
created_at: "2026-10-28T09:35:00Z"
updated_at: "2026-12-04T14:50:00+01:00"
category: tools
slug: carlessian-dashboard
aliases:
  - carlessian-palantir
  - palantir
title: "Carlessian Palantir (Carlessian Dashboard) — Unified Operational & Observability Control Plane"
implementation_repo: "https://github.com/palladius/carlessian-palantir"
---

# Carlessian Palantir (`carlessian-dashboard`) 🔮📊

> **Implementation Repo:** [`palladius/carlessian-palantir`](https://github.com/palladius/carlessian-palantir) (`~/git/carlessian-palantir`, private-first).

Un **Single Pane (Pain) of Glass** operativo e di osservabilità per tutto l'ecosistema Carlessiano: unisce in un'unica vista **le issue aperte**, **i deploy/push rotti su tutte le piattaforme**, **lo stato dei track Conductor locali**, **gli alert via email (inclusi futuri SLO GCP)** e **i controlli sintetici / deploy freshness** (Prometheus + Grafana).

---

## 🎯 Obiettivi (Goals)

### Pillar 1 — Operational Control Plane ("Cos'è rotto o aperto adesso?")

1. **🐙 GitHub (Read-Only):**
   - Tutte le **GitHub Issues (GHI)** aperte nei repo di `palladius` (e org configurate), con filtro immediato:
     - **Su di me** (assegnate a me, o in attesa di mia risposta / `agy-request-info`).
     - **Non su di me / Altri / Agent-triaged** (`agy-actionable`, `agy-non-automateable`, `location:*`, `host:*`).
   - **Broken Pushes & Builds**: GitHub Actions fallite e **GitHub Pages (`GHP`)** deploy rotti.

2. **🦊 GitLab (Read-Only):**
   - Tutte le **GitLab Issues (GLI)** aperte (stessa distinzione *su di me* vs *altri*).
   - **Broken Pushes & Pipelines**: pipeline CI/CD e GitLab Pages fallite.

3. **☁️ Cloudflare Workers & Pages (Read-Only):**
   - Stato dei deploy e build fallite su **Cloudflare Workers / Pages** (es. `https://lobby-sudafrica-journal.palladiusbonton.workers.dev/` e altri worker/siti ospitati su Cloudflare).

4. **🌐 Netlify (Read-Only):**
   - Stato dei deploy e build fallite su **Netlify** (es. `ricc.rocks` e altri siti statici).

5. **🎼 Local Conductor / Condutree Scanner:**
   - Scansione locale di `~/git/*/conductor/` (e worktree/condutree) per visualizzare in tabella lo stato di tutti i track/piani aperti, in corso, completati o fermi da troppo tempo.

6. **📧 Email Alert Ingestor (Gmail Read-Only):**
   - Lettura **strettamente Read-Only** delle email di errore/notifica (deploy falliti da GitHub, GitLab, Cloudflare, Netlify, certificati in scadenza, ecc.).
   - Estensibile in fase successiva per ingerire **broken SLOs di Google Cloud (GCP) via email** e correlarli con i servizi monitorati.

### Pillar 2 — Infrastructure, Synthetics & Deploy Freshness (v0.1)

7. **Dashboard Salute Host & Servizi (Prometheus + Grafana / `/metrics`):**
   - Stato di salute di workstation, home server, NAS e web app personali (Septober, giochi 3D, siti web, API Cloud Run).
   - **Sintetici & Playability Check**: non solo HTTP 200, ma verifica funzionale (`window.__APP_READY__ === true`, nessun crash JS, endpoint API chiave).
   - **Deploy Freshness Assertion (Anti-Incagliamento)**: confronto tra ultimo commit SHA / tag su `main` e `/.well-known/version.json` (o footer) dell'app live per intercettare deploy silenti/incagliati.

8. **Standard & Skill di Deployment (`carlessian-app-contract`):**
   - Contratto minimo comune (`/healthz`, `/version.json`, `window.__APP_READY__`) e skill AI per garantire che ogni nuova app aderisca automaticamente al monitoraggio.

---

## 🔒 Sicurezza & Modello di Accesso (Read-Only by Default)

Tutti i connettori esterni devono operare con **credenziali strettamente Read-Only (least privilege)**:
- **Gmail:** OAuth scope `gmail.readonly` (es. profilo isolato `gws` / `gog` RO, mai write/send/delete).
- **GitHub:** PAT fine-grained / `gh` con permessi di sola lettura (`issues:read`, `actions:read`, `pages:read`, `metadata:read`).
- **GitLab:** PAT con scope `read_api`.
- **Cloudflare:** API Token con permessi `Account.Workers Scripts:Read`, `Account.Cloudflare Pages:Read`.
- **Netlify:** Personal Access Token / OAuth RO per leggere siti e deploy status.
- **Zero segreti in Git:** configurazione via `.env` locale (escluso da git) o `gprism`.

---

## 🚫 Non-Goals

- Non vogliamo ricostruire Datadog/PagerDuty enterprise o una piattaforma multi-tenant commerciale.
- Nessuna mutazione automatica non richiesta su repo, email o deploy: la dashboard **osserva, aggrega, evidenzia e linka** (click-to-open).
- Nessun over-engineering iniziale: prima connettori modulari e vista operativa chiara, poi Grafana/Prometheus e correlazione avanzata.

---

## 🏗️ Architettura & Decisioni Aperte (da confermare in `carlessian-palantir`)

### Componenti Logici
```
[GitHub RO] [GitLab RO] [Cloudflare RO] [Netlify RO] [Gmail RO] [Local ~/git/*/conductor]
        \        |            |              |            |              /
         +-------+------------+--------------+------------+-------------+
                                      |
                                      v
                    +-----------------------------------+
                    |  Palantir Collector & Normalizer  |
                    |  (TTL Cache + SQLite / JSON SOT)  |
                    +-----------------------------------+
                            /                   \
                           v                     v
          +-------------------------+   +-----------------------+
          | Operational Web UI      |   | /metrics (Prometheus) |
          | (Issues, Broken Pushes, |   | -> Grafana + Alerts   |
          |  Conductor, Email SLOs) |   |    (Uptime & SLOs)    |
          +-------------------------+   +-----------------------+
```

### Decisioni da allineare con Riccardo prima di scrivere codice
*(Tracciate in `~/git/carlessian-palantir/docs/START_HERE.md`)*:
1. **Stack tecnologico:** Go / Rust / Python / TypeScript (Hono + React) / Rails 8 — standalone web UI + `/metrics`, oppure Grafana-first?
2. **Hosting & Topologia:** Locale su workstation/Mac (dove esiste `~/git/*/conductor/`) + sync/push verso Sinologo NAS o Cloud Run, oppure architettura ibrida (agent locale + dashboard centrale)?
3. **Sorgente Gmail RO:** `gog` / `gws` CLI locale vs Gmail API diretta con OAuth RO?
4. **Priorità MVP (ordine dei connettori):** partire da GH + GL + Conductor + Broken Pushes (CF/Netlify) e aggiungere Gmail/GCP SLO in M2?

---

## 📋 Contratto Carlessiano per le Applicazioni (`carlessian-app-contract`)

Ogni applicazione web/API espone:
1. **`GET /healthz`** → `{"status": "ok", "uptime": ...}`
2. **`GET /version.json`** (o `/.well-known/version.json`):
   ```json
   {
     "repo": "palladius/family-mahjong-3d",
     "version": "1.0.4",
     "commit_sha": "a1b2c3d",
     "deployed_at": "2026-10-28T08:00:00Z"
   }
   ```
3. **Playability Hook:** `window.__APP_READY__ === true`.

---

## 🚀 Milestones di Implementazione

- [ ] **M0 — Bootstrap & Alignment (`~/git/carlessian-palantir`):**
  - Conferma stack, hosting e credenziali RO con Riccardo (`docs/START_HERE.md`).
- [ ] **M1 — Unified Issues & Broken Pushes (GH + GL + Cloudflare + Netlify):**
  - Collector RO con cache TTL per GHI/GLI (*su di me* vs *altri*) e stato ultimi deploy/workflow/pipeline falliti.
- [ ] **M2 — Local Conductor / Condutree Scanner:**
  - Scanner di `~/git/*/conductor/` con stato track, percentuale task completati e staleness.
- [ ] **M3 — Gmail RO Alert Ingestor & GCP Broken SLOs:**
  - Parser email RO per alert di build/deploy rotti e notifiche SLO GCP.
- [ ] **M4 — Observability & Freshness (Prometheus + Grafana + Synthetics):**
  - Export `/metrics`, Blackbox Prober, deploy freshness assertion (`version.json` vs `main`) e skill `carlessian-app-contract`.
