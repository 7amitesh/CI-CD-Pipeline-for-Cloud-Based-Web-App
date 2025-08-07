# 🚀 CI/CD Pipeline for Cloud-Based Web App

A complete DevOps project demonstrating automated deployment of a containerized Flask web application to an Azure Virtual Machine using **CI/CD pipelines** with **GitHub Actions**, **Ansible**, **Docker**, **Terraform**, and **Prometheus-Grafana** monitoring.

---

## 🛠️ Tech Stack & Tools

- **Backend App:** Flask (Python)
- **CI/CD:** GitHub Actions, Azure DevOps (optional)
- **Containerization:** Docker
- **Configuration Management:** Ansible
- **Infrastructure as Code:** Terraform
- **Web Server:** Nginx (Reverse Proxy)
- **Cloud Provider:** Microsoft Azure (VM)
- **Monitoring & Logging:** Prometheus, Grafana
- **Scripting:** Bash, Shell
- **Others:** Git, systemd, UFW (firewall), Ubuntu

---

## 🧩 Project Overview

### 🎯 Goal
To automate deployment of a Flask web app using modern DevOps tools and best practices, ensuring scalability, reliability, and visibility.

### 📦 Key Features

- Push-based CI/CD via GitHub Actions
- Dockerized application with multi-stage builds
- Automated provisioning of Azure infrastructure with Terraform
- Server configuration and app deployment using Ansible
- Reverse proxy setup with Nginx
- Monitoring system metrics and app status with Prometheus + Grafana
- Secure deployment with UFW and SSH key-based access

---

## 📁 Project Structure

```bash
.
├── app/                       # Flask application source code
│   └── app.py
├── Dockerfile                # Dockerfile for Flask app
├── nginx/
│   └── default.conf          # Nginx configuration file
├── ansible/
│   ├── playbook.yml          # Ansible playbook for provisioning
│   └── roles/
├── terraform/
│   └── main.tf               # Terraform Azure VM script
├── .github/
│   └── workflows/
│       └── ci-cd.yml         # GitHub Actions workflow
├── prometheus/
│   └── prometheus.yml        # Config for Prometheus scraping
├── grafana/
│   └── dashboards/           # JSON dashboards
└── README.md
