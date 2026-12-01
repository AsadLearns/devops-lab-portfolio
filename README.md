# DevOps Lab Portfolio

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)

A hands-on **DevOps & CI/CD Portfolio** demonstrating containerized Python/Flask web application delivery using **Docker**, **Jenkins**, and **GitHub Actions**.

## Architecture & Pipeline
- **Application Layer:** Python Flask backend (`app.py`, `requirements.txt`) serving HTML/Jinja2 templates (`templates/`).
- **Containerization:** `Dockerfile` packaging the Flask service for reproducible local and cloud deployments.
- **CI/CD Automation:**
  - `Jenkinsfile` — Declarative Jenkins pipeline for build, test, and container stages.
  - `.github/` — GitHub Actions workflows for automated repository CI checks.

## Repository Structure
```text
devops-lab-portfolio/
├── .github/             # GitHub Actions CI/CD workflows
├── templates/           # Flask HTML templates
├── app.py               # Flask application entrypoint
├── Dockerfile           # Container image definition
├── Jenkinsfile          # Jenkins CI/CD pipeline
├── requirements.txt     # Python dependencies
└── index.html           # Static portfolio landing page
```

## Getting Started

### Run Locally
```bash
pip install -r requirements.txt
python app.py
```

### Run with Docker
```bash
docker build -t devops-lab-portfolio .
docker run -p 5000:5000 devops-lab-portfolio
```