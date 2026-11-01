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
