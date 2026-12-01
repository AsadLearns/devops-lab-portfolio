# DevOps Lab Portfolio

A hands-on DevOps and CI/CD portfolio project demonstrating containerized Python/Flask application delivery using **Docker**, **Jenkins**, and **GitHub Actions**.

## Tech Stack

- **Backend:** Python, Flask (`app.py`, `requirements.txt`)
- **Frontend:** HTML / Jinja2 (`templates/`, portfolio pages)
- **Containerization:** Docker (`Dockerfile`)
- **CI/CD:** Jenkins (`Jenkinsfile`) & GitHub Actions (`.github/`)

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