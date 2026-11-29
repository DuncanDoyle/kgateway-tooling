# kgateway-tooling

Coordination for the kgateway tooling projects: xdsview (Envoy data-plane library), Snellius (web UI and findings engine) and kgwctl (CLI). No code lives here.

- [`program.md`](program.md) — components and their roles, contracts, dependency edges, policy provenance and mirror rules, xDS convergence, architecture guidelines, ownership, upstream asks, order of work and the coordination protocol.
- [`go.work.example`](go.work.example) — a Go workspace for building the projects against each other locally.

## Architecture

```mermaid
flowchart LR
  subgraph cluster["Kubernetes cluster"]
    gwapi["Gateway API objects<br/>and their status"]
    ctrl["kgateway controller<br/>owns translation and policy semantics"]
    proxy["Envoy proxies"]
  end

  subgraph libs["Libraries"]
    xds["xdsview<br/>what Envoy runs,<br/>from a config dump"]
    eng["Snellius engine<br/>findings (KGWUI codes)"]
  end

  subgraph live["Live, in the cluster"]
    ui["Snellius web UI"]
    agent["snellius-agent<br/>headless, no UI<br/>(planned, Phase 11)"]
    mcp["Snellius MCP<br/>(planned)"]
  end

  cli["kgwctl<br/>one-shot CLI"]
  bundle[("support bundle")]
  offline["Snellius bundle mode<br/>outside the cluster<br/>(planned, E16)"]
  metrics["your metrics platform<br/>Prometheus, Grafana, Datadog …<br/>rules and notifications"]

  gwapi --> eng
  ctrl -- "controller metrics" --> eng
  proxy -- "config dump" --> xds
  proxy -- "proxy evidence" --> eng

  eng --> ui
  eng -.-> agent
  eng -.-> mcp
  eng -- "runs in-process" --> cli
  xds -- "proxy routes" --> cli
  xds -. "runtime filter chain (Phase 12)" .-> ui

  agent -. "findings as metrics" .-> metrics
  ui -. "optional findings metrics" .-> metrics
  cluster -- "reads with the user's kubeconfig" --> cli
  cli -- "captures" --> bundle
  bundle -. "bundle analyze (planned)" .-> cli
  bundle -.-> offline
  eng -.-> offline
```

Dashed lines are planned. Around these sit [snellius.dev](https://github.com/DuncanDoyle/snellius.dev) (Snellius user docs) and [snellius-demo](https://github.com/DuncanDoyle/snellius-demo) (install plus verified walkthrough scenarios). Downstream builds extend the libraries and the CLI through public seams only. Each component's role is in [program.md, Component roles](program.md#component-roles).
