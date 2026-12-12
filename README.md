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

## Production & SRE Highlights

- **Highload Observability & Swarm/K8s Operations:** Integrated multi-node microservices (40+ services, Kafka, Redis, ProxySQL, TCP/WebSocket telemetry receivers) into centralized VictoriaMetrics, VictoriaLogs, Vector (VRL), and Grafana stacks; tuned `cAdvisor` memory limits (`128m`) to eliminate OOM risks and built node/process exporter monitoring for non-containerized media/video hosts.
- **Monitoring Migration & Storage Tuning:** Engineered safe Zabbix 6.4 -> 7.0 LTS migration testing with PostgreSQL 17 / TimescaleDB to resolve 1.45 TB database degradation and proxy compatibility.
- **Disaster Recovery & Data Reliability:** Implemented Bareos + PostgreSQL continuous WAL archiving and Point-in-Time Recovery (PITR) workflows, plus Kubernetes Velero backups to Ceph S3.
- **SRE Automation & AIOps Tooling:** Built Python MCP servers and automated alert-triage workflows integrating Zabbix, NetBox IPAM, VictoriaMetrics, and VictoriaLogs APIs, alongside Go operational CLIs.
