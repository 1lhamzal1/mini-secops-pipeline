
# Mini DevSecOps CI/CD Pipeline

A fully automated DevSecOps CI/CD pipeline that builds, scans, and hardens containerized Python applications using GitHub Actions, Bandit, Docker, and Trivy.

## Security & Hardening Layers

- **SAST (Bandit):** Scans Python source code inside GitHub Actions before building the container image (`bandit -r . -ll -x ./.venv,./venv`).
- **Container Hardening (Dockerfile):** Uses `python:3.12-slim`, applies OS package upgrades (`apt-get upgrade -y --no-install-recommends`), cleans up `apt` lists, and drops privileges to a non-root user (`appuser`).
- **Image Vulnerability Gate (Trivy):** Enforces `exit-code: '1'` with `ignore-unfixed: true` and `severity: 'CRITICAL,HIGH'` to block vulnerable images from passing CI.

## Security Evolution (CI/CD Journey)

1. **Detection:** Integrated Aqua Security Trivy into GitHub Actions (`ci.yml`) to scan the containerized Python image and report OS/library CVEs.
2. **Enforcement:** Upgraded the scan step with `exit-code: '1'`, `ignore-unfixed: true`, and `severity: 'CRITICAL,HIGH'` so the pipeline automatically fails when fixable severe vulnerabilities are detected.
3. **Remediation & Hardening:** Hardened the `Dockerfile` by switching to `python:3.12-slim`, applying OS package upgrades, cleaning up package caches, and running as a non-root user (`appuser`), restoring the pipeline to a passing green build.

## Author

**Hamza Fouad** — DevSecOps & Cloud Security Enthusiast

[![GitHub](https://img.shields.io/badge/GitHub-1lhamzal1-181717?style=flat-square&logo=github)](https://github.com/1lhamzal1)
