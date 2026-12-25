# Icons (primitive)

A monochrome icon library for IT/cloud diagrams: 87 icons, indexed below, with the copy-ready `<svg>` snippets in the detail files at the end. Icons are drawn in `currentColor` (one exception below) so they inherit ink from their parent SVG and adapt to the editorial skin or any user-onboarded brand palette. Browse the gallery at `../assets/icons.html`.

## Usage

Find the icon by name in the index, open its detail file, and copy the fenced `<svg>` snippet under its `### name` heading into your diagram. Default size is 24×24; wrap in `<g transform="translate(x,y) scale(s)">` to position and resize. Set `color`, `fill`, or `stroke` on the parent group/SVG to control color.

Generic icons are stroked (1.5px, hairline, like the rest of the skill); most brand silhouettes are filled. Don't mix the two styles in the same diagram unnecessarily. The stroked exceptions among brand/language icons are `docker`, `terraform`, `aws`, `azure`, `github`, `active-directory` and `sql`.

## Exceptions to check before placing

- **Non-24 viewBox** (the `width`/`height` attributes are still 24, so a nested `<svg>` scales automatically; if you lift the paths into a 24-unit grid, scale by 24 ÷ viewBox size): `redis`, `mysql`, `starrocks` (0 0 100 100); `spss`, `stata`, `rstudio` (0 0 128 128); `dagster` (0 0 483 483); `hop` (0 0 440 506, portrait); `pentaho` (47.7 35.8 381 108, wide wordmark); `sas` (0 0 129 53, wide wordmark). The wide/portrait marks letterbox in a square 24×24 slot unless you give them a slot with their own aspect ratio.
- `dagster` contains one `fill="#fff"` path, so it is not purely `currentColor`; on a dark background that cut-out stays white.
- **Verify license before use:** `hop` (hop.apache.org), `pentaho` (cdn.worldvectorlogo.com), `dagster` (cdn.prod.website-files.com), `sas` (upload.wikimedia.org) and `stata` (icon.icepanel.io) were direct fetches, not from the licensed libraries below. Their detail-file entries say so; check the license before redistributing a diagram that uses them.

## Index

### Compute — `primitive-icons-core.md`

- `laptop` — User laptop or workstation.
- `phone` — Mobile phone or tablet client.
- `desktop` — Desktop computer.
- `server` — Physical server or VM host.
- `container` — Container image or running instance.
- `vm` — Virtual machine.

### People — `primitive-icons-core.md`

- `user` — End user or single actor.
- `users` — Group / cohort / team.
- `admin` — Privileged user / admin.
- `robot` — Bot, agent, or automated process.

### Network — `primitive-icons-core.md`

- `cloud` — Cloud provider or boundary.
- `internet` — Public internet.
- `cdn` — CDN or edge cache.
- `firewall` — Firewall or perimeter control.
- `vpn` — VPN or encrypted tunnel.
- `load-balancer` — Load balancer / traffic split.
- `gateway` — API gateway or ingress door.
- `dns` — DNS / name resolution.

### Data — `primitive-icons-core.md`

- `database` — Relational or document database.
- `file` — Generic file.
- `log` — Log file / event stream.
- `queue` — Message queue / FIFO.
- `cache` — Cache layer.
- `bucket` — Object storage / S3 bucket.
- `backup` — Backup or snapshot.
- `search` — Search index / query.

### Kubernetes — `primitive-icons-platform.md`

- `pod` — Pod (smallest deployable unit).
- `node` — Cluster node.
- `service` — K8s service / virtual endpoint.
- `deployment` — Deployment rollout.
- `ingress` — Ingress controller / route in.
- `volume` — Persistent volume.

### Action — `primitive-icons-platform.md`

- `api` — API surface / endpoint.
- `request` — Outbound request.
- `response` — Inbound response.
- `sync` — Sync / reconcile loop.
- `lock` — Locked / authenticated.
- `key` — Key / secret.
- `alert` — Warning / paged alert.

### DevOps — `primitive-icons-platform.md`

- `git-branch` — Branch / fork point.
- `terminal` — Shell / CLI.
- `pipeline` — CI/CD pipeline.
- `bug` — Bug / defect.
- `monitoring` — Metrics / observability.
- `test` — Test / experiment.

### Brand

- `docker` — Docker engine / image. [primitive-icons-brand.md]
- `terraform` — Terraform IaC. [primitive-icons-brand.md]
- `aws` — Amazon Web Services. [primitive-icons-brand.md]
- `azure` — Microsoft Azure. [primitive-icons-brand.md]
- `github` — GitHub. [primitive-icons-brand.md]
- `kubernetes` — Kubernetes. [primitive-icons-brand.md]
- `gcp` — Google Cloud. [primitive-icons-brand.md]
- `postgres` — PostgreSQL. [primitive-icons-databases-a.md]
- `redis` — Redis. [primitive-icons-databases-b.md]
- `nginx` — Nginx. [primitive-icons-brand.md]
- `gitea` — Gitea self-hosted git. [primitive-icons-brand.md]
- `keycloak` — Keycloak identity / SSO. [primitive-icons-brand.md]
- `active-directory` — Active Directory / LDAP identity directory. [primitive-icons-brand.md]
- `minio` — MinIO S3-compatible object storage. [primitive-icons-brand.md]
- `mysql` — MySQL. [primitive-icons-databases-b.md]
- `oracle` — Oracle Database. [primitive-icons-databases-b.md]
- `sqlserver` — Microsoft SQL Server. [primitive-icons-databases-a.md]
- `sqlite` — SQLite embedded database. [primitive-icons-databases-b.md]
- `hive` — Apache Hive data warehouse. [primitive-icons-databases-b.md]
- `starrocks` — StarRocks MPP analytical DB. [primitive-icons-databases-b.md]

### Data stack

- `nifi` — Apache NiFi data flow. [primitive-icons-data-stack-orchestration.md]
- `airflow` — Apache Airflow scheduler / DAG runner. [primitive-icons-data-stack-orchestration.md]
- `hop` — Apache Hop data orchestration / ETL. [primitive-icons-data-stack-orchestration.md]
- `pentaho` — Pentaho PDI (Kettle) ETL & data integration. [primitive-icons-data-stack-orchestration.md]
- `dagster` — Dagster data orchestration platform. [primitive-icons-data-stack-orchestration.md]
- `trino` — Trino distributed SQL query engine. [primitive-icons-data-stack-analytics.md]
- `superset` — Apache Superset BI / dashboards. [primitive-icons-data-stack-analytics.md]
- `redash` — Redash open-source BI & dashboards. [primitive-icons-data-stack-analytics.md]
- `tableau` — Tableau data visualization. [primitive-icons-data-stack-analytics.md]
- `powerbi` — Microsoft Power BI. [primitive-icons-data-stack-analytics.md]
- `jupyter` — Jupyter / JupyterLab notebooks. [primitive-icons-data-stack-analytics.md]

### Language — `primitive-icons-language-stats.md`

- `python` — Python.
- `r` — R statistical language.
- `sql` — SQL / generic relational query.

### Statistical tools — `primitive-icons-language-stats.md`

- `spss` — IBM SPSS Statistics.
- `sas` — SAS analytics platform.
- `stata` — Stata statistical software.
- `rstudio` — RStudio / Posit IDE for R and Python.
- `qgis` — QGIS open-source GIS platform.

### File formats — `primitive-icons-platform.md`

- `excel` — Microsoft Excel spreadsheet.
- `csv` — Comma-separated values file.
- `txt` — Plain text file.

## License attribution

- **Tabler Icons** — MIT — https://github.com/tabler/tabler-icons
- **Simple Icons** — CC0 — https://github.com/simple-icons/simple-icons
- **Devicon** — MIT — https://github.com/devicons/devicon
- **log-z/logos** — MIT — https://github.com/log-z/logos

Those libraries' licenses permit redistribution, including in this repository's MIT-licensed source; the five direct-fetch icons above are not covered by that statement. Brand logos retain their respective trademarks; this set is for documentation and illustrative use only. Each icon's source is recorded under its snippet in the detail files.

## Detail Files

- `references/primitive-icons-core.md` — SVG snippets for Compute, People, Network and Data icons. Open with `muse.read` when the diagram needs a laptop, server, user, cloud, firewall, database, queue, cache or similar generic icon.
- `references/primitive-icons-platform.md` — SVG snippets for Kubernetes, Action, DevOps and File formats icons. Open when the diagram needs a pod, node, ingress, API, lock, key, alert, git branch, pipeline, monitoring, Excel, CSV or TXT icon.
- `references/primitive-icons-brand.md` — SVG snippets for Docker, Terraform, AWS, Azure, GitHub, Kubernetes, GCP, Nginx, Gitea, Keycloak, Active Directory and MinIO. Open when a named platform logo is needed.
- `references/primitive-icons-databases-a.md` — SVG snippets for PostgreSQL and Microsoft SQL Server (the two largest paths). Open when either database logo is needed.
- `references/primitive-icons-databases-b.md` — SVG snippets for Redis, MySQL, Oracle, SQLite, Apache Hive and StarRocks. Open when one of those database logos is needed.
- `references/primitive-icons-data-stack-orchestration.md` — SVG snippets for Apache NiFi, Apache Airflow, Apache Hop, Pentaho and Dagster. Open for ETL/orchestration diagrams; check the license notes for Hop, Pentaho and Dagster first.
- `references/primitive-icons-data-stack-analytics.md` — SVG snippets for Trino, Apache Superset, Redash, Tableau, Power BI and Jupyter. Open for query, BI and notebook diagrams.
- `references/primitive-icons-language-stats.md` — SVG snippets for Python, R and SQL, plus SPSS, SAS, Stata, RStudio and QGIS. Open for language/statistical-tool diagrams; check the license notes for SAS and Stata first.
