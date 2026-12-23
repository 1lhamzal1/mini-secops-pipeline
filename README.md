# 🛡️ Mini DevSecOps CI/CD Pipeline

![CI/CD](https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)
![Docker](https://img.shields.io/badge/Container-Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.9-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Trivy](https://img.shields.io/badge/Security-Trivy-1904DA?style=for-the-badge&logo=aquasecurity&logoColor=white)

A fully automated **DevSecOps CI/CD pipeline** that builds, packages, and scans a containerized Python application for security vulnerabilities using **Docker**, **GitHub Actions**, and **Trivy** before deployment.

---

## 📌 Project Architecture & Workflow

1. Developer pushes code or opens a pull request on `main`/`master`.
2. **GitHub Actions** checks out the repository and sets up **Docker Buildx**.
3. The workflow builds the container image (`my-app:latest`).
4. **Trivy** scans the image against up-to-date vulnerability databases.
5. Results are filtered for `CRITICAL` and `HIGH` severities and printed in the workflow logs.

---
```
## ✨ Key Features

- **Automated Continuous Integration (CI):** Automatically triggers the container build process on every `push` or `pull_request` to the `main`/`master` branch.
- **Automated Container Security Scanning (SecOps):** Integrates **Aqua Security Trivy** to scan the built Docker image against up-to-date vulnerability databases before any deployment.
- **Severity Threshold Filtering:** Specifically targets **CRITICAL** and **HIGH** severity vulnerabilities to cut through noise and prioritize actionable security fixes.
- **Actionable Reporting:** Generates a clear, structured vulnerability summary table directly inside the GitHub Actions workflow logs.

---

## 🛠️ Tech Stack & Tools

| Category | Technology |
| :--- | :--- |
| **Language** | Python 3.9 |
| **Containerization** | Docker (Docker Buildx) |
| **CI/CD Orchestration** | GitHub Actions |
| **Security Scanner** | Trivy (Aqua Security) |

---

## 📂 Repository Structure

```text
mini-secops-pipeline/
├── .github/
│   └── workflows/
│       └── ci.yml          # GitHub Actions CI/SecOps workflow configuration
├── app.py                  # Sample Python application
├── Dockerfile              # Container build configuration
└── README.md               # Project documentation

⚙️ How It Works

    1.

    Build Phase: The GitHub Actions runner initializes Docker Buildx and builds the application image tagged as my-app:latest with local loading enabled (load: true).
    2.

    Security Scan Phase: Trivy scans my-app:latest against updated CVE/vulnerability databases, filters results for CRITICAL and HIGH severities, and outputs a comprehensive analysis table inside the workflow logs.

🚀 Getting Started Locally

To run and test the containerized application on your local machine:

# 1. Clone the repository
git clone [https://github.com/1lhamzal1/mini-secops-pipeline.git](https://github.com/1lhamzal1/mini-secops-pipeline.git)
cd mini-secops-pipeline

# 2. Build the Docker image
docker build -t my-app:latest .

# 3. Run the container
docker run --rm -p 5000:5000 my-app:latest

docker run --rm -p 5000:5000 my-app:latest

👨‍💻 Author

Hamza Fouad — DevSecOps & Cloud Security Enthusiast
