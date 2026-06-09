# Dockerized Web App with Docker Compose

## Overview
Containerized a Python Flask web application with a MySQL database using Docker and Docker Compose.

## Architecture
User → Flask App (Container) → MySQL Database (Container)

## Tools Used
- Docker
- Docker Compose
- Python Flask
- MySQL
- Ubuntu (Linux)

## Container Setup
| Container | Role |
|-----------|------|
| flask-app | Web application frontend |
| mysql-db  | Database backend |

## Key Highlights
- Multi-container setup managed with Docker Compose
- Service dependencies and networking configured
- Optimized Dockerfile using alpine base image
- Reduced environment setup time to under 2 minutes

## What I Learned
- Writing Dockerfiles for multi-tier applications
- Managing containers with Docker Compose
- Container networking and service dependencies
- Optimizing image size using alpine base images
