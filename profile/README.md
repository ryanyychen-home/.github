# A home for things I build.

Personal apps, game-night tools, and the infrastructure that keeps them running.
Built and maintained by [Ryan Chen (Yu You Chen)](https://uuchen.dev).

**[Explore the homelab](https://landing.uuchen.dev)** · **[Personal website](https://uuchen.dev)**

[Explore the interactive architecture map](https://landing.uuchen.dev/#architecture):
filter the stack by category and select a component to see how it works.
If the server is offline, [read the same architecture and component explanations on GitHub](https://github.com/ryanyychen-home/k3s-server-landing#architecture).

## The projects

| Project | What it does | Explore |
| --- | --- | --- |
| **Mahjong Tracker · Pei了U來 麻將館** | A mobile-friendly mahjong tracker for session results, player rankings, trends, and settling up with friends. | [Open app](https://mahjong.uuchen.dev) · [Source](https://github.com/ryanyychen-home/mahjong-tracker) |
| **RangeLab** | Browser-based Hold’em practice with simulated six-player hands, preflop chart drills, and precomputed heads-up solver decisions with strategy and EV feedback. | [Open app](https://poker.uuchen.dev) · [Source](https://github.com/ryanyychen-home/poker-gto-trainer) |
| **re.fmt** | Image format conversion, batch processing, ZIP downloads, and app icon exports. Uploaded originals expire automatically; converted files are removed after download or expiration. | [Open app](https://reformat.uuchen.dev) · [Source](https://github.com/ryanyychen-home/reformat) |
| **Card Wallet** | A private tracker for credit cards, benefits, statement transactions, and spending, with a read-only public preview using fictional data. | [Try the preview](https://cards.uuchen.dev/preview/) |
| **The landing page** | A hub for hosted apps, with a filterable architecture diagram and clickable component explanations. | [Visit](https://landing.uuchen.dev) · [Source and architecture notes](https://github.com/ryanyychen-home/k3s-server-landing) |

## Behind the apps

The platform runs on a **single-node K3s cluster on an Ubuntu VPS on OVH Cloud**,
with configuration managed in Git. Cloudflare Tunnel brings HTTPS requests to
internal Traefik ingress, which routes them to the right application.

GitHub Actions builds application images and publishes them to GitHub Container
Registry (GHCR), then commits the image reference to the application's manifests.
Terraform bootstraps Argo CD, which keeps the platform and applications in sync
with their declared configuration. Host setup and K3s installation and upgrades
are managed separately.

Prometheus collects server, container, Kubernetes, Traefik, Cloudflare connector,
and application metrics every 60 seconds. Grafana provides VM Overview, Mahjong
Tracker, RangeLab, and Card Wallet dashboards. Application dashboards share health,
origin traffic, latency, and resource panels, with app-specific metrics below them.
The monitoring interfaces and Argo CD require Cloudflare Access; they are owner-only
tools. Alert notifications are not configured.

```mermaid
flowchart LR
    Visitor[Web visitors] -->|HTTPS| Tunnel[Cloudflare Tunnel]
    Tunnel -->|Requests| Traefik[Traefik]
    Traefik -->|Service routing| Apps[Hosted applications]

    Git[Git repositories] --> Actions[GitHub Actions]
    Actions -->|Container images| GHCR[GHCR]
    Actions -->|Commit image reference| Git
    GHCR -->|Referenced images| K3s[K3s on Ubuntu]
    Git -->|Desired configuration| Argo[Argo CD]
    Terraform[Terraform] -->|Bootstrap| Argo
    Argo -->|Reconcile| K3s
    K3s -->|Run workloads| Apps

    K3s -->|Host and cluster metrics| Prometheus[Prometheus]
    Apps -->|Application metrics| Prometheus
    Traefik -->|Ingress metrics| Prometheus
    Tunnel -->|Connector metrics| Prometheus
    Prometheus -->|Query results| Grafana[Grafana dashboards]
```

Monitoring arrows show **data flow**: sources → Prometheus → Grafana.
Prometheus initiates the HTTP scrapes, and Grafana initiates queries to Prometheus.
Crossing lines are separate connections; components are the junctions.

| Repository | Purpose |
| --- | --- |
| [k3s-server](https://github.com/ryanyychen-home/k3s-server) | Cluster configuration, Terraform bootstrap, Argo CD applications, ingress, and Prometheus/Grafana monitoring. |
| [k8s-manifest-template](https://github.com/ryanyychen-home/k8s-manifest-template) | A reusable starting point for deploying containerized web apps to the cluster. |

See the [monitoring guide](https://github.com/ryanyychen-home/k3s-server/blob/main/docs/monitoring.md)
for collected metrics, dashboards, retention, and access details.
The personal website at [uuchen.dev](https://uuchen.dev) is hosted separately from this cluster.

## Built to learn. Made to use.

This is a place to build useful tools, experiment with infrastructure, and learn
by running real applications. Each app owns its code and deployment manifests;
the platform repository connects them to the cluster.

Small projects. Repeatable deployments. Room for the next idea.
