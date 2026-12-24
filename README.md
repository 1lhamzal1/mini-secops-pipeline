# 🛡 Mini DevSecOps CI/CD Pipeline

![CI/CD](https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white)
![Docker](https://img.shields.io/badge/Container-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)
![Bandit](https://img.shields.io/badge/SAST-Bandit-FF5722?style=flat-square&logo=python&logoColor=white)
![Trivy](https://img.shields.io/badge/Security-Trivy-1904DA?style=flat-square&logo=aquasecurity&logoColor=white)

A fully automated DevSecOps CI/CD pipeline that builds, packages, and scans a containerized Python application for security vulnerabilities using Docker, GitHub Actions, Bandit, and Trivy before deployment.

---

## 📌 Project Architecture & Workflow

```mermaid
flowchart TD
    A[Code Push / Pull Request] --> B[GitHub Actions Triggered]
    B --> C[Checkout Repository Code]
    C --> D[Run Bandit SAST Scan]
    D --> E{SAST Issues Found?}
    E -->|Yes - Exit 1| F1[Block Pipeline & Report SAST Logs]
    E -->|No| G[Set up Docker Buildx]
    G --> H[Build Hardened Image - appuser]
    H --> I[Run Trivy Security Scan]
    I --> J{CRITICAL / HIGH CVEs?}
    J -->|Yes - Exit 1| F2[Block Pipeline & Report Trivy Logs]
    J -->|No| K[Pipeline Passed / Summary Generated]
```

---

## ✨ Key Features

- Automated Continuous Integration (CI): Automatically triggers the container build process on every push or pull_request to the main/master branch.
- Static Application Security Testing (SAST): Runs Bandit on Python source code inside GitHub Actions before building the container image.
- Automated Container Security Scanning (SecOps): Integrates Aqua Security Trivy to scan the built Docker image against up-to-date vulnerability databases before any deployment.
- Severity Threshold Filtering: Specifically targets CRITICAL and HIGH severity vulnerabilities to cut through noise and prioritize actionable security fixes.
- Actionable Reporting: Generates a clear, structured vulnerability summary table directly inside the GitHub Actions workflow logs.

---

## 🛠 Tech Stack & Tools

| Category | Technology |
| :--- | :--- |
| Language | Python 3.12 |
| SAST | Bandit |
| Containerization | Docker (Docker Buildx, non-root `appuser`) |
| CI/CD Orchestration | GitHub Actions |
| Security Scanner | Trivy (Aqua Security) |

---

## 📂 Repository Structure

```text
mini-secops-pipeline/
├── .github/
│   └── workflows/
│       └── ci.yml          # GitHub Actions CI/SecOps workflow configuration
├── app.py                  # Sample Python application
├── Dockerfile              # Hardened container build configuration
└── README.md               # Project documentation
```

---

## ⚙️ How It Works

1. SAST Phase: Bandit scans the Python source code (`bandit -r . -ll -x ./.venv,./venv`) and fails the pipeline if high-severity issues are detected.
2. Build Phase: The GitHub Actions runner initializes Docker Buildx and builds the hardened application image tagged as `my-app:latest` with non-root `appuser` and local loading enabled (`load: true`).
3. Security Scan Phase: Trivy scans `my-app:latest` against updated CVE/vulnerability databases, filters results for `CRITICAL` and `HIGH` severities with `ignore-unfixed: true` and `exit-code: '1'`, and outputs a comprehensive analysis table inside the workflow logs.

---

## 🚀 Getting Started Locally

To run and test the containerized application on your local machine:

```bash
# 1. Clone the repository
git clone https://github.com/1lhamzal1/mini-secops-pipeline.git
cd mini-secops-pipeline

# 2. Build the Docker image
docker build -t my-app:latest .

# 3. Run the container
docker run --rm -p 5000:5000 my-app:latest
```

---

## Security Evolution (CI/CD Journey)

This repository showcases an iterative DevSecOps workflow — evolving from passive scanning to active enforcement and remediation:

1. Detection: Integrated Aqua Security Trivy into GitHub Actions (`ci.yml`) to scan the containerized Python image and report OS/library CVEs (apt, gzip, etc.).
2. Enforcement: Upgraded the scan step with `exit-code: '1'`, `ignore-unfixed: true`, and `severity: 'CRITICAL,HIGH'` so the pipeline automatically fails when fixable severe vulnerabilities are detected.
3. Remediation: Hardened the Dockerfile by switching to `python:3.12-slim`, applying OS package upgrades (`apt-get upgrade -y --no-install-recommends`), cleaning up package caches, and running as a non-root user (`appuser`), restoring the pipeline to a passing green build.

## Security & Hardening Layers

- SAST (Bandit): Scans Python source code inside GitHub Actions before building the container image (`bandit -r . -ll -x ./.venv,./venv`).
- Container Hardening (Dockerfile): Uses `python:3.12-slim`, applies OS package upgrades (`apt-get upgrade -y --no-install-recommends`), cleans up `apt` lists, and drops privileges to a non-root user (`appuser`).
- Image Vulnerability Gate (Trivy): Enforces `exit-code: '1'` with `ignore-unfixed: true` and `severity: 'CRITICAL,HIGH'` to block vulnerable images from passing CI.

---

## 👨‍💻 Author

Hamza Fouad — *DevSecOps & Cloud Security Enthusiast*  
[![GitHub](https://img.shields.io/badge/GitHub-1lhamzal1-181717?style=flat-square&logo=github)](https://github.com/1lhamzal1)
