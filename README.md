# 🚀 Automated Monitoring Stack using Ansible, Podman, Prometheus & Grafana

This project demonstrates how to **automate a complete monitoring stack** using **Ansible** and **Podman** without Kubernetes.  
The stack includes:

- **Node Exporter** for system metrics
- **Prometheus** for metrics collection and storage
- **Grafana** for visualization and dashboards

The project is designed with **real DevOps practices** and focuses on:
- Automation
- Idempotency
- Service persistence after node reboot
- Clean role-based Ansible structure

---

## 🏗️ Architecture Overview
+-------------------+ +-------------------+
| Node1 | | Node2 |
| (Production Node) | | (DR Node) |
|-------------------| |-------------------|
| - Node Exporter | | - Node Exporter |
| - Prometheus | | - Grafana |
| - Podman | | - Podman |
+-------------------+ +-------------------+

Prometheus scrapes metrics from all Node Exporters
Grafana connects to Prometheus as a Data Source


---

## 🧰 Technologies Used

- **Ansible** – Configuration management & automation
- **Podman** – Container runtime (Docker alternative)
- **Prometheus** – Metrics collection
- **Node Exporter** – Host metrics exporter
- **Grafana** – Metrics visualization
- **Docker Hub (docker.io)** – Image registry

---

## 📁 Project Structure

project-monitor-stack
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

## ⚙️ Inventory Example

```ini
[production]
Node1 ansible_host=192.168.80.134

[DR]
Node2 ansible_host=192.168.80.135

---

## 🎯Key DevOps Concepts Demonstrated

- Role-based Ansible design

- Infrastructure automation

- Containerized monitoring without Kubernetes

- Configuration management

- High availability mindset (Production & DR)

- System observability

## 📌 Future Improvements

- Add Alertmanager

- Secure services with TLS

- Add Grafana dashboards automatically

- Use Ansible Vault for secrets

- Add CI/CD pipeline 

## 👨‍💻 Author

Mohamed
DevOps / Cloud / Linux Enthusiast
