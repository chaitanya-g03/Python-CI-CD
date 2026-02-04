# CI/CD Pipeline for Python Application

## 📌 Project Overview
This project demonstrates an end-to-end CI/CD pipeline for a Python-based application.  
The pipeline automates code integration, Docker image creation, image push to Docker Hub, and deployment on an AWS EC2 instance using Jenkins.

The goal of this project is to implement a real-world DevOps workflow similar to what is used in production environments.

---

## 🛠️ Tech Stack Used
- **Operating System:** Linux (Ubuntu)
- **Version Control:** Git & GitHub
- **CI/CD Tool:** Jenkins
- **Containerization:** Docker
- **Container Registry:** Docker Hub
- **Cloud Platform:** AWS EC2
- **Application:** Python (Flask)

---

## 🔄 CI/CD Workflow
1. Developer pushes code to GitHub.
2. Jenkins pipeline is triggered.
3. Jenkins pulls the latest code from GitHub.
4. Jenkins builds a Docker image for the Python application.
5. Jenkins pushes the Docker image to Docker Hub.
6. Jenkins deploys the Docker container on an AWS EC2 instance.
7. The application is accessible via EC2 public IP.

---

## 📂 Project Structure
├── app.py # Python Flask application
├── requirements.txt # Python dependencies
├── Dockerfile # Docker image definition
├── Jenkinsfile # Jenkins CI/CD pipeline
└── README.md # Project documentation
