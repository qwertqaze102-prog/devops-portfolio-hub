# DevOps Portfolio Hub

Central index for **Valentin Avdonin's** production-oriented DevOps / SRE / Platform Engineering repositories.

## End-to-End Platform Architecture

```mermaid
flowchart LR
    ICP["infra-control-plane<br/>Terraform + Ansible"] --> PP["pipeline-platform<br/>GHA / GitLab / Jenkins"]
    PP --> PG["platform-gitops<br/>Kustomize / Argo CD"]
    PG --> OF["opsforge<br/>Flask API + Redis Worker"]
    OF --> OBS["observability-suite<br/>Prometheus / Loki / Grafana"]
    OBS -.->|"alerts & runbooks"| ICP
```

## Primary Engineering Projects

| Project | Focus | CI Status | Key Artifacts |
| :--- | :--- | :---: | :--- |
| **[opsforge](https://github.com/qwertqaze102-prog/opsforge)** | Internal ops platform (API, worker, jobs, audit, metrics, tests) | [![ci](https://github.com/qwertqaze102-prog/opsforge/actions/workflows/ci.yml/badge.svg)](https://github.com/qwertqaze102-prog/opsforge/actions/workflows/ci.yml) | Flask API, Redis worker, Docker Compose, `pytest` |
| **[platform-gitops](https://github.com/qwertqaze102-prog/platform-gitops)** | Multi-env GitOps monorepo (`dev` → `stage` → `prod`) | [![validate](https://github.com/qwertqaze102-prog/platform-gitops/actions/workflows/validate.yml/badge.svg)](https://github.com/qwertqaze102-prog/platform-gitops/actions/workflows/validate.yml) | Kustomize overlays, Argo CD root app, rollback docs |
| **[infra-control-plane](https://github.com/qwertqaze102-prog/infra-control-plane)** | Terraform modules + Ansible bootstrap & hardening roles | [![ci](https://github.com/qwertqaze102-prog/infra-control-plane/actions/workflows/ci.yml/badge.svg)](https://github.com/qwertqaze102-prog/infra-control-plane/actions/workflows/ci.yml) | `network`/`compute`/`firewall` modules, 4 Ansible roles |
| **[observability-suite](https://github.com/qwertqaze102-prog/observability-suite)** | Metrics, logs, blackbox probes, alerts, dashboards-as-code | [![ci](https://github.com/qwertqaze102-prog/observability-suite/actions/workflows/ci.yml/badge.svg)](https://github.com/qwertqaze102-prog/observability-suite/actions/workflows/ci.yml) | Prometheus, Alertmanager, Loki, Grafana, runbook |
| **[pipeline-platform](https://github.com/qwertqaze102-prog/pipeline-platform)** | Reusable CI/CD templates for containerized services | [![ci](https://github.com/qwertqaze102-prog/pipeline-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/qwertqaze102-prog/pipeline-platform/actions/workflows/ci.yml) | GitHub Actions, GitLab CI, Jenkins, sample service |

## Profile & Contact

- **GitHub:** [qwertqaze102-prog](https://github.com/qwertqaze102-prog)
- **Email:** [vavdonin.84@mail.ru](mailto:vavdonin.84@mail.ru)
