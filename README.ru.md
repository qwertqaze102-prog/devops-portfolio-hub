# devops-portfolio-hub (RU)

Индекс активных DevOps / SRE / Platform Engineering репозиториев профиля `qwertqaze102-prog`. Все проекты под лицензией MIT и проходят проверку в GitHub Actions.

Сайт: [qwertqaze102-prog.github.io](https://qwertqaze102-prog.github.io) · [English README](README.md)

## Платформенные репозитории

| Репозиторий | Описание | CI |
| :--- | :--- | :---: |
| [aws-platform-infra](https://github.com/qwertqaze102-prog/aws-platform-infra) | AWS Terraform baseline (`dev`/`prod`): VPC, EKS 1.31, IRSA (EBS CSI, External Secrets, ALB Controller), Karpenter, Multi-AZ RDS, строгий Trivy CI gate | [![ci](https://github.com/qwertqaze102-prog/aws-platform-infra/actions/workflows/ci.yml/badge.svg)](https://github.com/qwertqaze102-prog/aws-platform-infra/actions/workflows/ci.yml) |
| [k8s-platform-blueprint](https://github.com/qwertqaze102-prog/k8s-platform-blueprint) | Полный Kubernetes-контур: настройка кластера (`kind`/`kubeadm`), Deploy/Svc/Ingress, Helm + ConfigMap/Secret, GitLab CI/CD, Prometheus/Grafana, Argo CD, диагностика Pod и логов | [![ci](https://github.com/qwertqaze102-prog/k8s-platform-blueprint/actions/workflows/ci.yml/badge.svg)](https://github.com/qwertqaze102-prog/k8s-platform-blueprint/actions/workflows/ci.yml) |
| [opsforge](https://github.com/qwertqaze102-prog/opsforge) | Внутренняя ops-платформа (Flask API, Redis worker, audit log, `/metrics`, Docker Compose) | [![ci](https://github.com/qwertqaze102-prog/opsforge/actions/workflows/ci.yml/badge.svg)](https://github.com/qwertqaze102-prog/opsforge/actions/workflows/ci.yml) |
| [platform-gitops](https://github.com/qwertqaze102-prog/platform-gitops) | Мультиокружной Kubernetes-репозиторий (`dev` → `stage` → `prod`) с Kustomize и `kubeconform` | [![validate](https://github.com/qwertqaze102-prog/platform-gitops/actions/workflows/validate.yml/badge.svg)](https://github.com/qwertqaze102-prog/platform-gitops/actions/workflows/validate.yml) |
| [infra-control-plane](https://github.com/qwertqaze102-prog/infra-control-plane) | Terraform-модули (`dev`/`prod`) и Ansible-роли харденинга | [![ci](https://github.com/qwertqaze102-prog/infra-control-plane/actions/workflows/ci.yml/badge.svg)](https://github.com/qwertqaze102-prog/infra-control-plane/actions/workflows/ci.yml) |
| [observability-suite](https://github.com/qwertqaze102-prog/observability-suite) | Prometheus, Alertmanager (шаблон Telegram), Loki (30d retention), Promtail, Blackbox SLA/TLS, Grafana, `promtool`-тесты и runbook | [![ci](https://github.com/qwertqaze102-prog/observability-suite/actions/workflows/ci.yml/badge.svg)](https://github.com/qwertqaze102-prog/observability-suite/actions/workflows/ci.yml) |
| [pipeline-platform](https://github.com/qwertqaze102-prog/pipeline-platform) | Переиспользуемые CI/CD шаблоны для GitHub Actions, GitLab CI и Jenkins | [![ci](https://github.com/qwertqaze102-prog/pipeline-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/qwertqaze102-prog/pipeline-platform/actions/workflows/ci.yml) |

## Инструменты дежурного инженера

| Репозиторий | Описание | CI |
| :--- | :--- | :---: |
| [k8s-debug-kit](https://github.com/qwertqaze102-prog/k8s-debug-kit) | Скрипт сбора диагностического бандла `kdiag.sh` и офлайн-проверка K8s манифестов | [![ci](https://github.com/qwertqaze102-prog/k8s-debug-kit/actions/workflows/ci.yml/badge.svg)](https://github.com/qwertqaze102-prog/k8s-debug-kit/actions/workflows/ci.yml) |
| [pg-backup-ops](https://github.com/qwertqaze102-prog/pg-backup-ops) | CLI для бэкапов PostgreSQL, проверки SHA-256 и ротации без внешних зависимостей | [![ci](https://github.com/qwertqaze102-prog/pg-backup-ops/actions/workflows/ci.yml/badge.svg)](https://github.com/qwertqaze102-prog/pg-backup-ops/actions/workflows/ci.yml) |
| [nginx-slo-exporter](https://github.com/qwertqaze102-prog/nginx-slo-exporter) | Prometheus-экспортер JSON-логов Nginx и burn-rate алерты | [![ci](https://github.com/qwertqaze102-prog/nginx-slo-exporter/actions/workflows/ci.yml/badge.svg)](https://github.com/qwertqaze102-prog/nginx-slo-exporter/actions/workflows/ci.yml) |
| [helm-app-starter](https://github.com/qwertqaze102-prog/helm-app-starter) | Hardened Helm v3 чарт (JSON Schema, PDB, HPA, NetworkPolicy, non-root FS) | [![ci](https://github.com/qwertqaze102-prog/helm-app-starter/actions/workflows/ci.yml/badge.svg)](https://github.com/qwertqaze102-prog/helm-app-starter/actions/workflows/ci.yml) |
| [ci-security-baseline](https://github.com/qwertqaze102-prog/ci-security-baseline) | Переиспользуемый DevSecOps workflow (Gitleaks, Hadolint, проверка non-root, Trivy) | [![ci](https://github.com/qwertqaze102-prog/ci-security-baseline/actions/workflows/ci.yml/badge.svg)](https://github.com/qwertqaze102-prog/ci-security-baseline/actions/workflows/ci.yml) |
| [incident-postmortems-lab](https://github.com/qwertqaze102-prog/incident-postmortems-lab) | CLI расчёта error budget, шаблон blameless postmortem, пример SEV-2 и runbook по latency | [![ci](https://github.com/qwertqaze102-prog/incident-postmortems-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/qwertqaze102-prog/incident-postmortems-lab/actions/workflows/ci.yml) |

Контакты: [vavdonin.84@mail.ru](mailto:vavdonin.84@mail.ru) / [valentinavdonin531@gmail.com](mailto:valentinavdonin531@gmail.com) · Telegram: [@valentin_06](https://t.me/valentin_06)
