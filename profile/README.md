# A home for things I build.

Personal apps, game-night tools, and the infrastructure that keeps them running.
Built and maintained by [Ryan Chen](https://uuchen.dev).

[Explore the sites](https://landing.uuchen.dev) · [Personal website](https://uuchen.dev)

## The projects

| Project | What it does | Explore |
| --- | --- | --- |
| **Pei了U來 麻將館** | A mobile-friendly mahjong tracker for session results, player rankings, trends, and settling up with friends. | [Open app](https://mahjong.uuchen.dev) · [Source](https://github.com/ryanyychen-home/mahjong-tracker) |
| **RangeLab** | A six-max poker training app with interactive hand scenarios and decision feedback. Under active development. | [Source](https://github.com/ryanyychen-home/poker-gto-trainer) |
| **The landing page** | A front door to the apps and the platform behind them. | [Visit](https://landing.uuchen.dev) · [Source](https://github.com/ryanyychen-home/k3s-server-landing) |

## Behind the apps

The platform runs on **K3s on an OVHcloud server**, with configuration managed in Git.
Terraform bootstraps Argo CD, which keeps the platform and applications in sync
with their declared configuration. Cloudflare Tunnel brings web traffic to
Traefik, which routes requests to the right application.

```mermaid
flowchart LR
    Visitor[Web visitors] --> Cloudflare[Cloudflare Tunnel]
    Cloudflare --> Traefik[Traefik]
    Traefik --> Apps[Apps on K3s]
    Git[Git repositories] --> Argo[Argo CD]
    Argo --> Apps
```

| Repository | Purpose |
| --- | --- |
| [k3s-server](https://github.com/ryanyychen-home/k3s-server) | Cluster configuration, platform components, Terraform bootstrap, and Argo CD applications. |
| [k8s-manifest-template](https://github.com/ryanyychen-home/k8s-manifest-template) | A reusable starting point for deploying containerized web apps to the cluster. |

## Built to learn. Made to use.

This is a place to build useful tools, experiment with infrastructure, and learn
by running real applications. Each app owns its code and deployment manifests;
the platform repository connects them to the cluster.

Small projects. Repeatable deployments. Room for the next idea.
