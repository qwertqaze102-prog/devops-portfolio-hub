# Valentin Avdonin — DevOps Portfolio Hub


## Portfolio map

```mermaid
mindmap
  root((DevOps Portfolio))
    Containers
      Docker LEMP
      Microservices
      Kubernetes
      Helm
      GitOps
    Automation
      Ansible
      Terraform
      Jenkins
      GitLab CI
    Observability
      Prometheus
      Grafana
      Zabbix
    Ops scripting
      Bash
      PowerShell
      Python
      Linux admin
```

## Badges

![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat&logo=jenkins&logoColor=white)
![GitLab CI](https://img.shields.io/badge/GitLab%20CI-FC6D26?style=flat&logo=gitlab&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat&logo=ansible&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat&logo=terraform&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat&logo=grafana&logoColor=white)
![Zabbix](https://img.shields.io/badge/Zabbix-D40000?style=flat&logo=zabbix&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat&logo=nginx&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnubash&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat&logo=powershell&logoColor=white)

> **Target stack proof** for employers  
> Linux · Docker · Kubernetes · Jenkins · GitLab CI · Ansible · Terraform · Prometheus · Grafana · Zabbix · Nginx · Git · Python · Bash · PowerShell

---

## 🎯 Stack → Repository map

| Technology | Repository | What I demonstrate |
|------------|------------|--------------------|
| **Linux** | [linux-admin-playbook](https://github.com/qwertqaze102-prog/linux-admin-playbook) | sysadmin checks, systemd, nginx ops, new-server checklist |
| **Docker** | [docker-lemp-stack](https://github.com/qwertqaze102-prog/docker-lemp-stack) · [docker-compose-microservices](https://github.com/qwertqaze102-prog/docker-compose-microservices) | multi-service Compose, healthchecks, networks, reverse proxy |
| **Kubernetes** | [k8s-demo-app](https://github.com/qwertqaze102-prog/k8s-demo-app) · [helm-chart-demo](https://github.com/qwertqaze102-prog/helm-chart-demo) · [gitops-demo-manifests](https://github.com/qwertqaze102-prog/gitops-demo-manifests) | Deploy/Service/Ingress/HPA, Helm, GitOps layout |
| **Jenkins** | [jenkins-pipeline-demo](https://github.com/qwertqaze102-prog/jenkins-pipeline-demo) | LTS in Docker + declarative `Jenkinsfile` stages |
| **GitLab CI** | [gitlab-ci-demo](https://github.com/qwertqaze102-prog/gitlab-ci-demo) | `.gitlab-ci.yml` with lint/test/build/deploy + manual prod |
| **Ansible** | [ansible-linux-hardening](https://github.com/qwertqaze102-prog/ansible-linux-hardening) | idempotent hardening role (users, SSH, UFW, fail2ban) |
| **Terraform** | [terraform-vps-bootstrap](https://github.com/qwertqaze102-prog/terraform-vps-bootstrap) | IaC structure, variables/outputs, cloud-init bootstrap |
| **Prometheus** | [monitoring-prometheus-grafana](https://github.com/qwertqaze102-prog/monitoring-prometheus-grafana) | scrape configs, alert rules, exporters |
| **Grafana** | [monitoring-prometheus-grafana](https://github.com/qwertqaze102-prog/monitoring-prometheus-grafana) | provisioned datasource + dashboards path |
| **Zabbix** | [zabbix-monitoring-demo](https://github.com/qwertqaze102-prog/zabbix-monitoring-demo) | Zabbix server/web/agent compose lab |
| **Nginx** | [nginx-reverse-proxy-tls](https://github.com/qwertqaze102-prog/nginx-reverse-proxy-tls) | TLS, security headers, rate limiting, reverse proxy |
| **Git** | [git-workflow-cheatsheet](https://github.com/qwertqaze102-prog/git-workflow-cheatsheet) | branch model, tags, review checklist for infra |
| **Python** | [python-infra-tools](https://github.com/qwertqaze102-prog/python-infra-tools) | healthcheck, cert expiry, inventory conversion |
| **Bash** | [bash-ops-toolkit](https://github.com/qwertqaze102-prog/bash-ops-toolkit) | health report, watchdog, backups, log rotation |
| **PowerShell** | [powershell-ops-toolkit](https://github.com/qwertqaze102-prog/powershell-ops-toolkit) | Windows host health, disks, events, safe restarts |

---

## 🧪 20-minute employer review path

1. **Docker:** run `docker-compose-microservices` → `curl /api/health`  
2. **Monitoring:** open Prometheus/Grafana stack + Zabbix lab READMEs  
3. **Automation:** skim Ansible role + Terraform bootstrap  
4. **K8s:** kustomize overlays + Helm chart  
5. **CI/CD:** Jenkinsfile + GitLab CI stages  
6. **Ops scripts:** Bash + PowerShell toolkits  

---

## 🛠 Full stack (resume line)

`Linux` · `Docker` · `Kubernetes (base)` · `Jenkins` · `GitLab CI` · `Ansible` · `Terraform` · `Prometheus` · `Grafana` · `Zabbix` · `Nginx` · `Git` · `Python` · `Bash` · `PowerShell`

## 📬 Contact
- Email: **vavdonin.84@mail.ru**
- GitHub: **https://github.com/qwertqaze102-prog**


## 🚀 Runnable lab (start here if you want live demo)

**[runnable-devops-lab](https://github.com/qwertqaze102-prog/runnable-devops-lab)** — готовые работы, которые поднимаются:

```bash
# without Docker
python no-docker/demo_lab.py
# with Docker
cd stacks/web-api && docker compose up -d --build
```

Looking for **DevOps / SRE / Infrastructure / SysAdmin** roles (remote / hybrid).

## Screenshots / how it looks

> Diagrams above show architecture. Run the stack locally and attach UI screenshots here if needed:
> - `docs/screenshots/` folder (optional)
> - keep secrets out of screenshots

