# 🚀 Automated Monitoring Stack: Ansible + Podman

This project automates the deployment of a complete monitoring stack (Prometheus, Grafana, and Node Exporter) across multiple Linux nodes without Kubernetes.

---

## 🏗️ Architecture Overview
- **Node1 (Production):** Node Exporter, Prometheus, Grafana.
- **Node2 (DR):** Node Exporter.
- **Flow:** Prometheus scrapes metrics from all nodes; Grafana visualizes data via Prometheus data source.

---

## 📁 Project Structure
```text
monitoring-project/
├── inventory/my-inventory
├── group_vars/all.yml
├── roles/
│   ├── node_exporter/tasks/main.yml
│   ├── prometheus/tasks/main.yml
│   ├── prometheus/files/prometheus.yml
│   └── grafana/tasks/main.yml
├── site.yml
└── README.md

## 🚀 Deployment Steps
1. Clone the repository:
git clone https://github.com/your-username/monitoring-project.git && cd monitoring-project
2. Run the Ansible playbook:
ansible-playbook site.yml -i inventory/my-inventory

## 🛠️ Access & Configuration
• Prometheus: http://<Node1-IP>:9090
• Grafana: http://<Node1-IP>:3000 (Default: admin / admin)
Sample PromQL Query (CPU Usage):
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
## ✨ Key DevOps Concepts
• Infrastructure Automation: Role-based Ansible design.
• Container Persistence: Using --restart=always to survive node reboots.
• Observability: Full system metrics collection and visualization.
## 👨‍💻 Author
Mohamed - DevOps / Cloud / Linux Engineer
