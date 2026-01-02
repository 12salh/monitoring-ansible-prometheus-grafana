# 🚀 Automated Monitoring Stack: Ansible + Podman

This project implements a complete monitoring stack using **Ansible** and **Podman** without Kubernetes. It automates the deployment of **Node Exporter**, **Prometheus**, and **Grafana** across multiple Linux nodes with persistent containers.

---

## 🏗️ Architecture Overview
* **Node1 (Production):** Node Exporter, Prometheus, Grafana.
* **Node2 (DR):** Node Exporter.
* **Flow:** Prometheus scrapes metrics from all Node Exporters; Grafana visualizes metrics using Prometheus as a data source.

---

## 📁 Project Structure
project-monitor-stack/
├── ansible.cfg
├── my-inventory
├── README.md
├── roles
│   ├── common
│   │   └── tasks
│   │       └── main.yml
│   ├── grafana
│   │   ├── files
│   │   │   └── container-grafana.service
│   │   └── tasks
│   │       └── main.yml
│   ├── node_exporter
│   │   ├── files
│   │   │   └── container-node_exporter.service
│   │   ├── tasks
│   │   │   └── main.yml
│   │   └── templates
│   │       └── node_exporter.service.j2
│   └── prometheus
│       ├── files
│       │   └── container-prometheus.service
│       ├── tasks
│       │   └── main.yml
│       └── templates
│           └── prometheus.yml.j2
└── site.yml

---

## ⚙️ Key DevOps Concepts
* **Infrastructure Automation:** Role-based Ansible design for configuration management.
* **Idempotency:** Ensures the system reaches the desired state without side effects.
* **Service Persistence:** Systemd integration for containers to survive node reboots.
* **Scalability:** Easily add more nodes to the inventory for monitoring.

---

## 🚀 Deployment Steps
1. **Configure Inventory:** Update `my-inventory` with your server IPs.
2. **Run Playbook:** `ansible-playbook -i my-inventory site.yml`

---

## 🛠️ Access & Configuration
* **Prometheus:** http://<Node1-IP>:9090
* **Grafana:** http://<Node1-IP>:3000 (Default: admin / admin)

### Sample PromQL Queries:
* **CPU usage:** 100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
* **Memory usage:** (node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes) / node_memory_MemTotal_bytes * 100

---

## 📌 Future Improvements
- [ ] Add Alertmanager for real-time alerts.
- [ ] Secure services using TLS.
- [ ] Auto-provision Grafana dashboards.
- [ ] Integrate CI/CD pipeline.

---

## 👨‍💻 Author
**Mohamed** - DevOps / Cloud / Linux Enthusiast
