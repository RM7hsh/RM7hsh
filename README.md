# Rajabali Rahimov

**DevOps / SRE & Linux Infrastructure Engineer**

Building production-grade Linux infrastructure, high-availability Kubernetes & container platforms, full-stack observability pipelines, and end-to-end IaC/GitOps automation.

---

## Core Engineering Stack

- **Infrastructure as Code & Virtualization:** OpenTofu / Terraform, Ansible, Packer, Proxmox VE, QEMU/KVM (`libvirt`), SaltStack
- **Kubernetes & Cloud-Native:** Kubernetes (`kubeadm` HA), Cilium (eBPF, Gateway API, L2 LB, Hubble, Tetragon), ArgoCD (App-of-Apps), Rook-Ceph (RBD, CephFS, S3 RGW), CloudNativePG, Valkey, Kyverno, Trivy Operator, cert-manager, External Secrets, Velero DR
- **Edge, PKI & Identity:** HAProxy, Keepalived (VRRP), CoreDNS + etcd, OpenBao (PKI Root/Intermediate CA), Keycloak (OIDC/OAuth2 SSO), NORA OCI pull-through cache
- **Observability & Telemetry:** VictoriaMetrics, VictoriaLogs, `vmagent`, `vmalert`, Alertmanager, Vector (VRL), Grafana (Dashboards-as-Code), Grafana Tempo, OpenTelemetry, `cAdvisor`, `node_exporter`, `process_exporter`, Zabbix 6.4 / 7.0 LTS
- **Automation & Backend:** Go (`net/http`, Prometheus client, OpenTelemetry, Cobra/CLI), Python (REST APIs, MCP servers, AIOps triage), Bash, GitHub/Gitea Actions CI/CD
- **Databases, Messaging & OS:** PostgreSQL (WAL archiving, PITR, TimescaleDB, CNPG), MySQL 8 / NDB Cluster, ClickHouse, Redis / Valkey, Apache Kafka, RabbitMQ; Ubuntu/Debian, RHEL/Rocky/RED OS, Astra Linux, ALT Linux

---

## Flagship Platform: RM Cloud Platform (`4 + 1` Architecture)

100% open-source, license-free private cloud built from bare hypervisor to GitOps observability and chaos testing:

| Repository | Layer | Scope |
|---|---|---|
| [**rm-cloud-platform**](https://github.com/RM7hsh/rm-cloud-platform) | Umbrella Portal | Full architecture, network/VIP matrix, verification guide, Alertmanager runbooks |
| [**rm-infra-bootstrap**](https://github.com/RM7hsh/rm-infra-bootstrap) | Layer 0–1 (IaaS & Core) | Packer golden image, OpenTofu Proxmox modules, Ansible roles (`HAProxy+Keepalived`, `CoreDNS`, `OpenBao CA`, `NORA`, `Gitea`, `VictoriaMetrics/Logs`, `kubeadm` K8s) |
| [**rm-k8s-platform**](https://github.com/RM7hsh/rm-k8s-platform) | Layer 2 (GitOps Platform) | ArgoCD App-of-Apps, Cilium eBPF + Gateway API + Tetragon, Rook-Ceph + CSI, CNPG HA, Keycloak OIDC, Kyverno, Trivy, Velero S3 DR, Tempo/OTel |
| [**rm-telemetry-service**](https://github.com/RM7hsh/rm-telemetry-service) | Layer 3 (Workload) | Go REST microservice (CNPG PostgreSQL + Valkey + OpenTelemetry + Prometheus `/metrics` + JSON logs), Helm chart & CI/CD |
| [**rm-sre-toolkit**](https://github.com/RM7hsh/rm-sre-toolkit) | Layer 4 (SRE & Chaos) | Go CLI `labctl`, Grafana 24-grid Dashboards-as-Code, `k6` load testing & PodChaos failure injection |

---

## Work Highlights

- **CI/CD:** moved builds from Drone CI to Gitea Actions with local runners, shared pipeline templates and a package/image cache (NORA).
- **Monitoring & logs:** VictoriaMetrics, Grafana, Vector, VictoriaLogs and Zabbix; alerts, exporters, onboarding new servers with Ansible.
- **Delivery:** moved a service from Ansible-based deployment to Docker Swarm.
- **AI in infrastructure:** Python agent for alert triage and a read-only MCP server for monitoring data.

---

## Соревнования

Финалы, в которые я прошёл: «Профессионалы» 2026 (1 место на региональном чемпионате, 4 место на итоговом этапе), «Технокактус» 2026 Alt/Linux Skills (1 место), «СтудИТ» 2026 (3 место), «ИТ-Планета» 2026 Astra Linux (4 место), DevOps Sprint от МТС (5 место), Open OS Challenge 2025 (9 место) и другие.
Подробности по каждому конкурсу: [**rm-competitions**](https://github.com/RM7hsh/rm-competitions). Решение по РЕД ОС на Ansible: [redos-itplanet-ansible-lab](https://github.com/RM7hsh/redos-itplanet-ansible-lab).

---

Telegram: [@IRajabali](https://t.me/IRajabali) · Site: [rm2007.web.app](https://rm2007.web.app)
