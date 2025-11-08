# AI Agent Instructions

This document provides essential context for AI agents working in this DevOps bootcamp project.

## Project Overview

This is a DevOps bootcamp project focused on infrastructure automation and modern DevOps practices using AI-assisted development with Gemini. The project covers:

- Containerization with Docker
- Container orchestration with Kubernetes
- CI/CD automation using GitHub Actions
- Observability stack with Prometheus and Grafana
- AI-assisted DevOps using Gemini prompting

## Key Directories and Files

*This section will be updated as project files are added, but expected structure includes:*

- `/docs` - Project documentation and guides
- `/docker` - Dockerfile(s) and container configurations
- `/k8s` - Kubernetes manifests and configurations
- `/.github/workflows` - GitHub Actions workflow definitions
- `/monitoring` - Prometheus and Grafana configurations

## Development Workflow

### Setting Up the Development Environment

Required tools:
- Docker Desktop
- kubectl CLI
- GitHub CLI
- Local Kubernetes cluster (e.g., minikube, kind, or Docker Desktop K8s)
- Prometheus & Grafana (to be deployed on K8s)

*Specific setup instructions will be added as development progresses.*

### Build and Test

*Build and test procedures, including Docker image building, K8s deployments, and monitoring setup will be documented here.*

## Coding Conventions

Key practices to follow:
- Infrastructure as Code (IaC) for all configurations
- Docker multi-stage builds for optimized images
- Kubernetes manifest organization by component
- Monitoring-driven development with proper instrumentation
- AI-assisted development using Gemini prompts

## Integration Points

The project will integrate with:
- GitHub Container Registry for Docker images
- Kubernetes cluster for deployments
- GitHub Actions for CI/CD pipelines
- Prometheus for metrics collection
- Grafana for metrics visualization

*Specific integration details and configurations will be added as they are implemented.*

---

Note: This document will be continuously updated with concrete examples and patterns as the project evolves. Each section will include specific code examples and configurations once implemented.

For updates or clarifications, please provide feedback on:
1. Specific requirements for each component (Docker, K8s, monitoring)
2. Preferred patterns for configuration management
3. Any additional tools or integrations to be included