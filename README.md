# 🛡️ Mini DevSecOps CI/CD Pipeline

A fully automated DevSecOps pipeline that builds, tests, and scans a containerized Python application for security vulnerabilities using Docker, GitHub Actions, and Trivy.

---

## 📌 Project Architecture & Workflow

`mermaid
graph TD
    A[Code Push / PR] --> B[GitHub Actions Triggered]
    B --> C[Checkout Repository Code]
    C --> D[Set up Docker Buildx]
    D --> E[Build Docker Image]
    E --> F[Run Trivy Security Scan]
    F -->|Critical/High Vulnerabilities Checked| G[Pipeline Passed / Summary Generated]

  🚀 Key Features
​Continuous Integration (CI): Automates the container building process on every commit or pull request to main/master branches.
​Automated Security Scanning (SecOps): Integrates Trivy to perform vulnerability scanning on the built Docker image before deployment.
​Severity Thresholds: Filters scan results to target CRITICAL and HIGH severity vulnerabilities to optimize security review.  

​🛠️ Tech Stack & Tools
​Language: Python 3.9
​Containerization: Docker
​CI/CD Orchestration: GitHub Actions
​Security Scanner: Trivy (Aqua Security)

Repository Structure
mini-secops-pipeline/
├── .github/
│   └── workflows/
│       └── ci.yml          # GitHub Actions CI/SecOps workflow configuration
├── app.py                  # Sample Python application
├── Dockerfile              # Docker container configuration
└── README.md               # Project documentation

⚙️ How It Works
​Build Phase: GitHub Actions runner sets up Docker Buildx and builds the image tagged as my-app:latest with local loading enabled (load: true).
​Security Scan Phase: Trivy scans my-app:latest against updated vulnerability databases and generates a comprehensive analysis table directly inside the Action workflow logs.

​👤 Author
​  Hamza Fouad - DevSecOps / Cloud Security Enthusiast
