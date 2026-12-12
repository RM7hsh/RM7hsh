# Раджабали Рахимов (`@RM7hsh`)

**Junior+ DevOps / SRE & Linux Infrastructure Engineer**  
Открыт к удалённой работе · Telegram: [@IRajabali](https://t.me/IRajabali) · Портфолио: [rm2007.web.app](https://rm2007.web.app) · Email: `radzabali2007@gmail.com`

Занимаюсь Linux-инфраструктурой, настройкой CI/CD, контейнеризацией и системами мониторинга. Работаю с инцидентами по метрикам и логам, автоматизирую рутинные задачи на Ansible, Bash и Python, пишу утилиты и сервисы на Go. Участвую во внедрении ИИ в инфраструктуру (агенты разбора инцидентов, MCP-серверы).

---

## Ключевой стек

| Направление | Технологии и инструменты |
|---|---|
| **ОС и российские платформы** | Linux (Debian, Ubuntu, Rocky Linux, Astra Linux SE, РЕД ОС, Альт Сервер) |
| **Контейнеры и оркестрация** | Docker, Docker Compose, Docker Swarm, Kubernetes (`kubeadm`, Ingress / Gateway API, Cilium eBPF, Rook-Ceph, Velero), Helm |
| **CI/CD и GitOps** | GitLab CI, Gitea Actions, GitHub Actions, локальные раннеры, кэширующий прокси (NORA), ArgoCD |
| **IaC и виртуализация** | Ansible, Terraform / OpenTofu, Packer, SaltStack, Proxmox VE, QEMU/KVM (`libvirt`) |
| **Мониторинг и логи** | VictoriaMetrics, VictoriaLogs, Prometheus, Grafana, Zabbix 6.4 / 7.0, Vector, ELK, Alertmanager, OpenTelemetry / Grafana Tempo |
| **Веб, сети и безопасность** | Nginx, HAProxy, Keepalived (VRRP), TCP/IP, VLAN, OSPF/BGP, VPN, `iptables`/`nftables`, Samba AD / FreeIPA / ALD Pro, Keycloak (OIDC), OpenBao (PKI) |
| **БД, брокеры и код** | PostgreSQL (WAL/PITR, CNPG), MySQL 8 / NDB Cluster, Valkey / Redis, Kafka, ClickHouse, RabbitMQ · Bash, Python, Go |

---

## Что делаю на практике (коммерческий и командный опыт)

- **CI/CD:** перевёл сборки с Drone CI на Gitea Actions, настроил локальные раннеры, общие шаблоны пайплайнов и автозапуск релизов через webhook; развернул кэширующий прокси NORA для ускорения и автономности сборок.
- **Миграция и доставка сервисов:** самостоятельно перенёс сервис из развёртывания через Ansible в Docker Swarm (с MySQL и Nginx).
- **Мониторинг и логи:** развиваю стек VictoriaMetrics, Grafana, Vector, VictoriaLogs и Zabbix — настраиваю экспортеры, алерты и подключение новых серверов через Ansible, расследую сбои (диски, OOM, нагрузка, сеть).
- **ИИ и автоматизация:** разработал Python-агента для первичного разбора алертов Zabbix и read-only MCP-сервер для безопасной работы ИИ с данными мониторинга и IPAM.
- **Linux и железо:** администрирование серверов с нуля (RAID, IPMI), траблшутинг и автоматизация на Bash / Python.

---

## Флагманский проект: `RM Cloud Platform` (`4 + 1` архитектура)

Открытая облачная платформа в 5 репозиториях — от развёртывания ВМ в Proxmox через OpenTofu/Ansible до Kubernetes GitOps, мониторинга и хаос-тестирования:

| Репозиторий | Слой | Что внутри |
|---|---|---|
| [**rm-cloud-platform**](https://github.com/RM7hsh/rm-cloud-platform) | Обзор и эксплуатация | Архитектура, матрица сервисов, инструкции проверки и runbook-и на аварии |
| [**rm-infra-bootstrap**](https://github.com/RM7hsh/rm-infra-bootstrap) | Слой 0–1 (IaaS и Core) | Packer-образы, OpenTofu для Proxmox, роли Ansible: HAProxy + Keepalived, CoreDNS, OpenBao CA, NORA, Gitea, VictoriaMetrics/Logs, `kubeadm` |
| [**rm-k8s-platform**](https://github.com/RM7hsh/rm-k8s-platform) | Слой 2 (GitOps) | ArgoCD App-of-Apps: Cilium eBPF + Gateway API + Tetragon, Rook-Ceph, CloudNativePG, Valkey, Keycloak OIDC, Kyverno, Trivy, Velero S3 DR, Tempo |
| [**rm-telemetry-service**](https://github.com/RM7hsh/rm-telemetry-service) | Слой 3 (Сервис) | REST-сервис на Go (PostgreSQL + Valkey + OpenTelemetry + Prometheus `/metrics` + JSON-логи), Helm-чарт и CI/CD-пайплайн |
| [**rm-sre-toolkit**](https://github.com/RM7hsh/rm-sre-toolkit) | Слой 4 (SRE и тесты) | CLI-утилита `labctl` на Go (healthcheck, LogsQL, бэкапы), дашборды Grafana, нагрузочные тесты `k6` и проверка отказа подов |

---

## Другие открытые репозитории

| Репозиторий | Назначение |
|---|---|
| [**rm-competitions**](https://github.com/RM7hsh/rm-competitions) | Все финалы и призовые места на ИТ-чемпионатах и олимпиадах |
| [**redos-itplanet-ansible-lab**](https://github.com/RM7hsh/redos-itplanet-ansible-lab) | Автоматизация стенда РЕД ОС на Ansible (Samba AD, DHCP, Squid, iRedMail, Nextcloud, `firewalld`) |
| [**terraform-ansible-docker-lab**](https://github.com/RM7hsh/terraform-ansible-docker-lab) | Провижининг пула ВМ в Proxmox через Terraform + Ansible, Docker и приватный Registry |
| [**infrastructure-automation-blueprint**](https://github.com/RM7hsh/infrastructure-automation-blueprint) | Шаблон IaC с Terraform, Ansible, Docker Compose и проверками в GitHub Actions CI |
| [**ansible-linux-monitoring-platform**](https://github.com/RM7hsh/ansible-linux-monitoring-platform) | Ansible-развёртывание стека Prometheus, Grafana, Alertmanager, Blackbox и Node Exporter с CI |
| [**linux-hardening-audit-toolkit**](https://github.com/RM7hsh/linux-hardening-audit-toolkit) | Python CLI для базового аудита безопасности Linux (SSH, firewall, sudo, systemd, порты) с тестами `pytest` |

---

## Соревнования (только финалы)

- **«Профессионалы» 2026** (сетевое и системное администрирование) — **1 место** на региональном чемпионате, **4 место** на итоговом межрегиональном этапе
- **«Технокактус» 2026** (Alt/Linux Skills) — **1 место**
- **«СтудИТ»** (сетевое и системное администрирование) — **3 место** (2026), **6 место** (2025)
- **«ИТ-Планета» 2026** — **4 место** (Astra Linux), финалист (РЕД ОС)
- **DevOps Sprint от МТС** — **5 место** (GitLab CI, Helm)
- **Open OS Challenge 2025** — **9 место** в очном финале
- **UserCup 2026** — **5 место** (промпты), **8 место** (аналитика Loginom) · **«Траектория будущего» 2025** — **4 место**

Подробнее: [**rm-competitions**](https://github.com/RM7hsh/rm-competitions)
