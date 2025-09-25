# Project 1 - Xausy

This is my DevOps learning project.  
In this project I will practice Git, Docker, Ansible, Kubernetes, CI/CD and more.


📌 Project Specification – Task Manager App
📝 Overview

The Task Manager App is a simple web application that allows users to create, manage, and track tasks.
It will serve as a DevOps learning project, demonstrating Git workflows, Dockerization, CI/CD pipelines, Kubernetes deployments, Helm charts, automation with n8n, and security best practices.

🎯 Objectives

Learn modern DevOps practices by applying them to a real project.

Practice CI/CD pipelines with GitHub Actions and Jenkins.

Gain hands-on experience with Docker, Kubernetes, Helm, and Ansible.

Integrate OAuth authentication for security.

Follow 12-Factor App principles for app design.

🔹 Features
Core Features

Add new tasks.

Mark tasks as complete/incomplete.

Edit existing tasks.

Delete tasks.

View list of tasks in a clean UI.

Optional Advanced Features

User authentication with OAuth (Google/GitHub login).

Tasks linked to individual users.

Notifications via n8n workflows (e.g., Slack/Telegram alert when new task added).

Task deadlines & reminders.

🛠️ Tech Stack

Frontend: React + TailwindCSS

Backend: Node.js + Express

Database: PostgreSQL

DevOps & Tools:

Git, GitHub, GitHub Actions

Jenkins (alternative CI/CD)

Docker & Docker Compose

Kubernetes + Helm Charts

Ansible (for infra setup)

n8n (for automation)

OAuth (Google/GitHub)

Trivy (for container security scanning)

📂 Project Structure (Planned)
project-1-xausy/
│── frontend/          # React app
│   ├── src/           # Components, pages
│   └── Dockerfile     
│
│── backend/           # Node.js Express API
│   ├── src/           # Routes, controllers
│   ├── Dockerfile
│   └── database.sql   # DB schema (Postgres)
│
│── deploy/            # DevOps files
│   ├── docker-compose.yml
│   ├── k8s/           # Kubernetes manifests
│   ├── helm/          # Helm chart
│   ├── ansible/       # Ansible playbooks
│   └── ci-cd/         # GitHub Actions & Jenkins pipelines
│
└── README.md          # Documentation

🚀 DevOps Roadmap for This Project
Phase 1: Git & GitHub

Initialize Git repo.

Create branching workflow (feature → develop → main).

Push code to GitHub.

Phase 2: Frontend + Backend

Build basic React frontend (task UI).

Build Express backend API with CRUD routes.

Connect backend to PostgreSQL DB.

Phase 3: Dockerization

Write Dockerfile for frontend & backend.

Use docker-compose to run frontend + backend + DB.

Phase 4: CI/CD

Set up GitHub Actions pipeline:

Lint & test code.

Build Docker images.

Push to GitHub Container Registry (GHCR).

Replicate pipeline with Jenkins.

Phase 5: Deployment

Deploy app using Kubernetes.

Package with Helm charts for easy deployment.

Phase 6: Automation & Security

Automate infra setup with Ansible.

Add OAuth login (Google/GitHub).

Add n8n workflow (notify on new task).

Scan Docker images with Trivy.

✅ Deliverables

A functional Task Manager app.

A fully documented GitHub repo.

Working CI/CD pipelines with GitHub Actions and Jenkins.

Docker + Kubernetes deployment.

Helm charts for packaging.

Notes & documentation of DevOps learnings.